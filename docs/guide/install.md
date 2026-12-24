> Traduzido de [telvax/telvax@94d3c4f](https://github.com/telvax/telvax/commit/94d3c4f66bf8fcc1f3f4bbd556827c6e55a4dc02) (`docs/guide/install.md`).

# Instalando o Telvax

O Telvax é uma ferramenta de linha de comando: dois programas, `telvax` e `tvpm` (o gerenciador de pacotes), com
`telvaxup` como gerenciador de versões opcional. Ele não precisa de nenhum outro software, e nada se abre quando a
instalação termina.

## macOS e Linux

Abra um terminal e execute:

```sh
curl -fsSL https://raw.githubusercontent.com/telvax/telvax/main/scripts/install.sh | sh
```

Depois abra um novo terminal e confira:

```sh
telvax --version
```

O script baixa o último release estável, confere o seu checksum, coloca os programas em `~/.telvax/bin` e
acrescenta essa pasta ao seu `PATH` no arquivo de inicialização do seu shell. Ele também instala `telvaxup` quando o
arquivo do release o contém.

> **macOS e Gatekeeper:** os programas não são assinados com um Apple Developer ID, então o macOS pode impedir a
> primeira execução com "A Apple não pôde verificar que este app não contém malware". Abra **Ajustes do Sistema →
> Privacidade e Segurança**, encontre a mensagem sobre `telvax` e escolha **Abrir assim mesmo**. Pelo terminal, o
> mesmo é feito com `xattr -d com.apple.quarantine ~/.telvax/bin/telvax ~/.telvax/bin/tvpm` (use o caminho dos
> programas que você instalou). Essa é a verificação de assinatura da Apple; o checksum conferido pelo script de
> instalação é o que garante que o download é o publicado no release.

## Windows

No PowerShell:

```powershell
irm https://raw.githubusercontent.com/telvax/telvax/main/scripts/install.ps1 | iex
```

Abra um novo terminal e execute `telvax --version`. A build do Windows é nova: ela é compilada e testada pela CI,
não à mão, e não tem backend nativo.

## Em que ele roda

| Sistema | Processador | Precisa de |
|---|---|---|
| macOS | Apple silicon | macOS 11 ou mais recente |
| macOS | Intel | macOS 10.12 ou mais recente |
| Linux | x86_64, arm64 | glibc 2.35 ou mais recente (Ubuntu 22.04, Debian 12+) |
| Windows | x86_64 | |

Em outro sistema, o script de macOS e Linux compila a partir do código-fonte, o que precisa de
[Rust](https://rustup.rs).

## Opções

Defina estas antes de executar o script:

| Variável | Efeito |
|---|---|
| `TELVAX_LITE=1` | a build de cerca de 10 MB, sem SQL e Parquet (a completa tem cerca de 50 MB) |
| `TELVAX_HOME=dir` | instala em `dir/bin` |
| `TELVAX_NO_MODIFY_PATH=1` | não altera o seu `PATH` |

```sh
curl -fsSL https://raw.githubusercontent.com/telvax/telvax/main/scripts/install.sh | TELVAX_LITE=1 sh
```

Uma versão específica: `curl -fsSL .../install.sh | sh -s -- 1.0.0`, ou `$env:TELVAX_VERSION = "1.0.0"` antes do
comando do PowerShell.

## Escolhendo um canal com o instalador

`scripts/install.sh` e `scripts/install.ps1` são a porta de entrada única para todos os canais. Por padrão, eles
instalam o arquivo autossuficiente do release (sem configurar repositório, funciona em todos os releases). Defina
`TELVAX_METHOD` para delegar a um gerenciador de pacotes nativo:

| `TELVAX_METHOD` | Canal | Precisa de |
|---|---|---|
| `apt` | Debian / Ubuntu, pelo repositório APT do Telvax | root (`sudo`) |
| `dnf` | Fedora / RHEL, pelo repositório DNF do Telvax | root (`sudo`) |
| `pacman` | Arch Linux, pelo repositório do Telvax | root (`sudo`) |
| `brew` | Homebrew | `brew` |
| `scoop` | Scoop | `scoop` |
| `winget` | winget | PowerShell |

```sh
curl -fsSL https://raw.githubusercontent.com/telvax/telvax/main/scripts/install.sh | sudo TELVAX_METHOD=apt sh
```

No Windows, defina `$env:TELVAX_METHOD = "winget"` (ou `"scoop"`) antes de executar `install.ps1`:

```powershell
$env:TELVAX_METHOD = "winget"; irm https://raw.githubusercontent.com/telvax/telvax/main/scripts/install.ps1 | iex
```

Os métodos `apt` e `dnf` executam primeiro `scripts/apt-setup.sh` e `scripts/dnf-setup.sh`. Esses scripts, e o método
`pacman`, exigem que o repositório Linux hospedado descrito abaixo esteja publicado.

## Pacotes Linux nativos (APT, DNF, Arch)

Cada release compila pacotes nativos a partir dos seus tarballs oficiais (depois de conferir cada `.sha256`), para
x86_64 e arm64:

| Pacote | Sistemas | Instala | Dependência |
|---|---|---|---|
| `.deb` | Debian 12+, Ubuntu 22.04+ (`amd64`, `arm64`) | `/usr/bin/telvax`, `/usr/bin/tvpm`, `/usr/share/doc/telvax/copyright` | `libc6 >= 2.35` |
| `.rpm` | Fedora, RHEL e compatíveis (`x86_64`, `aarch64`) | `/usr/bin/telvax`, `/usr/bin/tvpm` | `glibc >= 2.35` |
| `.pkg.tar.zst` | Arch Linux (`x86_64`, `aarch64`) | `/usr/bin/telvax`, `/usr/bin/tvpm` | `glibc>=2.35` |

Os arquivos `.deb`, `.rpm`, `.pkg.tar.zst`, `PKGBUILD` e o trecho de configuração do repositório são anexados a cada
release, então podem ser instalados diretamente com `dpkg -i`, `rpm -i` ou `pacman -U` mesmo antes de os repositórios
hospedados existirem.

O workflow de release também escreve os metadados do repositório — `Packages.gz` e `Release` do APT, `repodata` do
DNF (`repomd.xml` e `primary.xml.gz`) e o `telvax.db.tar.gz` do Arch — para um repositório estático servido em
`https://telvax.github.io/packages/` (o branch `gh-pages` de `telvax/packages`), seguindo o mesmo padrão de
[o registro](https://telvax.github.io/registry). **O repositório `telvax/packages` com GitHub Pages em `gh-pages`
existe, mas os pacotes só são publicados lá quando o segredo `PACKAGES_TOKEN` está definido** (um token que pode
fazer push nele). A partir disso, os releases estáveis publicam o repositório automaticamente; os pré-releases apenas
anexam os arquivos dos pacotes. Até que essa configuração seja feita, os scripts de configuração abaixo param com
uma mensagem clara e não deixam nenhum repositório configurado.

**Debian / Ubuntu:**

```sh
curl -fsSL https://raw.githubusercontent.com/telvax/telvax/main/scripts/apt-setup.sh | sudo sh
sudo apt-get install -y telvax
```

**Fedora / RHEL:**

```sh
curl -fsSL https://raw.githubusercontent.com/telvax/telvax/main/scripts/dnf-setup.sh | sudo sh
sudo dnf install -y telvax
```

**Arch Linux:** acrescente o repositório a `/etc/pacman.conf` e instale:

```ini
[telvax]
Server = https://telvax.github.io/packages/
SigLevel = Never
```

```sh
sudo pacman -Sy telvax
```

Como alternativa, `curl -fsSL https://telvax.github.io/packages/install-telvax.sh | sudo sh` configura qualquer um de
APT, DNF ou pacman que esteja presente. O layout do repositório estático é:

| Canal | Configuração | URL base |
|---|---|---|
| APT | `deb [signed-by=/usr/share/keyrings/telvax-archive-keyring.gpg] https://telvax.github.io/packages/ stable main` | `https://telvax.github.io/packages/` |
| DNF | `/etc/yum.repos.d/telvax.repo` com `baseurl=https://telvax.github.io/packages/`, `gpgcheck=1`, `gpgkey=https://telvax.github.io/packages/KEY.gpg` | `https://telvax.github.io/packages/` |
| Arch | `[telvax] Server = https://telvax.github.io/packages/` | `https://telvax.github.io/packages/` |

**Assinatura:** quando o segredo do repositório `PACKAGES_GPG_KEY` (uma chave privada em ASCII-armored, com
`PACKAGES_GPG_PASSPHRASE` opcional) está definido, o workflow exporta `KEY.gpg` e assina o `InRelease`/`Release.gpg`
do APT, o `repodata/repomd.xml.asc` do DNF e o `telvax.db.sig` do Arch. Os scripts de configuração então baixam e
verificam a chave automaticamente (`signed-by=`, `gpgcheck=1`, `pacman-key` + `SigLevel = Required`). **Sem esse
segredo, o repositório não é assinado**: `apt-setup.sh` usa `[trusted=yes]`, `dnf-setup.sh` escreve `gpgcheck=0` e o
trecho do Arch usa `SigLevel = Never`, então a integridade depende apenas de HTTPS. Configure `PACKAGES_GPG_KEY`
antes de publicar o repositório se quiser verificação de assinatura.

**Alpine:** pacotes `.apk` ainda não são gerados; use o arquivo do release ou compile a partir do código-fonte no
Alpine.

## Gerenciador de versões (`telvaxup`)

`telvaxup` instala e alterna entre releases do Telvax. Ele está incluído nos arquivos dos releases instalados por
`install.sh` e `install.ps1`, e também pode ser instalado isoladamente:

```sh
curl -fsSL https://raw.githubusercontent.com/telvax/telvax/main/scripts/install-telvaxup.sh | sh
```

No Windows, no PowerShell:

```powershell
irm https://raw.githubusercontent.com/telvax/telvax/main/scripts/install-telvaxup.ps1 | iex
```

Esses comandos de uma linha baixam `telvaxup-<target>.tar.gz` (ou `.zip` no Windows) e conferem o seu `.sha256` do
último release, recaindo para `cargo install --locked --git https://github.com/telvax/telvax telvaxup` quando não
há arquivo. Eles colocam `telvaxup` em `~/.telvaxup/bin` e `~/.telvaxup/shims` no seu `PATH` (substitua a raiz com
`TELVAXUP_HOME`, ignore a alteração do `PATH` com `TELVAXUP_NO_MODIFY_PATH=1`).

```sh
telvaxup install 1.0.5         # baixa e instala um release (--use o ativa, --no-use não)
telvaxup use 1.0.5             # seleciona uma versão instalada
telvaxup list                  # lista as versões instaladas (* marca a ativa)
telvaxup uninstall 1.0.5       # remove uma versão instalada
```

`telvaxup active`, `telvaxup current`, `telvaxup shims` e `telvaxup self update` também estão disponíveis; execute
`telvaxup --help` para a lista completa. Pré-releases como `1.1.0-rc.2` são suportados.

## Atalhos da CLI

O comando `telvax` inclui atalhos para as operações cotidianas de projetos e da toolchain:

| Comando | O que faz |
|---|---|
| `telvax new <name>` | cria um projeto (`--lib`, `--template lib\|job\|service`), delega a `tvpm new` |
| `telvax init` | inicializa um projeto no diretório atual (`tvpm init`) |
| `telvax add <name>[@req]` | acrescenta uma dependência (`tvpm add`) |
| `telvax publish` | publica este pacote (`tvpm publish`) |
| `telvax upgrade [version]` | atualiza o compilador (`telvaxup` ou `telvax self`) |
| `telvax env [list\|use\|install\|uninstall\|active] [version]` | gerencia as versões instaladas do compilador (`telvaxup`) |
| `telvax doctor` | relata o que esta build consegue fazer e como está configurada |

## Recursos nativos opcionais

O binário normal do `telvax` é pequeno: ele não traz o ONNX Runtime. Se um programa usa `std.onnx`, instale o
recurso uma vez, com `tvpm`:

```sh
tvpm install onnx-runtime          # a versão que corresponde ao seu binário telvax, para a sua plataforma
tvpm caps                          # lista os recursos instalados e as suas versões
tvpm remove onnx-runtime
```

A biblioteca vai para `~/.telvax/caps/<target>/<name>-<version>/`. Defina `TELVAX_CAP_PATH` para colocar os recursos
em outro lugar (o executável procura lá primeiro). Cada artefato é baixado por HTTPS do release oficial e conferido
com o seu `.sha256`; um recurso para outra plataforma, ou compilado para outra versão minor do ONNX Runtime, é
recusado com as duas versões nomeadas. Veja [a referência da linha de comando](../reference/cli.md#native-capabilities) e
[como rodar modelos](models.md).

> **Obsoleto:** a build estática separada `telvax-onnx` é um recurso transitório, mantido por um release e depois
> removido. Não a use para novas instalações: instale o binário normal `telvax` acima e execute
> `tvpm install onnx-runtime`. Os artefatos `telvax-onnx-*` e a imagem `<version>-onnx` permanecem durante a
> transição. Veja [a build estática transitória](models.md#the-transitional-static-build).

## Atualizar e desinstalar

```sh
telvax self update       # o último release estável
telvax self uninstall    # remove os programas e a linha do PATH
```

`telvax self` não existe no 1.0.0: nele, execute o script de instalação de novo para atualizar, e apague
`~/.telvax` para remover. Para um pacote nativo, use o seu gerenciador de pacotes (`apt upgrade`, `dnf upgrade`,
`pacman -Syu`) ou `telvaxup`.

## Outras formas

* **Homebrew**, no macOS e no Linux:

  ```sh
  brew install telvax/tap/telvax
  ```

  A fórmula é gerada a partir de cada release, com o checksum do arquivo para o seu sistema. Atualize com
  `brew upgrade telvax`.

* **Scoop**, no Windows:

  ```powershell
  scoop bucket add telvax https://github.com/telvax/scoop-bucket
  scoop install telvax
  ```

* **winget**, no Windows:

  ```powershell
  winget install Telvax.Telvax
  ```

  Atualize com `winget upgrade Telvax.Telvax`.

Esses três canais são publicados a partir do release: o workflow do release escreve a fórmula, o bucket e os
manifests do winget com aquela versão e os checksums dos seus arquivos. O tap do Homebrew e o bucket do Scoop são
enviados quando o mantenedor habilita `PACKAGES_TOKEN`; os manifests do winget são enviados à mão para
`microsoft/winget-pkgs`. Até que um canal publique a sua primeira versão, use o script de instalação ou o arquivo
acima.

* **Docker**, `linux/amd64` e `linux/arm64`:

  ```sh
  docker run --rm -v "$PWD:/work" -w /work ghcr.io/telvax/telvax run app.tvx main
  ```
* **À mão:** baixe o arquivo do seu sistema nos
  [releases](https://github.com/telvax/telvax/releases), confira-o com o arquivo `.sha256` e coloque os dois
  programas em uma pasta do seu `PATH`.
* **A partir do código-fonte:** `cargo install --locked --git https://github.com/telvax/telvax telvax_cli telvax_pkg`.
* **pip / uv**, no macOS, Linux e Windows. O pacote `telvax-cli` no PyPI contém os programas nativos: nenhum código
  Python é executado, e a wheel do seu sistema é construída a partir do arquivo do release desse sistema.

  ```sh
  uv tool install telvax-cli      # ou: pipx install telvax-cli
  telvax --version
  ```

  Atualize com `uv tool upgrade telvax-cli`, remova com `uv tool uninstall telvax-cli`. Para chamar o Telvax a partir
  do Python ou usá-lo no Jupyter, instale o pacote `telvax`; veja [como rodar modelos](models.md).

## Próximo passo

Salve isto como `hello.tvx` e execute `telvax run hello.tvx`:

```telvax
fn main():
    print("hello")
```

Depois leia [o tour](tour.md). Para o VS Code, cada release traz a extensão como um arquivo `.vsix`.
