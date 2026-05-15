# 📘 Guia de Publicação — Dobro Frete.Calc

Este guia te leva do **arquivo ZIP** até um **link público funcionando**, sem precisar saber programar. Tempo total: **15 minutos**.

---

## 📦 O que tem dentro do ZIP

Você recebeu o arquivo `dobro-frete-calc.zip`. Dentro dele tem o projeto React completo:

```
dobro-frete-calc/
├── public/               ← Ícone da página
├── src/                  ← Código da aplicação
│   ├── App.jsx          ← Calculadora completa (com todos os dados embutidos)
│   ├── main.jsx         ← Inicialização do React
│   └── index.css        ← Estilos globais
├── index.html           ← Página HTML principal
├── package.json         ← Lista de dependências
├── vercel.json          ← Configuração pronta para Vercel
├── netlify.toml         ← Configuração pronta para Netlify
└── README.md            ← Documentação técnica
```

Você **não precisa abrir nenhum desses arquivos** — só vai subir tudo na nuvem.

---

# 🚀 Caminho mais fácil: Vercel via GitHub (recomendado)

Esse é o caminho mais simples se você nunca fez deploy. Tudo via navegador, sem instalar nada.

## Passo 1 — Criar conta no GitHub
1. Acesse **[github.com](https://github.com)**
2. Clique em **Sign up** (canto superior direito)
3. Crie sua conta (gratuita)

> ⏱️ Demora 2 minutos. Pode usar seu email pessoal ou corporativo.

## Passo 2 — Extrair o ZIP no seu computador
1. Salve o `dobro-frete-calc.zip` em uma pasta fácil de encontrar (ex: Área de Trabalho)
2. **Windows:** clique com botão direito → **Extrair tudo**
3. **Mac:** dê duplo clique no arquivo
4. Vai aparecer uma pasta chamada `dobro-frete-calc`

## Passo 3 — Criar repositório no GitHub
1. No GitHub, clique no botão verde **"New"** (ou em `+` no canto superior direito → **New repository**)
2. Em **Repository name**, escreva: `dobro-frete-calc`
3. Marque **Public** (gratuito) — ou **Private** se preferir
4. **NÃO** marque "Add a README file"
5. Clique em **Create repository**

> 📌 Você vai cair numa tela com vários comandos. Ignore esses comandos — vamos fazer pela interface visual.

## Passo 4 — Subir os arquivos para o GitHub (pelo navegador)
1. Na página do repositório recém-criado, clique em **"uploading an existing file"** (link azul no meio da tela)

   Ou se não aparecer, clique em **"Add file"** → **"Upload files"**

2. Abra a pasta `dobro-frete-calc` que você extraiu

3. **Selecione TODOS os arquivos e pastas de DENTRO da pasta** (não a pasta em si — só o conteúdo)

   - No Windows: `Ctrl + A` dentro da pasta
   - No Mac: `Cmd + A` dentro da pasta

4. **Arraste** todos os arquivos selecionados para a área de upload do GitHub

5. Aguarde o upload terminar (pode levar 1-2 minutos)

6. Role para baixo e clique no botão verde **"Commit changes"**

> ✅ Pronto. Seus arquivos agora estão no GitHub.

## Passo 5 — Conectar com a Vercel
1. Acesse **[vercel.com](https://vercel.com)**
2. Clique em **Sign Up**
3. Escolha **Continue with GitHub** (mais fácil)
4. Autorize a Vercel a acessar sua conta

## Passo 6 — Importar o projeto
1. Na Vercel, clique em **"Add New..."** → **"Project"**
2. Você vai ver a lista dos seus repositórios do GitHub
3. Encontre `dobro-frete-calc` e clique em **Import**
4. A Vercel detecta automaticamente que é um projeto Vite. **Não precisa mexer em nada.**
5. Clique no botão azul **"Deploy"**

## Passo 7 — Pegar o link
1. Aguarde o build terminar (mais ou menos 1 minuto — você vê uns logs rodando)
2. Quando terminar, a Vercel mostra um **🎉 Congratulations!**
3. Aparece um link tipo: `https://dobro-frete-calc-xxxxx.vercel.app`
4. Esse é o seu link público! Pode compartilhar com qualquer pessoa.

---

# ⚡ Caminho ainda mais rápido: Netlify Drop (sem GitHub)

Se você quer um link em **2 minutos** sem criar conta no GitHub:

## Passo 1 — Extrair o ZIP
Mesma coisa do caminho anterior — extraia o `dobro-frete-calc.zip` numa pasta.

## Passo 2 — Preparar o build
Esse caminho exige um build prévio. Como você não tem ambiente de desenvolvimento, **vai precisar instalar o Node.js uma única vez**:

1. Acesse **[nodejs.org](https://nodejs.org)**
2. Baixe a versão **LTS** (botão verde grande à esquerda)
3. Instale (Next, Next, Next — não precisa mexer em nada)
4. Reinicie o computador

## Passo 3 — Gerar o build
1. Abra o **Terminal** (Mac) ou **Prompt de Comando** (Windows)
2. Digite `cd ` (com espaço no final) e arraste a pasta `dobro-frete-calc` para o terminal — isso vai colar o caminho automaticamente
3. Aperte Enter
4. Digite e aperte Enter em cada um:

```
npm install
npm run build
```

5. Aguarde terminar (3-5 minutos na primeira vez)
6. Vai aparecer uma pasta nova chamada `dist` dentro de `dobro-frete-calc`

## Passo 4 — Subir na Netlify
1. Acesse **[app.netlify.com/drop](https://app.netlify.com/drop)**
2. **Arraste a pasta `dist`** (não a pasta inteira do projeto, só a pasta `dist`) para a área indicada
3. Em ~30 segundos, a Netlify gera um link tipo `https://random-name-xxxxx.netlify.app`
4. Pronto — link funcionando.

> 💡 Se quiser um nome customizado, crie uma conta gratuita na Netlify e renomeie o site nas configurações.

---

# 🎯 Comparação rápida dos dois caminhos

|  | Vercel + GitHub | Netlify Drop |
|---|---|---|
| Instalar algo no computador? | Não | Sim (Node.js) |
| Precisa de conta? | Sim (2 contas: GitHub + Vercel) | Não obrigatório |
| Tempo até o link funcionar | ~15 min | ~5 min |
| Atualizar a aplicação depois | Automático (subir no GitHub) | Manual (refazer build + drop) |
| **Recomendado para** | Uso contínuo, atualizações futuras | Teste rápido, prova de conceito |

**Recomendação:** comece pelo **Netlify Drop** para ver funcionando rápido. Depois, quando quiser deixar permanente e com atualizações fáceis, migre para o **Vercel + GitHub**.

---

# 🔗 Domínio customizado (opcional)

Tanto Vercel quanto Netlify permitem usar um domínio próprio (ex: `frete.dobro.com.br`):

### Na Vercel:
1. Dashboard do projeto → **Settings** → **Domains**
2. Adicione seu domínio
3. Vercel mostra os registros DNS que você precisa configurar no seu provedor (Registro.br, GoDaddy, etc.)
4. Em 10-60 minutos o domínio começa a funcionar

### Na Netlify:
1. **Site settings** → **Domain management** → **Add custom domain**
2. Mesmo processo

> ⚠️ Configurar DNS pode exigir ajuda de quem cuida do domínio da empresa.

---

# 🛠️ Atualizando a aplicação no futuro

## Pela Vercel + GitHub
1. Edite o arquivo que precisa mudar **direto no GitHub** (clique no arquivo → ícone de lápis ✏️)
2. Faça as alterações no campo de texto
3. Clique em **"Commit changes"** no final
4. A Vercel detecta automaticamente e republica o site em ~1 minuto

## Pela Netlify Drop
1. Faça `npm run build` de novo no terminal
2. Acesse o dashboard da Netlify
3. Clique no site → aba **Deploys** → **Drag and drop your site output folder here**
4. Arraste a nova pasta `dist`

---

# ❓ Problemas comuns

**"O build falhou no Vercel/Netlify"**
→ Provavelmente algum arquivo do ZIP não foi enviado completo. Refaça o upload garantindo que `package.json` e a pasta `src` estão presentes.

**"Página em branco depois do deploy"**
→ Aguarde 1-2 minutos. A primeira carga é mais lenta porque o app tem muitos dados embutidos (~600 KB).

**"npm install dá erro"**
→ Verifique se instalou o Node.js LTS (versão 18 ou superior). Reinicie o terminal depois da instalação.

**"Não consigo arrastar arquivos no GitHub"**
→ Use Chrome ou Firefox. O Safari às vezes tem problemas com arrastar pastas.

**"Quero remover o link público depois"**
→ Vercel/Netlify: dashboard do projeto → Settings → Delete project. Link some imediatamente.

---

# 🆘 Suporte

Tudo o que você precisa para rodar a calculadora está dentro do ZIP. Os arquivos `vercel.json` e `netlify.toml` já têm a configuração ideal pré-pronta — você não precisa configurar nada manualmente.

Bom uso!
