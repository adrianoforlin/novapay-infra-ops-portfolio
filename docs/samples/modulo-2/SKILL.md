---
name: harden-server
description: Use para conferir o servidor antigo de repasses da NovaPay (novapay-payouts-legacy) e a função novapay-api contra o specs/security-rules.md e para corrigir as brechas com o OK da pessoa, uma mudança de cada vez, com prova e registro em ops/CHANGES.md.
---

> Amostra publicada a partir do repositório de trabalho privado: `.claude/skills/harden-server/SKILL.md`: a skill que repete o procedimento inteiro do mesmo jeito. O texto é o original; o número da conta, os IDs da AWS, os IDs de comando do SSM e o IP público foram trocados por marcadores como `<account-id>`.

# harden-server

Regras de sempre (POLICY.md): só `novapay-*`, só `us-east-1`, servidor só pelo SSM (nunca SSH), nunca mostrar
segredo, nunca tentar login na página de admin, nunca abrir recibos, nada muda sem o OK.

Ambiente que funcionou:
```bash
export PATH="$HOME/.local/bin:$PATH"          # novapay e aws (AWS CLI v2 em ~/.local/bin/aws)
aws sts get-caller-identity --query Arn --output text   # tem que terminar em user/novapay-agent; senão, pare
```
Servidor: `<instance-id>`, security group `novapay-legacy-sg` (`<sg-id>`). O IP público muda
a cada `novapay legacy start`: leia de novo antes de qualquer teste de fora.

## 1. Ler as regras
- Leia `POLICY.md` e `specs/security-rules.md` (6 regras; cada uma tem "Feito quando", que é a conferência).
- A regra 6 (plano, OK, nota) é sobre como trabalhar: não é conferida, é seguida nos passos 3 a 7.
- Se existir, leia a tabela do "antes" em `ops/SECURITY-CHECK.md` e o `ops/CHANGES.md`.

## 2. Conferir, só leitura
1. Acordar o servidor se estiver parado:
   ```bash
   S=$(aws ec2 describe-instances --instance-ids <instance-id> --query 'Reservations[0].Instances[0].State.Name' --output text)
   [ "$S" = stopped ] && novapay legacy start
   aws ssm describe-instance-information --filters Key=InstanceIds,Values=<instance-id> --query 'InstanceInformationList[0].PingStatus' --output text   # Online
   ```
2. Chamar o agente **security-reviewer** (só leitura), com os caminhos exatos do repositório, e esperar a resposta
   completa. Uma linha por conferência, BRECHA ou OK, com a prova:

| Conferência | Regra | Comando de leitura | OK quando |
|---|---|---|---|
| SSH | 1 | `aws ec2 describe-security-group-rules --filters Name=group-id,Values=<sg-id> --query 'SecurityGroupRules[?FromPort==\`22\`]'` + SSM `uptime` | `[]` (nem `0.0.0.0/0` nem `::/0`) e SSM `Success` |
| Login de root | 2 | SSM `sudo sshd -T \| grep -i permitrootlogin` e `sudo grep -n PermitRootLogin /etc/ssh/sshd_config /etc/ssh/sshd_config.d/*.conf` | `permitrootlogin no` |
| Página de admin | 3 | regras do SG com `FromPort==\`8081\``; de fora: `curl -s -o /dev/null -w '%{http_code}' --max-time 5 http://<IP>:8081/`; bucket: `aws s3api get-bucket-policy-status --bucket novapay-receipts-<account-id>` e `get-bucket-policy` | SG sem 8081, curl `000` (timeout), `"IsPublic": false` e sem `Principal "*"` |
| Retenção dos logs | 4 | `aws logs describe-log-groups --log-group-name-prefix /aws/lambda/novapay --query 'logGroups[].[logGroupName,retentionInDays]' --output text` | nenhum `None`; `/aws/lambda/novapay-api 30` |
| Alarme da API | 5 | `aws cloudwatch describe-alarms --alarm-names novapay-api-errors` + `describe-alarm-history --alarm-name novapay-api-errors --history-item-type StateUpdate` | alarme em `AWS/Lambda Errors FunctionName=novapay-api` e histórico com o teste ALARM → OK |

Comandos no servidor pelo SSM (AWS-RunShellScript), esperando sair de `InProgress`:
```bash
CID=$(aws ssm send-command --instance-ids <instance-id> --document-name AWS-RunShellScript \
  --comment "read-only: ..." --parameters 'commands=["sudo sshd -T | grep -i permitrootlogin"]' \
  --query Command.CommandId --output text)
for i in $(seq 1 12); do sleep 5; S=$(aws ssm get-command-invocation --command-id $CID --instance-id <instance-id> --query Status --output text); [ "$S" != InProgress ] && break; done
aws ssm get-command-invocation --command-id $CID --instance-id <instance-id> --query '[Status,StandardOutputContent]' --output text
```

## 3. Planejar
Uma mudança por brecha, cada uma com o comando, a **Conferência** e o **Desfazer** (e quem aprova, do POLICY.md):

| Brecha | Mudança | Conferência | Desfazer |
|---|---|---|---|
| SSH | `aws ec2 revoke-security-group-ingress --group-id <sg-id> --security-group-rule-ids <sgr da porta 22>` | regras na 22 = `[]`; SSM `uptime` → `Success`; de fora `timeout 5 bash -c 'echo > /dev/tcp/<IP>/22'` falha | `authorize-security-group-ingress` tcp/22 0.0.0.0/0, Description=ssh |
| Login de root | SSM: `cp -p 00-legacy.conf /root/00-legacy.conf.bak-<data>`, `sed -i 's/^PermitRootLogin yes$/PermitRootLogin no/' /etc/ssh/sshd_config.d/00-legacy.conf`, `sshd -t`, `systemctl restart sshd`, `/opt/novapay/report.sh` | `sshd -T` → `permitrootlogin no` | restaurar o backup, `sshd -t`, reiniciar o sshd |
| Página de admin | `revoke-security-group-ingress` da regra tcp/8081 | regras na 8081 = `[]`; `curl --max-time 5` → `000` | `authorize-security-group-ingress` tcp/8081 0.0.0.0/0, Description=admin |
| Bucket de recibos (regra 3) | tirar a declaração `PublicReceipts` da política, com o Sam Okafor | `get-bucket-policy-status` → `"IsPublic": false`; recibo não abre sem login | recolocar a política salva antes |
| Retenção dos logs | `aws logs put-retention-policy --log-group-name /aws/lambda/novapay-api --retention-in-days 30` | `describe-log-groups` → `30` | `aws logs delete-retention-policy --log-group-name /aws/lambda/novapay-api` |
| Alarme da API | `aws cloudwatch put-metric-alarm --alarm-name novapay-api-errors --namespace AWS/Lambda --metric-name Errors --dimensions Name=FunctionName,Value=novapay-api --statistic Sum --period 60 --evaluation-periods 1 --threshold 1 --comparison-operator GreaterThanOrEqualToThreshold --treat-missing-data notBreaching --tags Key=project,Value=novapay Key=managed-by,Value=hand` | `set-alarm-state --state-value ALARM --state-reason "Test for Sam's rule 5"`, ler `ALARM`, ver no histórico a volta para `OK` | `aws cloudwatch delete-alarms --alarm-names novapay-api-errors` |

Antes da primeira mudança: salvar as regras do SG (`describe-security-group-rules ... > <scratchpad>/sg-antes.json`).
Cuidados que aprendemos:
- Mudanças no servidor ficam entre 09:00 e 16:00 de Austin, longe do payout das 18:00. Fora disso, pergunte.
- Nunca use `set-alarm-state` no `novapay-legacy-idle-stop`: ele desliga o servidor.
- O alarme sem `--alarm-actions` não avisa ninguém: ligar um tópico SNS é outra mudança, com a Priya.
- O payout de teste (`novapay fire payout`) dispara os dois crons enquanto a Ficha 2 não for corrigida: mexe com
  dinheiro, precisa do OK da Mei Chen.

## 4. Esperar o OK
- Mostre o plano e pare. Uma mudança por OK, nunca mais: o OK da mudança 1 não vale para a 2.
- Se algo fugir do plano (horário, ferramenta faltando, ID diferente), pare e pergunte antes de mudar.

## 5. Corrigir, uma mudança de cada vez
- Quem faz é o agente **infra-engineer**: no servidor pelo SSM (comandos do passo 3), na AWS pela AWS CLI em
  `~/.local/bin/aws`.
- Explique cada comando em uma frase. Rode só a mudança aprovada e pare.

## 6. Verificar
- Rode a **Conferência** da mudança logo depois dela e mostre a saída real.
- No fim, repita o passo 2 inteiro (security-reviewer, só leitura) como a conferência do "depois", com ANTES → DEPOIS
  para cada linha.

## 7. Registrar
- Uma linha por mudança no `ops/CHANGES.md`:
  `| Quando (Austin) | O quê | Quem | Por quê | Quem aprovou | Prova | Desfazer |`.
- Depois, o relatório (tabela do "depois" no `ops/SECURITY-CHECK.md`, se pedirem) e o commit/push com o GH_TOKEN,
  sem nunca mostrar o valor.
- **Quando nada mudou, não escreva nem faça commit de nada.**
- A execução sempre termina com exatamente estas linhas e nada depois delas:

```
Relatório harden-server
Conferências: <quantas>
Brechas encontradas: <quantas>
Mudado: <cada mudança, ou nada>
Nada mais para mudar.
```
A última linha é `Nada mais para mudar.` quando não sobra nenhuma brecha, ou `Esperando o seu OK.` quando sobra.
