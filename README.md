# Rodrigo Celestino | Portfólio

Portfólio profissional single-page. React 19 + Vite + Tailwind CSS v4.

## Scripts

| Comando           | Descrição                    |
| ----------------- | ---------------------------- |
| `npm run dev`     | Servidor de desenvolvimento  |
| `npm run build`   | Build de produção em `dist/` |
| `npm run preview` | Pré-visualiza o build        |
| `npm run lint`    | Verifica o código (ESLint)   |
| `npm run format`  | Formata o código (Prettier)  |

Requer Node 20.19+ (ou 22+).

## Organização

- `src/components/layout`: Header, Footer, Container
- `src/components/ui`: componentes reutilizáveis e sem conteúdo próprio
- `src/components/sections`: seções da página
- `src/data`: todo o conteúdo editável (perfil, projetos, experiência)
- `src/hooks`: hooks reutilizáveis
- `src/styles/index.css`: Tailwind e tokens de tema
- Alias `@` aponta para `src/`

## Deploy

Vercel (configuração em `vercel.json`).
