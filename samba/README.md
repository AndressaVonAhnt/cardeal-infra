# samba

**VM:** `srv` · **Script:** `setup-samba.sh`

Pasta compartilhada pela rede via SMB, com usuário e senha.

O que o script faz:

1. Instala o `samba` e cria a pasta `/srv/compartilhado`.
2. Adiciona o compartilhamento `[compartilhado]` (leitura e escrita, só para `funcionario`).
3. Cria o usuário `funcionario` e pede a senha do Samba (digitada sem eco).

```bash
sudo bash samba/setup-samba.sh
```

Testar: no cliente, `smbclient //arquivos.cardeal.local/compartilhado -U funcionario -c 'ls'`.
