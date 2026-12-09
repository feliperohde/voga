# Voga site

The public home of Voga, published as the GitHub repository `feliperohde/voga`: the site in `site/` (GitHub Pages, https://feliperohde.github.io/voga/) and the app's versions in its Releases. The app's source code is **not** here and must never be: it lives in the app repo (`../voga`), public at https://github.com/feliperohde/voga-app under the GPL-3.0. This repo has to stay public, because the app's updater reads `https://github.com/feliperohde/voga/releases/latest/download/latest.json` and people download the installers (Mac `.dmg`, Windows setup `.exe`, Linux `.deb` and AppImage) from the same releases.

`design.md` is the design system (tokens, type, layout). Read it before changing styles.

## Stack

- Plain static files, no build: `site/index.html`, `site/styles.css`, `site/main.js`. One page, in Brazilian Portuguese.
- Fonts are served by the site (`site/fonts/`, Source Serif 4, Source Sans 3 and Source Code Pro, latin subset, OFL): no Google Fonts and no analytics, so the only third party a visitor's browser talks to is GitHub's API.
- `.github/workflows/pages.yml` publishes `site/` on every push to `main` that touches it. In the repository settings, Pages › Source must be "GitHub Actions".

## Commands

- Preview: `python3 -m http.server -d site 8080`, then http://localhost:8080.
- Screenshots of the app: in the app repo `cd frontend && pnpm build:mock`, then here `node scripts/screenshots.mjs ../voga/frontend/out-mock [claims map live home compare]`. It serves the demo itself, in Portuguese, in both themes, and writes `site/screenshots/{name}-{light|dark}.webp` (1440×900 at 2x). Before each view it sets what is open in the app (`voga.context` in localStorage): the demo's politics investigation (`inv-demo`) for claims, map and live, nothing for Home, and `inv-demo` with the mayor's `inv-prefeita` for the comparison. The Map's layout differs on every load: the script finds the biggest company on the canvas, opens its panel and asks for its public data. The live view starts a session and waits for the demo's scripted debate.
- Release: see below.

## Publishing a version

In the app repo, bump the version and write its `RELEASE_NOTES.md` entry (the app's CLAUDE.md says how), then `cd frontend && pnpm tauri:build` (the standard build, named Voga, signs the updater files with `~/.voga/updater.key`) for the Mac, and push the tag to the app repo (`git tag v<version> && git push origin v<version>`): its GitHub Actions workflow (`.github/workflows/build.yml`) builds Windows and Linux with Vulkan, signed with the same key (the `TAURI_SIGNING_PRIVATE_KEY` secrets of feliperohde/voga-app). Wait for it to pass. Then, here:

```bash
node scripts/release.mjs ../voga --dry-run   # checks the files, prints the gh command
node scripts/release.mjs ../voga             # creates the release (needs gh auth login)
```

It uploads `target/release/bundle/dmg/Voga_<version>_aarch64.dmg`, `bundle/macos/Voga.app.tar.gz` + `.sig`, the tag's last successful Actions build in feliperohde/voga-app (`Voga_<version>_x64-setup.exe` + `.sig`, `Voga_<version>_amd64.deb`, `Voga_<version>_amd64.AppImage` + `.sig`; never the `.msi`: one Windows installer, which the updater also uses) and the `latest.json` made by the app's `scripts/generate-update-manifest-github.js` (darwin-aarch64, windows-x86_64, linux-x86_64), with the release notes as the body and as the updater's notes: every `RELEASE_NOTES.md` entry since the last version released here, as the computers update from it (0.5.0 and 0.5.1 went only to the phone). The Actions files are downloaded once per build (`$TMPDIR/voga-ci-<run id>`), so the real run after `--dry-run` reuses them. It refuses a version without all three systems: a `latest.json` missing one leaves that system's installs without updates. It refuses when the `.app` in `bundle/macos` is another version (the `bundle/dmg` folder keeps old builds) and when the tag is already released: a published version is never replaced, people and the updater already point at it.

The site needs no change for a new version: `main.js` asks GitHub's API for the latest release and points every `data-download="windows|mac|deb|appimage"` link at that system's file. No system comes first or is guessed: the header's and the hero's download buttons open a menu of the four (`details.download-menu`; on phones the menu lists them under the sections), each with what it needs and its size, and the Instalar step has a button per file. Systems are always listed Windows, Mac, Linux. The version and date go under the hero buttons. Without JavaScript, with no release yet (404) or when the API refuses (60 requests an hour per visitor's IP), the links keep their `href`, the releases page, and the line under the buttons says so.

## Content rules

- Brazilian Portuguese, for people who follow politics, not developers. Say what the app does with the app's own names for things (Início, Visão geral, Promessas, Mapa, Ao vivo, Fontes, Perguntar, Jornal, Comparação, Acompanhamentos, Acompanhar uma cidade, Sinais para conferir, Alertas).
- No em dash. None of: poderoso, revolucionário, inteligente, fácil, simples, incrível, or their English equivalents. No marketing numbers, no testimonials. Buttons name the action ("Baixar para Mac", "Ver como instalar").
- Voga never presents a finding as fact: write "possível contradição", "sugestão", "você confirma". It is the app's core rule.
- Never write that data never leaves the computer. The "Seus dados" table lists every place something goes, from the app's code: the sources' sites and services (with the Tesouro Nacional's SICONFI, for the list of cities and each one's budget, IBGE, to find a mayor's city, and the transparency portals of São Paulo, Minas Gerais, Espírito Santo and Bahia), the news sites (their pictures), Bing News and YouTube (the followed names), minhareceita.org (CNPJs), the CGU and the State of São Paulo (sanctions lists), Hugging Face and GitHub (model and yt-dlp downloads), GitHub (update check), and only if set up, the connected AI provider, Brave Search or SearXNG, and flowsint (Docker pulls its images from Docker Hub and GitHub's registry; a flowsint server gets the graph of confirmed facts). Update the table when the app starts talking to something new: `grep -rhoE 'https?://[A-Za-z0-9.-]+' frontend/src-tauri/src` in the app repo lists the hosts.
- Screenshots come only from the app's demo (`pnpm build:mock`), whose people, parties, companies and outlets are fictional. Never show a real politician. The example in the hero uses the demo's Marina Exemplo and is labeled as an example.
- Since 0.4.0 every feature is free from the first day, with no trial and no license key: never write about either.
- The app's code is linked at https://github.com/feliperohde/voga-app: in the FAQ ("O código do Voga é aberto?"), under "Seus dados" (so anyone can check the table) and in the footer.
- Contact is only through the repository's GitHub issues (no email on the site for now). The Mac app is signed and notarized by Apple, so the install steps have no Gatekeeper workaround: only macOS's "app downloaded from the internet" prompt on the first open. The Windows installer has no code signature yet, so its step explains SmartScreen ("Mais informações", then "Executar assim mesmo"); remove that when it is signed.
- Systems: Mac with Apple Silicon, Windows 10 and 11 (64 bits), Linux 64 bits (Ubuntu 22.04's glibc or newer). On Windows and Linux the built-in models and Whisper run on the GPU through Vulkan, else on the processor. The computer's sound in live sessions: macOS 14.2+ and Windows; Linux has only the microphone.

## Still pending

- If the site moves to its own domain: `canonical`, the `og:` URLs and the JSON-LD in `index.html`, and the install link in `scripts/release.mjs`.
