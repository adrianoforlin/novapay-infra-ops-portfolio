> Amostra publicada a partir do repositório de trabalho privado: `ops/HARDENING-REPORT.md`: o relatório de antes e depois entregue ao Head de Segurança. O texto é o original; o número da conta, os IDs da AWS, os IDs de comando do SSM e o IP público foram trocados por marcadores como `<account-id>`.

# Relatório de hardening para o Sam

Regras 1 a 5 de `specs/security-rules.md` (a regra 6 é como trabalhamos: cada mudança teve plano, OK e uma linha em `ops/CHANGES.md`). Antes: `ops/SECURITY-CHECK.md` (5 brechas). Depois: conferência do `security-reviewer`, só leitura, em 2026-12-17 (0 brechas).

| Conferência | Regra | Antes | Mudança | Aprovado por | Depois |
|---|---|---|---|---|---|
| SSH | 1. Nada de SSH pela internet. Só SSM. | BRECHA: `novapay-legacy-sg` com tcp/22 de `0.0.0.0/0` | Mudança 1: removida a regra tcp/22 `0.0.0.0/0` (`<sgr-id>`) | humano, em nome de Sam Okafor e Priya Raman | OK: nenhuma regra na porta 22; SSM `uptime` → `Success` |
| Login de root | 2. Nada de login como root. | BRECHA: `sshd -T` → `permitrootlogin yes` (`00-legacy.conf`) | Mudança 2: `PermitRootLogin no` em `00-legacy.conf`, `sshd -t`, sshd reiniciado | humano, em nome de Priya Raman e Sam Okafor | OK: `sshd -T` → `permitrootlogin no` |
| Página de admin | 3. Nenhuma página de admin nem bucket público com dados de cliente. | BRECHA: tcp/8081 de `0.0.0.0/0`; bucket de recibos com `PublicReceipts`, `Principal "*"` | Mudança 3: removida a regra tcp/8081 (`<sgr-id>`). Mudança 6: apagada a política pública do bucket `novapay-receipts-<account-id>` | humano, em nome de Sam Okafor e Priya Raman (3); em nome de Sam Okafor (6) | OK: nenhuma regra na 8081, `curl` de fora → `000`; bucket → `NoSuchBucketPolicy`, recibo sem login → `403` |
| Retenção dos logs | 4. Todo log tem uma retenção. | BRECHA: `/aws/lambda/novapay-api` sem retenção ("Never expire") | Mudança 4: retenção de 30 dias em `/aws/lambda/novapay-api` | humano, em nome de Priya Raman | OK: `novapay-api 30`; nenhum log group sem retenção |
| Alarme da API | 5. Toda função que o cliente usa tem um alarme de erro. | BRECHA: nenhum alarme em `AWS/Lambda Errors` da `novapay-api` | Mudança 5: alarme `novapay-api-errors` (Sum 60 s, >= 1), testado em ALARM | humano, em nome de Priya Raman | OK: alarme existe; histórico ALARM → OK (2 testes) |

Repasses: continuam rodando depois das mudanças (novapay fire payout).
Skill: .claude/skills/harden-server/SKILL.md - segunda execução: Nada mais para mudar.
