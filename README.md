# Cardeal Ltda: infraestrutura de rede

**Andressa Von Ahnt e Eduarda Fernandes** · *Redes de Computadores (UFPel)*

Rede de uma empresa simulada no VirtualBox: gateway com NAT, DHCP, DNS, servidor Web, compartilhamento de arquivos (SMB) e e-mail interno. Cada serviço é instalado e configurado por um script bash deste repositório.

Este README explica **como o repositório está organizado** e **como reproduzir a rede do zero**. A análise e as justificativas estão no relatório (`relatorio/`).

## Topologia

![Topologia](topologia/topologia.png)

| VM | Função | IP | Placas no VirtualBox |
|---|---|---|---|
| `gw` | Gateway (NAT) + DHCP + DNS | 192.168.10.1 | 1: NAT (WAN) · 2: Rede Interna `cardeal-lan` (LAN) |
| `srv` | Apache + Samba | 192.168.10.10 (fixo) | 1: Rede Interna `cardeal-lan` |
| `mail` | Postfix + Dovecot | 192.168.10.20 (fixo) | 1: Rede Interna `cardeal-lan` |
| `cliente` | i3, Firefox, Thunderbird, Wireshark | DHCP (.100 a .200) | 1: Rede Interna `cardeal-lan` |

Rede `192.168.10.0/24`, domínio `cardeal.local`. Só o `gw` tem placa NAT: as outras VMs saem para a internet passando por ele.

## Organização do repositório

```
.
├── config.env              valores usados por todos os scripts (IPs, domínio, placas)
├── modelo.sh               esqueleto para criar scripts novos
├── preparar-clone.sh       dá identidade própria a uma VM clonada   (todas as VMs)
├── topologia/              desenho da rede (.png e .drawio)
├── gateway/setup-gateway.sh   netplan, ip_forward e NAT (iptables)  (gw)
├── dhcp/setup-dhcp.sh         servidor DHCP Kea                      (gw)
├── dns/setup-dns.sh           BIND9 + zonas cardeal.local e reversa  (gw)
├── web/setup-web.sh           Apache + index.html; IP fixo           (srv)
├── samba/setup-samba.sh       pasta compartilhada SMB                (srv)
├── email/setup-email.sh       Postfix + Dovecot; IP fixo             (mail)
├── cliente/setup-cliente.sh   i3, programas de teste, rede           (cliente)
├── cliente/testar-rede.sh     testa todos os serviços                (cliente)
├── wireshark/              capturas .pcapng usadas no relatório
└── relatorio/              relatório (LaTeX), prints e dificuldades
```

Cada pasta tem um `README.md` com o que o script faz e como testar.

### `config.env`

Todos os scripts começam com `source ../config.env`, então nenhum IP ou nome fica escrito dentro deles. Para mudar a rede (outra faixa, outro domínio, outros nomes de placa), basta editar esse arquivo antes de rodar os scripts.

| Variável | Valor | Uso |
|---|---|---|
| `DOMINIO` | `cardeal.local` | zona DNS, e-mail, domínio entregue pelo DHCP |
| `REDE` / `PREFIXO` | `192.168.10.0` / `24` | sub-rede da LAN |
| `IP_GW`, `IP_SRV`, `IP_MAIL` | `.1`, `.10`, `.20` | IPs fixos |
| `DHCP_INICIO`, `DHCP_FIM` | `.100`, `.200` | faixa do DHCP |
| `IF_WAN`, `IF_LAN` | `enp0s3`, `enp0s8` | placas do gw (adaptador 1 e 2) |
| `IF_UNICA` | `enp0s3` | placa das demais VMs |
| `DNS_EXTERNO` | `8.8.8.8` | para onde o BIND repassa nomes de fora |

### Convenções dos scripts

- Rodam com `sudo bash <pasta>/<script>.sh` a partir da raiz do repositório (exceto `testar-rede.sh`, que roda sem sudo).
- Usam `set -euo pipefail`: param no primeiro erro.
- Podem ser executados de novo sem estragar nada (idempotentes): reescrevem os arquivos de configuração e conferem antes de adicionar regras.
- Validam a configuração antes de reiniciar o serviço (`kea-dhcp4 -t`, `named-checkconf`, `named-checkzone`) e terminam mostrando uma verificação.

## Como reproduzir a rede

### 1. Requisitos

- Computador host com **VirtualBox 7.2** ou mais novo (em hosts com kernel 7.0, versões anteriores não carregam o módulo `vboxdrv`).
- ISO do **Ubuntu Server 26.04 LTS** (`ubuntu-26.04.1-live-server-amd64.iso`).
- Cerca de 9 GB de RAM livre para as 4 VMs ligadas ao mesmo tempo.

### 2. Criar a VM base

Uma única instalação, que depois é clonada para as quatro máquinas.

1. Nova VM `base`: 2 GB de RAM, 2 CPUs, disco dinâmico de 10 GB, placa 1 em **NAT**.
2. Instalar o Ubuntu Server: "Use an entire disk" com **LVM desmarcado**; marcar **Install OpenSSH server**.
3. Depois de instalar: `sudo apt update && sudo apt full-upgrade -y`, desligar e tirar um snapshot ("instalação limpa").

### 3. Clonar as VMs

Para cada VM: botão direito na `base` → **Clone** → *Full clone* e *Generate new MAC addresses for all network adapters*. Depois, em **Settings → Network**:

| VM | Adaptador 1 | Adaptador 2 | Outros ajustes |
|---|---|---|---|
| `gw` | NAT, com *Port Forwarding* `127.0.0.1:2222 → 22` | Rede Interna `cardeal-lan` | — |
| `srv` | Rede Interna `cardeal-lan` | — | — |
| `mail` | Rede Interna `cardeal-lan` | — | — |
| `cliente` | Rede Interna `cardeal-lan` | — | 3 GB de RAM, 128 MB de vídeo (VMSVGA), disco de 20 GB |

No **cliente**, o disco é aumentado em duas etapas: com a VM desligada, em *Virtual Media Manager* → 20 GB; depois, dentro da VM, `sudo growpart /dev/sda 2 && sudo resize2fs /dev/sda2`.

**Ordem:** o `gw` vem primeiro e fica sempre ligado, porque as outras VMs só têm a Rede Interna e dependem dele para receber IP e acessar a internet.

### 4. Acessar as VMs por SSH

A janela do VirtualBox não permite copiar e colar em VMs sem interface gráfica, então o acesso é feito pelo terminal do host:

```bash
ssh -p 2222 usuario@127.0.0.1                       # gw (port forwarding do NAT)
ssh -J usuario@127.0.0.1:2222 usuario@192.168.10.X  # srv, mail, cliente (passando pelo gw)
```

Se aparecer `REMOTE HOST IDENTIFICATION HAS CHANGED` (um clone reutilizou um IP), apague a chave antiga com `ssh-keygen -R <ip>` ou `ssh-keygen -R "[127.0.0.1]:2222"`.

### 5. Levar o repositório para as VMs

- **No gw** (tem internet pela NAT): `git clone git@github.com:AndressaVonAhnt/cardeal-infra.git`. Como o repositório é privado, a VM usa uma *deploy key* só leitura (`ssh-keygen -t ed25519` e cadastrar a chave pública em *Settings → Deploy keys* do GitHub).
- **Nas outras VMs**, depois do gw configurado: copiar do gw pela LAN, sem chave nova:
  ```bash
  git clone usuario@192.168.10.1:cardeal-infra
  ```

### 6. Rodar os scripts

Em cada VM, entrar na pasta do repositório (`cd cardeal-infra`). O primeiro passo é sempre dar identidade ao clone (hostname, machine-id e chaves SSH próprios) e reiniciar:

```bash
sudo bash preparar-clone.sh <nome>   # gw, srv, mail ou cliente
sudo reboot
```

Depois, na ordem:

| # | VM | Comandos | Resultado |
|---|---|---|---|
| 1 | `gw` | `sudo bash gateway/setup-gateway.sh` | LAN `192.168.10.1`, roteamento e NAT |
| 2 | `gw` | `sudo bash dhcp/setup-dhcp.sh` | Kea entregando `.100`–`.200` |
| 3 | `gw` | `sudo bash dns/setup-dns.sh` | BIND respondendo `cardeal.local` e nomes da internet |
| 4 | `srv` | `sudo bash samba/setup-samba.sh` | compartilhamento `compartilhado`, usuário `funcionario` (pede senha) |
| 5 | `srv` | `sudo bash web/setup-web.sh rede` | Apache em `www.cardeal.local` e IP fixo `.10` |
| 6 | `mail` | `sudo bash email/setup-email.sh rede` | Postfix + Dovecot, usuários `ana` e `joao` (pede senhas) e IP fixo `.20` |
| 7 | `cliente` | `sudo bash cliente/setup-cliente.sh` e `sudo reboot` | i3 e programas de teste; depois do login, `startx` abre o i3 |

Cuidados:

- **Confira o prompt antes de rodar** (`hostname`): rodar um script na VM errada altera a máquina errada.
- Os scripts com o argumento `rede` trocam o IP da VM e derrubam a sessão SSH. Rode-os dentro do **`tmux`** (`sudo apt install -y tmux`) e reconecte pelo IP novo; o script continua rodando.
- Os scripts de Samba e e-mail pedem senha sem mostrar o que é digitado; não é travamento.
- O `setup-cliente.sh` pode mudar o IP do cliente dentro da faixa do DHCP ao aplicar o netplan; confira com `ip a`.

### 7. Verificar

No **cliente**, com as quatro VMs ligadas:

```bash
bash cliente/testar-rede.sh              # 13 verificações rápidas
bash cliente/testar-rede.sh --completo   # + login no Samba e envio/leitura de e-mail (pede senhas)
```

Testa DHCP, DNS, HTTP, SMB, SMTP, IMAP e acesso à internet, mostrando `OK` ou `FALHA` em cada item. O código de saída é o número de falhas. Resultado esperado: `16 OK, 0 falhas` com `--completo`.

Na interface gráfica do cliente (i3): `http://www.cardeal.local` no Firefox, contas `ana@cardeal.local` e `joao@cardeal.local` no Thunderbird (IMAP 143 e SMTP 25, sem criptografia) e as capturas no Wireshark.

## Capturas e relatório

- `wireshark/`: capturas de DHCP, DNS, HTTP e SMTP abertas no relatório (ver o README da pasta).
- `relatorio/`: relatório em LaTeX (`.zip` para o Overleaf), prints usados nele e o registro de dificuldades.
