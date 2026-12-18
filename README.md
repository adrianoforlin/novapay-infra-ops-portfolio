# NovaPay: Infraestrutura e Operações na AWS com Agentes de IA

**Papel:** Infrastructure & Operations Engineer · **Stack:** AWS (EC2, SSM, CloudWatch, Lambda, S3, CloudFormation) · Claude Code · agentes de IA · skills · Linux · Git/GitHub

Uma plataforma de pagamentos de uma fintech fictícia, rodando na minha própria conta AWS: um app serverless e um servidor legado que paga os lojistas toda noite. Eu dirijo um time de agentes de IA (Claude Code) para mapear, corrigir e operar essa plataforma, e toda mudança passa pela aprovação de uma pessoa.

## Jornada

| Módulo | O pedido | O que eu entreguei | Resultado |
|---|---|---|---|
| **[1 · Avaliação](docs/modulo-1-avaliacao.md)** | "Me diz o que a gente tem": um servidor sem documentação e sem dono | Inventário, runbook de incidentes e plano de correção, tudo só de leitura | 6 achados com prova, entre eles **US$ 1.851,74 pagos em dobro** e **backups parados há 43 dias**, sem alterar nada na AWS |
| **[2 · Hardening](docs/modulo-2-hardening.md)** | Uma página de regras do Head de Segurança: "Quem mudou o quê, e quem aprovou?" | A página como spec, conferência antes e depois, 6 mudanças aprovadas e registradas, e a skill `/harden-server` | **5 brechas → 0**, Security verde, repasses rodando e um procedimento que se repete |

![Arquitetura da solução no Módulo 2](docs/images/modulo-2/architecture.jpg)

> **English summary:** A fictional payments platform running in my own AWS account (a serverless app plus a legacy EC2 payouts server), operated with a team of AI agents built with Claude Code. In Module 1 the agents ran a read-only assessment through AWS Systems Manager and CloudWatch and produced an inventory, an incident runbook and a risk-ordered remediation plan (6 findings, nothing changed). In Module 2 a one-page security spec drove the hardening: a read-only reviewer agent checked each rule (5 gaps), an engineer agent closed them one human-approved change at a time, every change was logged with who approved it and how to undo it, payouts kept running, and the procedure became a reusable skill whose second run reported "nothing left to change".

## Como eu trabalho com os agentes
- **Regras escritas:** a política da empresa e as regras do time ficam no `CLAUDE.md`, lido em toda sessão; o pedido de cada trabalho fica numa spec em `specs/`.
- **Papéis separados:** um agente confere, só lendo (`security-reviewer`); outro executa (`infra-engineer`). Quem fez não é quem diz que está pronto.
- **Planeje primeiro e espere o meu OK:** uma mudança por aprovação, cada uma com a prova e o desfazer, e uma linha em `ops/CHANGES.md`.
- **Acesso seguro:** o servidor só é acessado pelo AWS Systems Manager (sem SSH e sem senhas), com uma identidade da AWS limitada.
- **O que funcionou vira skill:** um procedimento em `.claude/skills/`, rodado de novo para provar que se repete.

## Amostras do trabalho
Arquivos do repositório de trabalho, que é privado porque descreve as fraquezas do ambiente. Foram publicados com o número da conta, os IDs da AWS e o IP trocados por marcadores.

- **Módulo 1:** [plano de correção para a liderança](docs/samples/modulo-1/findings.md) · [uma ficha do runbook](docs/samples/modulo-1/runbook-ficha-1-disco.md)
- **Módulo 2:** [conferência do "antes"](docs/samples/modulo-2/SECURITY-CHECK.md) · [registro de mudanças](docs/samples/modulo-2/CHANGES.md) · [relatório de hardening](docs/samples/modulo-2/HARDENING-REPORT.md) · [skill `harden-server`](docs/samples/modulo-2/SKILL.md)

---
Adriano Forlin · [LinkedIn](https://www.linkedin.com/in/adrianoforlin)

Construído na prática durante o AI Agents Bootcamp (The Cloud Bootcamp). Diagramas de arquitetura: The Cloud Bootcamp. A NovaPay é uma empresa fictícia do curso.
