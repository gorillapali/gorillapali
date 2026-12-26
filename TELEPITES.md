# Telepítés iPhone-ra (ingyen, gép nélkül)

Előbb a Fájlok appban koppints a ZIP-re: kibontja egy mappába.

## A) Leggyorsabb: közvetlen feltöltés Cloudflare-re (GitHub nem kell)
1. Safariban: dash.cloudflare.com, ingyenes regisztráció.
2. Workers & Pages > Create application > Get started > Drag and drop your files
   (ha Pages / Upload assets felirat jelenik meg, azt válaszd).
3. Adj nevet (pl. gorilla-pali), és válaszd ki magát a ZIP-fájlt. Deploy.
4. Kapsz egy címet: https://valami.pages.dev

## B) GitHubbal (későbbi frissítéshez kényelmesebb)
1. github.com: New repository.
2. Add file > Upload files > choose your files: jelöld ki a kibontott mappa ÖSSZES fájlját
   (nincsenek almappák), majd Commit changes.
3. Cloudflare: Workers & Pages > Create application > Pages > Connect to Git, válaszd a tárolót.
4. Framework preset: None. Build command: üres. Build output directory: /  . Save and Deploy.

A kétféle projekt között később nem lehet átváltani, csak újat létrehozni.

## Telepítés a főképernyőre
1. Nyisd meg a pages.dev címet SAFARIBAN, és várd meg, míg betölt.
2. Megosztás gomb > Főképernyőhöz adás. Ha látod a „Megnyitás webappként” kapcsolót, legyen bekapcsolva.
3. Indítsd el az ikonról egyszer internettel. Utána repülőgép módban is próbáld ki.

## Mentés
- A haladás a telefonon tárolódik. A Safari-lapon és a főképernyős appban külön mentés van,
  ezért a telepítés után az ikonról játssz.
- Az ikon törlése vagy a webhelyadatok törlése a mentést is törli.
- Más címre (új projektre) költözve a mentés nem jön át.
