# Como colocar o Empreita Legal no Android

O app é uma **PWA** (app web instalável). Para instalar no celular, ele precisa estar num endereço **https**. Abaixo, do mais fácil ao mais completo.

---

## Opção 1 — GitHub Pages (grátis, recomendado)

1. Crie um repositório no GitHub (ex: `empreita-legal`).
2. Suba os arquivos desta pasta (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `favicon.png`).
3. No repositório: **Settings → Pages → Branch: main / (root) → Save**.
4. Em ~1 minuto o GitHub te dá um endereço `https://SEU-USUARIO.github.io/empreita-legal/`.
5. Abra esse endereço no **Chrome do Android** → menu **⋮** → **Instalar aplicativo**.

> Se preferir, eu mesmo posso preparar o repositório e subir — é só pedir.

## Opção 2 — Netlify Drop (sem configurar nada)

1. Acesse **https://app.netlify.com/drop**.
2. Arraste esta pasta inteira para a página.
3. Ele gera um endereço `https://...netlify.app` na hora.
4. Abra no Chrome do Android → **⋮** → **Instalar aplicativo**.

## Instalar (depois de hospedado)

- **Android / Chrome:** menu **⋮** → **Instalar aplicativo** (ou **Adicionar à tela inicial**).
- **iPhone / Safari:** botão **Compartilhar** → **Adicionar à Tela de Início**.

O app passa a abrir em tela cheia, com ícone próprio, e funciona **offline**.

---

## Opção 3 — Gerar um arquivo `.apk` de verdade

Se você quer um instalador Android nativo (para distribuir o arquivo):

1. Hospede o app (Opção 1 ou 2) e copie o endereço `https`.
2. Acesse **https://www.pwabuilder.com**, cole o endereço e clique em **Start**.
3. Em **Android**, clique em **Generate Package** → baixe o `.apk` (ou `.aab` para a Play Store).
4. Envie o `.apk` para o celular e instale (será preciso permitir "instalar apps desconhecidos" nessa origem).

> O PWABuilder usa o app já hospedado; o `.apk` é só um "envelope" que abre a PWA em tela cheia.

---

## Teste rápido no computador

Dentro desta pasta, rode um servidor local e abra no navegador:

```
python3 -m http.server 4173
```

Depois acesse `http://localhost:4173`. Em `localhost` o navegador já trata como seguro, então a instalação e o modo offline funcionam para teste.
