# Waterbox para Debian 13 (Trixie)

Sandbox seguro para executar agentes CLI de IA (como o **Claude Code** e o **Codex**) usando **systemd-nspawn**, adaptado para Debian 13.

Este script é uma adaptação do [waterbox original](https://github.com/morkin1792) criado por **morkin1792** (baseado em Arch), portado para distribuições baseadas em **Debian** — sem necessidade de ajustes manuais pós-instalação.

> **Versão:** `v1.23-debian` — porte fiel da v1.23 do upstream, trazendo múltiplos ambientes, suporte a Codex, isolamento por **ID-mapping** (user namespace), autostart/restauração de sessão, agendamento e recursos de jogos.

---

## O que é o Waterbox?

Um contêiner **isolado por namespaces, usuário e rede**, que oferece um terminal interativo completo (ZSH + tmux) com as ferramentas de desenvolvimento já instaladas. Ideal para:

- Rodar agentes de IA em modo *bypass* (permissões elevadas) **sem expor o sistema host**.
- Testar scripts ou comandos potencialmente perigosos.
- Compartilhar apenas diretórios específicos do host, de forma controlada.

O container usa o **kernel do host**, mas com:

- **ID-mapping (user namespace):** por padrão o root de dentro do container **não** é o root do host. O usuário interno (`water`, uid 1000) é mapeado para o seu usuário do host apenas nos diretórios que você compartilha; o root do container fica sem privilégio no host. (Em filesystems que não suportam ID-mapping, como mídia *live*, existe o fallback explícito `--unsafe-host-root`, que recria o comportamento antigo "root do container = root do host".)
- **Rede isolada** por `veth`, com o host acessível de dentro como `host` (ex.: `host:3000` para serviços locais).
- **Limites de recursos** (RAM, CPU, I/O e nº de processos) para o container não derrubar o host.

---

## Principais recursos desta versão

- **Múltiplos ambientes:** boxes independentes (rootfs, pacotes, contas, shares e rede próprios). Use um para trabalho e outro para jogos, por exemplo.
- **Dois agentes:** Claude Code e Codex, instalados via `npm`. As contas são compartilhadas entre os agentes (`agent-env`): uma conta vale para os dois, cada um com seu login, e o histórico de conversas é compartilhado entre contas do mesmo agente.
- **GUI:** encaminhamento de display. **Wayland ligado por padrão** (isola bem os clientes); **X11 desligado por padrão** (sem isolamento entre clientes) — habilite com `--x11` conscientemente. GPU (`/dev/dri`) compartilhada por padrão.
- **Jogos:** `--game` (= `--gui` + `--audio` + `--gamepad`), Wine + DXVK em ambientes criados com `--game`, multiarch i386, e passagem opcional de `--usb`, `--audio` e `--gamepad`.
- **Autostart + restauração de sessão:** o box pode subir junto com o host; após uma queda inesperada (falta de energia, reboot), as sessões tmux e os chats dos agentes são restaurados.
- **Agendamento:** `wake-claude` (abre a janela de cota de 5h de uma conta Claude, mesmo com o box desligado) e `schedule-command` (envia um comando a uma sessão viva num horário).
- **Compartilhamento de pastas** com ID-mapping (dono correto dentro da box).
- **Statusline do Claude Code**, tema **oh-my-posh** e barra do **tmux** por conta/ambiente.

---

## Diferenças em relação ao original (Arch)

- **Base Debian:** usa `debootstrap` em vez do tarball/`pacman` do Arch.
- **Pacotes** mapeados para os repositórios Debian; instalação resiliente (se um nome divergir, o pacote é pulado em vez de abortar o bootstrap).
- **Multiarch i386** (`dpkg --add-architecture i386`) no lugar do `[multilib]` do Arch, para jogos 32-bit.
- **Claude Code, Codex e oh-my-posh** instalados no ambiente do usuário (npm / instalador oficial), já que não estão nos repositórios Debian. `zsh-history-substring-search` é clonado no bootstrap.
- **Dotfiles de vim/nano** baixados do seu próprio GitHub (configurável por `WATERBOX_DOTFILES_URL`).
- **Auto-update desligado por padrão** (para nunca sobrescrever o porte Debian pelo script Arch). Habilite apontando `WATERBOX_UPDATE_URL` para a URL raw do seu próprio waterbox Debian.

---

## Dependências (no host)

Antes de usar, instale no Debian:

```bash
sudo apt update
sudo apt install debootstrap systemd-container iptables iproute2 curl gnupg python3 acl
```

> `acl` (comando `setfacl`) só é necessário se você for usar `--usb` ou `--gamepad`. Na primeira execução, o waterbox também detecta ferramentas faltando e oferece instalá-las.

---

## Instalação do script

Clone o repositório e entre na pasta do porte Debian:

```bash
git clone https://github.com/Mr-Zer00/MyLinux.git
cd MyLinux/MyLinux/waterbox-debian-version
```

Copie o script para um diretório do `PATH` e torne-o executável:

```bash
sudo cp waterbox /usr/bin/waterbox
sudo chmod +x /usr/bin/waterbox
```

Confira a versão:

```bash
waterbox version      # ex.: waterbox v1.23-debian.3
```

Inicie:

```bash
waterbox
```

Na primeira execução, o waterbox:

1. Instala um pequeno **helper root** imutável (pede sua senha uma vez; é o que permite as operações privilegiadas sem `sudo` aberto).
2. Cria o primeiro ambiente (`main`) — pergunta se é para jogos.
3. Faz o **bootstrap** de um Debian mínimo em `~/.waterbox/root` (debootstrap + apt + npm). Leva alguns minutos, dependendo da conexão.
4. Sobe o container e abre uma **sessão tmux** dentro dele.

---

## Primeiro uso (dentro da box)

```bash
agent-env            # cria/escolhe a conta e faz login (uma vez em cada agente)
claude               # roda o Claude Code na conta ativa
codex                # roda o Codex na conta ativa
```

- Detachar sem fechar a sessão: **`Ctrl-b d`**. Reanexar depois: `waterbox` no host.
- Encerrar a sessão: `exit` ou `Ctrl-d`.
- Novo projeto com `claude remote-control` numa pasta própria: `waterbox-rc <pasta>`.

Faça backup de **`~/.agent-env`** (dentro da box) para guardar os logins de todos os agentes + o histórico de conversas compartilhado.

---

## Uso (comandos)

### Box

| Comando | Descrição |
| ----- | ----- |
| `waterbox` / `waterbox start [<sessão>]` | Inicia o box (se preciso) e anexa. Sem sessão, abre um menu para anexar/criar. Tab completa sessões vivas. |
| `waterbox start --here` | Compartilha o diretório atual e abre uma nova sessão dentro dele. |
| `waterbox stop` | Desliga o box graciosamente (preserva os dados). |
| `waterbox restart` | `stop` + `start` (use após mudar flags de GUI/GPU/USB/áudio). |
| `waterbox status` | Mostra se o box está rodando e seus limites de recursos. |
| `waterbox reset` | Apaga a rootfs e reconstrói do zero (pergunta o que manter: home, shares, wakes). |
| `waterbox autostart [on\|off\|status]` | Sobe o box junto com o host e restaura sessões após queda. |
| `waterbox update` | Auto-update (desligado por padrão neste porte; veja `WATERBOX_UPDATE_URL`). |
| `waterbox version` | Mostra a versão. |
| `waterbox help` | Ajuda. `waterbox <comando> --help` detalha cada um. |

### Ambientes

| Comando | Descrição |
| ----- | ----- |
| `waterbox env` | Menu de ambientes (Enter inicia · `a` novo · `r` renomeia · `d` apaga). |
| `waterbox env list` | Lista ambientes e estado (running / stopped / not built). |
| `waterbox env create <nome> [--game]` | Cria um ambiente (construído no primeiro start; `--game` já traz Wine). |
| `waterbox env rename <old> <new>` | Renomeia (mesmo com o box rodando). |
| `waterbox env delete <nome>` | Destrói a rootfs do ambiente (precisa estar parado; você digita o nome para confirmar). |
| `--env <nome>` | Escolhe o ambiente em qualquer comando acima. |

### Compartilhamento

| Comando | Descrição |
| ----- | ----- |
| `waterbox share add "<path>"` | Compartilha uma pasta do host dentro de `~/workspace` (permitido dentro da sua home, ou em `/mnt`, `/media`, `/run/media` que você possua). Mapeia o dono corretamente (ID-mapping). |
| `waterbox share detach "<path>"` | Remove o compartilhamento (ao vivo; só desmonta, nunca apaga arquivos). |
| `waterbox share list` | Lista as pastas compartilhadas. |

### Agendamento

| Comando | Descrição |
| ----- | ----- |
| `waterbox wake-claude [<conta> <HH:MM> [once\|daily]]` | **(Só Claude)** Abre a janela de cota de 5h de uma conta num horário — dispara mesmo com o box desligado. Sem argumentos, abre um gerenciador. |
| `waterbox schedule-command [<sessão> <HH:MM> "<cmd>" [once\|daily]]` | Digita `<cmd>` + Enter numa sessão viva no horário. `""` envia só Enter. |

### Contas (dentro da box)

| Comando | Descrição |
| ----- | ----- |
| `agent-env` | Menu de contas (vale para todos os agentes). `load`/`add`/`default`/`usage`/`delete`/`help`. |
| `claude` / `codex` | Roda o agente na conta ativa. |

---

## Flags de boot (start / restart)

| Flag | Efeito |
| ----- | ----- |
| `--gui` / `--no-gui` | Liga/desliga o encaminhamento de display. |
| `--x11` | Expõe X11/Xwayland explicitamente (⚠ X11 não isola clientes). |
| `--no-gpu` | Não compartilha `/dev/dri`. |
| `--usb` | Compartilha USB (⚠ acesso bruto a **todos** os dispositivos USB). |
| `--audio` | Som (entrada e saída) via ponte Pulse isolada no host (⚠ acessa o microfone). |
| `--gamepad` | Passa os controles conectados no momento. |
| `--game` | Pacote de jogos: `--gui` + `--audio` + `--gamepad`. |
| `--here` | Compartilha o diretório atual e abre a sessão nele. |
| `--env <nome>` | Escolhe o ambiente. |

> As flags de dispositivo valem **no boot**: para mudá-las num box já rodando, use `waterbox restart` com as flags desejadas.

---

## Segurança (resumo)

- O root do container **não** é o root do host (ID-mapping). As únicas pontes para fora são os diretórios que você compartilha, mapeados para o seu usuário.
- **X11 (`--x11`)** entrega o display inteiro ao box (qualquer cliente X pode registrar teclas, capturar a tela e injetar eventos). Por isso é opt-in. No Wayland, os apps só-X11 usam um servidor X próprio da box (quando `xwayland-satellite` estiver disponível na sua versão do Debian).
- `--usb`, `--audio` e `--gamepad` ampliam o acesso do box a hardware; use só quando precisar.
- As operações privilegiadas passam por um **helper root imutável** com regra `sudo` restrita a esse único binário (verbos fixos e validados), em vez de um `sudo` aberto.

---

## Localizações e configuração

**Arquivos no host:**

- Primeiro ambiente: `~/.waterbox/root` (rootfs) · demais em `~/.waterbox/envs/<n>/`.
- Backup recomendado: `~/.waterbox/root/home/water/.agent-env` (logins + histórico).
- Host acessível de dentro: `host` (ou o hostname real), IP `10.20.(30+n).1`.

**Variáveis de ambiente úteis:**

| Variável | Para quê |
| ----- | ----- |
| `DEBIAN_RELEASE` | Release do Debian no bootstrap (padrão `trixie`). |
| `DEB_MIRROR` | Mirror do apt no bootstrap. |
| `WATERBOX_DOTFILES_URL` | Base das URLs do `vimrc`/`nanorc` (baixa `<base>/vimrc` e `<base>/nanorc`). |
| `WATERBOX_UPDATE_URL` | Habilita o auto-update apontando para a URL raw do seu waterbox Debian. |
| `WATERBOX_GUI` | `1`/`0` força GUI ligada/desligada (padrão: auto — ligada no Wayland). |

---

## Créditos

- Projeto original (Arch): **morkin1792** — <https://github.com/morkin1792/mylinux>
- Porte para Debian: **Mr-Zer00** — <https://github.com/Mr-Zer00/MyLinux>
