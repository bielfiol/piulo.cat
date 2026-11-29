---
title: "Reduir la mida d’un PDF (des de Linux)"
description: "Com poder reduir la mida d'un PDF?"
pubDate: "Dec 27 2023"
author: "Biel Fiol Garí"
heroImage: '../../assets/terminal.png'
---

Moltes vegades he de pujar arxius al registre digital d’administracions públiques i hi ha certes limitacions quant a la mida dels arxius (en el moment d’escriure l’entrada la limitació són 5 arxius que no poden excedir de 10 MB i el total d’arxius no pot superar els 15 MB).

```bash frame="none"
gs -sDEVICE=pdfwrite -dCompatibilityLevel=1.4 -dPDFSETTINGS=/ebook -dQUIET -dBATCH -sOutputFile=pdf_reduit.pdf pdf_original.pdf
```

## Paràmetres
- `-sDEVICE=pdfwrite`: Fa que generi un PDF nou.
- `-dBATCH`: Fa que en acabar surti de Ghostscript en lloc de seguir esperant ordres. 
- `-dQUIET`: Suprimeix els missatges a pantalla.
- `-sOutputFile=pdf_reduit.pdf`: Nom de l'arxiu PDF nou a generar.
- `-dCompatibilityLevel=1.4`: Indicam la versió del PDF resultant. Aquí hem posat la 1.4, que és compatible amb gairebé tot.

## Altres configuracions
Aquests són alguns dels valors de `-dPDFSETTINGS`:

- `/screen` (72 dpi, mida petita i qualitat dolenta)
- `/ebook` (150 dpi, qualitat mitjana)
- `/printer` (300 dpi, qualitat alta)
- `/prepress` (300 dpi, qualitat alta preservant el color)
- `/default` (quasi idèntic a `screen`, però amb una qualitat lleugerament superior)

A mi amb `/ebook` m'ha anat bé per reduir els diferents PDF amb una qualitat/mida del fitxer prou bona.

## Notes
### Sobre la  Compressió
Tota compressió implica pèrdua. Per això hem de decidir quina és la pèrdua que estam disposats a assumir o, en alguns casos, la que podem assumir.
### Signatures digitals
Òbviament, en generar un nou document PDF, les signatures existents a l'original es perden.