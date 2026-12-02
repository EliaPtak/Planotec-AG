# Planotec AG – Website mit Login zum Bearbeiten

## 1. Auf GitHub hochladen
1. Auf github.com ein neues Repository erstellen (z. B. `planotec-website`).
2. «uploading an existing file» wählen und den **Inhalt** dieses Ordners hineinziehen
   (index.html, admin, content, images, ANLEITUNG.md) → «Commit changes».

## 2. Mit Netlify verbinden
1. Auf netlify.com: «Add new site» → «Import an existing project» → GitHub → Repository wählen.
2. Build command leer lassen, Publish directory leer lassen (bzw. `/`) → «Deploy».

## 3. Login einrichten (einmalig)
1. In Netlify: Projekt → **Project configuration → Identity** → «Enable Identity».
2. Unter Identity → **Registration** auf «Invite only» stellen (damit sich niemand Fremdes registriert).
3. Unter Identity → **Services → Git Gateway** → «Enable Git Gateway».
4. Unter **Identity → Invite users** deine E-Mail-Adresse einladen.
5. Mail öffnen, Link klicken, Passwort festlegen.

## 4. Inhalte bearbeiten
- `https://DEINE-SEITE.netlify.app/admin/` öffnen und einloggen.
- Bereiche: Allgemein & Kontaktdaten, Startseite, Über uns, Leistungen & Gewerke, Referenzen (mit Fotos), Team (mit Fotos), Impressum & Datenschutz.
- «Publish» klicken → nach ca. 1 Minute ist die Änderung online.

## 5. Kontaktformular
- Anfragen erscheinen in Netlify unter **Forms → kontakt**.
- E-Mail-Benachrichtigung: Forms → **Form notifications** → «Add notification» → Email.

## Hinweis
- Heisst dein GitHub-Branch nicht `main`, in `admin/config.yml` die Zeile `branch: main` anpassen.
