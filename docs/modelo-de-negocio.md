# Modelo de negócio (Sprint 3)

Revisão dos números do PRD da Sprint 1 com preços reais pesquisados em novembro de 2026.
O PRD estimava ponto de equilíbrio com 7 clientes porque considerava os planos gratuitos
de hospedagem. Para cobrar de clientes, a operação precisa de planos pagos, empresa aberta
e contador, então o número foi refeito.

## Preço

| | |
|---|---|
| Plano | Único, **R$ 39,90/mês** |
| Teste grátis | 14 dias |
| Inclui | Clientes, orçamentos, agenda e histórico ilimitados |

**Por que R$ 39,90, e não R$ 29,90 como no PRD:** com R$ 29,90, o StudioControl empataria
com os concorrentes mais baratos e precisaria de 21 clientes para se pagar. Com R$ 39,90,
ele continua abaixo da maioria dos concorrentes e o ponto de equilíbrio cai para 16 clientes.

## Custos fixos mensais

| Item | Por quê | Valor |
|---|---|---|
| Vercel Pro | O plano Hobby (grátis) é para uso pessoal, não comercial | US$ 20 |
| Supabase Pro | O plano Free pausa após 1 semana sem uso e não tem backup diário | US$ 25 |
| Subtotal em reais | Dólar a R$ 5,515 (27/11/2026) + IOF de 3,5% no cartão internacional | **R$ 257** |
| Contabilidade | Microempresa no Simples Nacional (SaaS não pode ser MEI) | R$ 225 |
| Domínio .com.br | R$ 40 por ano | R$ 3 |
| **Total** | | **R$ 485** |

Esse custo não muda até algumas centenas de clientes. O primeiro limite a chegar é o
armazenamento de imagens de referência (100 GB no Supabase Pro), suficiente para dezenas
de milhares de fotos.

## Por cliente

| | Valor |
|---|---|
| Mensalidade | R$ 39,90 |
| Imposto: Simples Nacional, Anexo V, sem folha de pagamento (15,5%) | − R$ 6,18 |
| Cobrança no cartão via Asaas (R$ 0,49 + 2,99%) | − R$ 1,68 |
| **Margem por cliente** | **R$ 32,03** |

## Ponto de equilíbrio

R$ 485 ÷ R$ 32,03 = 15,2, ou seja, **16 clientes pagantes**.
Isso equivale a 0,05% dos 33.627 estúdios de tatuagem com CNPJ ativo no Brasil.

## Projeção de 12 meses

Premissas: 3 novos clientes por mês nos meses 1 a 3, 5 por mês nos meses 4 a 6 e 8 por mês
a partir do mês 7, todos por abordagem direta no Instagram; 5% dos clientes cancelam a cada
mês; sem anúncios pagos e sem salário dos sócios.

| Mês | Clientes | MRR | Resultado do mês |
|---|---|---|---|
| 1 | 3 | R$ 120 | − R$ 389 |
| 2 | 6 | R$ 233 | − R$ 298 |
| 3 | 9 | R$ 341 | − R$ 211 |
| 4 | 13 | R$ 524 | − R$ 65 |
| 5 | 18 | R$ 697 | + R$ 75 |
| 6 | 22 | R$ 862 | + R$ 207 |
| 7 | 29 | R$ 1.138 | + R$ 428 |
| 8 | 35 | R$ 1.400 | + R$ 639 |
| 9 | 41 | R$ 1.649 | + R$ 839 |
| 10 | 47 | R$ 1.886 | + R$ 1.029 |
| 11 | 53 | R$ 2.111 | + R$ 1.210 |
| 12 | 58 | R$ 2.325 | + R$ 1.381 |

A operação se paga a partir do **mês 5**. No mês 12, o MRR é de **R$ 2.325**.

**Valor de cada cliente ao longo do tempo (LTV):** com 5% de cancelamento ao mês, um
cliente fica em média 20 meses: 20 × R$ 32,03 ≈ **R$ 640**.

## Concorrentes

| Sistema | Preço por mês | Observação |
|---|---|---|
| Artattoo | Grátis (com limite) a R$ 89,90 | |
| Sinal Ink | Grátis + 4,9% por sinal, ou R$ 59 | Foco em cobrança de sinal |
| InkAgenda | R$ 29,90 a R$ 99,90 | |
| Inkrise | R$ 29,99 | Até 4 tatuadores |
| TattFlow | R$ 49,90 | Preço promocional |
| Tattoo Studio | R$ 149,90 | |
| GestãoInk | R$ 199 a R$ 399 | Estúdios maiores |

A existência desses sistemas mostra que tatuadores já pagam por esse tipo de ferramenta.
O diferencial do StudioControl é a simplicidade: ele segue exatamente o caminho de um
atendimento (cliente, orçamento, sinal, sessão, histórico) e mostra em um toque o desenho
e o valor a cobrar, sem os menus de um sistema de gestão completo.

## Mercado

- **33.627** empresas ativas com CNAE 9609-2/06 (serviços de tatuagem e piercing) no Brasil
- **11.021** delas no estado de São Paulo
- Fora dessa conta, os tatuadores que trabalham sem CNPJ

## Pedido de investimento (simulação Shark Tank)

**R$ 20 mil por 10% da empresa** (avaliação de R$ 200 mil).

| Uso | Valor |
|---|---|
| Anúncios para atrair tatuadores | R$ 13,2 mil |
| 12 meses de custo fixo (12 × R$ 485) | R$ 5,8 mil |
| Abertura da empresa (taxas da Junta Comercial e alvará) | R$ 1 mil |

Se o custo para conquistar cada cliente por anúncio (CAC) ficar perto de R$ 150, os
R$ 13,2 mil trazem cerca de 88 clientes além dos conquistados por abordagem direta.
Com LTV de R$ 640, cada R$ 1 investido em anúncio volta cerca de R$ 4. O CAC é uma
estimativa e precisa ser medido nas primeiras campanhas.

## Fontes (consultadas em novembro de 2026)

- Vercel, plano Hobby e preço do Pro: https://vercel.com/docs/plans/hobby
- Supabase, planos e limites: https://supabase.com/pricing
- Dólar comercial em 27/11/2026: https://infomoney.com.br/mercados/dolar-hoje-abertura-fechamento-comercial-turismo-27112026
- Asaas, taxas de cobrança: https://www.asaas.com/precos-e-taxas
- CNAE para SaaS, MEI e anexos do Simples: https://contaja.com.br/blog/cnae-saas/
- Contabilizei, mensalidade e abertura: https://www.contabilizei.com.br/quanto-custa-contabilizei/
- Preço de domínio .com.br: https://hostgator.com.br/blog/quanto-custa-um-dominio/
- Empresas com CNAE 9609-2/06: https://cnpj.chat/cnae/9609206-servicos-de-tatuagem-e-colocacao-de-piercing
- Concorrentes: https://inkrise.app, https://www.inkagenda.app, https://www.tattflow.com.br,
  https://artattoo.pro, https://sinal.ink, https://tattoostudio.com.br, https://gestaoink.site
