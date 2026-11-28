# gateway

**VM:** `gw` · **Script:** `setup-gateway.sh`

Transforma o gw em roteador entre a LAN (`cardeal-lan`) e a internet (NAT do VirtualBox).

O que o script faz:

1. Desativa o netplan do instalador (amarrado ao MAC da VM base) e cria `/etc/netplan/01-cardeal.yaml`: `enp0s3` por DHCP (WAN) e `enp0s8` com `192.168.10.1/24` (LAN).
2. Liga o repasse de pacotes (`net.ipv4.ip_forward=1`) em `/etc/sysctl.d/99-cardeal-forward.conf`.
3. Cria as regras do iptables: `MASQUERADE` na WAN, `FORWARD` liberado só da LAN para a WAN e para respostas (`conntrack`), política `FORWARD DROP`.
4. Salva as regras com `iptables-persistent` para sobreviverem ao reboot.

```bash
sudo bash gateway/setup-gateway.sh
```

Testar: no gw, `ip a` (LAN com `.1`) e `sudo iptables -t nat -L -v`; numa VM da LAN, `ping 8.8.8.8`.
