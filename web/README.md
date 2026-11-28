# web

**VM:** `srv` · **Script:** `setup-web.sh` · **Arquivo:** `index.html`

Apache servindo a página da Cardeal em `www.cardeal.local`.

O que o script faz:

1. Instala o `apache2` e copia `index.html` para `/var/www/html/`.
2. Define o `ServerName` como `www.cardeal.local`.
3. Com o argumento `rede`: escreve o netplan com IP fixo `192.168.10.10/24`, rota padrão pelo gw e DNS do gw (com `search cardeal.local`).

```bash
sudo bash web/setup-web.sh rede   # use tmux: o IP muda e a sessão SSH cai
```

Testar: no cliente, `curl http://www.cardeal.local` ou abrir no Firefox.
