# 🐙 GitHub Repo Explorer

**Sign in with GitHub and browse your repositories, built with Angular 6, RxJS 6 and an Express proxy.**
GitHub OAuth login, the authenticated user's repositories sorted by creation date, and instant client-side filtering by name, description or language. Built in June 2018 as a technical challenge.

> **Status:** this is a 2018 project on Angular 6 and Node 8, kept as history. It is not maintained, its dependencies are years out of date, and the Heroku app that hosted it (`github-repository-list.herokuapp.com`) no longer exists. The design notes below describe what was done at the time, including what I would do differently now.

[![Angular](https://img.shields.io/badge/Angular-6-DD0031?logo=angular&logoColor=white)](https://angular.io)
[![License](https://img.shields.io/github/license/hebertpaziam/github-repo-explorer)](LICENSE)

---

## ✨ What it does

1. **Sign in** (`/autenticacao`): a "Logar com Github" button sends the user to GitHub's OAuth authorize page with the `public_repo` scope. The callback URL is derived from `location.protocol` and `location.host`, so the same build works locally and when hosted.
2. **Callback** (`/carregando-sessao`): reads the `?code` query parameter, exchanges it for an access token, stores the token in `localStorage` and redirects to the list. A missing code shows an error toast and sends the user back.
3. **My repositories** (`/meus-repositorios`, guarded): `GET /user/repos?sort=created` rendered as cards with name (linking to GitHub), description, forks, stars, language, license and the creation date formatted as `DD/MM/YYYY às HH:mm`. A search box filters the loaded list by name, description or language with a 400 ms debounce. "Sair" in the navbar signs out.
4. **Not found** for any other route, and toast notifications for errors and for unauthorized access.

---

## 🧠 Design decisions

These describe the choices made in 2018.

**An Express proxy so the browser only talks to its own origin.** `server.js` mounts `express-http-proxy` at `/github.com` and `/api.github.com`, forwarding to `https://github.com` and `https://api.github.com`, and `proxy.config.json` mirrors the same two rules for `ng serve`. The OAuth code-for-token exchange is a `POST` to `github.com/login/oauth/access_token`, which a browser cannot call cross-origin, so `GithubService` posts to `/github.com/login/oauth/access_token` and reads repositories from `/api.github.com/user/repos` instead. One code path in development and production, no CORS. What I would change today: the proxy forwards the request as-is, so the OAuth client secret still lives in `src/environments/` and ships in the bundle. The token exchange belongs on the server, with the secret in an environment variable.

**One service owns the session.** `GithubService` holds the token and exposes `signStatusObservable`, a `BehaviorSubject<boolean>`. It reads `localStorage` in its constructor, so a page refresh keeps the user signed in, and `signIn` / `singOut` are the only places that write the token and push a new status. The navbar subscribes to that subject to show or hide the "Sair" button; nothing else needs to know how the session is stored.

**Guard with feedback, not a silent redirect.** `AuthGuard` implements both `canActivate` and `canLoad`. When the user is not signed in it navigates to `/autenticacao` and shows a toast naming the route that required authentication, so the redirect does not look like a bug.

**The OAuth callback is a route, not a hack.** `LoadingComponent` is a real routed component that subscribes to `ActivatedRoute.queryParams`, hands the `code` to the service and shows the Octocat spinner while the exchange happens. The `redirect_uri` sent to GitHub is built from `location`, so the OAuth app only needs one callback path.

**Client-side search with RxJS.** `RepositoryListComponent` keeps the full response in `repositories` and the filtered view in `repositoriesToShow`. Keystrokes go into a `Subject`, piped through `debounceTime(400)` and `distinctUntilChanged`, and `doSearch` filters on `name`, `description` and `language` with null checks for repositories that have no description or language. No extra API calls while typing.

**Styles from scratch, organised with RSCSS.** The challenge rewarded hand-written styles, so `bootstrap-reboot.min.css` is included only as a reset and there are no Bootstrap components. Each component has its own SCSS written in RSCSS conventions: a component class (`.repository-list`), elements selected with the direct-child combinator (`> .repository`, `> .stats`) and variants prefixed with a dash (`.-forks`, `.-text`). Font Awesome supplies the icons, `vanillatoasts` the notifications and `moment` the date formatting.

**Path aliases and a shared module.** `tsconfig.json` maps `@app-services/*`, `@app-models/*`, `@app-guards/*` and `@environment`, so feature components import from stable names rather than `../../shared/...`. `SharedModule` re-exports `CommonModule`, `FormsModule` and `RouterModule` for the feature components.

**Deploy with no build step on the host.** `Procfile` runs `npm start`, which is `node server.js`: it serves `dist/` as static files, proxies the two GitHub origins and falls back to `index.html` for every other path so Angular's router handles deep links. The `dist/` folder was committed on purpose so Heroku did not have to run the Angular CLI (commit "commit dist files to publish").

---

## 🧪 Quality

Honest picture of what is in the repository:

- **Unit tests** with Karma and Jasmine, 7 spec files, one per component. They are shallow: `NO_ERRORS_SCHEMA`, stubbed `GithubService`, `Router` and `Title`, and assertions limited to instance creation and "makes expected calls". The 2018 README already said the tests were incomplete.
- **Lint and format:** TSLint with Codelyzer (`npm run lint`), a Prettier config, EditorConfig.
- **End-to-end:** the Protractor scaffold generated by the CLI is still there but was never adapted to the app.
- **No CI**, no git hooks.

```bash
npm test            # Karma (opens Chrome)
npm run lint        # TSLint
```

---

## 🚀 Getting started

The `engines` field pins **Node.js 8.11.2** and **npm 6.1.0**. The Angular 6 toolchain was built for that generation of Node; expect installation problems on current versions, so use a version manager.

You also need a GitHub OAuth App whose callback URL is `<your host>/carregando-sessao`. Put its client id and secret in `src/environments/environment.ts` (and `environment.prod.ts`). Keep in mind the warning in the design notes: these values end up in the browser bundle.

```bash
git clone https://github.com/hebertpaziam/github-repo-explorer.git
cd github-repo-explorer
npm install
npx ng serve        # http://localhost:4200, dev server with proxy.config.json
```

Build and run the Express server the way Heroku did:

```bash
npm run build       # ng build --prod into dist/
npm start           # node server.js on http://localhost:4200 (or $PORT)
npm run serve       # ng build (dev) followed by node server.js
```

---

## 🗂️ Project structure

```
server.js             # Express: static dist/, proxies to github.com and api.github.com, SPA fallback
proxy.config.json     # same proxy rules for ng serve
Procfile              # web: npm start (Heroku)
dist/                 # committed production build (see Design decisions)
src/app/
├── authentication/   # sign-in page, redirects to GitHub OAuth
├── loading/          # OAuth callback: exchanges ?code for a token
├── repository-list/  # guarded list with debounced search
├── navbar/ footer/ not-found/
├── shared/
│   ├── guards/       # AuthGuard (canActivate, canLoad)
│   ├── models/       # Repository, License
│   ├── services/     # GithubService (session + API calls)
│   └── share.module.ts
├── app.routing.ts
└── app.module.ts
```

---

## 📋 Origin

Built in June 2018 as a technical challenge. The evaluation checklist from the original README, with the status reported at the time, is kept in [CHALLENGE.md](CHALLENGE.md).

## 📄 License

[MIT](LICENSE)
