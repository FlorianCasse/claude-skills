# Lisibilité et thème itq

Appliquer ces pratiques à la vue choisie, puis vérifier son rendu à la taille où
elle sera projetée. Le guide appartient au skill ; le serveur fournit les valeurs
du thème via `get_theme` et le contrôle en lecture seule via `check_style`.

## Charte

Les valeurs effectives viennent de `get_theme({})` ; ne pas les recopier dans
chaque création quand le serveur les applique. Avec `itq`, choisir les rôles
selon leur sens :

| Usage | Choix de composition |
| --- | --- |
| Composant sombre | `role: "component"` |
| Zone claire et titre au-dessus du cadre | `role: "container"` |
| Liaison physique ou logique | `role: "physical"` ou `role: "logical"` |
| Élément ou chemin mis en avant | `accent: true`, réservé à un seul sens |
| Zone secondaire | Une teinte claire du thème |
| Police | Sans empattement ; Titillium Web si fournie par l'exploitant |

Le corail est réservé à l'accent ; le rouge n'est pas une couleur de réseau
ordinaire. Ne pas faire concurrence à l'accent avec plusieurs rouges ou couleurs
vives. Si un état de port utilise le corail, il porte déjà un sens à expliquer.
Éviter les petits textes blancs sur corail : préférer un contour ou un trait
d'accent et un texte navy sur fond clair.

`get_theme({})` donne le thème **actif** ; `itq` n'est pas le défaut garanti
(`neutral` est le défaut de `main`). `font.family` est informatif et n'applique
pas la police. Titillium Web exige une police fournie par l'exploitant dans le
slot prévu, puis la famille 9 pour les nouveaux textes : voir
[les réglages de police](recipes.md#police-et-thème).

Avec le bloc `style` d'`itq`, les créations Mermaid et les squelettes `add`
reçoivent un trait net, des contours et liaisons à 1 px et des rectangles arrondis
à 8 px au plus. Les valeurs explicites restent prioritaires. Les rôles et l'accent
sont utilisables seulement si le thème actif contient `style` ; avec `neutral`,
sans ce bloc, garder [le style explicite](recipes.md#créer-un-dessin).
Le serveur ne restyle pas les éléments existants, les scènes fournies ou restaurées,
ni les opérations `patch`. Les façades gardent leur gabarit : ne pas arrondir leurs
ports ni redimensionner séparément leurs ancres pour imiter une boîte logique.

## Les neuf règles

| Règle | Bon exemple | Mauvais exemple |
| --- | --- | --- |
| **1. Trait net et police sans empattement.** Aucun effet main levée ; `roughness: 0`. | Six nœuds au trait net, mêmes polices et tailles. | Trait tremblé, texte manuscrit et trois polices mélangées. |
| **2. Rectangles légèrement arrondis, contour fin sombre, aplats pleins.** | Boîtes navy à contour 1 px, arrondi plafonné à 8 px. | Gros contours, hachures et arrondis différents pour des unités équivalentes. |
| **3. Peu de couleurs.** Une teinte foncée, une ou deux teintes de zone, un accent. | Zones claires ; seul le chemin étudié est corail. | Chaque serveur a sa couleur ; plusieurs chemins rouges attirent simultanément l'œil. |
| **4. Hiérarchie par imbrication.** Groupes logiques en pointillé fin, fond clair, titre au-dessus du cadre. | Domaine → cluster → hôtes ; le titre « Cluster A » est au-dessus de son rectangle. | Boîtes flottantes, titre au milieu des câbles, fond saturé sur tout le domaine. |
| **5. Unités identiques en grille stricte.** Mêmes tailles et mêmes écarts. | Quatre leafs de 160 × 80, départs sur une grille de 20 et écarts constants de 40. | Leafs de 159, 166 et 172 de large, dispersés sans alignement. |
| **6. Liaisons fines à angle droit, grises ou sombres, étiquette sur la liaison.** Pointillé = logique, plein = physique. | Flux logique pointillé étiqueté « API », câble physique plein ; couloirs sans traversée de boîte. | Diagonales traversant les labels, pointillé utilisé au hasard pour distinguer des câbles physiques. |
| **7. Du blanc, des alignements stricts, une symétrie gauche/droite.** | Deux spines centrés au-dessus de deux colonnes de leafs, marges et couloirs réservés. | Tous les ports et tous les réseaux serrés dans une unique vue illisible. |
| **8. Texte court et contrasté.** Blanc sur sombre, sombre sur clair. | « GPU × 4 » en blanc sur navy ; inventaire détaillé dans une autre vue. | Paragraphe de spécifications en bleu clair sur fond blanc, police réduite pour le faire entrer. |
| **9. Légende seulement si une couleur porte un sens.** Une légende de façades peut expliquer réseaux et états des ports. | « Corail : flux étudié » ou légende dérivée des réseaux réellement présents. | « Bleu : rectangle » alors que le bleu ne distingue aucune information. |

La grille de 20, les tailles et écarts ci-dessus sont des repères de composition,
pas une exigence d'échelle physique. Une baie utilise sa propre grille en U.
Commencer par la vue de décision, puis produire les vues par réseau de
[la recette choisie](templates.md), avec leurs liaisons recalculées.

## Appliquer avec les outils actuels

1. Créer d'abord les zones, puis les composants avec `patch_elements`.
   Avec `style`, un `label` de `role: "container"` devient un titre au-dessus
   du cadre ; le serveur choisit aussi le contraste des labels de composants.
   Sans ce bloc, créer le titre libre et régler explicitement le style.
   Un groupe Excalidraw n'est pas un cadre d'export.
2. Choisir les rôles et l'accent plutôt que répéter les défauts du thème.
   Garder les valeurs explicites pour les choix particuliers ou `neutral`.
   Voir [les deux modes de création](recipes.md#créer-un-dessin).
3. Les flèches automatiques des squelettes sont directes. Pour un flux logique
   à coudes, utiliser des `points` explicites et contrôler le rendu. Pour les
   câbles entre ports de façades, utiliser le routeur `edit_faceplates`.
4. Avec `itq`, les nouveaux réseaux de façades sans couleur prennent un trait
   plein et évitent l'accent. Cinq couleurs automatiques sont disponibles ; le
   sixième réseau sans couleur est refusé. Fournir une couleur explicite si
   nécessaire ou pour stabiliser le sens des couleurs entre vues. Sous `neutral`,
   la rotation couleur/trait reste active. Un réseau existant garde son style.
5. Exporter en PNG et vérifier texte, hiérarchie, marges, câbles et légende.
   La grille ou un contrôle de style ne garantissent pas la lisibilité projetée.

## Contrôle de style

`check_style` est disponible dans les trois profils, en lecture seule. Il renvoie
des avertissements, sans correction automatique. Suivre [la recette de contrôle](recipes.md#contrôler-le-style) :
exiger `checked: true`, lire la version, la couverture et les consignes renvoyées.
Une lecture en échec laisse le style inconnu, même avec `warnings: []` ; signaler
`reason`, sans annoncer « conforme ». Un écart attendu dans `expectedWarnings`
doit être expliqué selon le contexte, sans réécriture en boucle.

S1 à S5 excluent notamment les façades ; S6 peut examiner leurs légendes. Le
contrôle ne garantit ni la lisibilité ni l'absence de chevauchement : la relecture
visuelle du PNG reste obligatoire, même sans avertissement. Les neuf règles,
les exemples et les modèles restent dans le skill.

## Sources

- [Issue #41 : les neuf règles](https://github.com/FlorianCasse/MCPExcaliDash/issues/41).
- [Spec de style sur main](https://github.com/FlorianCasse/MCPExcaliDash/blob/main/docs/specs/excalidash-style.md) : partage entre valeurs et contrôle côté serveur, composition côté skill ; voir aussi l'[issue #1](https://github.com/FlorianCasse/claude-skills/issues/1). Ce dépôt serveur est privé ; ces liens exigent un accès autorisé.
- [README du serveur sur main](https://github.com/FlorianCasse/MCPExcaliDash/blob/main/README.md) : comportement livré des thèmes, polices et façades.
