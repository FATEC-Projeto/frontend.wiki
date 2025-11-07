# 🧠 Wiki do Projeto: Workflow Fatec Frontend

Guia oficial para o Hackathon do **Workflow Fatec** focado em **Frontend**.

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

| Tecnologia       | Função                    | Por que foi escolhida? |
|------------------|---------------------------|-------------------------|
| **Next.js**      | Framework React           | Roteamento, SSR, otimizações de performance. |
| **React**        | UI baseada em componentes | Manutenção simples e reuso. |
| **TypeScript**   | Tipagem estática          | Menos bugs, melhor DX. |
| **Tailwind CSS** | Estilização               | Agilidade, responsividade e consistência. |
| **Zod**          | Validação de schemas      | Confiabilidade nos dados da API e formulários. |

*(Opcional para squads avançados: ShadCN UI, React Query, Zustand/Redux Toolkit, Framer Motion etc.)*

### 1.2. Estrutura de Diretórios Chave

| Diretório                    | Descrição |
|-----------------------------|----------|
| `app/(dashboard)/admin/`    | Telas e fluxos da Secretaria/Admin. |
| `app/(dashboard)/aluno/`    | Telas e fluxos do Aluno. |
| `app/(public)/`             | Login, Primeiro Acesso, páginas abertas. |
| `components/`               | Componentes reutilizáveis (botões, cards, modal, etc.). |
| `hooks/`                    | Lógica encapsulada em hooks customizados. |
| `utils/api.ts`              | Cliente HTTP para comunicação com o Backend. |
| `public/`                   | Ícones, logos, imagens e estáticos. |

---

## 2. Configuração Rápida para o Hackathon

### 2.1. Pré-requisitos

- Node.js 20+
- pnpm
- Backend rodando (ex.: `http://localhost:3000`)

### 2.2. Passos

```bash
git clone [URL_DO_SEU_REPOSITORIO_FRONTEND]
cd workflow-fatec-frontend

pnpm install
