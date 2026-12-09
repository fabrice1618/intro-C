# Part 6: Le préprocesseur

Les directives du préprocesseur commencent par un dièse (#) et sont traitées avant la compilation.

- `#define` : définit une constante symbolique ou une macro (substitution de texte), par exemple `#define PI 3.1415`.
- `#include` : inclut le contenu d’un fichier d’en-tête (`<stdio.h>` pour les en-têtes système, `"temps.h"` pour les vôtres).
- `#ifdef` : compile le bloc suivant seulement si le symbole est défini.
- `#ifndef` : compile le bloc suivant seulement si le symbole n’est pas défini (utilisé pour les gardes d’inclusion).
- `#endif` : termine un bloc conditionnel (`#if`, `#ifdef`, `#ifndef`).
- `#pragma` : donne une instruction spécifique au compilateur (par exemple `#pragma once`, équivalent non standard des gardes d’inclusion).

