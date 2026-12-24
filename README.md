# Backup restic + Cloudflare R2

[![Testes](https://github.com/Euller-Pinheiro/backup-restic-r2/actions/workflows/testes.yml/badge.svg)](https://github.com/Euller-Pinheiro/backup-restic-r2/actions/workflows/testes.yml)
![Bash](https://img.shields.io/badge/Bash-4EAA25?logo=gnubash&logoColor=white)
![restic](https://img.shields.io/badge/restic-0.16%2B-blue)
![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-green)

**[English below](#english)**

Kit de backup para servidores Linux. Exporta os bancos de dados de forma consistente, cifra tudo com o [restic](https://restic.net), guarda no **Cloudflare R2** (ou em qualquer S3, B2, SFTP ou disco local), aplica retenção, verifica o repositório toda semana e **avisa no Zabbix e no Telegram** quando o backup para.

É a versão aberta do que eu uso em produção nos servidores da [ESX Tecnologia](https://esxtecnologia.com). O kit protege ERP, cofre de senhas, helpdesk e sites, e cada servidor ocupa uma fração dos 10 GB gratuitos do R2.

## Por que assim

| Problema comum | O que o kit faz |
|---|---|
| Copiar o arquivo do banco com o app rodando gera cópia corrompida | SQLite via `.backup` seguido de `PRAGMA integrity_check`. MySQL/MariaDB via `mysqldump --single-transaction`. PostgreSQL via `pg_dump -Fc`. MongoDB via `mongodump --archive --gzip`. Redis via `redis-cli --rdb`, que pede um snapshot ao próprio servidor. |
| Um dump falha e substitui o bom de ontem | Cada dump é escrito num arquivo temporário e só substitui o anterior se passar na verificação. |
| O backup para de rodar e ninguém percebe | Uma marca de sucesso só é gravada se **todas** as etapas derem certo. O Zabbix lê a idade dela e alerta. |
| Backup que nunca foi restaurado | `backup-restore-test.sh` restaura os dumps do último snapshot e confere cada um. |
| Servidor invadido apaga o próprio backup | Recomendação: um bucket e um token por servidor, com escopo só naquele bucket. |
| O armazenamento corrompe em silêncio | Verificação semanal com `restic check --read-data-subset=10%`, sobre uma amostra diferente a cada vez. |
| O servidor roda em UTC e o horário "03:00" vira meia-noite | Os timers do systemd usam o sufixo `UTC` explícito. |
| Dois backups ao mesmo tempo | Trava com `flock`. A segunda execução sai sem fazer nada. |
| Quem não usa Zabbix só descobre a falha quando precisa restaurar | Aviso opcional pelo **Telegram** na falha e quando o backup volta ao normal. |

## O que vem no kit

```
bin/backup-dumps.sh          dumps consistentes (sqlite, mysql, postgres, mongodb, redis)
bin/backup-run.sh            ciclo: dumps -> restic backup -> retenção -> marca de sucesso
bin/backup-check.sh          verificação do repositório
bin/backup-restore-test.sh   restaura e confere os dumps do último snapshot
bin/backup-notify.sh         aviso pelo Telegram (falha, volta ao normal, teste)
systemd/                     timers diário (backup) e semanal (verificação)
zabbix/backup-restic.conf    itens backup.restic.age e backup.restic.check.age
exemplos/                    backup.env, dumps.conf, excludes
install.sh                   instala sem sobrescrever a configuração existente
```

## Instalação

```bash
sudo apt install restic sqlite3 && sudo restic self-update
git clone https://github.com/Euller-Pinheiro/backup-restic-r2 && cd backup-restic-r2
sudo ./install.sh
```

1. **Cloudflare R2:** crie um bucket para o servidor (ex.: `backup-web01`). Em *Manage R2 API Tokens*, gere um token **Object Read & Write** restrito a esse bucket e com validade **Forever**. Token que expira é backup que para sem ninguém perceber.
2. **Configure** `/etc/backup-restic/backup.env` (repositório, chaves, pastas) e `/etc/backup-restic/dumps.conf` (bancos):
   ```
   sqlite    app1         /opt/app1/db.sqlite3
   mysql     erp          erp_producao
   mysql     zabbix       zabbix --ignore-table=zabbix.history --ignore-table=zabbix.trends
   postgres  site         site_producao
   mongodb   loja         loja
   redis     cache        127.0.0.1:6379
   ```
   MongoDB e Redis têm detalhes próprios de senha e restauração: veja [MongoDB e Redis](#mongodb-e-redis).
3. **Guarde a senha** de `/etc/backup-restic/restic-password` **fora do servidor**. Sem ela não há restauração. Se o seu cofre de senhas roda nesse mesmo servidor, guarde a senha também fora do cofre.
4. **Teste:**
   ```bash
   sudo backup-run.sh && tail -20 /var/log/backup-restic.log
   sudo backup-restore-test.sh        # "Restauração OK: N dumps conferidos."
   ```
5. **Ative os agendamentos:**
   ```bash
   sudo systemctl enable --now backup-restic.timer backup-restic-check.timer
   ```

### Alerta no Zabbix

O `install.sh` copia `zabbix/backup-restic.conf` para a pasta do agente. Reinicie o agente e, no host:

- **Item:** chave `backup.restic.age`, tipo *Zabbix agent*, intervalo de 10 minutos, unidade `s`.
- **Trigger:** `last(/SEU-HOST/backup.restic.age)>129600`, ou seja, 36 horas sem backup bem-sucedido.
- (Opcional) Faça o mesmo com `backup.restic.check.age` e o limite de 8 dias.

### Aviso pelo Telegram (opcional)

O Zabbix percebe quando o backup **para de acontecer**. O Telegram avisa **na hora** em que uma etapa falha, e de novo quando o backup volta a funcionar. Os dois se completam: se o servidor desligar, nenhum script roda para avisar, e aí só o Zabbix pega.

1. No Telegram, fale com o **@BotFather**, mande `/newbot` e copie o token.
2. Mande uma mensagem qualquer para o bot, ou adicione-o ao grupo da equipe.
3. Abra `https://api.telegram.org/bot<TOKEN>/getUpdates` e anote o `"chat":{"id":...}`. Grupos têm id negativo.
4. Preencha no `/etc/backup-restic/backup.env`:
   ```bash
   TELEGRAM_BOT_TOKEN=123456789:AAE...
   TELEGRAM_CHAT_ID=-1001234567890
   NOTIFY_ON=falha        # falha (padrão) | sempre | desligado
   ```
5. Teste: `sudo backup-notify.sh teste "funcionou"`

Um aviso de falha chega assim:

```
❌ Backup com FALHA — web01
FALHA nos dumps — backup NÃO marcado como sucesso
Veja: tail -50 /var/log/backup-restic.log
2026-10-20 06:20:14 UTC
```

**Decisões de projeto, e por quê:**

| Decisão | Motivo |
|---|---|
| Padrão `NOTIFY_ON=falha`, sem "deu tudo certo" diário | Mensagem que chega todo dia igual acostuma a pessoa a não ler o canal. Quando a falha vier, ela passa despercebida. |
| Aviso de **volta ao normal**, uma vez só | Quem recebeu a falha precisa saber que pode parar de se preocupar, sem ter que entrar no servidor. Uma marca em `/var/lib/backup-restic/backup-falhou` lembra que houve falha. |
| O token vai para o `curl` pela entrada padrão (`curl -K -`) | Na linha de comando, o token apareceria no `ps` para qualquer usuário do servidor. Se ele surgir numa mensagem de erro, é trocado por `<token>` antes de ir para o log. |
| Token e chat validados por expressão regular | Um valor com aspas ou espaço não consegue alterar a configuração passada ao `curl`. |
| Tempo máximo de 20 s e erro de envio ignorado | O Telegram fora do ar nunca pode travar nem derrubar o backup. O erro fica registrado no log. |
| Texto puro, sem Markdown | Nada na mensagem precisa ser escapado, então um nome de arquivo com `_` ou `*` não quebra o envio. |

## MongoDB e Redis

Nenhum dos dois deve ser copiado direto da pasta de dados com o serviço rodando: os arquivos mudam durante a cópia e o resultado pode não abrir. Os dois têm uma forma oficial de exportar uma cópia consistente, e é essa que o kit usa.

### MongoDB

```
mongodb   loja    loja   --config=/etc/backup-restic/mongodump.yaml
mongodb   geral   todos  --config=/etc/backup-restic/mongodump.yaml --oplog
```

- Cada linha vira um arquivo só, `mongodb-<nome>.archive.gz`, gerado com `mongodump --archive --gzip`. Um arquivo único é mais simples de guardar, conferir e restaurar do que uma pasta com um `.bson` por coleção.
- `todos` exporta a instância inteira. Num **replica set**, acrescente `--oplog`: o mongodump grava também as operações feitas durante o dump, e a restauração com `--oplogReplay` volta a um único instante consistente. Essa opção só existe para o dump completo.
- **Senha fora da linha de comando.** Uma `--uri` com senha em `dumps.conf` apareceria no `ps`. Use `--config` com um arquivo `chmod 600`:
  ```yaml
  # /etc/backup-restic/mongodump.yaml
  uri: mongodb://backup:SENHA@127.0.0.1:27017/?authSource=admin
  ```
  O usuário `backup` precisa só do papel `backup` do MongoDB.
- **Conferência:** o kit só aceita o arquivo se o gzip estiver íntegro e o conteúdo começar com o número mágico do formato archive (`0x8199e26d`). O `backup-restore-test.sh` faz o mesmo e, se o `mongorestore` estiver instalado, roda um `--dryRun`.
- **Restaurar:**
  ```bash
  mongorestore --gzip --archive=mongodb-loja.archive.gz --nsInclude='loja.*' --drop
  mongorestore --gzip --archive=mongodb-geral.archive.gz --oplogReplay      # dump com --oplog
  ```

### Redis

```
redis     cache   127.0.0.1:6379
redis     filas   /run/redis/redis-server.sock
```

- O `redis-cli --rdb` pede ao servidor um snapshot pelo mesmo caminho que uma réplica usa para sincronizar. O Redis gera o RDB de um instante só, sem parar de atender, e o arquivo chega pela rede. Assim não dependemos do `dump.rdb` em disco, que pode estar velho ou nem existir, se `save` estiver desligado.
- O alvo é `host:porta` ou o caminho do socket Unix. A senha vai em `REDISCLI_AUTH`, no `backup.env`, que o `redis-cli` lê do ambiente sem aparecer no `ps`. Com ACL, o usuário precisa poder rodar `SYNC` e `REPLCONF`.
- Serviços gerenciados na nuvem costumam bloquear o `SYNC`. Nesse caso, use o snapshot do próprio provedor.
- Um Redis **sem** dados que importam (só cache) não precisa de backup: não coloque na lista.
- O dump espera o `repl-diskless-sync-delay` do servidor, 5 s por padrão, antes de começar.
- **Conferência:** cabeçalho `REDIS` + versão (ex.: `REDIS0011`) e, se existir, `redis-check-rdb`. Se o servidor for de uma versão mais nova que o `redis-check-rdb` local, deixe `REDIS_CHECK_RDB=` vazio no `backup.env`.
- **Restaurar:** pare o Redis, copie o arquivo para a pasta de dados com o nome de `dbfilename` (normalmente `/var/lib/redis/dump.rdb`, dono `redis`) e suba de novo. **Atenção:** com `appendonly yes`, o Redis carrega o AOF e **ignora** o RDB. Desligue o AOF para subir com o RDB e ligue de novo depois com `CONFIG SET appendonly yes`, que reescreve o AOF a partir dos dados carregados.

## Restaurar

```bash
set -a; . /etc/backup-restic/backup.env; set +a
restic snapshots
restic restore latest --target /tmp/restaurado --include /opt/app1
```

## Testes

[`tests/test.sh`](tests/test.sh) roda o ciclo inteiro contra um repositório restic local e verifica:

- a instalação;
- os dumps e o primeiro backup;
- **MongoDB** (com um `mongodump` falso) e **Redis** contra um `redis-server` de verdade: o RDB volta do snapshot e sobe num segundo Redis com as mesmas chaves;
- a **restauração real**;
- a verificação do repositório;
- a retenção;
- que **banco ausente ou corrompido não vira sucesso**, sem apagar o dump bom anterior;
- a trava contra execução dupla;
- os itens do Zabbix;
- o **aviso pelo Telegram**, contra um servidor falso local ([`tests/telegram_falso.py`](tests/telegram_falso.py)): falha, volta ao normal, `NOTIFY_ON`, Telegram fora do ar e o token fora do log.

O GitHub Actions roda os testes e o ShellCheck a cada push.

```bash
./tests/test.sh
```

## Autor

**Euller Pinheiro**, Diretor Técnico da [ESX Tecnologia](https://esxtecnologia.com). A ESX cuida de TI gerenciada, infraestrutura e desenvolvimento em São Paulo.

Quer backup monitorado nos servidores da sua empresa sem ter que pensar nisso? [Fale com a ESX](https://esxtecnologia.com).

---

<a name="english"></a>
## English

A backup kit for Linux servers. It takes consistent database dumps (SQLite `.backup` with an integrity check, `mysqldump --single-transaction`, `pg_dump -Fc`, `mongodump --archive --gzip`, `redis-cli --rdb`), runs an encrypted [restic](https://restic.net) backup to **Cloudflare R2** (or any restic backend), applies retention, verifies the repository weekly and exposes **Zabbix** items, so you get an alert when backups stop.

Optional **Telegram** alerts are sent when any step fails and once when backups recover (`NOTIFY_ON=falha|sempre|desligado`). The bot token is passed to `curl` through stdin, so it never shows up in `ps`, and a Telegram outage never breaks the backup.

A failed dump never overwrites the last good one, and never counts as success. `backup-restore-test.sh` proves that your backup actually restores. Fully tested in CI against a local repository.

Licensed under [MIT](LICENSE).
