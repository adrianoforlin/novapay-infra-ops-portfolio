[← Voltar ao projeto](../README.md) · [← Módulo 1: Avaliação](modulo-1-avaliacao.md)

# Módulo 2 · NovaPay: Hardening de um Servidor Legado e de uma API Serverless a partir de uma Spec de Uma Página, com Agentes de IA usando Skills do Claude Code

**Papel:** Infrastructure & Operations Engineer · **Stack:** AWS (EC2, Security Groups, SSM, CloudWatch, S3) · Claude Code · agentes de IA · skills · Linux · Git/GitHub

**Em resumo:**
- **5 brechas → 0:** a mesma conferência, só de leitura, rodada antes e depois.
- **6 mudanças, cada uma com plano, OK de uma pessoa e uma linha no registro** (o que mudou, quem fez, por quê, quem aprovou, a prova e como desfazer).
- **Nada quebrou:** o SSM continuou respondendo depois de fechar a porta 22, e um repasse de teste continuou caindo na página de repasses.
- **O procedimento virou a skill `/harden-server`:** na segunda execução ela respondeu "Nada mais para mudar". Em trabalho novo, achou a política pública do bucket de recibos, planejou, esperou o OK e registrou a correção como as outras.

![Arquitetura da solução no Módulo 2](images/modulo-2/architecture.jpg)

## O pedido
Depois de ler os achados do [Módulo 1](modulo-1-avaliacao.md), o Head de Segurança da NovaPay respondeu com uma página de regras e uma pergunta: "Quem mudou o quê, e quem aprovou?". Essa página virou a spec do trabalho: salva sem mudanças em `specs/security-rules.md`, com as regras resumidas em linhas de "sempre" e "nunca" no `CLAUDE.md`, que o agente lê em toda sessão.

As seis regras, resumidas:

| # | Regra | Como se prova que está feita |
|---|---|---|
| 1 | SSH só pelo SSM, nunca pela internet | O security group não aceita a porta 22 de nenhum lugar, e um comando pelo SSM continua respondendo |
| 2 | Sem login como root | A configuração do SSH diz `PermitRootLogin no`, conferida pelo SSM |
| 3 | Nada de cliente aberto para o mundo | A porta 8081 da página de admin fechada para a internet, e um recibo não abre sem login |
| 4 | Todo log com prazo de guarda | Nenhum log group "Never expire"; os logs da API guardados 30 dias |
| 5 | Toda função usada pelo cliente com alarme de erro | Alarme nos erros da `novapay-api`, testado em ALARM e de volta a OK |
| 6 | Toda mudança aprovada por uma pessoa e anotada | Cada mudança com plano, OK antes de rodar e uma nota no repositório |

Uma condição valia para tudo: nada disso podia parar os repasses da noite.

## Como eu trabalhei
**Spec em `specs/` → regras no `CLAUDE.md` → conferência do "antes" (`security-reviewer`, só leitura) → plano com Conferência e Desfazer para cada brecha → meu OK, uma mudança por vez → `infra-engineer` corrige pelo SSM e pela AWS CLI → conferência da mudança + linha no `ops/CHANGES.md` → conferência do "depois" → relatório → skill `/harden-server`**

- **Quem confere não é quem corrige:** o `security-reviewer` só lê e não consegue nem gravar arquivos; o `infra-engineer` só muda depois do meu OK.
- **Uma mudança por OK:** o OK da mudança 1 não vale para a 2. Se algo quebrar, sei exatamente qual foi.
- **Desfazer escrito antes de mudar:** cada linha do plano e do registro tem o comando que volta atrás.
- **Exceções ficam anotadas:** três mudanças no servidor rodaram fora da janela de 09:00 às 16:00, com a exceção aprovada e registrada.

## Antes e depois

| Conferência | Antes | Mudança | Aprovado por | Depois |
|---|---|---|---|---|
| SSH | Porta 22 aberta para `0.0.0.0/0` | 1: regra da porta 22 removida do security group | Pessoa, em nome do Head de Segurança e da Head de Infra | Nenhuma regra na 22; SSM `uptime` → `Success` |
| Login de root | `permitrootlogin yes` | 2: `PermitRootLogin no`, validado com `sshd -t`, sshd reiniciado | Pessoa, em nome da Head de Infra e do Head de Segurança | `permitrootlogin no` |
| Página de admin e recibos | Porta 8081 aberta; política do bucket de recibos com `Principal "*"` | 3: regra da 8081 removida. 6: política pública do bucket apagada, feita pela skill | Pessoa, em nome dos dois (3) e do Head de Segurança (6) | `curl` de fora → timeout; recibo sem login → `403` |
| Retenção dos logs | Logs da API "Never expire" | 4: retenção de 30 dias | Pessoa, em nome da Head de Infra | API 30 dias; nenhum log group sem retenção |
| Alarme da API | Nenhum alarme de erro na API | 5: alarme `novapay-api-errors`, testado de propósito | Pessoa, em nome da Head de Infra | Alarme criado; histórico ALARM → OK |

Repasses: um repasse de teste continuou caindo depois das mudanças.

**Os arquivos de verdade** (do repositório de trabalho privado, com IDs, conta e IP trocados por marcadores):
- [A conferência do "antes"](samples/modulo-2/SECURITY-CHECK.md): uma linha por regra, BRECHA ou OK, com o comando e a saída.
- [O registro de mudanças](samples/modulo-2/CHANGES.md): quem mudou o quê, quem aprovou e como desfazer.
- [O relatório para o Head de Segurança](samples/modulo-2/HARDENING-REPORT.md): antes, mudança, quem aprovou, depois.
- [A skill `harden-server`](samples/modulo-2/SKILL.md): ler as regras → conferir → planejar → esperar o OK → corrigir → verificar → registrar, com um formato fixo de resposta para comparar uma execução com a outra.

## Evidências
Clique em uma imagem para abrir em tamanho real.

<table>
<tr>
<td width="50%"><a href="images/modulo-2/01-security-check-antes.png"><img src="images/modulo-2/01-security-check-antes.png" alt="Conferência de segurança antes"></a><br><b>1. A conferência do "antes": 5 brechas</b></td>
<td width="50%"><a href="images/modulo-2/02-plano-e-aprovacao.png"><img src="images/modulo-2/02-plano-e-aprovacao.png" alt="Plano de hardening e aprovação"></a><br><b>2. O plano, com Conferência e Desfazer, e o meu OK</b></td>
</tr>
<tr>
<td width="50%"><a href="images/modulo-2/03-status-security-verde.png"><img src="images/modulo-2/03-status-security-verde.png" alt="Página de status com Security verde"></a><br><b>3. Security e Checkout verdes na página de status</b></td>
<td width="50%"><a href="images/modulo-2/04-alarme-api-em-alarm.png"><img src="images/modulo-2/04-alarme-api-em-alarm.png" alt="Alarme da API em In alarm"></a><br><b>4. O alarme da API em ALARM, durante o teste</b></td>
</tr>
<tr>
<td width="50%"><a href="images/modulo-2/06-segunda-execucao-nada-mais.png"><img src="images/modulo-2/06-segunda-execucao-nada-mais.png" alt="Segunda execução da skill"></a><br><b>5. A segunda execução da skill: "Nada mais para mudar"</b></td>
<td width="50%"><a href="images/modulo-2/07-hardening-report.png"><img src="images/modulo-2/07-hardening-report.png" alt="Relatório de hardening"></a><br><b>6. O relatório de antes e depois</b></td>
</tr>
</table>

<details>
<summary>Ver a skill no GitHub</summary>

![Skill harden-server no GitHub](images/modulo-2/05-skill-harden-server.png)

</details>

## O que continua aberto
- **O alarme da API ainda não avisa ninguém:** ligar a um tópico SNS é outra mudança, que precisa do OK da Head de Infra.
- **Os repasses em dobro, os backups e o disco** continuam vermelhos e amarelos na página de status. A correção dos repasses mexe com dinheiro e precisa do OK de Payments; os outros dois seguem no runbook do Módulo 1.

## O que eu aprendi
- Uma spec com "como se prova" transforma "seguro" em algo conferível: cada regra tem uma prova, e o "antes" e o "depois" usam exatamente a mesma conferência.
- Uma mudança por OK, sempre com o desfazer escrito antes: se algo quebrar, sei qual mudança foi, e "quem mudou o quê, e quem aprovou?" se responde sozinho no registro.
- Uma skill só está provada quando faz um trabalho novo do mesmo jeito: a segunda execução não mudou nada, e a brecha nova do bucket passou pelos mesmos passos, plano, OK e registro.

O mesmo procedimento funciona na Azure, no Google Cloud e na Oracle Cloud: só mudam os nomes dos serviços.

## Próximos passos
- **Módulo 3:** as manhãs ficam lentas às 9h, e o agente passa a ler as métricas de verdade pelo MCP.

---
Adriano Forlin · [LinkedIn](https://www.linkedin.com/in/adrianoforlin)

Construído na prática durante o AI Agents Bootcamp (The Cloud Bootcamp). Diagrama de arquitetura: The Cloud Bootcamp. A NovaPay é uma empresa fictícia do curso.
