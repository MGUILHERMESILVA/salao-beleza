# 💈 SalãoPro — Sistema de Gestão para Salão de Beleza

Sistema completo e robusto para gestão de salão de beleza, desenvolvido com **Node.js + React + TypeScript + MySQL**.

---

## 📋 Índice

- [Visão Geral](#visão-geral)
- [Tecnologias](#tecnologias)
- [Módulos do Sistema](#módulos-do-sistema)
- [Arquitetura](#arquitetura)
- [Modelagem do Banco de Dados](#modelagem-do-banco-de-dados)
- [Rotas da API](#rotas-da-api)
- [Estrutura de Pastas](#estrutura-de-pastas)
- [Instalação e Configuração](#instalação-e-configuração)
- [Variáveis de Ambiente](#variáveis-de-ambiente)
- [Contribuição](#contribuição)

---

## Visão Geral

O **SalãoPro** é uma plataforma completa para gerenciamento de salões de beleza, cobrindo todas as operações do negócio:

- Cadastro e gestão de clientes, profissionais, serviços e produtos
- Agendamento online com controle de disponibilidade por profissional
- Ponto de venda (PDV) com vendas de serviços, combos e produtos
- Registro de execução de serviços por profissional
- Gestão financeira: contas a pagar/receber, caixa e conciliação
- Controle de comissões por profissional
- Relatórios e dashboard gerencial

---

## Tecnologias

### Backend
| Tecnologia | Versão | Uso |
|---|---|---|
| Node.js | 20.x | Runtime |
| TypeScript | 5.x | Tipagem estática |
| Express | 4.x | Framework HTTP |
| Prisma ORM | 5.x | ORM + Migrations |
| MySQL | 8.x | Banco de dados |
| JWT | — | Autenticação |
| Bcrypt | — | Hash de senhas |
| Zod | — | Validação de dados |
| Day.js | — | Manipulação de datas |

### Frontend
| Tecnologia | Versão | Uso |
|---|---|---|
| React | 18.x | UI Framework |
| TypeScript | 5.x | Tipagem estática |
| Vite | 5.x | Build tool |
| React Router | 6.x | Roteamento |
| Zustand | — | Gerenciamento de estado |
| React Query | — | Cache e sync de dados |
| Axios | — | HTTP Client |
| Tailwind CSS | 3.x | Estilização |
| shadcn/ui | — | Componentes de UI |
| React Hook Form | — | Formulários |
| Recharts | — | Gráficos |
| FullCalendar | — | Agenda |

---

## Módulos do Sistema

### 1. Autenticação e Usuários
- Login com JWT (Access Token + Refresh Token)
- Controle de perfis: `ADMIN`, `GERENTE`, `PROFISSIONAL`, `CAIXA`
- Permissões por módulo
- Recuperação de senha por e-mail

### 2. Cadastro de Clientes
- Ficha completa: nome, CPF, telefone, e-mail, endereço, foto
- Histórico de atendimentos
- Controle de créditos e débitos do cliente
- Preferências e observações
- Busca rápida por nome, CPF ou telefone

### 3. Cadastro de Profissionais
- Dados pessoais e contratuais
- Especialidades e serviços que executa
- Horários de trabalho (escala semanal)
- Percentual ou valor fixo de comissão por serviço/produto
- Folgas e férias
- Metas mensais

### 4. Serviços
- Cadastro com nome, descrição, categoria, preço e duração estimada
- Ativo/inativo
- Associação a profissionais habilitados
- Preço variável por profissional (opcional)
- Controle de materiais/insumos consumidos

### 5. Combos de Serviços
- Agrupamento de serviços com desconto
- Preço do combo (pode ser menor que a soma)
- Validade do combo
- Restrição por dias/horários

### 6. Produtos
- Cadastro: nome, código de barras, categoria, marca, fornecedor
- Preço de custo e preço de venda
- Estoque mínimo com alerta
- Movimentação de estoque (entrada, saída, ajuste)
- Relatório de estoque crítico

### 7. Agenda
- Visualização por dia, semana e mês
- Agendamento por cliente, serviço e profissional
- Verificação automática de conflito de horários
- Status: `AGENDADO`, `CONFIRMADO`, `EM_ATENDIMENTO`, `CONCLUIDO`, `CANCELADO`, `NAO_COMPARECEU`
- Envio de lembrete por WhatsApp/SMS (integração configurável)
- Bloqueio de horário (folga, almoço, reunião)
- Reagendamento e histórico

### 8. Vendas / PDV
- Venda de serviços, combos e produtos em uma única comanda
- Desconto por item ou no total
- Múltiplas formas de pagamento na mesma venda:
  - Dinheiro, cartão de débito, cartão de crédito (parcelado), PIX, voucher
- Comanda aberta (atendimento em andamento)
- Impressão de cupom / nota
- Cancelamento de venda com estorno
- Troco automático

### 9. Execução de Serviços por Profissional
- Registro de qual profissional executou cada serviço da venda
- Início e fim do atendimento (cronômetro)
- Associação automática com o agendamento
- Base para cálculo de comissão

### 10. Comissões
- Cálculo automático por venda finalizada
- Regras flexíveis:
  - Percentual sobre serviço
  - Percentual sobre produto
  - Valor fixo por serviço executado
  - Metas com bonificação extra
- Extrato de comissão por período e profissional
- Status: `PENDENTE`, `APROVADO`, `PAGO`
- Pagamento registrado com data e forma de pagamento

### 11. Contas a Pagar
- Lançamento de despesas: fornecedores, aluguel, salários, etc.
- Categorias de despesa configuráveis
- Vencimento e pagamento com data e valor
- Parcelas
- Status: `PENDENTE`, `PAGO`, `VENCIDO`, `CANCELADO`
- Alertas de vencimento próximo

### 12. Contas a Receber
- Vendas a prazo / crediário
- Controle de parcelas recebidas
- Geração automática a partir de vendas no crédito
- Status: `PENDENTE`, `RECEBIDO`, `VENCIDO`, `CANCELADO`

### 13. Caixa
- Abertura e fechamento de caixa por turno
- Saldo inicial informado na abertura
- Lançamentos manuais: sangria e suprimento
- Resumo por forma de pagamento
- Diferença apurada no fechamento
- Histórico de caixas anteriores

### 14. Controle de Recebimentos
- Conciliação de pagamentos com cartão (TEF)
- Registro de taxa de cartão por bandeira
- Previsão de recebimento (D+1, D+30)
- Extrato de recebimentos por período

### 15. Relatórios e Dashboard
- Dashboard com indicadores:
  - Faturamento do dia / mês
  - Ticket médio
  - Serviços mais realizados
  - Profissional com maior faturamento
  - Produtos mais vendidos
  - Taxa de ocupação da agenda
- Relatórios exportáveis (PDF / Excel):
  - Faturamento por período
  - Comissões por profissional
  - Estoque
  - Fluxo de caixa
  - Aniversariantes do mês (ação de marketing)

---

## Arquitetura

```
┌─────────────────────────────────────────────────────────┐
│                     FRONTEND (React)                     │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────┐  │
│  │  Agenda  │  │   PDV    │  │Financeiro│  │Relatór.│  │
│  └──────────┘  └──────────┘  └──────────┘  └────────┘  │
└──────────────────────┬──────────────────────────────────┘
                       │ REST API (JSON)
┌──────────────────────▼──────────────────────────────────┐
│                   BACKEND (Node.js)                      │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────┐  │
│  │  Routes  │→ │  Ctrl    │→ │ Services │→ │ Prisma │  │
│  └──────────┘  └──────────┘  └──────────┘  └────────┘  │
│  ┌──────────────────────────────────────────────────┐   │
│  │           Middleware (Auth, Validate, Log)        │   │
│  └──────────────────────────────────────────────────┘   │
└──────────────────────┬──────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────┐
│                     MySQL 8.x                            │
└─────────────────────────────────────────────────────────┘
```

---

## Modelagem do Banco de Dados

### Entidades Principais

```
usuarios          → id, nome, email, senha, perfil, ativo
clientes          → id, nome, cpf, telefone, email, endereco, foto, obs
profissionais     → id, usuario_id, especialidade, comissao_padrao, ativo
prof_horarios     → id, profissional_id, dia_semana, hora_inicio, hora_fim
servicos          → id, nome, descricao, categoria_id, preco, duracao_min, ativo
combos            → id, nome, descricao, preco, validade_ate, ativo
combo_servicos    → id, combo_id, servico_id
prof_servicos     → id, profissional_id, servico_id, preco_personalizado
produtos          → id, nome, codigo_barras, categoria_id, marca, fornecedor_id,
                    preco_custo, preco_venda, estoque, estoque_minimo, ativo
agendamentos      → id, cliente_id, profissional_id, data_hora, duracao_min,
                    status, obs, criado_por
agenda_servicos   → id, agendamento_id, servico_id
vendas            → id, cliente_id, profissional_id, data_hora, subtotal,
                    desconto, total, status, caixa_id
venda_itens       → id, venda_id, tipo(SERVICO|COMBO|PRODUTO), ref_id,
                    quantidade, preco_unitario, desconto, total
venda_pagamentos  → id, venda_id, forma_pagamento, valor, parcelas, nsu
execucoes         → id, venda_item_id, profissional_id, inicio, fim
comissoes         → id, profissional_id, venda_id, valor, percentual,
                    status, data_pagamento
caixa_sessoes     → id, operador_id, abertura, fechamento, saldo_inicial,
                    saldo_final, diferenca, status
caixa_movimentos  → id, sessao_id, tipo(ENTRADA|SAIDA|SANGRIA|SUPRIMENTO),
                    descricao, valor, referencia_id
contas_pagar      → id, descricao, categoria_id, fornecedor_id, valor,
                    vencimento, pagamento, status, parcela_atual, total_parcelas
contas_receber    → id, cliente_id, venda_id, descricao, valor,
                    vencimento, recebimento, status
estoque_mov       → id, produto_id, tipo, quantidade, custo_unitario,
                    referencia_id, obs, criado_por
categorias        → id, nome, tipo(SERVICO|PRODUTO|DESPESA), ativo
fornecedores      → id, nome, cnpj, telefone, email, contato, obs
```

---

## Rotas da API

### Autenticação
```
POST   /api/auth/login
POST   /api/auth/refresh
POST   /api/auth/logout
POST   /api/auth/forgot-password
POST   /api/auth/reset-password
```

### Usuários
```
GET    /api/usuarios
POST   /api/usuarios
GET    /api/usuarios/:id
PUT    /api/usuarios/:id
DELETE /api/usuarios/:id
```

### Clientes
```
GET    /api/clientes
POST   /api/clientes
GET    /api/clientes/:id
PUT    /api/clientes/:id
DELETE /api/clientes/:id
GET    /api/clientes/:id/historico
GET    /api/clientes/aniversariantes
```

### Profissionais
```
GET    /api/profissionais
POST   /api/profissionais
GET    /api/profissionais/:id
PUT    /api/profissionais/:id
GET    /api/profissionais/:id/agenda
GET    /api/profissionais/:id/comissoes
GET    /api/profissionais/:id/disponibilidade
```

### Serviços
```
GET    /api/servicos
POST   /api/servicos
GET    /api/servicos/:id
PUT    /api/servicos/:id
DELETE /api/servicos/:id
```

### Combos
```
GET    /api/combos
POST   /api/combos
GET    /api/combos/:id
PUT    /api/combos/:id
DELETE /api/combos/:id
```

### Produtos
```
GET    /api/produtos
POST   /api/produtos
GET    /api/produtos/:id
PUT    /api/produtos/:id
DELETE /api/produtos/:id
GET    /api/produtos/estoque-critico
POST   /api/produtos/:id/movimentacao
GET    /api/produtos/:id/movimentacoes
```

### Agenda
```
GET    /api/agenda
POST   /api/agenda
GET    /api/agenda/:id
PUT    /api/agenda/:id
DELETE /api/agenda/:id
PATCH  /api/agenda/:id/status
GET    /api/agenda/disponibilidade
```

### Vendas / PDV
```
GET    /api/vendas
POST   /api/vendas
GET    /api/vendas/:id
PUT    /api/vendas/:id
PATCH  /api/vendas/:id/fechar
PATCH  /api/vendas/:id/cancelar
POST   /api/vendas/:id/pagamento
GET    /api/vendas/:id/recibo
```

### Execuções
```
POST   /api/execucoes
PUT    /api/execucoes/:id
PATCH  /api/execucoes/:id/finalizar
```

### Comissões
```
GET    /api/comissoes
GET    /api/comissoes/:id
PATCH  /api/comissoes/:id/aprovar
POST   /api/comissoes/pagar
GET    /api/comissoes/resumo
```

### Caixa
```
GET    /api/caixa/sessao-ativa
POST   /api/caixa/abrir
PATCH  /api/caixa/fechar
POST   /api/caixa/sangria
POST   /api/caixa/suprimento
GET    /api/caixa/historico
GET    /api/caixa/sessao/:id
```

### Contas a Pagar
```
GET    /api/contas-pagar
POST   /api/contas-pagar
GET    /api/contas-pagar/:id
PUT    /api/contas-pagar/:id
PATCH  /api/contas-pagar/:id/pagar
DELETE /api/contas-pagar/:id
```

### Contas a Receber
```
GET    /api/contas-receber
POST   /api/contas-receber
GET    /api/contas-receber/:id
PATCH  /api/contas-receber/:id/receber
DELETE /api/contas-receber/:id
```

### Relatórios / Dashboard
```
GET    /api/dashboard
GET    /api/relatorios/faturamento
GET    /api/relatorios/comissoes
GET    /api/relatorios/estoque
GET    /api/relatorios/fluxo-caixa
GET    /api/relatorios/agenda
```

---

## Estrutura de Pastas

```
salao-beleza/
├── backend/
│   ├── src/
│   │   ├── config/
│   │   │   ├── database.ts       # Conexão Prisma
│   │   │   ├── auth.ts           # Config JWT
│   │   │   └── app.ts            # Setup Express
│   │   ├── controllers/
│   │   │   ├── authController.ts
│   │   │   ├── clienteController.ts
│   │   │   ├── profissionalController.ts
│   │   │   ├── servicoController.ts
│   │   │   ├── comboController.ts
│   │   │   ├── produtoController.ts
│   │   │   ├── agendaController.ts
│   │   │   ├── vendaController.ts
│   │   │   ├── execucaoController.ts
│   │   │   ├── comissaoController.ts
│   │   │   ├── caixaController.ts
│   │   │   ├── contasPagarController.ts
│   │   │   ├── contasReceberController.ts
│   │   │   └── relatorioController.ts
│   │   ├── middleware/
│   │   │   ├── auth.ts           # Verificação JWT
│   │   │   ├── permission.ts     # Controle de perfis
│   │   │   ├── validate.ts       # Validação Zod
│   │   │   └── errorHandler.ts   # Tratamento de erros
│   │   ├── models/               # Types e interfaces
│   │   ├── routes/
│   │   │   ├── index.ts          # Agregador de rotas
│   │   │   ├── auth.ts
│   │   │   ├── clientes.ts
│   │   │   ├── profissionais.ts
│   │   │   ├── servicos.ts
│   │   │   ├── combos.ts
│   │   │   ├── produtos.ts
│   │   │   ├── agenda.ts
│   │   │   ├── vendas.ts
│   │   │   ├── execucoes.ts
│   │   │   ├── comissoes.ts
│   │   │   ├── caixa.ts
│   │   │   ├── contasPagar.ts
│   │   │   ├── contasReceber.ts
│   │   │   └── relatorios.ts
│   │   ├── services/
│   │   │   ├── agendaService.ts  # Lógica de conflitos
│   │   │   ├── vendaService.ts   # Lógica de PDV
│   │   │   ├── comissaoService.ts
│   │   │   ├── caixaService.ts
│   │   │   └── estoqueService.ts
│   │   ├── utils/
│   │   │   ├── jwt.ts
│   │   │   ├── bcrypt.ts
│   │   │   ├── pagination.ts
│   │   │   └── formatters.ts
│   │   └── server.ts             # Entry point
│   ├── prisma/
│   │   ├── schema.prisma         # Schema do banco
│   │   └── seed.ts               # Dados iniciais
│   ├── package.json
│   ├── tsconfig.json
│   └── .env.example
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── ui/               # Componentes base (shadcn)
│   │   │   ├── layout/           # Sidebar, Header, Footer
│   │   │   ├── agenda/           # Componentes de agenda
│   │   │   ├── pdv/              # Componentes do PDV
│   │   │   ├── financeiro/       # Componentes financeiros
│   │   │   └── shared/           # Componentes reutilizáveis
│   │   ├── pages/
│   │   │   ├── Dashboard.tsx
│   │   │   ├── Agenda.tsx
│   │   │   ├── PDV.tsx
│   │   │   ├── Clientes.tsx
│   │   │   ├── Profissionais.tsx
│   │   │   ├── Servicos.tsx
│   │   │   ├── Combos.tsx
│   │   │   ├── Produtos.tsx
│   │   │   ├── Comissoes.tsx
│   │   │   ├── Caixa.tsx
│   │   │   ├── ContasPagar.tsx
│   │   │   ├── ContasReceber.tsx
│   │   │   ├── Relatorios.tsx
│   │   │   └── Configuracoes.tsx
│   │   ├── hooks/
│   │   │   ├── useAuth.ts
│   │   │   ├── useAgenda.ts
│   │   │   └── useCaixa.ts
│   │   ├── services/
│   │   │   ├── api.ts            # Instância Axios
│   │   │   └── *.service.ts      # Um por módulo
│   │   ├── store/
│   │   │   ├── authStore.ts      # Zustand
│   │   │   └── caixaStore.ts
│   │   ├── types/
│   │   │   └── index.ts          # Tipos globais
│   │   ├── utils/
│   │   ├── App.tsx
│   │   ├── main.tsx
│   │   └── router.tsx
│   ├── index.html
│   ├── package.json
│   ├── vite.config.ts
│   ├── tailwind.config.ts
│   └── tsconfig.json
│
├── docs/
│   ├── er-diagram.md             # Diagrama entidade-relacionamento
│   ├── api-examples.md           # Exemplos de chamadas à API
│   └── deploy.md                 # Guia de deploy
│
├── docker-compose.yml            # MySQL + Backend + Frontend
├── .gitignore
└── README.md
```

---

## Instalação e Configuração

### Pré-requisitos
- Node.js 20+
- MySQL 8+
- npm ou pnpm

### 1. Clone o repositório
```bash
git clone https://github.com/MGUILHERMESILVA/salao-beleza.git
cd salao-beleza
```

### 2. Configure o Backend
```bash
cd backend
cp .env.example .env
# Edite .env com suas configurações
npm install
npx prisma migrate dev
npx prisma db seed
npm run dev
```

### 3. Configure o Frontend
```bash
cd frontend
cp .env.example .env
npm install
npm run dev
```

### 4. Com Docker (opcional)
```bash
docker-compose up -d
```

O backend estará disponível em `http://localhost:3333` e o frontend em `http://localhost:5173`.

---

## Variáveis de Ambiente

### Backend (`.env`)
```env
# Banco de dados
DATABASE_URL="mysql://root:senha@localhost:3306/salao_beleza"

# JWT
JWT_SECRET="sua-chave-secreta-aqui"
JWT_EXPIRES_IN="8h"
JWT_REFRESH_SECRET="sua-chave-refresh-aqui"
JWT_REFRESH_EXPIRES_IN="7d"

# Servidor
PORT=3333
NODE_ENV=development

# Correio (recuperação de senha)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=seu@email.com
SMTP_PASS=sua-senha-app
```

### Frontend (`.env`)
```env
VITE_API_URL=http://localhost:3333/api
```

---

## Perfis de Acesso

| Módulo | ADMIN | GERENTE | PROFISSIONAL | CAIXA |
|---|:---:|:---:|:---:|:---:|
| Dashboard | ✅ | ✅ | ✅ | ✅ |
| Agenda | ✅ | ✅ | ✅ (própria) | ✅ |
| PDV / Vendas | ✅ | ✅ | — | ✅ |
| Clientes | ✅ | ✅ | leitura | leitura |
| Profissionais | ✅ | ✅ | próprio | — |
| Serviços/Combos | ✅ | ✅ | leitura | leitura |
| Produtos/Estoque | ✅ | ✅ | — | leitura |
| Comissões | ✅ | ✅ | própria | — |
| Caixa | ✅ | ✅ | — | ✅ |
| Contas Pagar/Receber | ✅ | ✅ | — | — |
| Relatórios | ✅ | ✅ | — | — |
| Configurações | ✅ | — | — | — |

---

## Roadmap

- [x] Documentação e modelagem completa
- [ ] Setup inicial do projeto (backend + frontend)
- [ ] Schema Prisma e migrations
- [ ] Autenticação JWT
- [ ] CRUD de cadastros base
- [ ] Módulo de Agenda
- [ ] PDV (Ponto de Venda)
- [ ] Módulo Financeiro
- [ ] Cálculo de Comissões
- [ ] Dashboard e Relatórios
- [ ] Testes automatizados
- [ ] Docker e deploy

---

## Contribuição

1. Fork o projeto
2. Crie uma branch: `git checkout -b feature/nome-da-feature`
3. Commit suas alterações: `git commit -m 'feat: adiciona nova feature'`
4. Push para a branch: `git push origin feature/nome-da-feature`
5. Abra um Pull Request

---

## Licença

MIT License — veja o arquivo [LICENSE](LICENSE) para detalhes.

---

*Desenvolvido por [MGUILHERMESILVA](https://github.com/MGUILHERMESILVA)*
