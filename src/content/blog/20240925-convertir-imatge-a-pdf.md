---
title: "Convertir imatge a PDF"
description: "Com podem convertir imatges a PDF?"
pubDate: "Sep 25 2024"
author: "Biel Fiol Garí"
heroImage: '../../assets/terminal.png'
---

Per convertir una imatge a PDF podem fer servir `convert` de les eines del paquet ImageMagick.

Si no el tenim instal·lat, el podem instal·lar amb:

```bash frame="none"
sudo apt install imagemagick
```

Després, per convertir la imatge a PDF, només ens queda fer servir `convert`.

```bash frame="none"
convert imatge.jpg document.pdf
```

Si volem fer un PDF amb diverses imatges n'hi haurà prou amb indicar les imatges i després el document final.

```bash frame="none"
convert imatge1.jpg imatge2.jpg imatge3.jpg fitxer_amb_totes_les_imatges.pdf
```

També podríem indicar els fitxers fent servir el comodí `*`:
```bash frame="none"
convert imatge*.jpg fitxer_amb_totes_les_imatges.pdf
```

Compte: el shell expandeix el comodí **per ordre alfabètic**, no numèric. Així, `imatge10.jpg` quedarà abans de `imatge2.jpg`.

Per evitar-ho, hi ha dues opcions:

- Posar zeros al davant als noms (`imatge01.jpg`, `imatge02.jpg`, …, `imatge10.jpg`).
- Ordenar els fitxers en ordre natural amb `sort -V`:

```bash frame="none"
convert $(ls imatge*.jpg | sort -V) document.pdf
```

Compte: `$(ls imatge*.jpg | sort -V)` no serveix si els noms tenen espais.

## Nota sobre `convert`
`convert` és obsolet a ImageMagick 7 i l'ordre recomanada és `magick`:

```bash frame="none"
magick imatge.jpg document.pdf
```