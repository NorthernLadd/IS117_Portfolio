# Justin Santiago’s Computer Science Portfolio

A VitePress portfolio with project case studies, a technical skills page, and a separate page for education, experience, and design coursework.

## Run locally

With Node.js and npm installed:

```sh
npm ci
npm run dev
```

## Preview a production build

```sh
npm run build
npm run preview
```

The static build is generated in `docs/.vitepress/dist`. For hosting under a repository subpath, use `npm run build -- --base /IS117_Portfolio/`. See the [VitePress deployment guide](https://vitepress.dev/guide/deploy) for host configuration.

Project and profile pages are Markdown files under `docs/`. The homepage and site styling live in `docs/.vitepress/theme/`.
