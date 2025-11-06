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

## 3. Desafios e Ideias para o Hackathon (Foco em UI/UX)

O objetivo é transformar a interface em algo excepcional, focado na usabilidade e na experiência do usuário.

### 3.1. Desafios de Interface e Experiência do Usuário (UI/UX)

*   **Dashboard de Métricas em Tempo Real:**
    *   Crie um **Dashboard** atraente para a visão `/admin/home` que exiba métricas chave (ex: tickets abertos hoje, tempo médio de resposta, tickets por setor) usando gráficos e visualizações de dados (bibliotecas como `recharts` ou `chart.js`).
    *   Implemente a conexão com o WebSocket do Backend para atualizar contadores e gráficos em tempo real.
*   **Melhoria do Fluxo de Abertura de Chamado (Aluno):**
    *   Redesenhe o formulário de abertura de chamado para ser um processo **guiado e multi-etapas** (wizard), tornando a coleta de informações mais intuitiva e menos intimidadora para o aluno.
    *   Adicione um recurso de **sugestão de categoria/setor** baseado em palavras-chave digitadas no título/descrição (simulando a integração com o LLM do desafio de Backend).
*   **Tema Escuro (Dark Mode) Completo:**
    *   Implemente um **Tema Escuro** que possa ser ativado pelo usuário e que se aplique de forma consistente a todos os componentes e páginas da aplicação.
*   **Sistema de Notificações Visuais:**
    *   Melhore a página `/aluno/notificacoes` e `/admin/notificacoes` para exibir notificações de forma clara e organizada (ex: agrupadas por ticket, com filtros de lidas/não lidas).
    *   Crie um **pop-up/toast** de notificação que apareça em qualquer página quando uma nova mensagem ou atualização de status for recebida (usando o WebSocket).

### 3.2. Desafios de Performance e Arquitetura

*   **Otimização de Carregamento de Dados:**
    *   Implemente técnicas de **paginação** e **virtualização de listas** nas páginas de listagem de tickets (ex: `/admin/chamados`) para garantir que a interface permaneça rápida mesmo com milhares de registros.
    *   Utilize o **React Query** (ou similar) para gerenciar o estado assíncrono e fazer *caching* inteligente dos dados da API.
*   **Internacionalização (i18n):**
    *   Prepare a aplicação para suportar múltiplos idiomas, implementando uma biblioteca de i18n (ex: `next-i18next` ou `react-i18next`) e traduzindo os textos chave.

---

**Dica Final:** Comece explorando os diretórios `app/(dashboard)/admin/` e `app/(dashboard)/aluno/` para entender a estrutura de rotas e as páginas existentes.

**Boa sorte e bom Hackathon!**
