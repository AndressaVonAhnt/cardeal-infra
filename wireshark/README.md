# wireshark

Capturas feitas na VM `cliente` (placa `enp0s3`), com a rede já integrada. Abra no Wireshark e use o filtro indicado.

| Arquivo | Filtro | O que mostra |
|---|---|---|
| `dhcp.pcapng` | `dhcp` | DORA completo: Discover, Offer, Request, ACK |
| `dhcp-init-reboot.pcapng` | `dhcp` | só Request e ACK: o cliente pediu de novo o IP que já tinha |
| `dns.pcapng` | `dns` | consultas de `www.cardeal.local` (autoritativa) e `google.com` (encaminhada) |
| `http.pcapng` | `tcp.port == 80` | handshake TCP, `GET /` e resposta `200 OK` |
| `email.pcapng` | `tcp.port == 25` | conversa SMTP completa (envio de uma mensagem para o servidor `mail`) |

Como gerar de novo: no cliente, abrir o Wireshark no i3, capturar na `enp0s3` e, num terminal, provocar o tráfego (por exemplo, `curl http://www.cardeal.local` para o HTTP). Para o DHCP completo, é preciso apagar o empréstimo antes: `sudo systemctl stop systemd-networkd`, `sudo rm /run/systemd/netif/leases/*` e religar.
