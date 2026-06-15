# Quiz — aplicație Android (activare cu premii)

Aplicația web React împachetată ca APK Android cu **Capacitor**. Build-ul se face automat în cloud prin **GitHub Actions** — nu ai nevoie de Android Studio sau SDK pe calculatorul tău.

## Ce face aplicația

- **Quiz** cu premii: utilizatorul trebuie să răspundă corect la toate întrebările pentru a câștiga.
- **Premiu aleatoriu** extras din stocul disponibil, cu **stoc persistent** care scade corect la fiecare câștig.
- **Confetti** la câștig.
- **Panou Admin** (acces secret: 4 tap-uri în colțul dreapta-sus → parolă `admin123`):
  - **Întrebări** — adăugare / editare / ștergere, 2–6 variante, marcare răspuns corect.
  - **Premii** — adăugare, reglare stoc cu +/−, ștergere.
  - **Design** — fundal gradient / culoare solidă / imagine, cu preview.
- **Salvare locală**: tot ce configurezi în Admin (întrebări, premii, stoc, design) rămâne salvat pe dispozitiv între deschideri.

## Cum obții APK-ul (pas cu pas)

1. Creează un repository nou pe GitHub (ex: `quiz-android`).
2. Urcă tot conținutul acestui folder în repo (inclusiv folderul `.github`).
3. La fiecare push pe branch-ul `main`, GitHub Actions construiește automat APK-ul.
   - Poți porni build-ul și manual din tab-ul **Actions → Build Android APK → Run workflow**.
4. Când build-ul s-a terminat, intră în rularea respectivă din **Actions** și descarcă artefactul **`quiz-debug-apk`** (conține `app-debug.apk`).
5. Copiază APK-ul pe telefon/tabletă și instalează-l (activează „Surse necunoscute" / „Install unknown apps").

## Modificări de conținut

Tot conținutul aplicației e în `www/index.html`. Poți edita direct acel fișier (întrebări inițiale, culori, texte) și apoi faci push — se reconstruiește un APK nou.

## Note tehnice

- APK-ul generat este **debug** (semnat cu cheia de debug) — perfect pentru sideload la evenimente/activări. Pentru publicare în Google Play e nevoie de un APK/AAB **release** semnat cu o cheie proprie (pas separat).
- `appId`: `ro.brandmotion.quiz` — îl poți schimba în `capacitor.config.json`.
- Folderul `android/` se generează automat în CI (`npx cap add android`), deci nu trebuie comis în repo.

## Parola de admin

Parola este momentan `admin123`, scrisă în `www/index.html` (caută `admin123`). Schimb-o cu ceva al tău înainte de eveniment. Reține că, fiind aplicație client-side, parola e doar o barieră ușoară — suficientă pentru a ține publicul departe de panou, nu o securitate reală.
