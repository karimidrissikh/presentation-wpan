# Présentation WPAN (ANP51, CPE Lyon)

- `wpan.tex` : les slides (LaTeX Beamer)
- `images/` : photos et logos
- `wpan.pdf` : dernière version compilée

## Compiler

```
latexmk -pdf wpan.tex
```

Il faut LaTeX installé (MiKTeX sur Windows).

## Travailler à plusieurs

1. `git pull` avant de commencer.
2. Modifier une slide, compiler, vérifier le PDF.
3. `git add wpan.tex wpan.pdf`, puis `git commit -m "ce que j'ai changé"`, puis `git push`.

Prévenez le groupe avant de modifier : tout est dans un seul fichier.
