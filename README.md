# App de Hábitos

Aplicativo simples de hábitos com tema moderno, microinterações (ripple, toasts, confete), barra de progresso e autenticação local (registro/login com hash de senha).

## Rodando localmente

- Requisitos: Node.js 18+
- Instalar deps: `npm install`
- Dev server: `npm run dev`
- Build: `npm run build`

## Publicar no GitHub

1. Inicialize o repositório:
   - `git init`
   - `git add .`
   - `git commit -m "Inicial commit"`

2. Crie um repositório vazio no GitHub e copie a URL (HTTPS):
   - `git remote add origin https://github.com/<seu-usuario>/<nome-do-repo>.git`
   - `git push -u origin main` (se seu branch for `main`)

## Deploy no GitHub Pages

Existem 2 caminhos:

### A) Deploy no site do usuário (raiz)

Crie o repositório `seu-usuario.github.io` e faça push para o `main`. Em Settings → Pages, selecione Deploy from a branch: `main` / `root`. Como o site roda em `/`, caminhos absolutos funcionam.

### B) Deploy como projeto (subcaminho)

Se publicar em `https://seu-usuario.github.io/<nome-do-repo>/`, ajuste o `base` do Vite:

```js
// vite.config.js
import { defineConfig } from 'vite'

export default defineConfig({
  base: '/<nome-do-repo>/',
})
```

Depois, faça o build e publique o `dist` no branch `gh-pages`:

```bash
npm run build
git subtree push --prefix dist origin gh-pages
```

Ative Pages em Settings → Pages: Fonte: `gh-pages` / `root`.

## Observações

- Senhas são salvas com hash SHA-256 no `localStorage` (prototipagem). Para produção, use backend (JWT/OAuth) e banco.
- `.gitignore` evita subir `node_modules`, `dist` e arquivos temporários.