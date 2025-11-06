# Wiki do Projeto: Workflow Fatec Frontend

Este guia é dedicado aos participantes do Hackathon que irão trabalhar na interface de usuário (Frontend) do **Workflow Fatec**.

O objetivo é permitir que você comece a codificar em minutos, focando na **experiência do usuário (UX)** e na **inovação visual**.

## 1. Visão Geral do Projeto

O **Workflow Fatec Frontend** é uma aplicação web moderna e responsiva, construída para interagir com a API Backend e fornecer duas experiências distintas:

*   **Visão do Administrador/Secretaria (`/admin`):** Foco na gestão de tickets, usuários, setores e relatórios.
*   **Visão do Aluno (`/aluno`):** Foco na abertura, acompanhamento e histórico de chamados.

### 1.1. Tecnologias Principais

| Tecnologia | Função | Por que foi escolhida? |
| :--- | :--- | :--- |
| **Next.js** | Framework React | Oferece roteamento, renderização do lado do servidor (SSR) e otimizações de performance. |
| **React** | Biblioteca JavaScript | Para a construção de interfaces de usuário reativas e baseadas em componentes. |
| **TypeScript** | Linguagem de Programação | Garante código mais seguro e menos propenso a erros, especialmente na manipulação de dados da API. |
| **Tailwind CSS** | Framework CSS | Para estilização rápida e responsiva, utilizando classes utilitárias. |
| **Zod** | Validação de Schema | Para garantir que os dados recebidos da API e os dados de formulários estejam no formato esperado. |

### 1.2. Estrutura de Diretórios Chave

O projeto segue a estrutura de roteamento do Next.js App Router:

| Diretório | Descrição |
| :--- | :--- |
| `app/(dashboard)/admin/` | Páginas e componentes específicos para a interface de **Administração/Secretaria**. |
| `app/(dashboard)/aluno/` | Páginas e componentes específicos para a interface do **Aluno**. |
| `app/(public)/` | Páginas públicas, como **Login** e **Primeiro Acesso**. |
| `components/` | Componentes de UI reutilizáveis (botões, cards, modais, etc.). |
| `hooks/` | Lógica de estado e efeitos encapsulada em React Hooks customizados. |
| `utils/api.ts` | Configuração do cliente HTTP (provavelmente `fetch` ou `axios`) para comunicação com o Backend. |
| `public/` | Arquivos estáticos (imagens, ícones, fontes). |

## 2. Configuração Rápida para o Hackathon

### 2.1. Pré-requisitos

Você precisará ter instalado em sua máquina:

1.  **Node.js** (versão 20+)
2.  **pnpm** (Gerenciador de pacotes: `npm install -g pnpm`)
3.  O **Backend** deve estar rodando (geralmente em `http://localhost:3000`).

### 2.2. Passos de Configuração

1.  **Clone o Repositório** (ou use a pasta do projeto):
    ```bash
    git clone [URL_DO_SEU_REPOSITORIO_FRONTEND]
    cd workflow-fatec-frontend
    ```

2.  **Instalar Dependências:**
    ```bash
    pnpm install
    ```

3.  **Configurar Variáveis de Ambiente:**
    Crie um arquivo `.env.local` na raiz do projeto. Você **DEVE** configurar a URL base da API.

    Exemplo de `.env.local`:
    ```
    # URL do Backend (onde a API está rodando)
    NEXT_PUBLIC_API_URL="http://localhost:3000"
    ```

4.  **Rodar em Modo Desenvolvimento:**
    ```bash
    pnpm run dev
    ```
    O servidor de desenvolvimento será iniciado em `http://localhost:3001` (ou outra porta disponível).

## 3. Desafios e Ideias para o Hackathon (Foco em Inovação e Arquitetura)

O objetivo é ir além da implementação básica, focando em **integração avançada** com o backend e **melhorias arquiteturais** para escalabilidade e reuso.

### 3.1. Desafios de Integração e UX Avançada

*   **Integração Visual do LLM (Classificação de Tickets):**
    *   Crie uma interface no detalhe do ticket (visão Admin) que exiba a **sugestão de classificação** (setor, prioridade, categoria) feita pelo LLM do Backend.
    *   Implemente um fluxo de **revisão e confirmação** onde o administrador pode aceitar a sugestão com um clique ou editá-la antes de salvar.
    *   Adicione um indicador visual (ex: um ícone de "IA Sugeriu") para destacar a automação.
*   **Visualização de SLA em Tempo Real:**
    *   Desenvolva um componente de **cronômetro/barra de progresso** que monitore o tempo restante para o SLA de um ticket.
    *   O componente deve mudar de cor (verde, amarelo, vermelho) conforme o prazo se aproxima ou é violado, fornecendo um alerta visual imediato.
*   **Sistema de Feedback e Avaliação de Atendimento:**
    *   Após o fechamento de um ticket, crie uma interface simples e amigável (ex: modal ou toast) para o aluno fornecer uma **avaliação** (estrelas, NPS) e um comentário sobre o atendimento.
    *   Desenvolva a tela de **Relatórios** para exibir a média de satisfação e os comentários.

### 3.2. Desafios Arquiteturais e de Reuso

*   **Criação de um Design System Básico:**
    *   Refatore os componentes de UI mais comuns (botões, inputs, cards, tabelas) para um **Design System** isolado.
    *   Opcional: Utilize ferramentas como **Storybook** para documentar e visualizar esses componentes fora da aplicação principal, promovendo o reuso e a consistência.
*   **Otimização de Carregamento de Dados com React Query:**
    *   Implemente o **React Query** (ou uma biblioteca similar de gerenciamento de estado assíncrono) para lidar com o *caching*, sincronização e atualização de dados da API.
    *   O objetivo é reduzir o número de requisições desnecessárias e melhorar a experiência do usuário em termos de velocidade e reatividade.
*   **Melhoria do Fluxo de Abertura de Chamado (Wizard):**
    *   Redesenhe o formulário de abertura de chamado para ser um processo **guiado e multi-etapas** (wizard), utilizando um componente de estado centralizado (ex: `useReducer` ou Redux/Zustand) para gerenciar os dados entre as etapas.

---

**Dica Final:** Comece explorando os diretórios `app/(dashboard)/admin/` e `app/(dashboard)/aluno/` para entender a estrutura de rotas e as páginas existentes.

**Boa sorte e bom Hackathon!**
