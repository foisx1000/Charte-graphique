# Charte graphique Fois 1000

Ce repo est la **seule source officielle** de la charte graphique de Fois 1000 : logos, couleurs, polices et styles des pages web.

Tous les repos de Fois 1000 viennent chercher leurs fichiers ici. On ne copie pas les logos ni les couleurs ailleurs. Comme ça, un changement fait ici se répercute partout.

**Voir la charte en images :** https://foisx1000.github.io/Charte-graphique/

---

## Couleurs

| Couleur | Code | Usage |
|---|---|---|
| Noir | `#000000` | Fond des pages |
| Blanc | `#ffffff` | Texte |
| Vert | `#23b680` | Boutons (avec texte **noir**, plus lisible que blanc) |
| Turquoise | `#44f0e0` | Sous-titres et liens |
| Lime | `#afff1b` | Accents **seulement**, en petit : pastille, chiffre clé, petit trait |

Les couleurs suivantes ne viennent pas du guide de marque. Elles ont été ajoutées pour les besoins des pages web :

| Couleur | Code | Usage |
|---|---|---|
| Gris carte | `#111111` | Fond des cartes et des champs |
| Gris bordure | `#262626` | Bordures et lignes de séparation |
| Gris bordure forte | `#3a3a3a` | Contour des champs et du bouton secondaire |
| Gris texte | `#a3a3a3` | Texte secondaire : dates, notes, intertitres |
| Rouge erreur | `#ff6b6b` | Messages d'erreur |

## Polices (Google Fonts)

| Police | Usage |
|---|---|
| **Cinzel Decorative** | Titres (en majuscules) et sous-titres (en casse normale) |
| **Montserrat** Regular | Tout le texte |
| **Montserrat** Thin | Seulement en grand (28 px et plus), sinon trop pâle à lire |

## Titres et texte

| Élément | Police | Taille | Couleur | Casse |
|---|---|---|---|---|
| Titre (`h1`) | Cinzel Decorative | 32 px (28 px au téléphone) | Blanc | MAJUSCULES |
| Sous-titre (`h2`) | Cinzel Decorative | 22 px | Turquoise | Normale |
| Intertitre (`h3`) | Montserrat Regular | 13 px, lettres espacées | Gris texte | MAJUSCULES |
| Texte | Montserrat Regular | 16 px, interligne 1,6 | Blanc | Normale |
| Petit texte | Montserrat Regular | 14 px | Gris texte | Normale |

## Boutons, cartes et accents

- **Bouton principal :** fond vert `#23b680`, texte noir, Montserrat 16 px, coins arrondis de 8 px.
- **Bouton secondaire :** fond transparent, contour gris, texte blanc.
- **Carte** (bloc d'information) : fond `#111111`, bordure `#262626`, coins arrondis de 12 px.
- **Lime :** jamais en grand. Seulement une pastille, un chiffre important ou un petit trait.
- **Écran de chargement :** fond noir, logo vert qui « respire » doucement, mot « Chargement » en Cinzel Decorative, petit trait lime qui va et vient. Voir la section « Écran de chargement » plus bas.

## Documents et diagrammes (fond blanc)

Pour ce qui s'imprime ou se partage comme fichier (diagrammes techniques, PDF, etc.), la charte s'applique sur **fond blanc** :

| Élément | Règle |
|---|---|
| Fond | Blanc `#ffffff` |
| Titre principal | Cinzel Decorative, MAJUSCULES, noir `#000000` |
| Titre de section (ex. « Legend ») | Cinzel Decorative, casse normale, noir |
| Texte (étiquettes, notes, légende, bas de page) | Montserrat Regular, noir |
| Texte secondaire (date, révision) | Montserrat Regular, gris foncé `#5c5c5c` (ajouté, hors guide de marque) |
| Traits et bordures de marque (cadre de légende, filets) | Vert `#23b680` |
| Logo | `logo-vert-sans-marge.svg` (ou `logo-noir.svg`) |

À éviter sur fond blanc :
- Du texte en vert `#23b680` : trop pâle sur blanc. Le garder pour les traits et les bordures.
- Le turquoise `#44f0e0` et le lime `#afff1b` : illisibles sur blanc.
- Montserrat Thin.

Ne suivent pas la charte : les couleurs qui ont un sens technique (fils, polarités, alertes) et les dessins d'appareils ou de produits réels.

**Toujours prévoir une police de secours**, au cas où les polices Google ne se chargent pas (sans Internet, ou quand le fichier est affiché comme une image) :
- `Montserrat, Arial, Helvetica, sans-serif`
- `Cinzel Decorative, Georgia, serif`

## Logos

Les logos sont gardés **tels que fournis**. Leurs verts (`#44c690` et `#5cff6c`) sont un peu différents de ceux de la palette : c'est voulu, on ne les modifie pas.

Toujours préférer le **SVG** (net à toutes les tailles). Le PNG sert seulement là où le SVG n'est pas accepté.

**Logos transparents** (sans fond, à poser sur une couleur) :

| Fichier | Sur quel fond |
|---|---|
| `logos/svg/logo-blanc.svg` | Fond noir (choix par défaut pour les pages web) |
| `logos/svg/logo-vert.svg` | Fond noir |
| `logos/svg/logo-vert-sans-marge.svg` | Fond noir, quand on veut le logo sans espace autour |
| `logos/svg/logo-vert-fluo.svg` | Fond noir |
| `logos/svg/logo-noir.svg` | Fond blanc ou clair |
| `logos/svg/logo-vert-autre-version.svg` | Autre tracé du logo vert, plus lourd (390 Ko). Préférer `logo-vert.svg` |
| `logos/svg/logo-vert-autre-version-sans-marge.svg` | Même chose, sans espace autour |

**Logos avec fond** (carré de couleur inclus) : le nom dit la couleur du logo, puis celle du fond.
Par exemple, `logo-blanc-fond-noir.svg` est le logo blanc sur un carré noir.

- `logo-blanc-fond-noir`, `logo-blanc-fond-vert`, `logo-blanc-fond-vert-fluo`
- `logo-noir-fond-blanc`, `logo-noir-fond-vert`
- `logo-vert-fond-blanc`, `logo-vert-fond-noir`, `logo-vert-fond-noir-2` (variante presque identique)
- `logo-vert-fluo-fond-blanc`

Les versions PNG portent les mêmes noms, dans `logos/png/` (sauf `logo-blanc-fond-vert`, `logo-vert-fond-noir-2` et les versions « sans marge » / « autre version », qui n'existent qu'en SVG).

**Adresse web d'un logo**, à utiliser dans les autres repos :

```
https://foisx1000.github.io/Charte-graphique/logos/svg/logo-blanc.svg
```

---

## Utiliser la charte dans une page web

Ajouter **une seule ligne** dans le `<head>` de la page :

```html
<link rel="stylesheet" href="https://foisx1000.github.io/Charte-graphique/fois1000.css">
```

La page prend alors automatiquement le fond noir, les polices, les titres, les boutons et les champs de la charte. Pour le reste, quelques classes sont prêtes :

| Classe | Effet |
|---|---|
| `f1000-carte` | Bloc d'information (fond gris foncé, bordure, coins arrondis) |
| `f1000-bouton` | Donne l'apparence du bouton principal à un lien |
| `f1000-bouton-secondaire` | Bouton secondaire (à ajouter sur un `button`) |
| `f1000-pastille` | Petite pastille lime |
| `f1000-accent` | Texte en lime |
| `f1000-petit` | Petit texte gris |
| `f1000-texte-mince` | Montserrat Thin en grand |
| `f1000-erreur` | Texte d'erreur en rouge |
| `f1000-logo` | Logo à la bonne taille dans un en-tête |
| `f1000-chargement` | Écran de chargement (voir plus bas) |

Exemple d'en-tête avec le logo :

```html
<img class="f1000-logo" src="https://foisx1000.github.io/Charte-graphique/logos/svg/logo-vert-sans-marge.svg" alt="Fois 1000">
```

### Écran de chargement

À montrer pendant qu'une page attend ses données. Il prend toute la hauteur de la fenêtre ; on le cache avec l'attribut `hidden` quand les données sont arrivées.

```html
<div class="f1000-chargement">
  <img src="https://foisx1000.github.io/Charte-graphique/logos/svg/logo-vert-sans-marge.svg" alt="Fois 1000">
  <div class="f1000-chargement-mot">Chargement</div>
  <div class="f1000-chargement-trait"></div>
</div>
```

On peut ajouter un petit texte dessous (classe `f1000-petit`), par exemple pour dire ce qui se charge.

Les couleurs, polices et tailles existent aussi sous forme de variables (`var(--f1000-vert)`, `var(--f1000-police-titre)`, etc.). Elles sont listées en haut de `fois1000.css`.

Ça fonctionne aussi dans les pages web Google Apps Script.

---

## Pour Claude

Quand tu crées ou modifies une page web, une interface ou un visuel pour Fois 1000, dans n'importe quel repo :

1. Lie le fichier de style avec la ligne `<link>` ci-dessus. Ne recopie pas les couleurs, les polices ni les tailles dans le code de la page.
2. Utilise les logos par leur adresse web (`https://foisx1000.github.io/Charte-graphique/logos/...`). Ne copie pas les fichiers de logo dans l'autre repo.
3. Respecte les règles de ce README : fond noir, texte blanc, boutons verts à texte noir, sous-titres turquoise, lime seulement en petit, Cinzel Decorative pour les titres, Montserrat pour le texte. Pour un document ou un diagramme sur fond blanc, suis la section « Documents et diagrammes (fond blanc) ».
4. Si un besoin n'est pas couvert par la charte (une nouvelle couleur, un nouvel élément), propose-le d'abord et ajoute-le ici, dans ce repo, plutôt que dans le projet.

---

## Modifier la charte

1. Modifier les fichiers de ce repo (couleurs et tailles : en haut de `fois1000.css`, et dans ce README).
2. Faire un commit, puis **Push origin** dans GitHub Desktop.
3. Après une ou deux minutes, toutes les pages qui utilisent la charte suivent. Un navigateur peut garder l'ancienne version quelques minutes : recharger la page au besoin.
