# Boodschappen

Een supersimpele gedeelde boodschappenlijst voor iPhone en Android.

## 1. Firebase instellen (eenmalig, ~5 minuten)

Firebase is gratis en zorgt dat jullie telefoons dezelfde lijst zien.

1. Ga naar https://console.firebase.google.com en log in met een Google-account.
2. Klik **Project maken**, noem het `boodschappen` (Google Analytics mag uit).
3. Links: **Build → Firestore Database → Database maken**. Kies locatie `europe-west`, start in **productiemodus**.
4. Tabblad **Regels**: vervang alles door de inhoud van `firestore.rules` en klik **Publiceren**.
5. Tandwiel → **Projectinstellingen** → onderaan het `</>` (web)-icoon → app registreren.
   Je krijgt een stukje `firebaseConfig`. Neem `apiKey`, `authDomain`, `projectId` en `appId` over in `config.js`.

(Die sleutels zijn niet geheim: ze staan altijd in een web-app. De beveiliging zit in de regels en de geheime link.)

## 2. Gebruiken

- Open de app. Er wordt automatisch een lijst gemaakt.
- Tik **Deel** en stuur de link naar je partner. Wie de link heeft, ziet en bewerkt dezelfde lijst.
- Zet hem op je beginscherm:
  - iPhone (Safari): Delen → *Zet op beginscherm*
  - Android (Chrome): ⋮ → *Toevoegen aan startscherm*

Bewaar de link goed: dat is de sleutel tot jullie lijst.
