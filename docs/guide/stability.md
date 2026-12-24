> Traduzido de [telvax/telvax@94d3c4f](https://github.com/telvax/telvax/commit/94d3c4f66bf8fcc1f3f4bbd556827c6e55a4dc02) (`docs/guide/stability.md`).

## Branches e lançamentos

O Telvax usa três branches de longa duração, com portões de CI progressivamente mais caros para que o trabalho
cotidiano seja rápido:

| Branch | Portão | Finalidade |
|---|---|---|
| `develop` | formatação + `cargo check` (alguns minutos) | trabalho cotidiano; mescle PRs pequenos aqui |
| `pre-release` | o portão rápido completo, mais jobs lentos em cada push | integração e pré-releases `-rc.N` |
| `main` | fila de merge (CI completo sobre o resultado mesclado) | apenas lançamentos estáveis |

Promova de `develop` para `pre-release` com um PR quando um grupo de mudanças estiver pronto para testes reais.
Corte uma pré-release a partir de `pre-release` com `scripts/cut-prerelease.sh 1.1.0-rc.1` (ou **Actions →
Pre-release → Run workflow** quando esse workflow estiver no branch padrão). Isso compila e publica binários de
teste; `releases/latest` continua no lançamento estável. Instale um com:

```sh
curl -fsSL https://raw.githubusercontent.com/telvax/telvax/main/scripts/install.sh | sh -s -- 1.1.0-rc.1
```

Todo domingo às 23:00 de Brasília (segunda-feira, 02:00 UTC), um workflow abre um PR de `pre-release` → `main` se
houver mudanças e o coloca na fila de merge. Ele não faz nada quando os branches são iguais, então a fila não é
usada sem necessidade. O lançamento estável semanal roda segunda-feira às 07:00 UTC (04:00 de Brasília), depois
desse merge. Um PR ainda pode ser promovido manualmente a qualquer momento abrindo o mesmo PR e enfileirando-o.

# Estabilidade da sintaxe

Esta página é sobre a linguagem. O que mais a 1.0 mantém (a linha de comando, as saídas JSON, os arquivos, as
plataformas) está em [o que a 1.0 promete](https://github.com/telvax/telvax/blob/main/docs/guide/compatibility.md).

Um programa que funciona hoje continua funcionando. A sintaxe é agrupada em **edições**. A única edição até agora
é a `2026`, e a sua sintaxe está congelada: a partir da versão que contém esta página, um programa escrito na
edição 2026 é aceito por todo Telvax posterior que leia a edição 2026.

## O que é prometido

* **Programas não quebram.** Todo programa em `tests/editions/2026/` deve continuar passando em
  `telvax check`, em `telvax fmt --check` e, quando tem funções `test_...`, em `telvax test`. O teste
  que os executa é `cli/tests/editions.rs`.
* **Os arquivos são congelados.** `tests/editions/2026/CHECKSUMS` guarda um hash de cada programa. Alterar um
  programa, ou adicionar um sem a sua linha, faz o teste falhar. Um pull request que precisa editar um programa
  congelado é uma mudança incompatível e exige uma nova edição (abaixo).
* **Sintaxe nova pode ser adicionada.** Uma palavra, uma forma ou uma função da biblioteca padrão que não faz
  nenhum programa antigo deixar de funcionar é uma mudança `feat:` comum. Os programas novos também entram no
  diretório congelado, então a promessa cresce.
* **As mensagens de erro não fazem parte dela.** O texto de um diagnóstico, os avisos do lint e a saída de
  `telvax fmt` para código que o formatador rejeitava antes podem mudar. O formatador não muda o
  layout de um programa que já está formatado.
* **A formatação é idempotente, e as configurações são locais a um pacote.** `telvax fmt` pode quebrar uma linha
  depois de `[fmt] max-width` em `telvax.toml`, em uma vírgula dentro de `()`, `[]` ou `{}` onde uma quebra de
  linha não é sintaxe, e pode escrever literais de texto com o `quote` configurado. Nada disso muda o significado
  de um programa, e formatar um arquivo já formatado não muda nada: `fmt --check` sobre um programa congelado
  continua passando com os padrões. Alterar uma configuração `[fmt]` reformata o código de propósito, então um
  pacote que quer uma largura menor executa `telvax fmt` uma vez e faz commit do resultado.

## O que não é prometido

* A biblioteca `std` pode ganhar funções, e uma função pode ganhar uma nova sobrecarga. Remover ou mudar uma
  segue a mesma regra da sintaxe: uma nova edição.
* O backend nativo, a execução em GPU e as saídas para aceleradores estão listados em
  `docs/design/status.md`; o que roda ali pode crescer, e um programa que não compilava nativamente pode passar a compilar.
* A correção de um bug pode rejeitar um programa que só funcionava por causa do bug (um erro de tipo que o verificador deixou passar).
  A mudança diz isso em `CHANGELOG.md`.

## Escolhendo uma edição

`telvax.toml` dá o nome da edição de um pacote:

```toml
[package]
name = "app"
version = "0.1.0"
edition = "2026"
```

* Sem a linha, o pacote é lido como a edição estável mais recente (`2026`), nunca como uma prévia.
  `tvpm new` a escreve, então um pacote novo já nasce fixado.
* Uma edição que o compilador não conhece é um erro que lista as que ele conhece e manda atualizar o
  Telvax se o pacote for mais novo.
* Um arquivo solto, sem `telvax.toml`, é lido como a edição estável mais recente.

## Uma nova edição

Uma mudança que faz um programa antigo deixar de compilar, ou muda o seu significado, entra em uma nova edição
e não na existente:

1. A edição antiga continua compilando como antes. O compilador lê as duas, escolhidas por `edition`.
2. O novo diretório `tests/editions/<ano>/` recebe os seus próprios programas congelados e o seu `CHECKSUMS`, e o
   ano é acrescentado a `EDITIONS` em `tools/package-manager/src/manifest.rs`.
3. `CHANGELOG.md` lista o que mudou, e o `telvax-migrate` (`tools/migrate`) ganha uma regra que reescreve o
   código antigo para a nova edição onde isso puder ser feito de forma mecânica.
4. Por quanto tempo uma edição antiga continua suportada é decidido quando a segunda edição é proposta; remover
   uma é uma mudança `feat!:` à parte.

## Formas obsoletas

Uma forma que uma edição posterior remove é **obsoleta (deprecated)** primeiro: `telvax check` e o servidor de
linguagem a relatam como um aviso que diz o que escrever em vez dela e qual edição a remove, e
`telvax check --deny-warnings` a transforma em erro. Uma forma permanece obsoleta, com o seu aviso, por pelo
menos uma release minor antes de uma edição a remover, e na edição para a qual foi escrita continua funcionando
enquanto essa edição for suportada.

## A edição de prévia

`2027-preview` é um ensaio da próxima edição, lido apenas por um pacote que o peça
(`edition = "2027-preview"`): um arquivo sem `telvax.toml` e um pacote sem a linha continuam sendo lidos como
2026. Ela não é estável: pode mudar, ou desaparecer se a próxima edição não for desejada, e então o seu diretório
é apagado enquanto o código e os testes que provaram o mecanismo permanecem. A sua única diferença em relação à
2026: `std.string` não existe, e as suas funções (`join`, `slice`, `repeat`) estão em `std.text`, onde a 2026
também as tem. Na 2026, `std.string` ainda funciona, com um aviso de obsolescência.

`telvax migrate` reescreve um programa 2026 para ela (veja a referência da linha de comando), e
`tests/editions/2027-preview/` tem os seus programas congelados, com um `telvax.toml` que nomeia a edição.

## O que existe hoje

Pronto: a linha `edition` e a sua verificação, duas edições lidas pelo compilador, pelo servidor de linguagem e
pelo formatador (`2026` e `2027-preview`, escolhidas pelo pacote), os programas congelados de cada uma e o teste
que os protege, avisos de obsolescência, `telvax migrate` no binário, e esta página. A ferramenta
`telvax-migrate` converte a antiga sintaxe no estilo Rust e ainda é um programa separado, que será removido.
