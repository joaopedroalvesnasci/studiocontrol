# Plano de melhorias (Sprint 3)

**Status: concluído.** Todas as etapas estão em produção (PRs #11 a #16).

Cada etapa é desenvolvida em sua própria branch, com `npm run build` antes do push,
teste guiado, revisão em Pull Request e conferência em produção antes da próxima.

| Etapa | O que entra | Banco | PR |
|---|---|---|---|
| 0 | Datas e "Hoje" no fuso de São Paulo | — | #11 |
| 1 | Confirmação de sinal e restante, com data e forma de pagamento | 4 colunas | #12 |
| 2 | Duração da sessão e bloqueio de horário ocupado | 1 coluna | #13 |
| 3 | Pendências (sessões atrasadas e pagamentos a receber) e "Sem data marcada" | — | #14 |
| 4 | Reagendar, com contagem de remarcações e a mesma checagem de horário | 1 coluna | #15 |
| 5 | Alternância Lista / Calendário na Agenda | — | #16 |

## Decisões

**Fuso horário.** O servidor da Vercel roda em UTC. Toda formatação de data usa
`America/Sao_Paulo`, e comparações de dia usam `chaveDoDia()` e `ehHoje()`
(`src/lib/formato.ts`). Sem isso, horários apareciam 3 horas adiantados em produção
e o "Hoje" falhava entre 21h e meia-noite.

**Pagamentos.** Sinal e restante têm confirmação própria, com data e forma
(Pix, Dinheiro, Débito, Crédito). Débito e crédito ficam separados porque as taxas
da maquininha são diferentes. O restante é sempre pago de uma vez; não há parcelas.

**Atendimentos anteriores à Etapa 1.** São preenchidos automaticamente: sinal
cadastrado conta como recebido (data do cadastro), sessões concluídas contam como
quitadas (data da sessão), e a forma de pagamento fica "não informada".

**Pendências.** Uma sessão agendada vira pendente a partir do dia seguinte à data
marcada, já que uma sessão de tatuagem dura horas.

**Reagendamento.** Registra quantas vezes o atendimento foi remarcado, para
identificar clientes que costumam faltar. Só conta quando uma sessão que já tinha
data muda de data: dar a primeira data a um orçamento ou mudar só a duração não conta.
A sessão mostra "Remarcada N vezes" e a página do cliente mostra o total.

**Calendário.** A Agenda abre na lista; um botão no topo alterna para o calendário
do mês. O modo fica no endereço (`/painel?modo=calendario&mes=2026-11&dia=2026-11-30`),
então a página é montada no servidor e o botão Voltar do navegador funciona. Cada dia
com sessão ganha um ponto: verde para agendada, cinza para concluída e paga, laranja
para pendente (atrasada ou com pagamento a receber, a mesma regra de "Precisa da sua
atenção"). Canceladas não aparecem. Ao tocar num dia, as sessões dele aparecem abaixo
com os mesmos cartões da lista.

**Duração e horário ocupado.** Cada sessão tem duração de 3 horas (padrão),
6 horas ou dia inteiro. Um tatuador não atende duas pessoas ao mesmo tempo, então
o sistema não salva uma sessão que se choque com outra agendada: mostra qual sessão
ocupa o horário e sugere o próximo horário livre do mesmo dia. Sessões que apenas
encostam (uma termina quando a outra começa) não são conflito. Canceladas e
concluídas não ocupam horário. A lógica fica em `src/lib/agenda.ts`.

## Fora do escopo

A aba Financeiro (faturamento por período e por forma de pagamento) foi planejada
e retirada do escopo da Sprint 3. Fica para uma versão futura, junto com despesas,
materiais e cálculo de lucro.
