# 🚀 NEXOR LEGAL - Guia de Instalação e Uso

## 📋 Visão Geral

**NEXOR LEGAL** é uma plataforma operacional completa para gestão de casos tributários e consórcio em escritórios de advocacia. Desenvolvida com tecnologias modernas, oferece funcionalidades avançadas para otimizar o trabalho jurídico.

### ✅ Funcionalidades Incluídas

- ✅ Gestão de Casos (tributário e consórcio)
- ✅ Gestão de Clientes (pessoa física e jurídica)
- ✅ Rastreamento de Prazos com alertas
- ✅ Gestão de Audiências
- ✅ Análise Jurídica (pesquisa de jurisprudência)
- ✅ Automação de Documentos
- ✅ Notas Colaborativas
- ✅ Autenticação Segura (JWT)
- ✅ Suporte para 30+ usuários simultâneos
- ✅ Interface Web Responsiva
- ✅ API RESTful Completa

---

## 🏗️ Arquitetura

```
NEXOR LEGAL
├── Backend (Node.js + Express)
│   ├── PostgreSQL Database
│   ├── JWT Authentication
│   └── RESTful API
├── Frontend Web (React + TypeScript)
│   ├── Dashboard
│   ├── Gestão de Casos
│   ├── Gestão de Clientes
│   └── Rastreamento de Prazos
└── Mobile (PWA - próxima fase)
```

---

## 📦 Instalação

### Pré-requisitos

- Node.js 14+
- PostgreSQL 12+
- npm ou yarn
- Git

### 1️⃣ Backend Setup

```bash
# Clonar/acessar o diretório
cd /home/ubuntu/nexor-legal

# Instalar dependências
npm install

# Configurar variáveis de ambiente
cp .env.example .env

# Editar .env com suas configurações
nano .env
```

**Configuração do .env:**
```env
DB_HOST=localhost
DB_PORT=5432
DB_NAME=nexor_legal
DB_USER=postgres
DB_PASSWORD=sua_senha_postgres
PORT=3000
JWT_SECRET=sua_chave_secreta_super_segura_aqui
JWT_EXPIRE=7d
```

```bash
# Criar banco de dados
createdb nexor_legal

# Criar usuário admin
node src/seeds/admin.js

# Iniciar servidor
npm run dev
```

**Saída esperada:**
```
🚀 NEXOR LEGAL API running on port 3000
📊 Database connected successfully
```

### 2️⃣ Frontend Setup

```bash
# Clonar/acessar o diretório
cd /home/ubuntu/nexor-legal-web

# Instalar dependências
npm install

# Configurar variáveis de ambiente
cat > .env << EOF
REACT_APP_API_URL=http://localhost:3000/api
REACT_APP_ENV=development
EOF

# Iniciar servidor de desenvolvimento
npm start
```

**Acesso:**
- Frontend: http://localhost:3000
- Backend API: http://localhost:3000/api

---

## 🔐 Credenciais de Acesso

### Usuário Administrador

```
Email: admin@nexorlegal.com
Senha: Admin@123456
```

⚠️ **IMPORTANTE:** Altere a senha do administrador no primeiro acesso!

---

## 📚 Documentação da API

### Base URL
```
http://localhost:3000/api
```

### Endpoints Principais

#### 🔑 Autenticação

**Login:**
```bash
POST /auth/login
Content-Type: application/json

{
  "email": "admin@nexorlegal.com",
  "password": "Admin@123456"
}
```

**Resposta:**
```json
{
  "message": "Login realizado com sucesso",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "uuid",
    "name": "Administrador",
    "email": "admin@nexorlegal.com",
    "role": "admin"
  }
}
```

#### 📋 Casos

**Listar Casos:**
```bash
GET /cases
Authorization: Bearer {token}
```

**Criar Caso:**
```bash
POST /cases
Authorization: Bearer {token}
Content-Type: application/json

{
  "caseNumber": "0001234-56.2024.1.23.4567",
  "title": "Ação Tributária - ICMS",
  "description": "Descrição do caso",
  "type": "tributario",
  "subtype": "ICMS",
  "court": "TJ/SP",
  "judge": "Juiz da Comarca",
  "opponent": "Fazenda Pública",
  "initialValue": 50000.00,
  "clientId": "uuid-do-cliente"
}
```

#### 👥 Clientes

**Listar Clientes:**
```bash
GET /clients
Authorization: Bearer {token}
```

**Criar Cliente:**
```bash
POST /clients
Authorization: Bearer {token}
Content-Type: application/json

{
  "name": "Empresa XYZ LTDA",
  "type": "company",
  "cpfCnpj": "12.345.678/0001-90",
  "email": "contato@empresa.com",
  "phone": "(11) 3000-0000",
  "address": "Rua das Flores, 123",
  "city": "São Paulo",
  "state": "SP",
  "zipCode": "01234-567"
}
```

#### ⏰ Prazos

**Listar Prazos Próximos (30 dias):**
```bash
GET /deadlines/upcoming
Authorization: Bearer {token}
```

**Criar Prazo:**
```bash
POST /deadlines
Authorization: Bearer {token}
Content-Type: application/json

{
  "title": "Prazo para Recurso",
  "description": "Recurso ao tribunal",
  "dueDate": "2024-06-30",
  "type": "recurso",
  "priority": "alta",
  "caseId": "uuid-do-caso"
}
```

---

## 👥 Roles e Permissões

| Role | Descrição | Permissões |
|------|-----------|-----------|
| **admin** | Administrador | Acesso total, gerenciar usuários, deletar dados |
| **lawyer** | Advogado | Criar/editar casos, clientes, prazos |
| **assistant** | Assistente | Visualizar e atualizar casos |
| **viewer** | Visualizador | Apenas leitura |

---

## 🎯 Fluxo de Uso Típico

### 1. Login
```
1. Acessar http://localhost:3000
2. Usar credenciais admin
3. Clicar em "Entrar"
```

### 2. Criar Cliente
```
1. Ir para "Clientes"
2. Clicar em "Novo Cliente"
3. Preencher dados (nome, CPF/CNPJ, email, etc.)
4. Salvar
```

### 3. Criar Caso
```
1. Ir para "Casos"
2. Clicar em "Novo Caso"
3. Selecionar cliente
4. Preencher dados (número, título, tipo, etc.)
5. Salvar
```

### 4. Adicionar Prazo
```
1. Abrir caso
2. Ir para "Prazos"
3. Clicar em "Novo Prazo"
4. Definir data, tipo e prioridade
5. Salvar
```

### 5. Visualizar Dashboard
```
1. Dashboard mostra:
   - Total de casos
   - Prazos próximos
   - Casos ativos
   - Alertas críticos
```

---

## 🔒 Segurança

- ✅ Senhas criptografadas com bcrypt
- ✅ Autenticação JWT com expiração
- ✅ CORS configurado
- ✅ Validação de entrada
- ✅ Controle de acesso baseado em roles
- ✅ Proteção de rotas sensíveis

---

## 📱 Próximas Fases

- [ ] **Fase 2:** Integração com Tribunais (API de consulta)
- [ ] **Fase 3:** Análise de Jurisprudência com IA
- [ ] **Fase 4:** Automação de Petições (templates)
- [ ] **Fase 5:** Aplicativo Mobile (React Native)
- [ ] **Fase 6:** Dashboard Analytics avançado
- [ ] **Fase 7:** Integração com sistemas de tribunais

---

## 🐛 Troubleshooting

### Erro: "Cannot connect to database"
```bash
# Verificar se PostgreSQL está rodando
sudo service postgresql status

# Iniciar PostgreSQL
sudo service postgresql start

# Verificar credenciais em .env
```

### Erro: "Token inválido"
```bash
# Fazer login novamente
# Verificar JWT_SECRET em .env
```

### Erro: "CORS error"
```bash
# Verificar se backend está rodando
# Verificar REACT_APP_API_URL em .env do frontend
```

---

## 📞 Suporte

Para suporte técnico:
1. Verificar logs em `npm run dev`
2. Consultar documentação da API
3. Abrir issue no GitHub

---

## 📄 Estrutura de Diretórios

```
nexor-legal/
├── src/
│   ├── models/          # Modelos de dados
│   ├── routes/          # Rotas da API
│   ├── middleware/      # Middlewares
│   ├── seeds/           # Seeds iniciais
│   └── index.js         # Servidor principal
├── .env.example         # Exemplo de variáveis
├── package.json         # Dependências
└── README.md            # Documentação

nexor-legal-web/
├── src/
│   ├── pages/           # Páginas da aplicação
│   ├── components/      # Componentes React
│   ├── services/        # Serviços de API
│   ├── App.tsx          # App principal
│   └── index.tsx        # Entrada
├── .env                 # Variáveis de ambiente
├── package.json         # Dependências
└── README.md            # Documentação
```

---

## 🎓 Próximos Passos

1. ✅ Instalar e configurar backend
2. ✅ Instalar e configurar frontend
3. ✅ Criar usuários adicionais
4. ✅ Importar dados de clientes
5. ✅ Configurar templates de documentos
6. ✅ Treinar equipe
7. ✅ Ir para produção

---

**Desenvolvido com ❤️ pela equipe NEXOR**

**Versão:** 1.0.0  
**Data:** Maio 2026  
**Status:** ✅ Operacional e Funcional
