# Zdrav

Baza zdravih obrokov (zajtrk, kosilo, večerja, malica) s sliko in sestavinami ter gumbom
"Presenečenje" za naključen izbor. Vsak uporabnik ima svoje obroke. Vanilla PWA brez builda,
Supabase JS prek CDN. Struktura in nastavitev sta v `README.md`.

## Zagon in deploy

- `npm start` (= `node serve.js`) na portu **8137** (`package.json` → `config.port`, povozi `PORT`).
  `npm run icons` znova ustvari ikone.
- Deploy: GitHub Pages iz `main` (push = objava).

## Podatki

- Supabase, skupni projekt `abjnxhfxjolwwxlckkje`: tabela `jedi`, Storage bucket `jedi-slike`, RLS
  po `user_id` (`supabase/schema.sql`).
- IndexedDB je samo bralni predpomnilnik za prikaz brez povezave; dodajanje in urejanje potrebujeta
  internet.
- Ponastavitev gesla: `js/auth.js` ujame `PASSWORD_RECOVERY`. Za delovanje morajo biti naslovi
  aplikacije v Supabase Auth → Redirect URLs.

## Pravila

- **Service worker**: ob spremembi datotek povečaj `VERSION` v `sw.js` (`'zdrav-vN'`).
- Tema (svetla/temna) je v CSS spremenljivkah v `style.css`; preklop v `js/theme.js`.
