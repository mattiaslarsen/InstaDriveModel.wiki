# Starting up with Matts template
https://replit.com/@matt/Vite-React-Starter
Validate with Run

# Install basics
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p

touch jsconfig.json

# Configure some files
..koden ligger längst ned. 
Copyed in code to jsconfig.json
Copyed in code to vite.config.js

# Installera Shadcn
~/FrontMattTemplateTake1$ npm install -g shadcn-ui@0.8.0

added 171 packages in 3s

42 packages are looking for funding
  run `npm fund` for details
~/FrontMattTemplateTake1$ shadcn-ui init
✔ Would you like to use TypeScript (recommended)? … no
✔ Which style would you like to use? › Default
✔ Which color would you like to use as base color? › Slate
✔ Where is your global CSS file? … src/index.css
✔ Would you like to use CSS variables for colors? … yes
✔ Are you using a custom tailwind prefix eg. tw-? (Leave blank if not) … 
✔ Where is your tailwind.config.js located? … tailwind.config.js
✔ Configure the import alias for components: … @/components
✔ Configure the import alias for utils: … @/lib/utils
✔ Are you using React Server Components? … no
✔ Write configuration to components.json. Proceed? … yes

✔ Writing components.json...
✔ Initializing project...
✔ Installing dependencies...

Success! Project initialization completed. You may now add components.

~/FrontMattTemplateTake1$ 

# Lägg till Shadcn UI components
npx shadcn-ui@0.8.0 add input button checkbox



# KOD SOM BEHÖVS
jsconfig.json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}

vite.config.js
import path from "path";
import react from "@vitejs/plugin-react";
import { defineConfig } from "vite";

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "./src"),
    },
  },
});


# Vitest Setup i Replit-miljö
Detta dokument beskriver hur vi konfigurerade Vitest för att köra tester mot vår backend-dev-URL i en Replit-miljö.
## 1. Installation
Först installerade vi Vitest och nödvändiga beroenden:
```bash
npm install -D vitest cross-fetch
2. Konfiguration av Vitest
Vi skapade en vitest.config.js fil i projektets rot:

import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',
    globals: true,
    setupFiles: ['./src/setupTests.js'],
  },
})
3. Setup-fil för tester
Vi skapade en src/setupTests.js fil för att konfigurera testmiljön:

import { vi } from 'vitest'
import { fetch, Request, Response } from 'cross-fetch'
// Använd cross-fetch som polyfill för fetch i testmiljön
global.fetch = fetch
global.Request = Request
global.Response = Response
// Simulera import.meta.env
import.meta.env = {
  MODE: 'test',
  VITE_BACKEND_URL_DEV: 'https://9670e842-a210-4eb8-8669-a86da0c73620-00-1n7yk76xf03th.spock.replit.dev',
  VITE_BACKEND_URL_PROD: 'https://api.example.com',
}
4. Uppdatering av package.json
Vi lade till följande scripts i package.json:

"scripts": {
  "test": "VITE_BACKEND_URL_DEV=https://9670e842-a210-4eb8-8669-a86da0c73620-00-1n7yk76xf03th.spock.replit.dev vitest",
  "test:inspect": "VITE_BACKEND_URL_DEV=https://9670e842-a210-4eb8-8669-a86da0c73620-00-1n7yk76xf03th.spock.replit.dev vitest src/api/fetchChapterList.inspection.test.js"
}
5. Skapande av inspektionstest
Vi skapade en src/api/fetchChapterList.inspection.test.js fil för att testa och inspektera API-anrop:

import { describe, it, expect } from 'vitest';
import { fetchChapterList } from './config';
import fs from 'fs/promises';
import path from 'path';
describe('fetchChapterList inspection', () => {
  it('fetches real data from backend and saves to file', async () => {
    // ... (se fullständig kod i filen)
  });
});
6. Körning av tester
För att köra testerna använder vi följande kommandon:

Kör alla tester: npm run test
Kör inspektionstestet: npm run test:inspect
7. Resultat
Inspektionstestet skapar en fil src/api/fetchChapterList.inspectionresult.txt som innehåller resultatet av API-anropet, begränsat till de första 3 kapitlen för överskådlighet.

Felsökning
Om du stöter på problem med nätverksanrop i Replit-miljön, kontrollera följande:

Se till att din Replit-app har tillgång till internet.
Verifiera att backend-URL:en är korrekt och tillgänglig.
Kontrollera CORS-inställningar på backend om nödvändigt.