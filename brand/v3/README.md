# SEAL — identité : le contrôle

## L'idée

SEAL fait ce que fait un scanner de contrôle : un token passe, on voit ce
qu'il contient, et on ne rend pas de verdict. L'agent de sûreté ne juge pas
le voyageur ; il montre ce qu'il y a dans la valise.

- **L'arche** est le portique du scanner.
- **Le rideau** de 14 lanières est ce que le faisceau traverse. Toutes
  longues : la marque.
- **Le wordmark** est un pochoir, comme un marquage de cargaison. Le A est
  l'arche.

## Couleurs — les fausses couleurs d'un scanner

| Rôle   | Valeur    | Usage               |
| ------ | --------- | ------------------- |
| Écran  | `#E6ECEE` | le fond             |
| Dense  | `#0E1317` | texte, wordmark     |
| Orange | `#F2801C` | le rideau, l'accent |
| Bleu   | `#1E4FD8` | l'arche             |
| Vert   | `#2F9A5B` | couleur secondaire  |
| Plomb  | `#5E6A73` | texte secondaire    |

## Typographie

- **Archivo** 800, interlettrage −3 % : titres.
- **Martian Mono** : données, étiquettes, interface.

## Fichiers

- `gen/marks.mjs` génère toutes les marques : `node gen/marks.mjs logo`.
- `logo/mark.svg` est la marque. Sous 48 px, utiliser `mark-small.svg` (5 lanières).
- `logo/avatar.svg` : photo de profil.
- `logo/lockup.svg`, `lockup-dense.svg` : marque + nom.
- Les mêmes marques en PNG (512 → 2048 px, fond transparent) sont dans `kit/logo/png/`.

Règle de ton : des faits. Jamais « scam », « rug » ni « safe ».
