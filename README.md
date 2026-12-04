# DIR Distribuidora — Gurtinho Sorvetes

Site institucional da **Gurtinho Sorvetes / DIR Distribuidora Alimentícia** (sorveteria em Corumbá-MS).
Página única SSR com SEO, JSON-LD, sitemap, botões de WhatsApp e integração com redes sociais.

Construído com **React 19 + TanStack Start (SSR) + Vite 8 + Tailwind CSS 4**, e publicado em **Cloudflare Workers** (build Nitro, preset `cloudflare`).

---

## Tecnologias

| Camada | Ferramenta |
|---|---|
| UI / Roteamento | React 19, TanStack Router + TanStack Start (SSR) |
| Build | Vite 8 + Nitro (target `cloudflare`) |
| Estilos | Tailwind CSS 4, shadcn/ui |
| Deploy | Cloudflare Workers (Wrangler) |
| Gerenciador | **npm** (oficial) |

## Gerenciador de pacotes

**O gerenciador oficial deste projeto é o `npm`.** O repositório mantém
`package-lock.json` (versionado). O projeto nasceu no Lovable/Bun, mas foi
padronizado em npm para reprodutibilidade — **não use `bun.lock`** (não existe
mais no repositório). Se você preferir Bun localmente, instale-o e rode
`bun install` (ele lê o `package.json`), mas os comandos e o lockfile
referência seguem npm.

Requer **Node.js 20+**.

```bash
npm install            # instala dependências (usa package-lock.json)
npm run dev            # servidor de desenvolvimento (Vite) — abre em http://localhost:5173
npm run build          # build de produção (gera o worker em .output/)
npm run preview        # preview do build
```

## Deploy no Cloudflare Workers

O `wrangler.jsonc` aponta para o output do Nitro: worker em `.output/server/index.mjs` e
assets estáticos em `.output/public` (verificado no build de 2026-12-04).

```bash
# 1) instalar dependências
npm install

# 2) build (gera .output/server e .output/public)
npm run build

# 3) teste local do worker (mesmo runtime edge do Cloudflare)
npx wrangler dev --config wrangler.jsonc

# 4) login uma vez
npx wrangler login

# 5) build + deploy
npm run deploy            # equivale a: vite build && wrangler deploy

# deploy de preview (versão não promovida, não muda a produção)
npm run deploy:preview
```

> O `wrangler.jsonc` usa `no_bundle: true` porque o worker é um **ESM multi-arquivo**
> (o `index.mjs` importa `./_libs/*` e `./_chunks/*` em runtime). O Wrangler envia
> esses arquivos como estão, em vez de re-bundlar.

### Custom domain (importante)

O arquivo `CNAME` **não é usado pelo Cloudflare** — ele é do Lovable/Netlify.
No Cloudflare, configure o domínio próprio em:
**Workers & Pages → `dir-distribuidora` → Settings → Domains** → adicione
`dirdistribuidora.com.br`, ative **Always Use HTTPS** e crie o redirect `www → apex`
(`www.dirdistribuidora.com.br → dirdistribuidora.com.br`). O DNS do domínio precisa
apontar para o Cloudflare.

### Variáveis / Secrets

Este projeto **não usa variáveis de ambiente nem secrets** — todos os dados de
contato (WhatsApp, endereço, redes) são conteúdo editorial fixo no código.
Quando você adicionar e-mail/CRM/etc., use o template
[`.dev.vars.example`](./.dev.vars.example): crie um `.dev.vars` local
(ignorado pelo `.gitignore`) e cadastre os segredos reais no Cloudflare com
`npx wrangler secret put NOME_DA_VARIAVEL`.

### Headers de segurança / CSP

Como o Cloudflare Workers **não** usa `_headers`, os headers de segurança são
definidos no próprio worker em [`src/server.ts`](./src/server.ts)
(contraste `SECURITY_HEADERS`): `Content-Security-Policy`,
`X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`,
`X-Frame-Options`.

**CSP — por que `script-src` e `style-src` mantêm `'unsafe-inline'` (medido, não chute):**

- **`script-src 'self' 'unsafe-inline'`** — o TanStack Start injeta 3 `<script>`
  inline por página; o `stream-barrier` embute **timestamps de render**
  (`u:<Date.now()>`), então o conteúdo **difer a cada request** (medido em
  2026-12-04: dois fetches de `/` deram SHA-256 diferentes). Hash/nonce fixo é
  **inviável** porque o conteúdo varia; `'unsafe-inline'` é o meio-termo que
  ainda bloqueia origens remotas. Se o TanStack Start passar a emitir nonce,
  remova `'unsafe-inline'` e use `'nonce-...'`.

- **`style-src 'self' 'unsafe-inline'`** — `style-src` rege **atributos `style=""`**,
  não só tags `<style>`. O HTML gerado tem **zero** tags `<style>` (o CSS sai por
  um `<link>` para `/assets/*.css` — coberto por `'self'`), mas a página usa **16
  atributos `style=""`** (Tailwind `style={{...}}` na [index.tsx](src/routes/index.tsx):
  `clamp()` no logo, `var(--space-gap)` nos cards, blobs `oklch`). Sem
  `'unsafe-inline'` esses 16 seriam ignorados e o layout quebraria. Ajuste
  futuro: mover esses estilos para a folha (fora do escopo agora).

## Estrutura

```
package.json / package-lock.json   deps e lockfile (npm)
LICENSE                            GNU AGPL-3.0 (verbatim)
wrangler.jsonc                     config do Cloudflare Workers
.dev.vars.example                  template de variáveis (Workers)
CNAME                              domínio (usado só pelo Lovable; CF usa o painel)
public/            assets estáticos (favicon, og-image, robots.txt)
src/routes/        página index + handler de sitemap.xml (+ README.md explicando as rotas)
src/routes/__root.tsx    layout raiz, meta, 404, error boundary
src/server.ts      entry do worker SSR + headers de segurança
src/components/ui/       shadcn/ui
src/lib/                 utils e tratamento de erro do SSR
```

## Personalização

- **Endereço / WhatsApp / horários / redes:** edite `src/routes/index.tsx`.
- **Meta / JSON-LD / canonical / og:** seção `head` de `src/routes/index.tsx`.
- **Sitemap:** `src/routes/sitemap[.]xml.ts` (adicione as URLs novas aqui).
- **Cor / tipografia / tokens:** `src/styles.css` (Tailwind + shadcn tokens).

## Licença

Projeto licenciado sob **GNU Affero General Public License v3.0 (AGPL-3.0)**.
Veja o arquivo [`LICENSE`](./LICENSE) para o texto completo.
