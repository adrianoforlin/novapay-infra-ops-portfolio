# NovaPay — Avaliação de Infraestrutura na AWS conduzida com Agentes de IA

**Papel:** Infrastructure & Operations Engineer · **Stack:** AWS · Claude Code · agentes de IA · AWS Systems Manager · CloudWatch · Linux · Git/GitHub

![Arquitetura da solução](docs/images/architecture.png)

> **English summary:** Read-only assessment of a payments platform running in my own AWS account (a serverless app plus a legacy EC2 payouts server), driven by a team of AI agents built with Claude Code. The agents reached the server only through AWS Systems Manager and read CloudWatch on the serverless side. The work found 6 operational issues, each tied to a status-page line, and produced an inventory, an incident runbook reviewed by an independent read-only security agent, and a risk-ordered remediation plan. Nothing in AWS was changed except starting the legacy server.

## O problema
Uma plataforma de pagamentos de um cenário real de fintech, implantada na minha própria conta AWS: um app serverless (API Gateway, Lambda, DynamoDB, S3) mais um servidor legado no EC2 que paga os lojistas toda noite. Sem documentação, sem inventário, e o administrador anterior tinha saído. O pedido da liderança de engenharia: "Me diz o que a gente tem."

## O que eu fiz
- Dirigi um time de agentes de IA (Claude Code), cada um definido como um arquivo em `.claude/agents/`, e fiz o agente escrever a memória do projeto (`CLAUDE.md`) a partir da política da empresa: somente leitura, nunca mostrar um segredo, planejar primeiro e esperar o meu OK.
- Coloquei o agente `infra-engineer` para avaliar o servidor legado pelo AWS Systems Manager (SSM Run Command: sem senhas, sem chaves SSH) e o lado serverless no CloudWatch (métricas, logs e alarmes da Lambda `novapay-api`), com o plan mode ligado para ele não conseguir mudar nada.
- Revisei cada plano antes de aprovar e conferi cada achado na saída do comando que o prova.
- Coloquei um segundo agente, independente e só de leitura, o `security-reviewer`, para revisar o runbook antes de ele chegar na liderança.
- No fim, pedi ao agente que listasse tudo o que mudou na AWS: a única ação foi ligar o servidor legado. Todo o resto foi leitura.

## Resultados
- **6 achados operacionais em 5 áreas de risco**, cada um ligado a uma linha da página de status da plataforma:

| # | Risco | Evidência | Impacto |
|---|---|---|---|
| 1 | Disco 93% cheio (um log de debug que nunca para) | `df -h` pelo SSM | Quando enche, os pagamentos param |
| 2 | Rotina de pagamentos agendada duas vezes | dois agendamentos em `/etc/cron.d` | Lojistas pagos duas vezes: US$ 1.851,74 em 7 noites |
| 3 | SSH aberto para a internet com login de root, e uma página de admin antiga na porta 8081 com senha padrão | security group + configuração do `sshd` + resposta HTTP da porta 8081 | Qualquer um pode tentar entrar, ou mudar para onde vão os pagamentos |
| 4 | Backups parados há 43 dias, e nenhum saiu do servidor | pasta de backups + bucket de backups vazio | Não tem como recuperar os dados |
| 5 | A API não tem nenhum alarme | alarmes do CloudWatch | Se o checkout quebrar, ninguém é avisado |

A linha 3 reúne três problemas de acesso: SSH aberto, login de root e a página de admin.

- **Inventário:** `ops/INVENTORY.md`, um achado por seção, cada um com o comando só de leitura e a saída que o prova (prints 07 a 12).
- **Runbook de incidentes:** `ops/RUNBOOK.md`, um cartão por risco (sintoma, como confirmar, correção segura, como verificar, quem chamar), validado por um segundo agente de revisão de segurança, independente (print 13).
- **Plano de correção priorizado:** `ops/FINDINGS.md`, uma página para a liderança de engenharia, ordenado por risco, em termos de negócio (dinheiro, clientes, dados) (print 14).

> Esses três arquivos ficam no repositório de trabalho, que é privado porque descreve as fraquezas do ambiente; aqui eles aparecem nos prints. Os prints foram editados para não mostrar IP, número da conta, endereços nem identificadores.

## Evidências

### 1. O plano do agente e a minha aprovação
![Plano do agente e aprovação](docs/images/01-plan-and-go.png)

### 2. Os agentes e o CLAUDE.md no repositório
![Agentes e CLAUDE.md](docs/images/02-agents-and-claude-md.png)

### 3. Comandos somente leitura no servidor legado pelo SSM, com o disco em 93%
![Comandos SSM](docs/images/03-ssm-readonly-commands.png)
![Disco em 93%](docs/images/04-disk-93-percent-debug-log.png)

### 4. Pagamentos em dobro e a página de admin exposta na porta 8081
![Pagamentos em dobro](docs/images/05-payouts-paid-twice.png)
![Página de admin exposta](docs/images/06-open-doors-admin-page.png)

### 5. O inventário e um cartão do runbook
![Finding 1 - Disk](docs/images/07-inventory-disk.png)
![Finding 2 - Timers](docs/images/08-inventory-timers.png)
![Finding 3 - Open doors](docs/images/09-inventory-open-doors.png)
![Finding 4 - Backups](docs/images/10-inventory-backups.png)
![Finding 5 - API alarms](docs/images/11-inventory-api-alarms.png)
![Status match](docs/images/12-inventory-status-match.png)
![Cartão do runbook](docs/images/13-runbook-recipe-card.png)

### 6. Os achados ao lado da página de status, e o histórico de commits
![Achados para a liderança](docs/images/14-findings-for-priya.png)
![Página de status](docs/images/15-novapay-status-page.png)
![Histórico de commits](docs/images/16-commit-history.png)

## Como funciona
1. A plataforma roda na minha conta AWS (uma stack do CloudFormation).
2. O agente tem a identidade dele na AWS, limitada e somente leitura.
3. Eu passo a avaliação para o agente `infra-engineer`, reviso o plano e aprovo.
4. Eu reviso o inventário, o runbook e os achados, e faço o commit.

## O que eu aprendi
- Um agente de IA trabalha bem quando as regras estão escritas: o `CLAUDE.md` e os arquivos em `.claude/agents/` dizem o que cada um pode fazer, e o plan mode transforma "somente leitura" de promessa em trava.
- Quem escreve não é quem confere: revisar o plano antes de aprovar, conferir cada achado na prova, pedir ao agente que liste tudo o que mudou, e deixar um segundo agente, só de leitura, revisar o runbook.
- Num servidor legado sem documentação, primeiro se mapeia, só lendo, e cada achado é ligado ao que o negócio vê; um runbook é uma ficha de receita que alguém meio dormindo consegue seguir às duas da manhã.

---
Adriano Forlin · [LinkedIn](https://www.linkedin.com/in/adrianoforlin)

Construído na prática durante o AI Agents Bootcamp (The Cloud Bootcamp). Diagrama de arquitetura: The Cloud Bootcamp.
