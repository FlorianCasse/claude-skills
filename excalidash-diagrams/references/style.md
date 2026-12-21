# Lisibilité et thème itq

Appliquer ces pratiques à la vue choisie, puis vérifier son rendu à la taille où
elle sera projetée. Le guide appartient au skill ; le serveur garde les valeurs
du thème et, à terme, le contrôle automatique.

## Charte

| Usage | Valeur |
| --- | --- |
| Composants, contours et texte sombre | Navy `#04055A` |
| Accent unique : élément ou chemin mis en avant | Corail `#FF4F41` |
| Zone secondaire claire | Bleu clair `#CDE3F7` |
| Fond de zone principale | `#EEF5FC` |
| Liaisons neutres | Navy ou gris `#535353` |
| Texte sur fond sombre | Blanc `#FFFFFF` |
| Traits et remplissage | 1 px, `roughness: 0`, `fillStyle: "solid"` |
| Rectangles | Arrondi de 8 px au plus : `roundness: {"type":3,"value":8}` |
| Police | Titillium Web, sans empattement |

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

Sur `main`, le thème ne porte pas encore les défauts de style de #41. Passer les
propriétés explicites aux squelettes `add`, puis retoucher les textes liés si
nécessaire. Les façades ont leur propre gabarit : ne pas arrondir leurs ports ni
redimensionner séparément leurs ancres pour imiter une boîte logique.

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
Quand les quatre réseaux d'une usine IA rendent la vue trop dense, produire
une vue par réseau plutôt que multiplier couleurs et croisements.

## Appliquer avec les outils actuels

1. Créer d'abord les rectangles de zone, puis les composants avec `patch_elements`.
   Dessiner le titre de zone comme texte libre au-dessus du cadre ; un groupe
   Excalidraw n'est pas un cadre d'export et ne crée pas un titre automatiquement.
2. Fournir `roughness`, `strokeWidth`, `fillStyle`, `roundness` et les couleurs.
   Pour le texte d'une boîte navy, récupérer son `labelId` et passer
   `properties: {"strokeColor":"#FFFFFF"}` dans une opération `patch`.
   Voir [l'exemple de création](recipes.md#créer-un-dessin).
3. Les flèches automatiques des squelettes sont directes. Pour un flux logique
   à coudes, utiliser des `points` explicites et contrôler le rendu. Pour les
   câbles entre ports de façades, utiliser le routeur `edit_faceplates`.
4. Sur `main`, les réseaux de façades sans couleur peuvent prendre le corail et
   des styles pointillés par rotation de palette. Fournir une `color` sobre à
   chaque **nouveau** réseau ; un réseau existant conserve sa couleur et son trait.
   Relever les écarts d'un dessin ancien avant toute recoloration demandée.
5. Exporter en PNG et vérifier texte, hiérarchie, marges, câbles et légende.
   La grille ou un contrôle de style ne garantissent pas la lisibilité projetée.

## Contrôles à venir (#41)

`get_style_guide` et `check_style` sont **à venir**, absents de `main` à la
vérification. Ne pas exécuter leurs exemples de spec comme des outils disponibles.
Le long guide et ses exemples restent dans ce skill ; ne pas réintroduire sa
duplication dans le serveur. Après livraison, découvrir leurs schémas effectifs.
`check_style` est prévu en lecture seule, avec des avertissements, sans correction
automatique. Continuer la relecture visuelle même si aucun avertissement ne remonte.

## Sources

- [Issue #41 : les neuf règles](https://github.com/FlorianCasse/MCPExcaliDash/issues/41).
- [Spec de style, branche de travail](https://github.com/FlorianCasse/MCPExcaliDash/blob/florian/excalidash-style/docs/specs/excalidash-style.md) : valeurs de thème et contrôle prévus ; le partage skill/serveur suit la décision de l'[issue #1](https://github.com/FlorianCasse/claude-skills/issues/1).
- [README du serveur sur main](https://github.com/FlorianCasse/MCPExcaliDash/blob/main/README.md) : comportement livré des thèmes, polices et façades.
