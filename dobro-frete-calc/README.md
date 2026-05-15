# Dobro · Frete.Calc

Calculadora de frete e SLA multi-transportadora da Dobro.
Compara automaticamente **Arlete**, **USALOG** (Capital e Interior),
**Braspress**, **Expresso M2000** e **C5 Logística**.

- **Origem fixa:** São Paulo / SP
- **Dados embutidos:** 2026 (sem necessidade de backend)
- **Stack:** React 18 + Vite 5

---

## Estrutura do projeto

```
dobro-frete-calc/
├── public/
│   └── favicon.svg          # Ícone da aba
├── src/
│   ├── App.jsx              # Componente principal + lógica de cálculo + dados
│   ├── main.jsx             # Entry point React
│   └── index.css            # Reset global e fontes
├── index.html               # HTML template
├── package.json             # Dependências e scripts
├── vite.config.js           # Configuração do Vite
├── vercel.json              # Configuração de deploy no Vercel
├── netlify.toml             # Configuração de deploy no Netlify
└── .gitignore
```

---

## 1. Rodar localmente

```bash
# 1. Instalar dependências
npm install

# 2. Subir servidor de desenvolvimento (http://localhost:3000)
npm run dev

# 3. Build de produção
npm run build

# 4. Preview do build local
npm run preview
```

---

## 2. Deploy no Vercel

### Opção A — CLI (mais rápido)

```bash
# 1. Instalar Vercel CLI globalmente (uma vez só)
npm i -g vercel

# 2. Da raiz do projeto, rode:
vercel

# Responda:
#   ? Set up and deploy "...dobro-frete-calc"? [Y/n] Y
#   ? Which scope? Escolha sua conta
#   ? Link to existing project? [y/N] N
#   ? Project name? dobro-frete-calc (ou outro nome)
#   ? In which directory is your code? ./
#   ? Want to override settings? [y/N] N

# 3. Após o primeiro deploy, para subir versão de produção:
vercel --prod
```

URL gerada: `https://dobro-frete-calc.vercel.app` (ou domínio customizado).

### Opção B — Git + Dashboard

1. Suba o projeto para um repositório GitHub/GitLab/Bitbucket
2. Acesse [vercel.com/new](https://vercel.com/new)
3. **Import** do repositório
4. Vercel detecta automaticamente Vite — clique em **Deploy**
5. URL pública é gerada instantaneamente

---

## 3. Deploy no Netlify

### Opção A — Drag & Drop (mais rápido)

```bash
npm run build
```

1. Acesse [app.netlify.com/drop](https://app.netlify.com/drop)
2. Arraste a pasta **`dist/`** gerada
3. URL é gerada em ~30 segundos

### Opção B — CLI

```bash
# 1. Instalar Netlify CLI
npm i -g netlify-cli

# 2. Login
netlify login

# 3. Deploy
netlify deploy --prod
```

### Opção C — Git + Dashboard

1. Suba o projeto para um repositório
2. Acesse [app.netlify.com](https://app.netlify.com)
3. **Add new site** → **Import an existing project**
4. Conecte o repositório
5. As configurações vêm prontas do arquivo `netlify.toml`

---

## 4. Deploy em outras plataformas

### Cloudflare Pages
```bash
npm run build
# Suba a pasta dist/ ou conecte via dashboard em pages.cloudflare.com
```

### GitHub Pages
```bash
npm i -D gh-pages
# Adicione "homepage": "https://USUARIO.github.io/REPO" no package.json
# Adicione no scripts: "deploy": "gh-pages -d dist"
npm run build && npm run deploy
```

---

## 5. Compartilhar link

Após o deploy:
- **Vercel:** URL fica disponível no dashboard. Pode adicionar domínio customizado em *Settings → Domains*.
- **Netlify:** mesmo padrão, *Site settings → Domain management*.
- **Link público:** copie a URL gerada e compartilhe.

---

## 6. Atualizando os dados das transportadoras

Os dados das 4 bases (Arlete, USALOG, Braspress, C5) estão **embutidos** no arquivo `src/App.jsx`, nos blocos:

```js
const DB_ARLETE    = { ... };   // 2.612 cidades
const DB_USALOG    = { ... };   // 3.965 cidades
const DB_BRASPRESS = { ... };   // 10.590 registros
const DB_C5        = { ... };   // 118 cidades
```

Para atualizar:
1. Rode o script Python de extração (não incluído neste pacote) sobre os novos arquivos XLSX/CSV
2. Substitua o JSON correspondente em `App.jsx`
3. Faça commit + push — o Vercel/Netlify faz redeploy automático

---

## 7. Stack técnica

| Item | Versão |
|---|---|
| React | 18.3.1 |
| Vite | 5.4.11 |
| Fontes | Google Fonts: Barlow + Manrope (CDN) |
| Backend | Nenhum (100% client-side) |
| Persistência | Nenhuma (sem login, sem cookies) |

---

## 8. Lógica resumida

A cada cálculo, a aplicação roda 5 engines em paralelo:

| Engine | Cobertura | Resultados |
|---|---|---|
| `calcArlete` | SP/RJ/PR/SC/RS/DF/GO/MG/ES | 1 cotação |
| `calcUSALOG` | Nacional (por grupo de UFs) | **2 cotações** (Capital + Interior) |
| `calcBraspress` | Nacional | 1 cotação |
| `calcM2000` | SP → SP, SP → RJ | 1 cotação |
| `calcC5` | PA / AM / AP | 1 cotação |

Ordenação por menor preço. Score de custo-benefício = `0,6 × preço_normalizado + 0,4 × SLA_normalizado`.

---

## Licença

Uso interno Dobro.
