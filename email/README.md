# email

**VM:** `mail` · **Script:** `setup-email.sh`

E-mail interno: **Postfix** (SMTP, porta 25: envio e entrega) e **Dovecot** (IMAP, porta 143: leitura). Cada usuário do Linux vira `usuario@cardeal.local`.

O que o script faz:

1. Instala o Postfix como "Internet Site" e configura domínio, rede aceita e entrega em `~/Maildir/`.
2. Configura o Dovecot para ler o mesmo Maildir (autenticação em texto puro, só para o laboratório).
3. Cria os usuários `ana` e `joao` e pede as senhas (digitadas sem eco).
4. Com o argumento `rede`: IP fixo `192.168.10.20/24`, rota pelo gw e DNS do gw.

```bash
sudo bash email/setup-email.sh rede   # use tmux: o IP muda e a sessão SSH cai
```

Testar: no cliente, `bash cliente/testar-rede.sh --completo` (envia de `ana` para `joao` e lê pelo IMAP) ou configurar as duas contas no Thunderbird.
