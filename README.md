# HERO GOALS — PWA (GitHub Pages)

Pacote pronto para publicação no **GitHub Pages** e instalação como aplicativo no celular (**Android** e **iPhone**).

## Arquivos do Pacote

- `index.html` — Aplicativo principal (revisado para PWA + safe-area iOS + botão de instalação).
- `manifest.json` — Manifesto Web App (`display: standalone`, `start_url: ./`, ícones `any` e `maskable`).
- `sw.js` — Service Worker com cache offline (`Network-First` para HTML e `Stale-While-Revalidate` para assets/CDNs).
- `icon-192.png`, `icon-512.png`, `icon-512-maskable.png`, `apple-touch-icon.png` — Ícones oficiais do app.
- `.nojekyll` — Garante que o GitHub Pages sirva todos os arquivos diretamente.

## Como publicar no GitHub Pages

1. Crie um repositório no GitHub (ex.: `hero-goals`).
2. Envie todos os arquivos da raiz deste pacote (`index.html`, `manifest.json`, `sw.js`, `.nojekyll`, `README.md` e os 4 arquivos `.png`) para a branch `main`.
3. Acesse **Settings → Pages** no repositório.
4. Em **Build and deployment**, selecione **Deploy from a branch**, escolha `main` e `/ (root)`, e clique em **Save**.
5. Aguarde ~1 minuto e abra a URL gerada (ex.: `https://<seu-usuario>.github.io/hero-goals/`).

## Como instalar no celular

- **Android (Chrome):** abra o link no Chrome e toque em **Instalar App Agora** (dentro do botão de Configurações ⚙️) ou no menu `⋮` → **Instalar aplicativo**.
- **iPhone (Safari):** abra o link no Safari, toque em **Compartilhar** (`↑`) → **Adicionar à Tela de Início** → **Adicionar**.

## Seus dados (44 Metas 2027)

- Em **Configurações (⚙️)** você pode importar seu arquivo JSON (`Backup Metas 2027`) ou clicar em **Carregar Pack Base (44 Metas 2027)**.
