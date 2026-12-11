# Assistente IA

Um assistente virtual simples, feito com HTML, CSS e JavaScript puros — sem frameworks, sem build e sem backend.

## O que é

Uma página estática que contém um chat. O "assistente" responde perguntas simples por regras locais em JavaScript (saudações, nome, como funciona, piadas, despedidas, etc.). Não há backend e não depende de nenhuma API externa.

## Como funciona

- O HTML define a interface: mensagens, campo de texto, botão "Enviar" e botões de sugestão.
- O JavaScript processa as mensagens e responde conforme palavras-chave definidas em `rules`.
- Exemplos de perguntas: "Olá", "Qual é o seu nome?", "Como você funciona?", "Dê uma piada", "Ajudar".

## Como publicar (gratuito — GitHub Pages)

1. Crie um repositório no GitHub (por exemplo, `assistente-ia`).
2. Envie os arquivos da pasta: `index.html`, `README.md`, `robots.txt`, `sitemap.xml` e `.github/workflows/deploy.yml`.
3. No repositório, acesse **Settings → Pages**.
4. Em **Build and deployment**, escolha **Source: GitHub Actions**.
5. Aguarde alguns minutos. O site ficará disponível em:
   `https://derick0721.github.io/assistente-ia/`

Alternativa: com branch `main`, em **Settings → Pages** escolha **Source: Deploy from a branch** e selecione `main` / (root).

## SEO e indexação

- `robots.txt` permite o acesso de todos os agentes e aponta para o sitemap.
- `sitemap.xml` lista a URL principal do site.
- Para aparecer no Google, adicione a propriedade no Google Search Console, envie o sitemap e solicite a indexação da URL principal.
- Não há custo: GitHub Pages é gratuito.

## Estrutura

- `index.html` — página do assistente (HTML, CSS e JS embutidos).
- `robots.txt` — regras de rastreamento e sitemap.
- `sitemap.xml` — sitemap do site.
- `.github/workflows/deploy.yml` — workflow de deploy (GitHub Actions → GitHub Pages).
