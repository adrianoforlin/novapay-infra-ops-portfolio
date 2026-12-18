> Amostra publicada a partir do repositório de trabalho privado: `ops/SECURITY-CHECK.md`: a tabela do "antes", escrita pelo agente `security-reviewer`, só leitura. O texto é o original; o número da conta, os IDs da AWS, os IDs de comando do SSM e o IP público foram trocados por marcadores como `<account-id>`.

# Conferência de segurança - antes

2026-12-17 · Agente `security-reviewer`, só leitura, contra as regras 1 a 5 de `specs/security-rules.md` (a regra 6 ficou de fora: é sobre como a gente trabalha). Conta `<account-id>`, us-east-1, servidor `<instance-id>` pelo SSM. **Nada foi mudado.**

| Conferência | Regra | BRECHA ou OK | Prova (o comando e a linha de saída, sem segredos) |
|---|---|---|---|
| SSH | 1. Nada de SSH pela internet. Só SSM. | BRECHA | `aws ec2 describe-security-groups --filters Name=group-name,Values=novapay-legacy-sg` → `"FromPort": 22, "ToPort": 22, "IpRanges": [{"Description": "ssh", "CidrIp": "0.0.0.0/0"}]`. O SSM responde: send-command `<command-id>` → `Status: Success` |
| Login de root | 2. Nada de login como root. | BRECHA | SSM `sudo sshd -T \| grep -i permitrootlogin` → `permitrootlogin yes`; vem de `/etc/ssh/sshd_config.d/00-legacy.conf:1:PermitRootLogin yes` |
| Página de admin | 3. Nenhuma página de admin nem bucket público com dados de cliente aberto pro mundo. | BRECHA | `aws ec2 describe-security-groups` (mesmo SG) → `"FromPort": 8081, "ToPort": 8081, "IpRanges": [{"Description": "admin", "CidrIp": "0.0.0.0/0"}]`. Bucket de recibos: `aws s3api get-bucket-policy-status` → `"IsPublic": true`; `get-bucket-policy` → `"Sid": "PublicReceipts", "Principal": "*", "Action": "s3:GetObject"` (o Block Public Access do bucket está ligado, mas a política continua pública) |
| Retenção dos logs | 4. Todo log tem uma retenção. | BRECHA | `aws logs describe-log-groups` (filtro novapay) → `/aws/lambda/novapay-api  None` ("Never expire"); `novapay-platform` e `novapay-status` têm 14 dias |
| Alarme da API | 5. Toda função que o cliente usa tem um alarme de erro. | BRECHA | `aws cloudwatch describe-alarms` → 9 alarmes, nenhum com `AWS/Lambda` / `Errors` / `FunctionName=novapay-api` |

**Brechas: 5 de 5.** As correções precisam de plano e de OK antes: a Priya Raman aprova o servidor, os alarmes e os logs, e o Sam Okafor aprova o que é público.
