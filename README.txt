PANKAKE DELIVERY - kako da ga postavis na GitHub (besplatno)

1) Napravi nalog na github.com (ako ga nemas) i klikni "New repository".
   Ime npr. pankake-delivery, izaberi "Public", klikni "Create repository".
2) Klikni "uploading an existing file" (ili Add file > Upload files) i prevuci
   SVA TRI fajla iz ovog zip-a: index.html, three.min.js, .nojekyll
   (raspakuj zip prvo). Klikni "Commit changes".
3) Idi na Settings > Pages. Pod "Build and deployment" izaberi
   Source: "Deploy from a branch", Branch: main, folder: / (root). Save.
4) Za minut-dva igra je na:  https://TVOJE-IME.github.io/pankake-delivery/

Grafika:
- Na slabijem racunaru igra sama bira nisku grafiku.
- Rucno: dodaj #low (laksa) ili #high (jaca) na kraj linka, npr.
  https://TVOJE-IME.github.io/pankake-delivery/#low
- Ili klikni dugme "Grafika" na pocetnom ekranu.

three.min.js je biblioteka za 3D (three.js r128, MIT licenca), da igra radi i
bez interneta za skripte. Fontovi se učitavaju sa Google Fonts ako ima neta,
a ako nema, koristi se obican font.
