> Cópia do `ops/FINDINGS.md` do repositório de trabalho privado: a página de uma lauda entregue à liderança de engenharia (a Priya, Head of Infra & Operations, no cenário do curso). O texto é o original; ele não contém identificadores da conta.

# Achados para a Priya · Módulo 1

2026-12-13 · Mapeamento só de leitura do servidor de repasses e da API. **Nada foi corrigido ainda.**

**Resumo:** o servidor antigo paga a Bean & Bloom duas vezes toda noite: é dinheiro saindo agora, e isso para na próxima execução das 18:00 se for corrigido hoje. O mesmo servidor está aberto para a internet e está sem backup há 43 dias. O disco está quase cheio. A API de checkout funciona, mas ninguém é avisado se ela parar.

## 1. Repasses em dobro
- **O que é:** duas tarefas agendadas rodam o mesmo script de repasses às 18:00. Uma delas é uma cópia esquecida da mudança de 2021.
- **Dinheiro e clientes:** a página de status mostra **$1,851.74 (185174 centavos) enviados por engano nos últimos 7 dias**. No log do servidor, a Bean & Bloom recebeu 2 x $373.20 em 12/12 (37320 centavos cada) e 2 x $351.95 em 11/12 (35195 centavos cada). Quanto recuperar e como fazer isso é decisão de Payments.
- **Página de status:** linha "Payouts", vermelho ("Bean & Bloom was paid twice on 7 evenings").
- **O que fazer:** ops/RUNBOOK.md, Ficha 2 - Repasses em dobro (primeiro guardar a prova dos duplicados, depois desativar a cópia, sempre antes das 18:00).
- **Quem aprova:** Mei Chen (toca dinheiro) + Priya Raman.

## 2. Portas abertas
- **O que é:** o servidor que paga os lojistas aceita conexões de qualquer lugar da internet pelo acesso remoto (com login de administrador permitido) e pela página de administração, que roda com poder total no servidor.
- **Dinheiro e clientes:** se alguém de fora entrar, pode mexer nos repasses de todos os lojistas. A NovaPay não precisa desse acesso remoto, porque o time usa outro canal, mais seguro.
- **Página de status:** linha "Security", vermelho ("3 security problems"). A mesma linha também cita um bucket de recibos público: **ainda não verificado** neste mapeamento.
- **O que fazer:** ops/RUNBOOK.md, Ficha 3 - Portas abertas (inclui trocar a senha padrão da página de administração).
- **Quem aprova:** Sam Okafor (segurança) + Priya Raman.

## 3. Disco 93%
- **O que é:** o disco do servidor está 93% cheio (sobram 611 MB). Quase tudo é um único log de depuração de 5.5 GB, que cresce a cada 10 minutos e nunca é limpo.
- **Dinheiro e clientes:** quando o disco encher, o repasse das 18:00 pode falhar e os lojistas deixam de ser pagos.
- **Página de status:** linha "Legacy server", amarelo ("Disk 93% full").
- **O que fazer:** ops/RUNBOOK.md, Ficha 1 - Disco ([amostra](runbook-ficha-1-disco.md)) (só depois de guardar a prova da Ficha 2, que está nesse mesmo log).
- **Quem aprova:** Priya Raman.

## 4. Backups
- **O que é:** o último backup real é de 30/10/2026. O script de backup procura uma pasta que não existe, envia para um lugar que não existe e esconde o erro. O local de backup correto da conta está vazio.
- **Dinheiro e clientes:** se o servidor morrer hoje, a NovaPay perde todo o histórico de repasses desde 30/10 e não consegue provar quanto pagou a cada lojista.
- **Página de status:** linha "Data", vermelho ("Last payouts backup 43 days ago").
- **O que fazer:** ops/RUNBOOK.md, Ficha 4 - Backups (corrigir o script e provar com um teste de restauração).
- **Quem aprova:** Priya Raman.

## 5. Sem alarme na API
- **O que é:** a API de checkout está saudável (731 chamadas em 7 dias, 0 erros), mas não tem nenhum alarme. Os logs dela também são guardados para sempre, sem prazo definido.
- **Dinheiro e clientes:** se o checkout quebrar, os clientes não conseguem pagar e a NovaPay só descobre quando um lojista reclamar.
- **Página de status:** linha "Checkout", amarelo ("Checkout works, but nobody is told if it breaks").
- **O que fazer:** ops/RUNBOOK.md, Ficha 5 - Alarme da API (alarme ligado a quem está de plantão e prazo de guarda dos logs).
- **Quem aprova:** Priya Raman. O prazo de guarda dos logs fica com Sam Okafor e Rachel Kim.

**Próximo passo:** pedir o OK para começar hoje pela Ficha 2 (guardar a prova dos duplicados e desativar a tarefa repetida), antes das 18:00.

Detalhes e evidências: `ops/INVENTORY.md`, no repositório privado (veja os prints 07 a 12 na [página do Módulo 1](../../modulo-1-avaliacao.md)).
