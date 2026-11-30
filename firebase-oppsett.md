RUSH BURSDAGSSKJERM – RETTET PAKKE

Last opp filene direkte til roten av GitHub-repositoryet:
index.html (TV-skjerm), admin.html (kontrollside), firebase-config.js (Firebase-innstillinger).
README.txt, firebase-oppsett.md og christmas-bg.webp følger med som hjelp/ressurs.
Ikke legg filene i en undermappe.

TV: https://joachim-dev-bit.github.io/Rush-bursdagsskjerm/
Kontroll-PC: https://joachim-dev-bit.github.io/Rush-bursdagsskjerm/admin.html

Logg inn på kontrollsiden med administratorens e-post og passord. Der legger du inn både navn og alder. TV-en logger inn anonymt og viser oppdateringer automatisk.
Firebase Authentication må ha Email/Password og Anonymous aktivert. Authorized domains må inneholde joachim-dev-bit.github.io. Realtime Database Rules må gi lesing til innloggede brukere og skriving kun til administratorens UID.

TV-siden viser nå en synlig feilmelding nederst hvis Firebase ikke kobler til.
