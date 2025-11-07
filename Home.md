# 🧠 Wiki do Projeto: Workflow Fatec Frontend

Guia oficial para o Hackathon do **Workflow Fatec**, com foco em **Frontend**.

O objetivo é permitir que você comece a codificar em minutos, priorizando:

- Experiência do usuário (UX)
- Inovação visual
- Integração sólida com o Backend
- Código organizado, testável e escalável

---

## 1. Visão Geral do Projeto

O **Workflow Fatec Frontend** é uma aplicação web moderna e responsiva, construída para interagir com a API Backend e fornecer duas experiências distintas:

- **Visão do Administrador/Secretaria (`/admin`):**
  - Gestão de tickets, usuários, setores, SLA, relatórios e insights.
- **Visão do Aluno (`/aluno`):**
  - Abertura guiada de chamados, acompanhamento, histórico e feedback de atendimento.

### 1.1. Tecnologias Principais

| Tecnologia | Função | Por que foi escolhida? |
|-------------|---------|------------------------|
| **Next.js** | Framework React | Roteamento, SSR, otimizações de performance. |
| **React** | Biblioteca de UI | Reatividade, modularidade e manutenção fácil. |
| **TypeScript** | Linguagem tipada | Segurança e prevenção de erros. |
| **Tailwind CSS** | Estilização | Agilidade e consistência visual. |
| **Zod** | Validação | Garantia de integridade de dados em formulários e API. |

*(Extras possíveis: ShadCN UI, React Query, Zustand, Redux Toolkit, Framer Motion.)*

### 1.2. Estrutura de Diretórios Chave

| Diretório | Descrição |
|------------|-----------|
| `app/(dashboard)/admin/` | Páginas e fluxos da Secretaria/Admin. |
| `app/(dashboard)/aluno/` | Telas e fluxo do Aluno. |
| `app/(public)/` | Login, Primeiro Acesso e páginas abertas. |
| `components/` | Componentes reutilizáveis. |
| `hooks/` | Lógica e efeitos encapsulados em hooks customizados. |
| `utils/api.ts` | Configuração do cliente HTTP. |
| `public/` | Logos, ícones e arquivos estáticos. |

---

## 2. Configuração Rápida para o Hackathon

### 2.1. Pré-requisitos

- Node.js 20+
- pnpm
- Backend rodando em `http://localhost:3000`

### 2.2. Passos

1. Clone o repositório e instale as dependências:
   ```bash
   git clone [URL_DO_REPOSITORIO]
   cd workflow-fatec-frontend
   pnpm install
   ```

2. Crie o arquivo `.env.local`:
   ```bash
   NEXT_PUBLIC_API_URL="http://localhost:3000"
   ```

3. Execute o servidor:
   ```bash
   pnpm run dev
   ```

Acesse em: [http://localhost:3001](http://localhost:3001)

---

## 3. Desafios de Integração e UX Avançada (Base)

Esses desafios conectam o Frontend ao Backend e são ideais para o Hackathon.

### 3.1. Integração Visual do LLM (Classificação de Tickets)

- Exibir no detalhe do ticket (Admin) a sugestão de:
  - Setor, prioridade e categoria.
- Permitir aceitar/ajustar a sugestão com um clique.
- Mostrar um ícone “⚡ IA sugeriu”.

### 3.2. Visualização de SLA em Tempo Real

- Cronômetro/barra de progresso no ticket.
- Cores dinâmicas: verde (no prazo), amarelo (atenção), vermelho (estourado).
- Feedback visual imediato para a equipe de suporte.

### 3.3. Sistema de Feedback de Atendimento

- Ao encerrar um ticket:
  - Coletar nota (estrelas/NPS) e comentário.
- Exibir em `/admin` um painel de satisfação geral.

### 3.4. Design System Básico

- Padronizar componentes de UI:
  - Botões, inputs, cards, tabelas, badges.
- Criar pasta `components/ui/`.
- (Opcional) Integrar com **Storybook**.

### 3.5. Otimização de Dados com React Query

- Usar **TanStack Query**:
  - Cache e sincronização automáticos.
  - Reduz requisições.
  - UX mais fluida.

### 3.6. Wizard de Abertura de Chamados

- Formulário multi-etapas (wizard):
  - Tipo → Detalhes → Anexos → Confirmação.
- Estado global (Zustand / `useReducer` / React Hook Form).
- Evita perda de dados e melhora clareza.

---

## 4. 🚀 Ideias Avançadas para o Hackathon

Funcionalidades extras para quem quer levar o projeto além.  
Escolha 2–3 que se complementem.

---

### 4.1. Inteligência Artificial e Automação

#### 4.1.1. Chat Assistente com IA

Chat flutuante (tipo Intercom) para guiar o aluno na abertura de tickets.

**Implementação:**
- Perguntas inteligentes.
- Sugestão de categoria, prioridade e setor.
- Auto-preenchimento do formulário.

**Stack:**
- Front: Next + Tailwind + Framer Motion.
- Hooks: `useChatAI`, `useSentimentAnalysis`.

#### 4.1.2. Análise de Sentimento em Tempo Real

- Detectar tom do texto (urgente, frustrado, neutro).
- Ajustar prioridade automaticamente.
- Badge animado indicando o “tom”.

#### 4.1.3. Templates Inteligentes

- Detectar padrões em descrições frequentes.
- Sugerir textos padrão.
- Aprendizado com histórico de tickets.

---

### 4.2. Experiência Visual e Interatividade

#### 4.2.1. Dashboard com Drag & Drop

- Kanban interativo `/admin`:
  - Colunas por status.
  - Arrastar tickets.
- Libs: `@dnd-kit/sortable`, `react-beautiful-dnd`.

#### 4.2.2. Visualização de Dados Avançada

- Heatmap de horários com mais tickets.
- Timeline de resolução.
- Sankey simplificado de fluxo.

Libs: `recharts`, `d3.js`, `visx`.

#### 4.2.3. Dark Mode Inteligente

- Temas: Light, Dark, High Contrast.
- Adaptação automática por horário.
- Transições suaves.

---

### 4.3. Performance e Otimização

#### 4.3.1. Virtual Scrolling

- Renderizar apenas o visível.
- Skeletons.
- Infinite scroll.

Libs: `react-window`, `@tanstack/react-virtual`.

#### 4.3.2. PWA

- Instalável.
- Offline básico.
- Push Notifications.

#### 4.3.3. Otimização de Imagens

- Lazy loading.
- Compressão automática.
- Suporte a WebP.

---

### 4.4. Colaboração e Comunicação

#### 4.4.1. Comentários em Tempo Real

- WebSocket para:
  - Mensagens instantâneas.
  - “Digitando…” ao vivo.
  - Reações com emojis.

#### 4.4.2. Co-edição de Tickets

- Links públicos temporários.
- Edição simultânea.
- Histórico visual de mudanças.

#### 4.4.3. Anexos Inteligentes

- Preview inline (PDF/imagens).
- OCR para extrair texto.
- Upload com progress bar.

---

### 4.5. Acessibilidade e Inclusão

#### 4.5.1. Navegação por Voz

- Web Speech API:
  - Ações por comando de voz.
  - Ditado em formulários.

#### 4.5.2. Modo de Alto Contraste

- Controle de contraste e fontes.
- Filtros para daltonismo.
- Preferências salvas por usuário.

---

### 4.6. Gamificação e Engajamento

#### 4.6.1. Sistema de Achievements

Para alunos:
- “Primeiro Ticket”, “Feedback Valioso”, “Resolução Rápida”.

Para admins:
- Medalhas de SLA, streaks de atendimento.

#### 4.6.2. Tutorial Interativo

- Onboarding guiado.
- Tooltips contextuais.
- Libs: `react-joyride`, `driver.js`.

---

### 4.7. Integrações Externas

#### 4.7.1. Calendário

- Agendar atendimentos.
- Sincronizar prazos (Google Calendar).

#### 4.7.2. Notificações Multicanal

- Email (já integrado).
- WhatsApp / Telegram / SMS (mock).

---

### 4.8. Analytics e Insights

#### 4.8.1. Dashboard Preditivo

- Previsão de volume.
- Padrões sazonais.
- Alertas de anomalias.

#### 4.8.2. Relatórios Customizáveis

- Dashboard drag & drop.
- Exportar PDF/Excel.
- Links compartilháveis.

---

### 4.9. Código, Arquitetura e Qualidade

#### 4.9.1. Micro-frontends

- Separar `/admin` e `/aluno`.
- Module Federation.
- Deploys independentes.

#### 4.9.2. Testes

- Unit: Jest.
- Integração: Testing Library.
- E2E: Cypress / Playwright.
- Visual: Percy.

#### 4.9.3. Documentação Interativa

- Storybook.
- Playground de API.

---

### 4.10. Funcionalidades Diferenciadas

#### 4.10.1. QR Code para Acesso Rápido

- QR no ID estudantil.
- Login instantâneo.

#### 4.10.2. Modo Totem

- Interface simplificada.
- Logout automático.
- Teclado virtual.

#### 4.10.3. Backup Local

- Rascunho automático.
- Recuperação de formulários.

---

## 5. Stack Recomendada para Features Avançadas

- **Real-time:** Socket.io (via backend) ou Pusher  
- **Estado global:** Zustand ou Redux Toolkit  
- **Animações:** Framer Motion ou React Spring  
- **Formulários complexos:** React Hook Form + Zod  
- **Cache e sincronização:** TanStack Query (React Query)

**Estrutura Sugerida para o Chat com IA:**

```
components/
  ai/
    ChatAssistant/
      index.tsx
      ChatMessage.tsx
      SuggestionBubble.tsx
      hooks/
        useChatAI.ts
        useSentimentAnalysis.ts
      styles/
        animations.css
```

---

## 6. 🏆 Critérios de Destaque

Os jurados avaliarão:

- **Inovação:** funcionalidades incomuns em sistemas de tickets.
- **Funcionalidade real:** nada de telas estáticas.
- **UX:** intuitivo, bonito e funcional.
- **Performance:** leve e rápido.
- **Qualidade do código:** tipado, modular e limpo.
- **Apresentação:** demonstre o impacto e o valor da solução.

---

## 💡 Dicas de Implementação

Para começar rápido:
1. Escolha 2–3 features que se complementem.
2. Monte um MVP funcional.
3. Faça um pitch demonstrando o diferencial visual e técnico.

---

## 🎯 Conclusão

Essa Wiki consolida todas as ideias avançadas para o **Hackathon Workflow Fatec**.  
Ela serve como um **mapa estratégico** para guiar a criação de um frontend inovador, escalável e visualmente impactante.

O segredo é **não tentar fazer tudo**, mas **entregar algo funcional, criativo e sólido**.

Com código limpo, UX intuitiva e integração inteligente com o backend,  
o Workflow Fatec pode se tornar um dos projetos mais inspiradores da Fatec.

**Boa sorte e bom código! 💻🔥**
