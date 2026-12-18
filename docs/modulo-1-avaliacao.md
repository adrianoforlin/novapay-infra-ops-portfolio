[← Voltar ao projeto](../README.md) · [Módulo 2: Hardening →](modulo-2-hardening.md)

# Módulo 1 · NovaPay — Avaliação de Infraestrutura na AWS conduzida com Agentes de IA

**Papel:** Infrastructure & Operations Engineer · **Stack:** AWS · Claude Code · agentes de IA · AWS Systems Manager · CloudWatch · Linux · Git/GitHub

**Em resumo:**
- **US$ 1.851,74 pagos em duplicidade em 7 noites:** duas tarefas agendadas rodavam o mesmo script de pagamentos.
- **Último backup há 43 dias,** e nenhuma cópia fora do servidor que paga os lojistas.
- **6 achados mapeados sem alterar nada na AWS,** cada um com a prova, a ficha de correção no runbook e quem aprova.

![Arquitetura da solução](images/modulo-1/architecture.png)

> **English summary:** Read-only assessment of a payments platform running in my own AWS account (a serverless app plus a legacy EC2 payouts server), driven by a team of AI agents built with Claude Code. The agents reached the server only through AWS Systems Manager and read CloudWatch on the serverless side. The work found 6 operational issues, each tied to a status-page line, and produced an inventory, an incident runbook reviewed by an independent read-only security agent, and a risk-ordered remediation plan. Nothing in AWS was changed except starting the legacy server.

## O problema
Uma plataforma de pagamentos de um cenário real de fintech, implantada na minha própria conta AWS: um app serverless (API Gateway, Lambda, DynamoDB, S3) mais um servidor legado no EC2 que paga os lojistas toda noite. Sem documentação, sem inventário, e o administrador anterior tinha saído. O pedido da liderança de engenharia: "Me diz o que a gente tem."

## O que eu fiz
- Subi a plataforma na minha conta AWS com uma stack do CloudFormation e dei ao agente uma identidade própria na AWS, limitada e somente leitura.
- Dirigi um time de agentes de IA (Claude Code), cada um definido como um arquivo em `.claude/agents/`, e fiz o agente escrever a memória do projeto (`CLAUDE.md`) a partir da política da empresa: somente leitura, nunca mostrar um segredo, planejar primeiro e esperar o meu OK.
- Coloquei o agente `infra-engineer` para avaliar o servidor legado pelo AWS Systems Manager (SSM Run Command: sem senhas, sem chaves SSH) e o lado serverless no CloudWatch (métricas, logs e alarmes da Lambda `novapay-api`). No inventário, liguei o plan mode, que impede o agente de mudar qualquer coisa até eu aceitar o plano; no runbook e nos achados, a trava foi o "planeje primeiro e espere o meu OK".
- Revisei cada plano antes de aprovar e conferi cada achado na saída do comando que o prova.
- Coloquei um segundo agente, independente e só de leitura, o `security-reviewer`, para revisar o runbook antes de ele chegar na liderança.
- No fim, pedi ao agente que listasse tudo o que mudou na AWS: a única ação foi ligar o servidor legado. Todo o resto foi leitura.

## Como eu dirigi os agentes
**Pedido → plano do agente → meu OK (ou ajuste) → leitura pelo SSM e pelo CloudWatch → `INVENTORY.md` → `RUNBOOK.md` → revisão do `security-reviewer` → `FINDINGS.md` → commit e push**

Todo pedido seguia a mesma estrutura: qual agente usar, o limite (somente leitura), o que verificar, o formato exato do resultado e o fecho "planeje primeiro e espere o meu OK".

<details>
<summary>Ver o pedido do inventário (resumido)</summary>

```text
Use o agente infra-engineer. Somente leitura: não mude nada.
Ligue o servidor legado e mapeie pelo SSM: disco, tarefas em /etc/cron.d,
portas abertas e security group, login de root no SSH, backups.
Depois o lado serverless: a função novapay-api, os logs e os alarmes.
Escreva ops/INVENTORY.md com uma seção por achado (comando, saída que
prova, o que significa) e uma tabela ligando cada achado à página de status.
Termine com: "Inventory written. Nothing was changed."
Planeje primeiro e espere o meu OK.
```

</details>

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

- **Inventário:** `ops/INVENTORY.md`, um achado por seção, cada um com o comando só de leitura e a saída que o prova.
- **Runbook de incidentes:** `ops/RUNBOOK.md`, um cartão por risco (sintoma, como confirmar, correção segura, como verificar, quem chamar), validado por um segundo agente de revisão de segurança, independente. **[Leia a Ficha 1 - Disco](samples/modulo-1/runbook-ficha-1-disco.md)**.
- **Plano de correção priorizado:** `ops/FINDINGS.md`, uma página para a liderança de engenharia, ordenado por risco, em termos de negócio (dinheiro, clientes, dados). **[Leia a página completa](samples/modulo-1/findings.md)**.

> Esses três arquivos ficam no repositório de trabalho, que é privado porque descreve as fraquezas do ambiente. Aqui eles aparecem nos prints e nas amostras em `docs/samples/modulo-1/`. Prints e amostras foram editados para não mostrar IP, número da conta, endereços nem identificadores.

## Evidências
Clique em uma imagem para abrir em tamanho real.

<table>
<tr>
<td width="50%"><a href="images/modulo-1/01-plan-and-go.png"><img src="images/modulo-1/01-plan-and-go.png" alt="Plano do agente e aprovação"></a><br><b>1. Plano do agente e a minha aprovação</b></td>
<td width="50%"><a href="images/modulo-1/02-agents-and-claude-md.png"><img src="images/modulo-1/02-agents-and-claude-md.png" alt="Agentes e CLAUDE.md"></a><br><b>2. Os agentes e o CLAUDE.md</b></td>
</tr>
<tr>
<td width="50%"><a href="images/modulo-1/04-disk-93-percent-debug-log.png"><img src="images/modulo-1/04-disk-93-percent-debug-log.png" alt="Disco em 93%"></a><br><b>3. Disco em 93%, lido pelo SSM</b></td>
<td width="50%"><a href="images/modulo-1/05-payouts-paid-twice.png"><img src="images/modulo-1/05-payouts-paid-twice.png" alt="Pagamentos em dobro"></a><br><b>4. Pagamentos em dobro</b></td>
</tr>
<tr>
<td width="50%"><a href="images/modulo-1/12-inventory-status-match.png"><img src="images/modulo-1/12-inventory-status-match.png" alt="Status match do inventário"></a><br><b>5. Inventário ligado à página de status</b></td>
<td width="50%"><a href="images/modulo-1/15-novapay-status-page.png"><img src="images/modulo-1/15-novapay-status-page.png" alt="Página de status"></a><br><b>6. Página de status da plataforma</b></td>
</tr>
</table>

<details>
<summary>Ver todos os 16 prints</summary>

**3. Comandos somente leitura no servidor legado pelo SSM**

![Comandos SSM](images/modulo-1/03-ssm-readonly-commands.png)

**4. Página de admin exposta na porta 8081**

![Página de admin exposta](images/modulo-1/06-open-doors-admin-page.png)

**5. Os 5 achados do inventário e um cartão do runbook**

![Finding 1 - Disk](images/modulo-1/07-inventory-disk.png)
![Finding 2 - Timers](images/modulo-1/08-inventory-timers.png)
![Finding 3 - Open doors](images/modulo-1/09-inventory-open-doors.png)
![Finding 4 - Backups](images/modulo-1/10-inventory-backups.png)
![Finding 5 - API alarms](images/modulo-1/11-inventory-api-alarms.png)
![Cartão do runbook](images/modulo-1/13-runbook-recipe-card.png)

**6. Os achados para a liderança e o histórico de commits**

![Achados para a liderança](images/modulo-1/14-findings-for-priya.png)
![Histórico de commits](images/modulo-1/16-commit-history.png)

</details>

## O que eu aprendi
- Um agente de IA trabalha bem quando as regras estão escritas: o `CLAUDE.md` e os arquivos em `.claude/agents/` dizem o que cada um pode fazer, e o plan mode transforma "somente leitura" de promessa em trava.
- Quem escreve não é quem confere: revisar o plano antes de aprovar, conferir cada achado na prova, pedir ao agente que liste tudo o que mudou, e deixar um segundo agente, só de leitura, revisar o runbook.
- Num servidor legado sem documentação, primeiro se mapeia, só lendo, e cada achado é ligado ao que o negócio vê; um runbook é uma ficha de receita que alguém meio dormindo consegue seguir às duas da manhã.

## Depois deste módulo
- **Correções de segurança:** feitas no [Módulo 2](modulo-2-hardening.md), a partir das regras do Head de Segurança, uma mudança aprovada de cada vez.
- **Ainda abertos:** os repasses em dobro, os backups e o disco dependem de outras aprovações (Payments e a liderança de Infra) e seguem no runbook.

---
Adriano Forlin · [LinkedIn](https://www.linkedin.com/in/adrianoforlin)

Construído na prática durante o AI Agents Bootcamp (The Cloud Bootcamp). Diagrama de arquitetura: The Cloud Bootcamp.
