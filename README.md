# PROJETO NEX — Backend

Sistema não oficial de fichas e campanhas para **Ordem Paranormal RPG**.

> ⚠️ Projeto não afiliado à Jambô Editora. Conteúdo de regras deve ser extraído e
> curado manualmente a partir do livro oficial — ver seção "Conteúdo do livro" abaixo.

## Stack

- **Next.js 16** (App Router) — frontend + API routes no mesmo projeto
- **TypeScript**
- **Prisma 7** + **PostgreSQL** — ORM e banco de dados
- **Auth.js (NextAuth v5)** + **Google OAuth** — autenticação, sessões em banco
- **Zod** — validação de payloads
- **Tailwind CSS** — estilização

## O que já está implementado (Fase 1 — Autenticação)

- [x] Schema completo do banco (21 models: usuários, logs, agentes, NPCs,
      ameaças, campanhas, homebrews, conteúdo oficial do livro)
- [x] Login via Google OAuth (Auth.js v5 + PrismaAdapter)
- [x] Sessões persistidas em banco (permite revogação imediata)
- [x] Atribuição automática de cargo `ADMIN` para e-mails em `ADMIN_EMAILS`
- [x] Sistema de logs (login, logout, alteração de perfil, banimento — outras
      ações serão logadas conforme cada CRUD for implementado)
- [x] Sistema de temas (salvar/ler preferência do usuário)
- [x] Banimento de usuário: bloqueia login, derruba sessões ativas, exige motivo
- [x] Middleware de proteção de rotas (`/agentes`, `/campanhas`, `/admin`, etc.)
- [x] Painel admin: listagem e banimento de usuários (`/api/admin/usuarios`)

## O que falta (próximas fases)

- [ ] CRUD de Agentes (ficha completa, cálculos de PV/PE/SAN/Defesa por NEX)
- [ ] CRUD de NPCs
- [ ] Bestiário (ameaças oficiais + homebrew)
- [ ] Campanhas (permissões Mestre/Co-Mestre/Jogador/Observador)
- [ ] Homebrews (classes, trilhas, origens, itens, rituais, criaturas, regras)
- [ ] Importação/exportação de fichas (JSON)
- [ ] Carga curada de Origens/Classes/Trilhas/Rituais/Itens/Poderes do livro
      (ver nota abaixo — **não é automatizável com segurança**)
- [ ] Rate limiting e hardening adicional (CSRF, validação de upload)

## ⚠️ Sobre "extrair automaticamente do livro"

O pedido original incluía extrair automaticamente todas as regras (origens,
classes, trilhas, rituais, itens, poderes, fórmulas de PV/PE/SAN) direto do PDF
do livro via IA. **Isso não foi feito automaticamente** porque:

1. Um parser automático de ~400 páginas erra nomes, números e exceções de
   regras sem revisão humana — e neste sistema, erro de regra = ficha errada
   na mesa de jogo.
2. O schema (`Origem`, `Classe`, `Trilha`, `Ritual`, `Item`, `Poder`, `Pericia`)
   já está pronto para receber esses dados.

**Caminho recomendado:** popular `prisma/data/*.json` por blocos (ex: primeiro
todas as Origens, depois Classes, etc.), cada um revisado contra o livro antes
do seed. Posso ajudar a montar esses blocos um de cada vez nas próximas
conversas.

## ⚠️ Sobre validação local

Este projeto foi escrito em um ambiente sandbox sem acesso de rede ao
binário do Prisma Engine (`binaries.prisma.sh` bloqueado), então **não foi
possível rodar `prisma generate` nem `next build` para validação automática**.

O código foi revisado manualmente linha a linha contra a documentação oficial
do Next.js 16 e do `@auth/prisma-adapter`, e uma incompatibilidade real foi
encontrada e corrigida durante essa revisão: o adapter exige que os models
de autenticação se chamem exatamente `User`, `Account`, `Session` e
`VerificationToken` (com campos `name`/`image`/`emailVerified`/`userId`),
não nomes em português — o schema inicial usava `Usuario`/`Conta`/`Sessao`
e teria quebrado o login em tempo de execução. Isso já está corrigido no
schema atual (ver comentários em `prisma/schema.prisma`), com tradução para
o vocabulário em português (`nome`, `foto`) feita na camada de API.

**Antes de usar em produção**, rode localmente:
```bash
npm install
npm run db:generate
npx tsc --noEmit
npm run build
```
e me avise se aparecer qualquer erro — corrijo rapidamente.

## Setup local

```bash
# 1. Instale as dependências
npm install

# 2. Copie e preencha as variáveis de ambiente
cp .env.example .env
# Edite .env com sua DATABASE_URL, AUTH_SECRET, e credenciais do Google OAuth

# 3. Gere o Prisma Client e rode as migrations
npm run db:generate
npm run db:migrate

# 4. (Opcional) Popule as perícias fixas do livro
npm run db:seed

# 5. Rode o projeto
npm run dev
```

### Criando credenciais do Google OAuth

1. Acesse https://console.cloud.google.com/apis/credentials
2. Crie um projeto (ou use um existente)
3. Configure a "Tela de consentimento OAuth"
4. Crie um "ID do cliente OAuth" → tipo "Aplicativo da Web"
5. Em **URIs de redirecionamento autorizados**, adicione:
   - `http://localhost:3000/api/auth/callback/google` (dev)
   - `https://SEU_DOMINIO.com/api/auth/callback/google` (produção)
6. Copie o Client ID e Client Secret para `.env`

### Gerando AUTH_SECRET

```bash
openssl rand -base64 32
```

## Estrutura de pastas

```
prisma/
  schema.prisma          # schema completo do banco
  seed.ts                 # seed inicial (perícias)
src/
  app/
    api/
      auth/[...nextauth]/ # rotas do Auth.js
      usuarios/me/         # perfil do usuário autenticado
      admin/usuarios/      # listagem e banimento (admin)
    login/                 # página de login
    banido/                # página exibida a usuários banidos
  lib/
    auth.ts                # configuração central do Auth.js
    authz.ts                # helpers exigirAutenticacao / exigirAdmin
    logs.ts                  # helper de registro de logs + captura de IP
    prisma.ts                 # singleton do Prisma Client
    validators/               # schemas Zod
  middleware.ts                # proteção de rotas + bloqueio de banidos
  types/next-auth.d.ts          # extensão de tipos da sessão
```

## Modelo de dados (visão geral)

- **Usuario / Conta / Sessao / TokenVerificacao** — autenticação (Auth.js)
- **Log** — auditoria de ações
- **Origem / Classe / Trilha / Poder / Pericia / Item / Ritual / Condicao** —
  conteúdo oficial do livro (a popular)
- **Agente / Npc** — fichas de personagem
- **Ameaca** — bestiário (oficial + homebrew)
- **Campanha / CampanhaJogador / Anotacao / Arquivo** — campanhas
- **Homebrew** — conteúdo customizado por usuários
