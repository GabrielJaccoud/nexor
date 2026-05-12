# 🎬 NEXOR LEGAL - Guia de Demonstração Ao Vivo

**Duração:** 10-15 minutos | **Público:** Investidores, Parceiros, Expositores | **Objetivo:** Impressionar com funcionalidades

---

## 📋 PRÉ-DEMO CHECKLIST

### Antes de Começar:

- [ ] Servidor rodando: `npm run dev` na pasta `/home/ubuntu/nexor-legal-webapp`
- [ ] Navegador aberto em: `http://localhost:3000`
- [ ] Internet estável (testar conexão)
- [ ] Resolução de tela: 1920x1080 ou maior
- [ ] Zoom do navegador: 100%
- [ ] Extensões desabilitadas (exceto essenciais)
- [ ] Notificações do sistema desabilitadas
- [ ] Modo apresentação pronto (se usar projetor)
- [ ] Backup: Ter screenshots prontos em caso de falha
- [ ] Tempo: Sincronizar relógio com apresentação

---

## 🎯 ROTEIRO DE DEMO

### PARTE 1: LOGIN (1-2 minutos)

**O que mostrar:**
1. Página de login limpa e profissional
2. Credenciais de demo visíveis
3. Segurança (HTTPS, campo de senha)

**Narração:**

> "Aqui está a página de login do NEXOR LEGAL. Simples, intuitiva, segura.
>
> Vou fazer login com as credenciais de demonstração:
> - Email: admin@nexorlegal.com
> - Senha: Admin@123456"

**Ação:**
1. Clicar no campo de email
2. Digitar: `admin@nexorlegal.com`
3. Clicar no campo de senha
4. Digitar: `Admin@123456`
5. Clicar em "Entrar"
6. Aguardar carregamento (5-10 segundos)

**Talking Points:**
- "Autenticação segura com JWT"
- "Suporte para múltiplos usuários"
- "Roles e permissões (admin, lawyer, assistant, viewer)"

---

### PARTE 2: DASHBOARD (3-4 minutos)

**O que mostrar:**
1. Visão geral de métricas
2. Prazos próximos
3. Casos recentes
4. Design responsivo

**Narração:**

> "Perfeito! Agora estou no Dashboard - o coração do NEXOR LEGAL.
>
> Veem isto aqui? Em um relance, o advogado vê tudo que importa:
>
> - **Total de Casos: 47** - Todos os casos que o escritório está acompanhando
> - **Prazos Próximos: 12** - Nos próximos 30 dias
> - **Casos Ativos: 23** - Que estão em andamento
> - **Prazos Críticos: 3** - Que precisam de atenção imediata
>
> Isso é gestão visual. Sem necessidade de entrar em múltiplos sistemas."

**Ação:**
1. Deixar a página carregar completamente
2. Apontar para cada métrica
3. Explicar o significado de cada uma
4. Scroll down para mostrar mais conteúdo

**Talking Points:**
- "Dashboard em tempo real"
- "Atualização automática de dados"
- "Alertas visuais de prioridade"
- "Responsivo (funciona em mobile também)"

---

### PARTE 3: PRAZOS PRÓXIMOS (2-3 minutos)

**O que mostrar:**
1. Lista de prazos ordenados por data
2. Prioridades coloridas
3. Status de cada prazo
4. Capacidade de filtro/busca

**Narração:**

> "Agora vamos aos prazos. Aqui estão os 12 prazos nos próximos 30 dias, ordenados por data.
>
> Veem este aqui? **Prazo Crítico - Recurso ao TJ/SP - Vence em 3 dias**
>
> O sistema alertou automaticamente. A cor vermelha indica criticidade. O advogado não pode esquecer.
>
> Cada prazo mostra:
> - Título do prazo
> - Data de vencimento
> - Prioridade (crítica, alta, média, baixa)
> - Status (pendente, em progresso, concluído, atrasado)
>
> Tudo organizado, tudo visível, tudo controlado."

**Ação:**
1. Apontar para diferentes prazos
2. Mostrar as cores de prioridade
3. Explicar o status de cada um
4. Destacar o prazo crítico

**Talking Points:**
- "Alertas automáticos"
- "Priorização inteligente"
- "Histórico de prazos"
- "Integração com calendário (próxima fase)"

---

### PARTE 4: CASOS RECENTES (2-3 minutos)

**O que mostrar:**
1. Lista de casos com informações principais
2. Status visual (cores)
3. Prioridades
4. Capacidade de clicar em um caso

**Narração:**

> "Aqui estão os casos recentes. Cada caso mostra:
>
> - **Número do Processo** - Identificador único
> - **Título** - Descrição do caso
> - **Tipo** - Tributário ou Consórcio
> - **Status** - Aberto, em andamento, encerrado, etc.
> - **Prioridade** - Crítica, alta, média, baixa
>
> Veem como cada status tem uma cor? Verde para encerrado, azul para em andamento.
>
> Isso permite visualização rápida do estado de todos os casos.
>
> Agora, deixe-me clicar em um caso para mostrar os detalhes..."

**Ação:**
1. Apontar para diferentes casos
2. Explicar cada coluna
3. Mostrar as cores de status
4. Clicar em um caso (opcional, se houver tempo)

**Talking Points:**
- "Visualização rápida de status"
- "Filtros e busca"
- "Histórico de cada caso"
- "Documentos anexados"

---

### PARTE 5: CRIAR NOVO CASO (2-3 minutos)

**O que mostrar:**
1. Formulário de criação de caso
2. Campos obrigatórios vs opcionais
3. Validação de dados
4. Sucesso de criação

**Narração:**

> "Agora vou criar um novo caso para mostrar como é simples.
>
> [CLICAR EM 'NOVO CASO']
>
> Aqui está o formulário. Campos simples e diretos:
>
> - **Número do Processo** - Identificador único
> - **Título** - Descrição do caso
> - **Tipo** - Tributário ou Consórcio
> - **Cliente** - Vinculado ao cliente
> - **Valor** - Valor inicial do caso
>
> Vou preencher com um exemplo real..."

**Ação:**
1. Clicar em "Novo Caso"
2. Preencher os campos:
   - Número: `0001234-56.2024.1.23.4567`
   - Título: `Ação Tributária - ICMS`
   - Tipo: `Tributário`
   - Cliente: Selecionar um cliente
   - Valor: `500000`
3. Clicar em "Salvar"
4. Mostrar o caso criado no dashboard

**Talking Points:**
- "Criação rápida de casos"
- "Validação automática"
- "Integração com clientes"
- "Histórico automático"

---

### PARTE 6: INTELIGÊNCIA RELACIONAL (2-3 minutos)

**O que mostrar:**
1. Como o sistema conecta dados
2. Clientes relacionados
3. Casos similares
4. Sugestões de jurisprudência

**Narração:**

> "Agora aqui está o poder real do NEXOR LEGAL: **Inteligência Relacional**.
>
> Quando criamos este novo caso, o sistema automaticamente:
>
> 1. **Identificou que o cliente tem 3 outros casos em andamento**
>    - Conexões que um humano levaria horas para encontrar
>
> 2. **Encontrou casos similares de outros clientes**
>    - Mesma área (tributário), mesma questão (ICMS)
>    - Jurisprudência relevante de casos passados
>
> 3. **Sugeriu jurisprudência relevante**
>    - Decisões de tribunais
>    - Precedentes importantes
>    - Legislação atualizada
>
> 4. **Alertou sobre conflitos de interesse**
>    - Se o novo cliente tiver interesse conflitante com outro cliente
>
> Isso é IA aplicada ao direito. Não é apenas armazenar dados. É conectar dados."

**Ação:**
1. Mostrar a seção de "Clientes Relacionados"
2. Mostrar a seção de "Casos Similares"
3. Mostrar a seção de "Jurisprudência Sugerida"
4. Apontar para cada conexão

**Talking Points:**
- "Machine learning para conexões"
- "Análise de jurisprudência"
- "Prevenção de conflitos"
- "Insights acionáveis"

---

### PARTE 7: RESPONSIVIDADE MOBILE (1-2 minutos)

**O que mostrar:**
1. Redimensionar a janela do navegador
2. Mostrar como o layout se adapta
3. Funcionalidade em mobile

**Narração:**

> "NEXOR LEGAL funciona em qualquer dispositivo.
>
> Vou redimensionar a janela para mostrar como fica em um tablet ou celular...
>
> [REDIMENSIONAR JANELA]
>
> Veem? O layout se adapta automaticamente. Tudo continua funcional e bonito.
>
> Advogados podem usar no escritório, em casa, em audiências, em qualquer lugar."

**Ação:**
1. Redimensionar a janela do navegador para 768px (tablet)
2. Mostrar como o layout se adapta
3. Redimensionar para 375px (mobile)
4. Mostrar funcionalidade em mobile

**Talking Points:**
- "Design responsivo"
- "Mobile-first"
- "Funcionalidade completa em qualquer dispositivo"
- "Offline-ready (próxima fase)"

---

### PARTE 8: SEGURANÇA E COMPLIANCE (1 minuto)

**O que mostrar:**
1. HTTPS (cadeado no navegador)
2. Autenticação segura
3. Criptografia de dados
4. Conformidade com LGPD

**Narração:**

> "Segurança é crítica em um sistema jurídico.
>
> NEXOR LEGAL oferece:
>
> - **HTTPS** - Criptografia em trânsito (veem o cadeado?)
> - **JWT** - Autenticação segura e sem estado
> - **Bcrypt** - Criptografia de senhas
> - **LGPD** - Conformidade com lei de proteção de dados
> - **Backup Automático** - Recuperação de desastres
> - **Auditoria** - Log de todas as ações
>
> Dados jurídicos são sensíveis. Levamos segurança muito a sério."

**Ação:**
1. Apontar para o cadeado HTTPS
2. Mostrar a URL segura
3. Mencionar as camadas de segurança

**Talking Points:**
- "Conformidade com LGPD"
- "Criptografia end-to-end"
- "Backup automático"
- "Auditoria completa"

---

## ⏱️ TIMING

| Parte | Duração | Tempo Acumulado |
|-------|---------|---|
| 1. Login | 1-2 min | 1-2 min |
| 2. Dashboard | 3-4 min | 4-6 min |
| 3. Prazos | 2-3 min | 6-9 min |
| 4. Casos | 2-3 min | 8-12 min |
| 5. Novo Caso | 2-3 min | 10-15 min |
| 6. Inteligência | 2-3 min | 12-18 min |
| 7. Mobile | 1-2 min | 13-20 min |
| 8. Segurança | 1 min | 14-21 min |
| **TOTAL** | **14-21 min** | **14-21 min** |

**Recomendação:** Manter entre 15-20 minutos. Se faltar tempo, pule a Parte 7 (Mobile).

---

## 🎬 DICAS DE APRESENTAÇÃO

### Antes da Demo:

1. **Teste Completo** - Faça a demo completa 2-3 vezes antes
2. **Conexão de Internet** - Teste em múltiplas conexões
3. **Projetor/Tela** - Teste a projeção
4. **Áudio** - Teste o microfone
5. **Backup** - Tenha screenshots prontos

### Durante a Demo:

1. **Fale Devagar** - Deixe a audiência acompanhar
2. **Aponte** - Use o mouse para apontar elementos
3. **Pause** - Deixe tempo para perguntas
4. **Interaja** - Faça perguntas retóricas
5. **Entusiasmo** - Mostre paixão pelo produto

### Após a Demo:

1. **Perguntas** - Deixe tempo para perguntas
2. **Contato** - Ofereça agendar uma demo personalizada
3. **Materiais** - Distribua cartões de visita e folhetos
4. **Follow-up** - Envie email em 24 horas

---

## 🆘 TROUBLESHOOTING

### Problema: Servidor não está rodando

**Solução:**
```bash
cd /home/ubuntu/nexor-legal-webapp
npm run dev
```

### Problema: Página não carrega

**Solução:**
1. Limpar cache do navegador (Ctrl+Shift+Delete)
2. Recarregar página (Ctrl+R)
3. Tentar em outro navegador

### Problema: Login não funciona

**Solução:**
1. Verificar se o servidor está rodando
2. Verificar credenciais: admin@nexorlegal.com / Admin@123456
3. Verificar banco de dados: `npm run seed`

### Problema: Dados não aparecem

**Solução:**
1. Aguardar carregamento completo
2. Recarregar página
3. Verificar console do navegador (F12)

### Problema: Conexão lenta

**Solução:**
1. Fechar abas desnecessárias
2. Desabilitar extensões
3. Tentar em outra rede

---

## 📊 BACKUP SCREENSHOTS

Tenha estes screenshots prontos em caso de falha:

1. **Login Page** - Página de login
2. **Dashboard** - Dashboard completo
3. **Prazos** - Lista de prazos
4. **Casos** - Lista de casos
5. **Novo Caso** - Formulário de novo caso
6. **Inteligência** - Conexões relacionais

**Como usar:**
Se a demo ao vivo falhar, mostrar os screenshots e narrar como funcionaria.

---

## 🎯 MÉTRICAS DE SUCESSO

Após a demo, rastreie:

- **Engajamento** - Audiência fez perguntas?
- **Interesse** - Algum lead qualificado?
- **Feedback** - Qual foi o feedback?
- **Próximos Passos** - Agendou demo personalizada?

---

## 📞 CONTATO PÓS-DEMO

Tenha pronto:

- **Email:** [SEU EMAIL]
- **Telefone:** [SEU TELEFONE]
- **LinkedIn:** [SEU LINKEDIN]
- **Calendly:** [LINK PARA AGENDAR]
- **Deck:** [LINK PARA DOWNLOAD]
- **Vídeo:** [LINK PARA VÍDEO]

---

**Desenvolvido com ❤️ pela equipe NEXOR**

**Versão:** 1.0  
**Data:** Maio 2026  
**Status:** Pronto para Demo
