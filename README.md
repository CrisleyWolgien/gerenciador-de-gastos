# **CyberCaixa — Gerenciador de Gastos**

Aplicação **full-stack** para gerenciamento de finanças pessoais com UI moderna e temática *cyberpunk*.  
Permite controlar despesas, definir orçamentos e visualizar hábitos de consumo de forma prática.

---

## Arquitetura

```mermaid
flowchart LR
    UI["React / Vite"] --> API["FastAPI"]
    API --> ORM["SQLModel"]
    ORM --> DB[("PostgreSQL")]
```

O backend organiza rotas, modelos, schemas e utilitários. O frontend fornece a interface de consulta e gerenciamento financeiro.

## 🚀 Funcionalidades

### ✅ Autenticação
- Registro e login com **JWT**

### 📊 Dashboard (SYSTEM_OVERVIEW)
- Gasto Total, Orçamento Total e Principal Categoria
- **Gráfico de Barras:** fluxo diário de gastos  
- **Gráfico de Pizza:** gastos por categoria  
- Cards de progresso por orçamento

### 💸 Gestão de Transações (TRANSACTIONS)
- **CRUD completo** para despesas
- Formulário de nova transação com nome, descrição, valor, data e categoria

### 🔎 Filtros Avançados
- Busca por nome/descrição/categoria
- Seletor de intervalo de datas (DateRangePicker)

### 🧩 Gestão de Orçamento (BUDGET_GRID)
- Criar, listar e excluir categorias personalizadas

### 🎨 Interface Temática
- Tema **cyberpunk** com fontes customizadas
- Fundo animado **Plexus** + efeitos *glitch*

---

## 🛠️ Tecnologias

### 🔹 Backend
- **Python 3** + **FastAPI**
- **SQLModel** (ORM)
- **PostgreSQL** (via Neon.tech)
- **JWT** para autenticação
- **Uvicorn** para servidor

### 🔹 Frontend
- **React 19**
- **Vite**
- **TailwindCSS**
- **React Router**
- **Recharts** (gráficos)
- **date-fns** (datas)

---

## ⚙️ Instalação

### 1️⃣ Backend
```bash
cd backend

# Criar venv
python3 -m venv venv
source venv/bin/activate  # Linux/macOS
# .\venv\Scripts\activate  # Windows

# Instalar dependências
pip install -r requirements.txt
```

Copie `backend/.env.example` para `backend/.env` e configure um banco de desenvolvimento e um segredo aleatório exclusivos. Nunca use credenciais de produção em exemplos, testes ou commits.

Criar tabelas:
```bash
python create_tables.py
```

Rodar servidor:
```bash
uvicorn main:app --reload
```

➡ Backend: http://127.0.0.1:8000

---

### 2️⃣ Frontend
```bash
cd frontend
npm install
npm run dev
```

➡ Frontend: http://localhost:5173

---

## 🔗 API — Endpoints Principais

| Método | Rota | Descrição |
|--------|------|-----------|
| POST | /users | Criar usuário |
| POST | /login | Login e retorno do token |
| GET | /dashboard/overview | Dados agregados do dashboard |
| GET | /expenses | Listar despesas com filtros |
| POST | /expenses | Criar despesa |
| PUT | /expense/{id} | Atualizar despesa |
| POST | /expense/{id}/delete | Remover despesa |
| GET | /budgets | Listar orçamentos |
| POST | /budget | Criar categoria |
| PUT | /budget/{id} | Atualizar categoria |
| POST | /budget/{id}/delete | Excluir categoria |
| GET | /budget/categories | Listagem simples de categorias |

---

## Próximas melhorias

- [ ] Migrações de banco versionadas.
- [ ] Testes automatizados de regras de negócio e API.
- [ ] Docker Compose para ambiente local reproduzível.
- [ ] Pipeline de integração contínua.

O projeto está em evolução; os itens acima ainda não são apresentados como funcionalidades concluídas.
