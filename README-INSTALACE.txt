MyLife Manager v1.8.4 – mobilní aktualizační protokol

Oprava:
- verzovaná registrace service workeru,
- automatická kontrola nové verze při každém otevření aplikace,
- jednorázové obnovení po převzetí nové verze,
- verzované odkazy na app.js, styles.css a manifest,
- nová PWA cache mylife-v1.8.4-1.

Aktualizační protokol pro každou další verzi:
1. Zvýšit VERSION v app.js.
2. Doplnit historii a Co je nového.
3. Zvýšit verze app.js, styles.css, manifestu a service workeru.
4. Změnit CACHE_VERSION.
5. Ověřit registration.update(), skipWaiting() a clients.claim().
6. Ověřit automatické Co je nového ve webové i mobilní PWA.

Na GitHubu nahraďte:
- app.js
- index.html
- styles.css
- service-worker.js
- manifest.webmanifest

GitHub popisek: v1.8.4 Mobilní aktualizační protokol
