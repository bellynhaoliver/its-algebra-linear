# ITS — Sistema Tutor Inteligente para Álgebra Linear

Protótipo funcional de um Sistema Tutor Inteligente (ITS) para apoio ao ensino de Álgebra Linear, com avaliação diagnóstica, grafo de conhecimento adaptativo e chat tutor com IA (Claude / Llama 3).

---

## Estrutura do repositório

```
its-algebra-linear/
├── public/
│   └── index.html        ← Toda a aplicação frontend (SPA)
├── api/
│   └── chat.js           ← Serverless function Vercel (proxy seguro para Anthropic)
├── vercel.json           ← Configuração de roteamento Vercel
├── package.json
├── .gitignore
└── README.md
```

---

## Pré-requisitos

| Ferramenta | Versão mínima | Link |
|------------|--------------|------|
| Node.js    | 18+          | https://nodejs.org |
| Git        | qualquer     | https://git-scm.com |
| Conta GitHub | — | https://github.com |
| Conta Vercel | — | https://vercel.com |
| Chave API Anthropic | — | https://console.anthropic.com |

---

## Passo a passo completo

### Parte 1 — Configurar o repositório GitHub

**1.1 Crie o repositório no GitHub**

1. Acesse https://github.com/new
2. Preencha:
   - **Repository name:** `its-algebra-linear`
   - **Visibility:** Public (ou Private — funciona nos dois casos)
   - **NÃO** marque "Add a README file" (já temos um)
3. Clique em **Create repository**

**1.2 Clone e inicialize localmente**

```bash
# Faça o download dos arquivos que o Claude gerou para uma pasta local
# (ou copie manualmente os arquivos index.html, api/chat.js, vercel.json, package.json, .gitignore, README.md)

# Entre na pasta do projeto
cd its-algebra-linear

# Inicialize o git
git init

# Adicione o repositório remoto (substitua SEU_USUARIO pelo seu username do GitHub)
git remote add origin https://github.com/SEU_USUARIO/its-algebra-linear.git

# Adicione todos os arquivos
git add .

# Faça o primeiro commit
git commit -m "feat: protótipo ITS Álgebra Linear - MVP inicial"

# Envie para o GitHub
git push -u origin main
```

> **Atenção:** Se o Git pedir nome/email, configure antes:
> ```bash
> git config --global user.name "Seu Nome"
> git config --global user.email "seu@email.com"
> ```

---

### Parte 2 — Deploy no Vercel (com chave API segura)

O Vercel hospeda o frontend estaticamente e executa a função `api/chat.js` como serverless function. A chave da API Anthropic fica **apenas no servidor**, nunca exposta no HTML.

**2.1 Conecte o Vercel ao GitHub**

1. Acesse https://vercel.com
2. Clique em **Add New → Project**
3. Clique em **Continue with GitHub** e autorize
4. Localize `its-algebra-linear` na lista e clique em **Import**

**2.2 Configure o projeto**

Na tela de configuração do Vercel:

| Campo | Valor |
|-------|-------|
| Framework Preset | **Other** |
| Root Directory | `.` (raiz do repositório) |
| Build Command | *(deixe vazio)* |
| Output Directory | `public` |
| Install Command | `npm install` |

Clique em **Deploy** (vai falhar na primeira vez sem a chave — isso é esperado).

**2.3 Adicione a variável de ambiente com a chave API**

1. No painel do projeto no Vercel, clique em **Settings → Environment Variables**
2. Adicione:

| Name | Value | Environment |
|------|-------|-------------|
| `ANTHROPIC_API_KEY` | `sk-ant-api03-...` (sua chave real) | Production, Preview, Development |

3. Clique em **Save**

**2.4 Redeploy**

1. Vá em **Deployments**
2. Clique no deployment mais recente → **⋮ → Redeploy**
3. Aguarde ~30 segundos

Sua aplicação estará disponível em `https://its-algebra-linear-SEU_USUARIO.vercel.app`

---

### Parte 3 — Testar localmente com Vercel Dev

Para rodar localmente com a serverless function funcionando:

```bash
# Instale as dependências
npm install

# Crie o arquivo de variáveis de ambiente local
echo "ANTHROPIC_API_KEY=sk-ant-api03-SUA_CHAVE_AQUI" > .env.local

# Inicie o servidor de desenvolvimento
npm run dev
# ou: npx vercel dev
```

Acesse: http://localhost:3000

> **Alternativa sem Vercel Dev:** abra `public/index.html` diretamente no navegador e defina a chave no console do navegador:
> ```javascript
> window.ANTHROPIC_KEY = 'sk-ant-api03-SUA_CHAVE_AQUI'
> ```
> Atenção: esta opção expõe a chave no cliente — use apenas para testes locais.

---

### Parte 4 — Atualizações futuras (fluxo de trabalho)

Após qualquer modificação no código:

```bash
git add .
git commit -m "fix: descrição da mudança"
git push
```

O Vercel detecta o push automaticamente e faz redeploy em ~30s.

---

## Como funciona a arquitetura de deploy

```
Usuário (navegador)
     │
     ▼
public/index.html  ←── Vercel CDN (estático, sem servidor)
     │
     │  POST /api/chat (JSON: { system, messages })
     ▼
api/chat.js  ←── Vercel Serverless Function (Node.js)
     │
     │  Injeta ANTHROPIC_API_KEY do ambiente
     ▼
api.anthropic.com/v1/messages  ←── Claude (LLM)
     │
     ▼
{ text: "resposta do tutor..." }  ←── de volta ao navegador
```

A chave da API **nunca aparece no código do frontend**. Ela fica apenas nas variáveis de ambiente do Vercel, que são criptografadas e injetadas em tempo de execução na função serverless.

---

## Variáveis de ambiente

| Variável | Onde configurar | Descrição |
|----------|----------------|-----------|
| `ANTHROPIC_API_KEY` | Vercel → Settings → Environment Variables | Chave da API Anthropic (obrigatória em produção) |

---

## Recursos implementados no MVP

- ✅ Login com nome do aluno
- ✅ Avaliação diagnóstica (11 questões, 1 por nó do grafo)
- ✅ Grafo de conhecimento com 11 nós (M1–M4, V1–V7)
- ✅ Modelo do Aluno com domínio por conceito (0–100%)
- ✅ Dashboard com estatísticas e grafo visual
- ✅ Chat tutor com IA adaptativa (Claude Sonnet)
- ✅ Renderização de LaTeX / matrizes via MathJax
- ✅ Atualização automática do domínio via chat (+20/-10/+10%)
- ✅ Avanço automático ao atingir 80% de domínio
- ✅ Proxy serverless seguro (chave nunca exposta no cliente)
- ✅ Design responsivo para uso em desktop e tablet

---

## Próximos passos (pós-MVP)

- [ ] Persistência com MongoDB (histórico entre sessões)
- [ ] Autenticação JWT
- [ ] Backend NestJS completo conforme especificação técnica
- [ ] Streaming de respostas do chat (mais responsivo)
- [ ] Suporte a Ollama (para uso 100% local sem custo de API)
- [ ] Painel administrativo para editar o grafo (React Flow)
- [ ] Relatórios exportáveis para professores

---

## Obter a chave da API Anthropic

1. Acesse https://console.anthropic.com
2. Faça login (ou crie uma conta)
3. Vá em **API Keys → Create Key**
4. Copie a chave (começa com `sk-ant-api03-`)
5. **Guarde com segurança** — ela só aparece uma vez

> O plano gratuito inclui créditos iniciais suficientes para testes extensivos do protótipo.
