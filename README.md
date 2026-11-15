This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://next.js.org/docs/app/building-your-application/deploying) for more details.

## Deploy manual a Git

Repo remoto: `git@github.com:gustallafermrd/circuitonew.git` (rama `main`).

### 1. Sincronizar con el remoto (siempre primero)

```bash
git status
git pull --rebase origin main
```

Si `git pull` falla por cambios locales sin commitear, guardalos o descartalos
antes de continuar:

```bash
git stash            # guardar cambios temporalmente
git pull --rebase origin main
git stash pop        # recuperarlos después
```

### 2. Publicar cambios reales

```bash
git status
git add .
git commit -m "descripción de los cambios"
git push origin main
```

### 3. Forzar actualización de la API de Joomla (push vacío)

Cuando solo necesitás que se regenere/redeploye el sitio (por ejemplo, porque
cambió contenido en Joomla y no hay cambios de código), hacé un commit vacío:

```bash
git pull --rebase origin main
git commit --allow-empty -m "chore: trigger rebuild para reflejar cambios en Joomla API"
git push origin main
```

Un commit vacío dispara el webhook de deploy en Vercel/VPS igual que un commit
normal, sin modificar archivos.

### 4. Verificar antes de pushear (opcional pero recomendado)

```bash
npm run lint
npm run build
```

### Notas

- Nunca hagas `git push --force` sobre `main`.
- Si el push es rechazado (`non-fast-forward`), ejecutá `git pull --rebase origin main`
  y volvé a intentar.
- El deploy se dispara automáticamente al hacer push a `main`.
