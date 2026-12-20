# Calendario turni

Web app per leggere il foglio turni da foto, vedere i propri turni nel calendario e cercare scambi a pari ore.

## Metterla online con GitHub Pages
1. Crea un repository pubblico chiamato `turni` su github.com.
2. "Add file" → "Upload files": carica index.html, manifest.json, sw.js, icon-192.png, icon-512.png.
3. Settings → Pages → Source: "Deploy from a branch" → branch `main`, cartella `/ (root)` → Save.
4. Dopo 1–2 minuti l'app è su https://TUO-NOME.github.io/turni/
5. Sul telefono: apri il link → Condividi → "Aggiungi alla schermata Home".

## Token per leggere le foto (gratis)
github.com → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token → Permissions: "Models" (Read-only). Incollalo nell'app in ⚙︎.
I dati restano solo sul telefono: usa "Esporta backup" ogni tanto.
