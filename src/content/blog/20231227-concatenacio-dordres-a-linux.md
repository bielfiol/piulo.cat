---
title: "Concatenació d’ordres a Linux"
description: "Com concatenar ordres a Linux?"
pubDate: "Dec 27 2023"
author: "Biel Fiol Garí"
heroImage: '../../assets/terminal.png'
---

## Caràcter `|`

Amb el caràcter `|` podem fer que la sortida de la primera ordre es converteixi en entrada de la segona.

```bash frame="none"
ordre1 | ordre2
```

Per exemple:

```bash frame="none"
ls | more
dpkg --list | grep gnome
```

## Caràcter `&`

En aquest cas farà que les ordres s’executin alhora.

```bash frame="none"
ordre1 & ordre2
```

També podem fer servir `&` per executar una ordre i que el procés s’executi mentre seguim treballant a la terminal.

```bash frame="none"
ordre &
```

## Caràcters `||`

Amb `||` la segona ordre s’executarà si ha fallat la primera ordre.

```bash frame="none"
ordre1 || ordre2
```

## Caràcters `&&`

La segona ordre sols s’executarà si la primera ordre acaba amb èxit.

```bash frame="none"
ordre1 && ordre2
```

Exemple:

```bash frame="none"
sudo apt update && sudo apt upgrade
```

## Caràcter `;`

Amb `;` la segona ordre s’executarà independentment que la primera ordre hagi tengut èxit o no.

```bash frame="none"
ordre1 ; ordre2
```
