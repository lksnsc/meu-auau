# Meu AuAu! 🐶

Uma cachorrinha virtual (pitbull marrom e branca, bem agitada e um
pouquinho teimosa) pra cuidar no celular: ração, água, sachêzinho,
passeio, brincar, carinho, banho, tirar pulguinhas, vacina com
carteirinha, remedinho, dormir e os comandinhos **sentar, deitar,
pega, correr e para**.

É um **PWA**: um site que pode ser instalado na tela inicial do
celular que nem um aplicativo, com nome e ícone próprios, e que
funciona sem internet depois da primeira visita.

Não precisa de servidor, banco de dados nem conta: a cachorrinha de
cada pessoa fica salva no navegador do próprio aparelho
(`localStorage`). Quem abrir o link ganha a sua própria cachorrinha —
ninguém mexe na de ninguém.

## Como publicar no GitHub Pages (recomendado)

Passo a passo usando a conta **lksnsc**:

1. Crie um repositório **público** novo chamado **`meu-auau`**
   (botão **New** na página de repositórios).
   - ⚠️ **Não** use o repositório `lksnsc.github.io` — ele já está em
     uso com outra página. O Meu AuAu! vai num repositório separado.
2. Suba **os arquivos deste pacote na raiz** do repositório `meu-auau`
   (o `index.html` precisa ficar na raiz, não dentro de uma pasta):
   `index.html`, `app.js`, `app.css`, `manifest.webmanifest`, `sw.js`,
   `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`,
   `icon-180.png` e este `README.md`.
   - No site do GitHub: **Add file → Upload files**, arraste os
     arquivos (descompacte o ZIP antes) e confirme com
     **Commit changes**.
   - Ou pelo terminal: `git init`, `git add .`, `git commit`,
     `git branch -M main`, `git remote add origin https://github.com/lksnsc/meu-auau.git`
     e `git push -u origin main`.
3. No repositório, vá em **Settings → Pages**.
4. Em **Build and deployment → Source**, escolha
   **Deploy from a branch**; em **Branch**, escolha **`main`** e a
   pasta **`/ (root)`**; clique em **Save**.
5. Espere 1–2 minutinhos e abra o endereço final:

   **https://lksnsc.github.io/meu-auau/**

   Esse é o link pra compartilhar. 🎉

> Todos os caminhos do pacote são relativos, então ele funciona tanto
> na raiz de um domínio quanto num subcaminho como `/meu-auau/`.

## Alternativa rápida: Netlify Drop

1. Acesse **app.netlify.com/drop** no computador.
2. Arraste a **pasta** com os arquivos (ou o ZIP) pra página.
3. O Netlify gera um endereço HTTPS na hora — é só compartilhar.

## Como instalar no celular

Abra o link publicado no navegador do celular e toque no botão
**“Instalar o Meu AuAu!”** dentro do app. Se a janelinha não aparecer:

- **Android (Chrome):** menu **⋮ → Instalar app** (ou
  **Adicionar à tela inicial**).
- **iPhone (Safari):** **Compartilhar → Adicionar à Tela de Início**.

Confirme o nome **Meu AuAu!** e pronto: ela ganha um ícone só dela
na tela inicial. A instalação e o modo offline precisam que o site
esteja publicado em **HTTPS** (o GitHub Pages e o Netlify já fazem
isso automaticamente).

## Arquivos do pacote

| Arquivo | Pra que serve |
| --- | --- |
| `index.html` | A página do app |
| `app.js` / `app.css` | O aplicativo (interface e cuidados) |
| `manifest.webmanifest` | Nome, ícone e cores do app instalável |
| `sw.js` | Service worker: guarda o app pra abrir sem internet |
| `icon-*.png` | Ícones 192, 512, maskable e do iPhone |
| `README.md` | Este guia |

## Bom saber

- A cachorrinha começa chamando **Nicky** e dá pra trocar o nome
  tocando no lápis ao lado dele.
- Ela **nunca vai embora**: se ficar tristinha, é só cuidar que ela
  volta a abanar o rabinho. Com o cuidado, cresce de filhote a adulta.
- Os dados ficam só no aparelho de cada pessoa. Limpar os dados do
  navegador apaga a cachorrinha daquele aparelho.
