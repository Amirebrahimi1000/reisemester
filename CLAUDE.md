# Reisemester – webversjonen

Reisespill for familier som installerbar nettapp (PWA) uten server eller konto.
Svar brukeren på norsk. Se `README.md` for innhold og oppsett.

- Live: https://amirebrahimi1000.github.io/reisemester/
- iPhone- og Android-appene er et eget repo: https://github.com/Amirebrahimi1000/reisemester-ios

## Bygg og kjør

```bash
npm install
npm run dev      # http://localhost:5199
npm run build    # typesjekk og bygg
```

Det finnes ingen automatiske tester her.

## Regler

- **Push til `main` publiserer nettsiden** via `.github/workflows/deploy.yml`. Spør brukeren før commit og push.
- Innholdet ligger i `src/data/`. Det deles ikke med mobilappene, som har egne filer.
- Framgangen lagres i nettleserens `localStorage` (`src/store.tsx`). Endringer i formatet må ikke slette gamle data.
- Adressen avhenger av repo-navnet. Får repoet nytt navn, må lenkene oppdateres.

## Status per 30.12.2026

Nyere arbeid er gjort i mobilappene. Webversjonen er bare på norsk og mangler blant annet
familieprofiler med bilde, lydquiz og QR-deling.

## Neste steg

- **Nytt navn** vurderes for alle versjonene, men er ikke bestemt; spør brukeren. Her står navnet i `index.html`,
  `vite.config.ts`, `src/App.tsx`, `src/screens/Journal.tsx`, `src/components/Diploma.tsx` og `README.md`.
