# StudioControl

> **Controle seu estúdio. Foque na sua arte.**
> Ajuda tatuadores autônomos e pequenos estúdios a organizar clientes, orçamentos, sinais e sessões
> sem depender de conversas espalhadas no WhatsApp, cadernos e planilhas.

**Equipe:** João Pedro Nascimento Alves (RA 214751) e Vinicius Leandro Dos Santos (RA 217315)

**Produção:** https://studiocontrol.vercel.app

## O que o app faz

O fluxo segue o caminho real de um atendimento: **Cliente → Orçamento → Sinal → Sessão → Histórico**.

**Núcleo (MVP, Sprint 2)**
- Cadastro, login e perfil do tatuador
- Clientes com telefone (link direto para o WhatsApp), Instagram e observações
- Atendimentos com descrição da arte, imagem de referência (upload ou link), valor total e sinal
- Valor restante calculado automaticamente
- Histórico de atendimentos por cliente

**Melhorias (Sprint 3)**
- **Pagamentos:** sinal e restante confirmados separadamente, com data e forma (Pix, Dinheiro, Débito, Crédito)
- **Duração e horário ocupado:** sessões de 3 horas, 6 horas ou dia inteiro; o app não deixa marcar
  dois clientes no mesmo horário e sugere o próximo horário livre
- **Pendências:** sessões que passaram da data sem atualização e pagamentos a receber aparecem em
  "Precisa da sua atenção", com contador no ícone da Agenda
- **Sem data marcada:** orçamentos aprovados que ainda não viraram sessão
- **Reagendar:** nova data com a mesma checagem de horário, contando quantas vezes cada cliente remarcou
- **Calendário:** a Agenda alterna entre lista e calendário do mês
- **Fuso horário:** todas as datas no horário de São Paulo

## Stack
- Next.js 16 (React 19 + TypeScript) e Tailwind CSS 4
- Supabase: PostgreSQL com RLS (cada tatuador só acessa os próprios dados), Auth e Storage
- Vercel: hospedagem, com deploy automático a cada merge na `main`

## Estrutura

```
src/
  app/
    painel/          Agenda (lista, calendário, pendências)
    atendimentos/    Novo atendimento e detalhe (pagamento, status, reagendar)
    clientes/        Lista, cadastro, edição e histórico
    perfil/          Dados do tatuador e saída
    login/ cadastro/ Autenticação
  components/        Navegação inferior, cabeçalhos e componentes de interface
  lib/
    agenda.ts        Duração, conflito de horário e próximo horário livre
    formato.ts       Moeda, datas no fuso de São Paulo, status e formas de pagamento
    supabase/        Clientes do Supabase (navegador e servidor)
  middleware.ts      Protege as páginas para usuários logados
supabase/            Scripts SQL do banco, em ordem de execução
docs/                Decisões, plano de melhorias, modelo de negócio e pitch
```

## Banco de dados

Rode os scripts no SQL Editor do Supabase, nesta ordem:

1. `supabase/schema.sql`: tabelas `clientes` e `atendimentos`, com RLS
2. `supabase/storage.sql`: bucket `referencias` e suas políticas
3. `supabase/etapa1-pagamentos.sql`: confirmação e forma de pagamento
4. `supabase/etapa2-duracao.sql`: duração da sessão
5. `supabase/etapa4-remarcacoes.sql`: contagem de remarcações

## Rodando localmente
1. Node.js 20+
2. `npm install`
3. Copie `.env.example` para `.env.local` e preencha a URL e a chave pública do Supabase
4. `npm run dev` e acesse http://localhost:3000

Antes de enviar mudanças, rode `npm run build`: ele encontra erros de tipo que o `npm run dev` não mostra.

## Documentação
- [Decisões de escopo do MVP](docs/decisoes-mvp.md)
- [Plano de melhorias da Sprint 3](docs/plano-melhorias.md)
- [Modelo de negócio e números](docs/modelo-de-negocio.md)
- [Roteiro do pitch e perguntas da banca](docs/pitch.md)
