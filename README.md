# Treino de Morse: app instalável (PWA)

Esta pasta é o app completo. Basta colocá-la num endereço https; o GitHub Pages é grátis.

## Publicar no GitHub Pages (uns 5 minutos, tudo pelo navegador)

1. Entre em github.com (crie uma conta grátis, se não tiver).
2. Clique em **+** (canto superior direito) → **New repository**.
   - Nome: por exemplo `morse`
   - Marque **Public** → **Create repository**.
3. Na página do repositório, clique em **uploading an existing file**.
4. Arraste para lá **todo o conteúdo desta pasta** (index.html, manifest.webmanifest, sw.js e a pasta icons).
   Os arquivos precisam ficar na raiz do repositório, não dentro de uma subpasta.
   Clique em **Commit changes**.
5. Vá em **Settings** → **Pages**.
   Em "Branch", escolha **main** e a pasta **/ (root)** → **Save**.
6. Espere 1 a 2 minutos. O endereço do app aparece no topo dessa página, algo como:
   `https://SEU-USUARIO.github.io/morse/`

Esse é o link que você manda no WhatsApp.

## Como a pessoa instala

- **Android (Chrome):** abre o link e toca em "Instalar app" (no aviso do Chrome ou no botão
  "Instalar app no celular", nas configurações do app). Também dá pelo menu ⋮ → "Instalar app".
- **iPhone (Safari):** abre o link → botão Compartilhar → "Adicionar à Tela de Início".
  Precisa ser no Safari. No iPhone, com o botão de silencioso ligado, o som pode não tocar.

Depois de instalado, o app abre em tela cheia, com ícone próprio, e funciona sem internet.

## Atualizar o app depois

1. Suba o novo `index.html` no mesmo repositório (Add file → Upload files).
2. Em `sw.js`, troque `morse-v1` por `morse-v2` (depois v3, e assim por diante) e suba também.
3. Quem já instalou recebe a versão nova na próxima vez que abrir o app com internet.

O progresso de cada pessoa (acertos, letras dominadas) fica salvo no próprio celular dela.
