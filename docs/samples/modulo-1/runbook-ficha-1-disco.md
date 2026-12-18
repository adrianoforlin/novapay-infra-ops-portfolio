# Amostra do runbook · Ficha 1 - Disco

> Trecho do `ops/RUNBOOK.md`, que fica no repositório de trabalho privado. Publicado aqui como amostra, com o número da conta AWS trocado por `<account-id>`. O runbook completo tem cinco fichas, uma por achado, e uma seção "Ordem segura" que diz em que sequência aplicá-las.
>
> Contexto: o servidor `novapay-payouts-legacy` só é acessado pelo AWS Systems Manager (`ssm_run` é a função da skill `ssm-inventory` que envia um comando pelo SSM Run Command), nunca por SSH. Nenhuma correção abaixo foi executada: cada passo precisa do OK de quem aprova.

## Ficha 1 - Disco

**Sintoma:** linha "Legacy server" em amarelo, "Disk 93% full". Se encher, o repasse das 18:00 falha ao gravar o log.

**Confirmar:** (só leitura)
- `ssm_run "df -h /"` -> esperar `Use%` acima de 90%.
- `ssm_run "sudo ls -lah /var/log/novapay/"` -> `payouts-debug.log` com vários GB.
- `ssm_run "sudo grep -v -iE 'pass|secret|key|token' /etc/cron.d/novapay-debug"` -> cron `*/10` que escreve 40 linhas "DEBUG payouts poll" no log.
- `ssm_run "grep -rl novapay /etc/logrotate.d/"` -> vazio (não há rotação).

**Correção segura:** (não executar sem OK; só depois da extração da Ficha 2; só na janela 09:00-16:00 do servidor)
0. Pré-checagem: `ssm_run "date; df -B1 --output=avail /; sudo stat -c %s /var/log/novapay/payouts-debug.log"`. Fora da janela, **parar**.
1. Parar o cron de debug sem apagá-lo: `ssm_run "sudo mkdir -p /root/cron-disabled && sudo mv /etc/cron.d/novapay-debug /root/cron-disabled/"`. Desfazer: mover de volta para `/etc/cron.d/`.
2. Guardar o histórico de repasses **fora** de `/var/log/novapay/` (fora da rotação) e no S3 privado (dados de dinheiro, não podem se perder; não exibir o conteúdo):
   `ssm_run "sudo install -d -m 700 /var/lib/novapay-history && sudo sh -c 'grep -v \" DEBUG payouts poll\" /var/log/novapay/payouts-debug.log > /var/lib/novapay-history/payouts-history-2026-12-13.log' && sudo wc -l /var/lib/novapay-history/payouts-history-2026-12-13.log"` (arquivo pequeno), depois
   `ssm_run "sudo aws s3 cp /var/lib/novapay-history/payouts-history-2026-12-13.log s3://novapay-backups-<account-id>/payouts-history/ --sse AES256"`. Se o servidor não tiver permissão no bucket, **parar** e chamar Priya (agente não mexe em IAM).
3. Arquivar o log grande **direto no S3, sem gravar `.gz` no disco quase cheio**, contar linhas antes e depois e só então esvaziar:
   `ssm_run "sudo sh -c 'set -o pipefail; wc -l < /var/log/novapay/payouts-debug.log > /root/debug-lines.txt; gzip -c /var/log/novapay/payouts-debug.log | aws s3 cp - s3://novapay-backups-<account-id>/legacy-logs/payouts-debug-2026-12-13.log.gz --sse AES256'"`
   Conferir: `ssm_run "sudo sh -c 'set -o pipefail; aws s3 cp s3://novapay-backups-<account-id>/legacy-logs/payouts-debug-2026-12-13.log.gz - | gunzip -c | wc -l; wc -l < /var/log/novapay/payouts-debug.log; cat /root/debug-lines.txt'"` -> os três números iguais (ninguém escreveu no meio, porque o cron de debug está parado e é longe das 18:00). Diferente ou erro: **não truncar**.
   Só então: `ssm_run "sudo truncate -s 0 /var/log/novapay/payouts-debug.log"`. Desfazer: `aws s3 cp` do `.gz` de volta e `gunzip -c`.
   (Alternativa se não houver S3: gravar `.gz` local só se `avail` do passo 0 for maior que o tamanho do log; senão, **parar**.)
4. Criar `/etc/logrotate.d/novapay` **só para `/var/log/novapay/payouts-debug.log`** (nunca `*.log`): `weekly`, `rotate 8`, `compress`, `missingok`, `notifempty`, `create 0640 root root`, **sem `copytruncate`** (o cron reabre o arquivo a cada execução com `>>`, então nada se perde), com `prerotate` que acrescenta as linhas não-DEBUG em `/var/lib/novapay-history/payouts-history.log` antes de rodar (`grep -v ' DEBUG payouts poll' "$1" >> ...; test $? -le 1`). Gravar via `sudo tee`. Testar com `sudo logrotate -d /etc/logrotate.d/novapay` (simulação). O `logrotate.timer` roda de madrugada, longe das 18:00. Desfazer: remover o arquivo.

**Conferir:** `ssm_run "df -h /"` bem abaixo de 80%; `ssm_run "ls /etc/cron.d/"` sem `novapay-debug`; `ssm_run "sudo ls -l /var/lib/novapay-history/"` e `aws s3 ls s3://novapay-backups-<account-id>/legacy-logs/` com tamanho > 0. Linha "Legacy server" da página de status volta para verde.

**Chamar:** Priya Raman (servidor legado).
