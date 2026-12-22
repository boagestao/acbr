# ACBr — dependências do DF-e do Boa Gestão

Fontes e schemas do [Projeto ACBr](https://projetoacbr.com.br/) (SVN `trunk2`), na revisão gravada em `REVISAO`, e as bibliotecas nativas usadas para compilar e rodar o serviço DF-e do monorepo [boagestao/bg](https://github.com/boagestao/bg) (`dfe/`).

- `Fontes/` — `trunk2/Fontes`
- `Schemas/` — `trunk2/Exemplos/ACBrDFe/Schemas`
- `Bibliotecas/` — bibliotecas nativas do DF-e, por plataforma (`x86_64`, `aarch64`, `win64`): `libsagui` (servidor HTTP do Brook) e, no Windows, as DLLs do OpenSSL, libxml2, libxslt e libiconv. Não vêm do ACBr e o `atualiza.sh` não mexe nelas.

Ajustes locais, aplicados pelo `atualiza.sh`:

- o DANFE da NF-e (`ACBrNFeDANFeFPDF.pas` e o leiaute da Reforma Tributária, NT 2026.010, em `ACBrNFeDANFeFPDFRTC.pas`) e o da NFC-e (`ACBrNFCeDANFeFPDF.pas`) usam Arial no lugar de Times.
- no DANFE da Reforma Tributária (`ACBrNFeDANFeFPDFRTC.pas`), a caixa da chave de acesso e o valor de cada campo reduzem a fonte até caber (em retrato, a chave perdia os últimos dígitos com Arial, e nome, endereço, bairro e município longos perdiam o fim, com Arial ou Times), e o quadro de faturas, que imprime no máximo 24 duplicatas, avisa no título quando há mais ("FATURA / DUPLICATAS (24 DE n - DEMAIS NO XML)"). Nas linhas dos itens, as colunas de alíquotas e de valores ficam "ICMS / CBS" na primeira linha e "IBS UF / IBS MUN" na segunda, sempre (zero incluído), e "IPI / IS" na terceira, cada um só quando tem base, alíquota ou valor; a coluna das bases segue a mesma ordem (ICMS, IBS/CBS, IPI, IS) e sobe as linhas seguintes. Sem IPI e sem IS, o item fica com duas linhas de tributos. A altura guardada pelo quadro dos itens fica limitada ao espaço da página: sem isso, a nota de 3 páginas ou mais em que os itens enchem uma página de continuação, sobrando menos de 0,5 mm, criava páginas sem fim (a impressão não terminava e a memória do processo crescia sem parar). O script falha se não achar os trechos: nesse caso, conferir se o ACBr mudou ou corrigiu o leiaute e rever os ajustes.
- em `ACBrDFeHttpOpenSSL.pas`, `Abortar` (usado no limite de tempo com `TimeOutPorThread`) só derruba a conexão (`synsock.Shutdown`), em vez de `Sock.CloseSocket`. O ACBr liberava a sessão do OpenSSL na thread da requisição enquanto a thread de envio ainda podia estar no `SSL_read`: a escrita em memória liberada corrompia o heap da libc e o DF-e parava de responder (18 e 22/12/2026). Defeito do próprio ACBr, igual na r49897: remover daqui quando for corrigido lá.

## Backports sobre a revisão de `REVISAO`

Trechos de revisões posteriores do `trunk2` aplicados à mão, sem subir o ACBr inteiro. O `atualiza.sh` não os reaplica: uma atualização para uma revisão que já os contenha os mantém; para uma revisão anterior, os perde (o script avisa).

- **NFS-e Padrão Nacional 1.02 em homologação** (sobre a r49505): a Produção Restrita da Sefin só aceita `versao="1.02"` na DPS e no `pedRegEvento` desde 07–08/12/2026 (Release 3 da NT 009); 1.00 e 1.01 voltam E1235. Entraram só os trechos da NFS-e nacional:
  - r49673: `Schemas/NFSe/PadraoNacional/1.02/Homologacao`;
  - r49674 (Release 3): `ntPN009v102`, `VersaoNTPadraoNacionalToVersaoXML` e `VersaoXMLAmbiente` em `Fontes/ACBrDFe/ACBrNFSeX` (a DPS e o evento saem com a versão da NT do ambiente, e a pasta e o nome do schema seguem essa versão); no `ACBrNFSeXServicos.ini`, só `HomVersaoNT=009.1.02` (as adesões de municípios posteriores à r49505 ficaram de fora);
  - r49688: escolha do nome do arquivo de schema (`Pos('DPS_v', ...) = 1`);
  - `ACBrNFSeXServicos.res` regenerado a partir do `.ini` (só o payload `RCDATA` muda; o cabeçalho do recurso é o original).

  Em produção (`ProVersaoNT=0`) o XML não muda: DPS 1.01. A virada da NT 009 em produção (URL própria, `/v2`) pede outra atualização. Sai daqui quando o `REVISAO` passar da r49688.

## Uso no monorepo

`dfe/acbr.lock` guarda o commit deste repositório usado pelo DF-e. `dfe/scripts/acbr.sh` (também chamado por `bun run setup` e pelo `build.sh` do DF-e) instala essa versão em `dfe/libs/acbr/` (`Fontes/`, `Schemas/` e `Bibliotecas/`), como o `bun install` faz com o `node_modules`.

## Atualização

1. `./atualiza.sh` (ou `./atualiza.sh <revisão>`), que precisa do `svn` e do `rsync`.
2. Revisar o diff, commitar como `ACBr trunk2 r<revisão>` e fazer push.
3. No monorepo, gravar o commit novo em `dfe/acbr.lock`, rodar `dfe/scripts/acbr.sh`, compilar o DF-e e commitar o lock junto com os ajustes de código.

## Licença

O ACBr é distribuído sob a LGPL; ver os cabeçalhos dos fontes e o site do projeto.
