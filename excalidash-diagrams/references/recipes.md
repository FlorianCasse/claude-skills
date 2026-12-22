# Recettes MCP

Style, contrats C34/C01 et statuts #40/#44 vérifiés le 22 décembre 2026 dans le [README de main](https://github.com/FlorianCasse/MCPExcaliDash/blob/70c4fae6c376bba7f59dace785b1c28edb96db25/README.md),
la [spec de style, §8](https://github.com/FlorianCasse/MCPExcaliDash/blob/main/docs/specs/excalidash-style.md#8-prompts-et-cohérence-avec-le-skill),
la clôture de #41 et la PR #91. Le dépôt serveur est privé ; les liens nécessitent
un accès autorisé. Les autres recettes conservent leur vérification du 21 décembre
sur `bd7142d` ; les outils exposés par la connexion et leurs schémas priment.
Les exemples sont des arguments
d'outils, pas des commandes shell. Remplacer les identifiants synthétiques par
ceux réellement renvoyés ; ne pas rejouer les créations à l'aveugle.

Accès direct : [capacités](#découvrir-les-capacités-c34), [profils](#profils-mcp_profile),
[aperçu approuvé](#aperçu-et-version-approuvée-c01),
[onglets ouverts](#onglets-ouverts-c35), [police et thème](#police-et-thème),
[création](#créer-un-dessin), [façades](#façades), [câbles](#câbles-et-routage),
[flux logiques](#flux-logiques), [exports](#export-pngsvg),
[contrôle de style](#contrôler-le-style),
[téléchargement](#lien-de-téléchargement), [PowerPoint](#refresh_pptx),
[autres fonctions et statuts](#autres-fonctions-et-statuts).

## Découvrir les capacités (C34)

1. Avant de choisir une recette ou d'appeler un outil, examiner la liste d'outils
   et les schémas d'entrée **du profil courant**. Un exemple ou une spec ne prouve
   pas qu'une option est livrée. Ne transmettre que les champs publiés, avec leur
   casse exacte, leur cardinalité et leurs contraintes ; ne pas tester la prise en
   charge d'un champ en lançant une écriture.
2. Sur un serveur ancien ou dont le contrat ne peut pas être confirmé, **rester
   en lecture** : lectures disponibles, conversion sans sauvegarde et exports
   directs si leurs schémas sont connus. Préparer les modifications hors serveur
   comme brouillon ; faire vérifier la version/connexion par l'exploitant avant
   de reprendre l'édition. Le numéro MCP `0.1.0` ne suffit pas à identifier une
   révision de code. Un outil absent peut aussi être masqué par le profil.
3. [C34 / #56](https://github.com/FlorianCasse/MCPExcaliDash/issues/56) : le serveur
   actuel refuse les options inconnues avant toute écriture. `frameID`, `elementId`
   ou `frameIds` ne remplacent pas `frameId` ou `elementIds`. Les **anciens** serveurs
   pouvaient retirer ces clés et exporter tout le dessin malgré un succès ; ne
   pas s'en servir pour tester une option. Contrôler le périmètre rendu avant remise.
4. Ne pas inventer `dryRun`. Pour une écriture destructive sur le serveur actuel,
   suivre [C01](#aperçu-et-version-approuvée-c01) : `preview_changes`, accord sur
   les pertes, puis mêmes arguments avec `previewId` et `baseVersion`. Sur les
   **anciens** serveurs, ces champs pouvaient être ignorés : ils ne les sécurisent
   pas et la règle de lecture seule reste applicable. `create_drawing` attend
   les champs au premier niveau, pas un objet `scene`.

## Aperçu et version approuvée (C01)

Ce parcours est disponible dans `edit` et `full`. Il est obligatoire pour
`replace_scene`, une restauration locale par `restore_snapshot`, `write_mermaid`
en `mode:"replace"` et un `patch_elements` contenant une suppression, même d'un
élément ajouté dans le même lot. Un ajout seul n'exige pas d'aperçu.

1. Lire la scène cible, puis appeler `preview_changes` avec `drawingId` et
   `change`. Dans `change`, fournir `tool` et les arguments du changement, sans
   `drawingId`, `previewId` ni `baseVersion`. L'aperçu ne modifie pas le dessin.
2. Examiner avec l'auteur les pertes d'éléments, de liaisons et de ports, ainsi
   que les fichiers conservés. Si une liste est tronquée, consulter la scène
   complète avant accord. Appliquer aussi [C35](#onglets-ouverts-c35).
3. Après accord, appeler le même outil sur le même dessin avec **exactement les
   arguments examinés**, plus les `previewId` et `baseVersion` renvoyés. Ces valeurs
   ne sont pas à deviner ; conserver le même processus serveur entre les appels.
4. Version différente, conflit, aperçu absent ou arguments modifiés : refaire
   l'aperçu et faire approuver son résultat. Ne pas remplacer seulement la version
   par celle de l'erreur. Le serveur ne rejoue pas un remplacement approuvé sur une
   version plus récente. Relire après une réponse incertaine avant toute répétition.

Pour un remplacement Mermaid, l'aperçu reçoit par exemple :

```json
{"drawingId":"dessin-exemple","change":{"tool":"write_mermaid","mermaid":"flowchart LR\nA[Source] --> B[Destination]","mode":"replace"}}
```

Après accord, transmettre le même `mermaid` et `mode` à `write_mermaid`, avec
`drawingId`, `previewId` et `baseVersion` issus de cet aperçu.
Pour `replace_scene`, passer `change:{tool:"replace_scene", scene}` à l'aperçu,
puis `replace_scene({drawingId, scene, previewId, baseVersion})` avec le même
objet `scene` et les valeurs renvoyées. Les noms sans valeur dans ces deux
formules désignent les données conservées, pas des arguments à envoyer tels quels.

Une restauration par MCP exige un repère `local:…` et ce même parcours avec
`change:{tool:"restore_snapshot", snapshotId}`. Les snapshots backend sont
refusés par le MCP ; utiliser un repère local ou l'éditeur. Les repères locaux
ne remplacent pas une sauvegarde durable et les fichiers sont fusionnés par union.

## Profils MCP_PROFILE

`MCP_PROFILE` est une configuration du **processus serveur**, pas un argument
d'outil. Le profil n'est pas modifiable par un appel MCP.

| Profil | Outils exposés sur main | Usage |
| --- | --- | --- |
| `read-only` | 11 : `get_theme`, `check_style`, `list_faceplate_models`, `list_collections`, `list_drawings`, `get_drawing`, `mermaid_to_excalidraw`, `list_history`, `export_png`, `export_svg`, `refresh_pptx` | Consultation, contrôle, conversion sans sauvegarde et exports directs |
| `edit` (défaut) | 25, dont `create_drawing`, `write_mermaid`, `patch_elements`, `edit_faceplates`, `create_export_link` | Création et édition usuelles |
| `full` | 26, ajoute `delete_drawing` | Suppression définitive ; inutile pour ces recettes |

Un outil absent peut être exclu par le profil. Ne pas essayer de contourner
celui-ci ; proposer les opérations disponibles ou demander une connexion adaptée.
`create_export_link` est exclu de `read-only` : son stockage peut évincer un
fichier. `refresh_pptx` n'écrit pas dans ExcaliDash, il retourne une présentation.

## Onglets ouverts (C35)

Avant **tout remplacement, toute restauration ou toute suppression en cascade
par le MCP**, fermer ou recharger **tous** les onglets ExcaliDash ouverts sur ce
dessin, puis rouvrir depuis le serveur après l'opération. Cela couvre
`replace_scene`, `write_mermaid` en `mode:"replace"`, la restauration locale
par `restore_snapshot` et `patch_elements`/`delete` avec ses textes liés supprimés.
Pour une restauration backend effectuée dans l'éditeur, garder la même précaution.

1. Lire la cible complète, sa version et les éléments affectés. Préférer une
   copie de travail pour une présentation ; sur place, conserver une référence
   antérieure et faire valider les pertes. Les repères locaux sont éphémères,
   pas une sauvegarde durable.
2. Demander à l'utilisateur de laisser finir les sauvegardes locales, suspendre
   l'édition et fermer tous les onglets concernés ; s'il choisit le rechargement,
   les recharger avant l'appel et ne plus y éditer jusqu'à la réouverture finale.
   Demander aux autres éditeurs concernés de faire de même. Si l'isolement ne peut
   pas être confirmé, différer l'opération destructive et préparer le delta hors serveur.
3. Appeler `preview_changes`, faire approuver les pertes, puis écrire avec
   **les mêmes arguments** et les `previewId` et `baseVersion` renvoyés,
   selon [C01](#aperçu-et-version-approuvée-c01).
   Sur conflit, demander un nouvel aperçu et un nouvel accord ; le remplacement
   approuvé n'est pas rejoué sur une version plus récente. Sur réponse incertaine,
   relire avant de réessayer.
4. Après l'écriture et **avant toute reprise de l'édition**, faire rouvrir le dessin
   **depuis le serveur** ou recharger tous les onglets conservés. Vérifier retraits,
   ordre et valeurs avec `get_drawing` en `mode:"full"` et dans l'éditeur rechargé.
   Inspecter le PNG de la scène finale.

[Défaut amont #378](https://github.com/ZimengXiong/ExcaliDash/issues/378), reproduit
sur ExcaliDash 0.7.0 et 0.7.1 : après un PUT accepté, un onglet peut conserver un
élément absent de la scène persistée et le réintroduire lors de sa sauvegarde,
**sans erreur 409**. Un élément retiré qui revient, ou un état restauré qui ne
s'applique pas dans un ancien onglet, peut signaler ce défaut : suspendre l'édition,
fermer ou recharger les onglets et relire avant une nouvelle correction approuvée.
Une restauration peut aussi perdre face à des révisions locales
plus récentes. La chaîne démontrée concerne le PUT ; la restauration backend par
POST doit être testée séparément. Le contournement couvre les deux par précaution,
sans promettre de résoudre les éditeurs concurrents inconnus ni le défaut amont.
Voir le [README du serveur, « Onglets ouverts : risque de réapparition après une écriture »](https://github.com/FlorianCasse/MCPExcaliDash/blob/ddfbb66eed04d26d2a25a7f092f23896929558fe/README.md#onglets-ouverts--risque-de-réapparition-après-une-écriture).

## Police et thème

1. Appeler `get_theme({})` et lire les rôles actifs ainsi que le bloc `style`,
   s'il est présent. Avec `itq` v2, le serveur applique ses défauts aux créations
   Mermaid et aux squelettes `add` ; une valeur explicite garde la priorité.
   `neutral` reste le défaut, en v1 sans `style`. Le thème se choisit côté
   serveur avec `DEFAULT_THEME=itq`, pas avec `theme:"itq"` dans un export :
   l'argument `theme` des exports vaut seulement `light` ou `dark`.
2. Pour Titillium Web, l'exploitant fournit un WOFF2 autorisé dans le slot
   `FONT_LIBERATION_SANS_WOFF2`, avec `FONT_LIBERATION_SANS_NAME=Titillium Web`
   et `DEFAULT_FONT_FAMILY=9`. Cette configuration exige un redémarrage géré par
   l'exploitant. Ne pas installer de police ou redémarrer le serveur implicitement.
3. Avec le slot configuré, `fontFamily:9` est possible sur les squelettes de texte
   et les labels. Les façades prennent `DEFAULT_FONT_FAMILY` sans option MCP de
   police. Sans le fichier fourni, la famille 9 reste Liberation Sans : annoncer
   ce repli, ne pas prétendre avoir rendu Titillium Web.
4. Le SVG incorpore par défaut **tout** le fichier de police monté ; vérifier
   les droits de redistribution et préférer un sous-ensemble fourni adapté.
   `embedFonts:false` réduit le fichier mais exige la police chez le lecteur.

## Créer un dessin

1. Pour retrouver une cible, appeler `list_drawings({search:"Architecture exemple", limit:20})`
   puis `get_drawing({drawingId:"dessin-exemple", mode:"full"})`. Ne pas assimiler
   un résultat de recherche au choix de l'utilisateur si plusieurs dessins correspondent.
2. Pour un nouveau dessin vide, appeler `create_drawing` avec :

   ```json
   {"name":"Architecture exemple"}
   ```

   `collectionId` est facultatif ; utiliser un ID connu de `list_collections({})`
   si un classement est demandé. Conserver l'ID retourné. `elements` et
   `appState` omis deviennent `[]` et `{}` ; aucun argument `scene` ici.
3. Si `get_theme` contient `style` et que les schémas exposent ces champs,
   appeler `patch_elements` avec les rôles de composition :

   ```json
   {
     "drawingId":"dessin-exemple",
     "operations":[{"action":"add","elements":[
       {"id":"zone-a","type":"rectangle","role":"container","x":0,"y":40,"width":480,"height":240,"label":{"text":"Zone A","fontSize":24,"fontFamily":9}},
       {"id":"gpu-a","type":"rectangle","role":"component","x":40,"y":100,"width":160,"height":80,"label":{"text":"GPU × 4","fontSize":20,"fontFamily":9}},
       {"id":"stockage-a","type":"rectangle","role":"component","x":280,"y":100,"width":160,"height":80,"label":{"text":"Stockage","fontSize":20,"fontFamily":9}}
     ]}]
   }
   ```

4. Le serveur crée le titre du conteneur au-dessus du cadre et choisit le contraste
   des labels. `added` donne un `id` par squelette, `titleId` pour le titre du
   conteneur et `labelId` pour les textes liés des composants. Conserver ces IDs ;
   ne pas ajouter `strokeColor` dans `label`, qui accepte `text`, `fontSize`, `fontFamily`.
   `accent: true` est réservé à l'élément ou au chemin mis en avant. Les rôles
   `physical` et `logical` s'appliquent aux flèches/lignes ; `role` et `accent`
   sont refusés sur le texte libre et sous un thème sans `style`, même avec `accent: false`.
5. Conserver les IDs pour `align`, `group` ou `patch` ; ajouter au plus 100
   squelettes par opération, 500 par appel et 100 opérations par appel.
   Appeler ensuite [le contrôle de style](#contrôler-le-style) et relire [les neuf règles](style.md).

**Sans bloc `style` (`neutral`)**, ne pas passer `role` ni `accent`. Conserver les
mêmes positions mais créer le titre de zone comme texte libre au-dessus du cadre.
Pour une boîte sombre de la charte, fournir explicitement ces propriétés au
squelette rectangle :

```json
{"strokeColor":"#04055A","backgroundColor":"#04055A","fillStyle":"solid","strokeWidth":1,"roughness":0,"roundness":{"type":3,"value":8}}
```

Pour la zone, choisir un fond clair `#EEF5FC` et `strokeStyle:"dashed"`.
Après création, utiliser les `labelId` réellement renvoyés pour les labels sur
fond sombre avec `patch_elements` :

```json
{"drawingId":"dessin-exemple","operations":[{"action":"patch","ids":["label-gpu-retourne","label-stockage-retourne"],"properties":{"strokeColor":"#FFFFFF"}}]}
```

Ces IDs sont des substitutions. Les propriétés d'un `patch` ne reçoivent aucun
défaut de thème ; une scène fournie ou restaurée et les éléments existants non plus.

Une alternative pour une structure logique rapide est
`write_mermaid({mermaid:"flowchart LR\nA[Source] --> B[Destination]", create:{name:"Flux exemple"}})`.
Fournir exactement une cible : `create` **ou** `drawingId`. Sur un dessin
existant, `mode:"append"` est le défaut et place le diagramme en dessous ;
`mode:"replace"` remplace les éléments existants et exige [l'aperçu C01](#aperçu-et-version-approuvée-c01),
puis les mêmes arguments avec `previewId` et `baseVersion` approuvés.
Le style et le tracé issus du
convertisseur peuvent nécessiter des retouches : Mermaid ne garantit pas la charte.
`mermaid_to_excalidraw({mermaid:...})` convertit sans sauvegarder. Réserver
`replace_scene({drawingId, scene, previewId, baseVersion})` aux remplacements
complets voulus : `scene` contient `elements`, `appState`, `files`, comme dans
l'aperçu approuvé. Le backend fusionne les fichiers au lieu d'en garantir la suppression.
Avant un remplacement, appliquer [la procédure des onglets ouverts](#onglets-ouverts-c35).

## Façades

1. Appeler `list_faceplate_models({})`, puis
   `list_faceplate_models({model:"dell-s5232f-on"})` pour les ports exacts,
   dimensions, face et hypothèses. Ne pas inventer un modèle, un alias de port
   ou un port sur une partie non liable. Les quatre modèles de `main` sont
   `dell-z9864f-on`, `dell-s5232f-on`, `dell-powerscale-f710`, `dell-poweredge-xe9780`.
2. Appeler `edit_faceplates` pour poser les équipements :

   ```json
   {
     "drawingId":"dessin-exemple",
     "operations":[
       {"action":"place","model":"dell-s5232f-on","instance":"leaf-a","x":0,"y":0,"label":"Leaf A"},
       {"action":"place","model":"dell-poweredge-xe9780","instance":"gpu-1","x":0,"y":240,"label":"GPU 1"}
     ]
   }
   ```

3. Conserver `placed` (IDs, groupes et bornes). Une instance doit être unique,
   même après suppression ; son nom reste réservé dans la scène. L'ID d'un port
   est stable : `fp:<instance>:<port>`. Les ports sont des ancres schématiques,
   pas une certification d'emplacement ou de câblage constructeur.
4. Au plus 60 opérations et 2 000 éléments créés par appel. Les poses précèdent
   les connexions qui les visent dans la liste atomique.

### Equipment names and spacing

`place` uses `labelPosition:"auto"` by default: names go left when space and
routing allow. With tight spacing they stay above the chassis, where cables
can cross them; automatic placement does not guarantee zero overlaps.

Leave generous horizontal spacing within each row. For 640 px wide faceplates,
start around **966 px between equipment x positions**, then adjust for name
width and cable space. Follow the gap in `warnings`, for example:

> Automatic equipment names moved above the chassis to preserve routing. Leave at least 326 px between switch-a and server-1 for the name.

The reported minimum is the **gap between chassis**, not the step between their
x positions; its value and equipment names vary. If this warning appears, widen
the row and regenerate the layout, then check the result before accepting it.

Read the `edit_faceplates` output and inspect the export:

- `warnings`: spacing and routing guidance; the field can be absent.
- `routing.textCollisions`: `[]` means no detected cable crossings through names
  or other text among the inspected orthogonal cables. Entries identify
  `cableId` and `textId`; `null` means diagnostics are incomplete.
- `routing.unrouted`: existing cables that kept their old path because rerouting
  failed, with `id` and `reason`. Resolve these before approving the layout.

Missing routing diagnostics leave the check unknown.

For an existing drawing whose names are above the chassis, read `get_drawing`,
ensure there is room on the left, then use the root option `relocateLabels`:

```js
edit_faceplates({drawingId:"drawing-example", operations:[], relocateLabels:"left"})
```

`labels.moved` counts names moved; `labels.kept` lists instances preserved because
their names were manually offset or too tall for the chassis. Names already on
the left and skipped cases are omitted from `kept`. Relocation also reroutes
existing orthogonal cables: check the same diagnostics and export afterward.

## Câbles et routage

1. Préparer une matrice explicite `{instance, port} → {instance, port}` avec le
   réseau et le label utiles. Un port ne reçoit qu'un câble de façade ; ne pas
   modéliser un breakout ou un agrégat comme plusieurs câbles sur la même ancre.
2. Après les poses ci-dessus, appeler `edit_faceplates` :

   ```json
   {
     "drawingId":"dessin-exemple",
     "routing":"orthogonal",
     "operations":[
       {"action":"connect","from":{"instance":"leaf-a","port":"1"},"to":{"instance":"gpu-1","port":"osfp1"},"network":"fabric","color":"#04055A","label":"Fabric"},
       {"action":"set_state","instance":"leaf-a","ports":["10"],"state":"seen"}
     ],
     "legend":{"labels":{"title":"Légende","free":"Libre","connected":"Connecté","seen":"Vu par le voisin"}}
   }
   ```

   Les alias sont ceux du catalogue ; confirmer la compatibilité réelle avant
   de présenter cette connexion illustrative comme un plan de câblage.
   `seen` est un état déclaré, pas une observation du réseau par le MCP.
3. Le routage orthogonal est le défaut. `routing:"straight"` à la racine ou
   sur un `connect` choisit un tracé direct ; le choix sur `connect` est prioritaire.
   Le serveur calcule les ancres, sorties de châssis et couloirs : ne pas les réécrire.
   Une couleur explicite vaut pour un nouveau réseau ; un réseau existant refuse
   une couleur différente. La légende reflète les réseaux et états présents.
4. Inspecter `routing.unrouted` et l'export. Si un nouveau câble est refusé,
   agrandir le couloir plutôt que prétendre que le tracé est valide. Pour un seul
   réseau, prévoir 4 unités de marge de chaque côté et 3 entre pistes :
   60 pistes demandent au moins 185 unités. Le routeur garde son bord de sortie.
5. Après un déplacement manuel, demander le recalcul seul :
   `edit_faceplates({drawingId:"dessin-exemple", operations:[], routing:"orthogonal"})`.
   Chaque appel recalcule les câbles orthogonaux vivants et peut remplacer des
   retouches manuelles de tracé. Un câble existant impossible à router peut être
   conservé et signalé ; ce n'est pas une validation réussie.
6. Les câbles ont des IDs générés, pas d'opération `disconnect` dédiée. Une
   suppression demandée passe par `patch_elements`/`delete` après [C01](#aperçu-et-version-approuvée-c01) ; supprimer un câble
   ne recalcule pas l'état des ports. Contrôler les états après cette modification.
   Appliquer [C35](#onglets-ouverts-c35) avant toute suppression en cascade.

Avec `itq`, les nouveaux câbles, châssis et échantillons de réseau de la légende
ont un trait de 1 px. Les câbles et châssis existants gardent leur épaisseur.
Un réseau nouveau sans couleur reste plein et évite l'accent (cinq couleurs,
refus au sixième) ; une couleur explicite permet d'en ajouter davantage.

## Flux logiques

Pour relier les deux boîtes de l'exemple, sous un thème avec `style`, appeler `patch_elements` :

```json
{
  "drawingId":"dessin-exemple",
  "operations":[{"action":"add","elements":[
    {"type":"arrow","role":"logical","start":{"id":"gpu-a"},"end":{"id":"stockage-a"},"label":{"text":"1","fontSize":20,"fontFamily":9}},
    {"type":"text","x":200,"y":200,"text":"1 · Données","fontSize":20,"fontFamily":9}
  ]}]
}
```

Sous `neutral`, omettre `role` et fournir le trait explicitement :
`strokeColor:"#04055A"`, `strokeStyle:"dashed"`, `strokeWidth:1`, `roughness:0` ;
pour le texte libre, préciser aussi la couleur sombre et `roughness:0`.

Le couloir entre les rectangles va de x=200 à x=280, soit 80 unités : seul
le numéro « 1 » reste sur la flèche. La clé « 1 · Données » est un texte libre
à y=200, sous les rectangles qui finissent à y=180 ; elle ne les recouvre plus.
Inclure ce texte libre dans une sélection d'export partielle : il n'est pas lié
à la flèche. Vérifier les métriques de la police effective dans le PNG final.

Ce tracé automatique est direct, pas un routage orthogonal. Pour un coude
explicite, une `arrow` peut fournir `x`, `y` et `points`, par exemple
`{"type":"arrow","role":"logical","x":200,"y":140,"points":[[0,0],[40,0],[40,80],[80,80]]}`
sous un thème avec `style` ; sous `neutral`, reprendre le trait explicite ci-dessus.
Sans `start`/`end`, cette polyligne n'est pas liée aux boîtes. Si les boîtes
bougent, son tracé doit être revu. Le routeur de façades ne route pas ces flux.

## Contrôler le style

1. Après les écritures, appeler `check_style({drawingId:"dessin-exemple"})`.
   Disponible dans `read-only`, `edit` et `full`, cet outil lit le dessin sans
   écrire ni corriger ; les écarts sont des avertissements.
2. Exiger **`checked: true`** avant d'interpréter `warnings`. Sans cette valeur,
   le contrôle n'est pas validé : une lecture ou une validation en échec laisse
   l'état inconnu, même sans erreur MCP et avec `warnings: []`. Signaler `reason`,
   sans annoncer « conforme ». En cas d'échec, `version` et `coverage` valent
   `null` : si `get_drawing` réussit, utiliser la version de cette lecture comme
   `expectedVersion` de `export_png`, en gardant le statut automatique « inconnu ».
   Ne jamais transmettre `expectedVersion: null` : l'export attend un entier.
3. Si **`checked: true`**, lire la `version` contrôlée, `coverage` et `guidance`.
   Les règles S1/S2 portent sur grille/tailles, S3 à S5 sur couleurs/accents/trait ;
   elles excluent les
   éléments supprimés, façades, images et cadres. S6 peut examiner les légendes
   de façades, sans valider leur gabarit. Ne pas étendre cette couverture à la
   lisibilité ou à l'absence de chevauchement.
4. Si **`checked: true`**, lire `expectedWarnings` et expliquer les écarts attendus
   sans réécrire en boucle.
   `off-grid` peut être attendu pour un placement Mermaid **si sa provenance est
   connue** ; `rough` est attendu pour les défauts de création de `neutral`.
   Ne pas déduire la provenance Mermaid de la seule géométrie.
5. Si **`checked: true`**, comparer la version contrôlée à celle de `get_drawing`
   et utiliser la version contrôlée comme `expectedVersion` de `export_png`.
   Si elles diffèrent, refaire le contrôle sur la version courante.
6. Après un contrôle réussi comme après un échec, inspecter obligatoirement le PNG
   à la taille de présentation : texte, hiérarchie, contraste, croisements et légende.
   Même `checked: true` avec zéro avertissement n'est pas une validation visuelle.

Une correction décidée avec l'auteur reste une écriture ordinaire, soumise aux
précautions de la recette concernée. En profil `read-only`, proposer les corrections.

## Export PNG/SVG

1. Appeler `export_png({drawingId:"dessin-exemple", scale:2, theme:"light", transparent:false, padding:20})`.
2. Inspecter l'image MCP : labels, couloirs, contraste, légende, taille projetée.
3. Pour le fichier vectoriel, appeler
   `export_svg({drawingId:"dessin-exemple", scale:2, embedFonts:true})`.
   Le contenu `text` contient le fichier dans `base64`, à décoder ; le contenu
   `image` de cet outil est seulement l'aperçu PNG. Les exports ne modifient pas le dessin.
4. `scale` vaut 1, 2 ou 3 ; `padding` est un entier de 0 à 1000. Fournir
   éventuellement **soit** `frameId`, **soit** `elementIds` (1–1000 IDs vivants
   uniques). Un rectangle ou groupe logique n'est pas un frame. La sélection
   ajoute les textes liés, pas tous les membres d'un groupe. Un frame exporte
   ses enfants déclarés par `frameId`, pas tout ce qui est visuellement dedans.

Les erreurs de ressource image non incorporée ou de taille d'export ne se
résolvent pas en téléchargeant arbitrairement des images : réduire la vue,
sélectionner un sous-ensemble ou signaler la ressource non exportable.

## Lien de téléchargement

1. Si le profil l'expose, appeler
   `create_export_link({drawingId:"dessin-exemple", format:"svg", scale:2, embedFonts:true})`.
   `format` est obligatoire (`png` ou `svg`) ; les autres options reprennent celles
   des exports. Il n'existe pas de paramètre `delivery` sur les exports directs.
2. Lire `download.url` si présent, sinon `download.path` à résoudre avec la base
   MCP configurée connue de l'utilisateur. Ne pas inventer de base publique à
   partir d'une URL de dessin. Afficher l'échéance `expiresAt` et préciser que le
   téléchargement nécessite le Bearer distinct `DOWNLOAD_AUTH_TOKEN`, géré hors
   conversation. Ne jamais incorporer de valeur de jeton dans le lien ou le message.
3. Le stockage est en mémoire, au plus 32 fichiers/64 Mio. Expiration, éviction
   ou redémarrage invalident le lien ; la durée annoncée est une limite haute
   (300 s par défaut). Régénérer si nécessaire : le nouveau rendu lit le dessin
   **courant**, il ne récupère pas forcément la même version.

## refresh_pptx

1. Obtenir le fichier PowerPoint de l'utilisateur. Les **images** ciblées doivent
   avoir un hyperlien vers `/shared/<drawingId>` ou `/editor/<drawingId>` de la
   base ExcaliDash configurée. Un lien dans un texte séparé ne suffit pas.
2. Encoder le fichier complet en base64 standard, avec padding, sans préfixe
   `data:` ni saut de ligne, puis appeler `refresh_pptx` avec les arguments :

   ```json
   {"pptxBase64":"<base64-du-fichier-fourni>","format":"svg","scale":2,"theme":"light","transparent":false,"padding":10}
   ```

   Le champ ci-dessus est un substitut, pas un fichier de test. Si la base publique
   des hyperliens diffère de celle du backend, fournir `drawingUrlPattern` avec
   cette base **littérale**, et non une expression régulière.
3. Décoder `pptxBase64` retourné dans un nouveau fichier et examiner `refreshed`,
   `skipped` et `errors`. Une image en erreur reste inchangée ; ne pas annoncer
   que tout le deck est à jour si des erreurs subsistent. `svg` inclut un PNG
   de secours ; cet outil conserve les images en place, il ne crée pas de slides.
4. Limites principales : entrée ZIP 6 Mio (8 388 608 caractères base64), 32 dessins
   distincts, 32 Mio décompressés. La réponse peut dépasser 40 Mio ; vérifier
   que le client peut la recevoir. Pour de gros decks, renvoyer à la CLI
   `refresh-pptx` existante et à l'aide du dépôt serveur, sans inventer d'outil MCP.
   L'option `embedFonts` n'est pas un argument de `refresh_pptx` sur `main`.

## Autres fonctions et statuts

| Fonction | Statut et usage prévu |
| --- | --- |
| `set_animation`, `export_animation` | **Livrés**, #44 lot 1, dans `edit` et `full` : scénario, étapes en images (ZIP) et page HTML. Les étapes SVG sont fixes ; vidéo MP4/GIF, SVG animé et étapes PowerPoint restent **à venir**. Découvrir les schémas avant usage. |
| `FACEPLATE_IMAGES_DIR` | **Livré**, #40. Slot de catalogue en lecture seule pour images et correspondances de ports fournies par l'utilisateur, avec repli sur façade dessinée. Ce n'est ni un outil MCP ni un paramètre `place`. |
| `import-vssx` | **Livrée**, #40. CLI facultative du dépôt serveur, pas outil MCP ; lire son aide et le README avant usage. |

### Scénario d'animation explicite (#44, lot 1 livré)

`set_animation` et `export_animation` sont livrés pour le lot 1 de
[#44](https://github.com/FlorianCasse/MCPExcaliDash/issues/44) : scénario, étapes
en images et page HTML. Redécouvrir les schémas avant usage, sans inventer leur
JSON. Le plan ci-dessous reste un scénario de composition, pas une recette
d'appel. Si ces outils sont absents de la connexion, livrer le scénario textuel
et un export PNG fixe ; annoncer seulement les livrables réellement obtenus.

Choisir **six étapes au plus**, selon le trajet et la décision à raconter, sur
un dessin de présentation dédié. Ne pas retenir le scénario implicite par ordre
de création : le cas à 11 équipements étudié conduit à 26 étapes, environ **33,2 s**,
sans flux déduit, et dépasserait les 20 s vidéo de la spec examinée. Ces durées
sont des mesures et limites de cette spec, pas un contrat d'outil livré.

Exemple synthétique à adapter (omettre les étapes sans données, sans les inventer) :

| Étape | Histoire et effet envisagé | Cibles à résoudre dans la même version |
| --- | --- | --- |
| 1 | Contexte et question de décision : apparition | Titre, zones utiles et hypothèses |
| 2 | Point de départ : apparition du calcul | Boîtes de calcul et leurs textes |
| 3 | Traversée du fabric : tracé progressif | Liaisons du premier chemin confirmé |
| 4 | Trajet vers le stockage : flux orienté | Liaisons et destination, sens explicite |
| 5 | Second chemin : tracé puis surbrillance | Chemin alternatif seulement s'il est fourni |
| 6 | Décision et incertitudes : accent | Point de décision, débits/sursouscription à valider |

Pour chaque étape, noter les vrais IDs renvoyés, les ensembles de châssis/éléments
et réseaux concernés, l'effet, l'ordre, le sens du flux et la durée souhaitée.
Un pointillé seul ne définit pas un flux animé. Résoudre les cibles à la même
version et revalider après tout changement ; ne pas fusionner silencieusement
des étapes choisies. Estimer durée et taille, puis contrôler les textes à la
résolution du support avant la capture.

L'animation envisagée porte sur le dessin entier : des éléments non ciblés peuvent
rester visibles. Une sélection d'effet n'est pas un recadrage ni une expurgation ;
la copie de présentation doit contenir seulement ce qui peut être remis.
Le lot 1 permet les étapes en images pour insertion manuelle et repli fixe et
le HTML autonome pour replay/pas à pas, avec état final en mouvement réduit.
Les étapes SVG fixes ne sont pas un SVG animé. MP4/GIF, SVG animé et étapes
PowerPoint restent **à venir** ; `refresh_pptx` ne crée pas de diapositives successives.

### Usage de la CLI import-vssx (livrée)

La CLI facultative `import-vssx` et les images de façades sont livrées (#40).
Le parcours ci-dessous est un rappel de préparation ; il ne fournit pas de
commande d'import. L'utilisateur lit le README et l'aide effective dans le dépôt
serveur avant de traiter ses propres fichiers `.vssx`. Ne pas inventer de flags.

1. Lister les formes : nom, taille, images et points de connexion. L'utilisateur
   choisit une forme et un nom de modèle ; le nom du fichier n'est pas le modèle.
2. Importer l'image et produire une correspondance de ports dans le slot livré
   `FACEPLATE_IMAGES_DIR`. PNG, JPEG, BMP et EMF sont pris en charge par la CLI ;
   lire son aide pour les conversions et dépendances nécessaires.
3. Vérifier les ports proposés et les corriger si nécessaire ; le nom d'une forme
   ne suffit pas à certifier l'emplacement des ports.
4. Vérifier le calage des ancres et l'échelle commune 19 pouces/hauteur en U avant
   de mélanger façades dessinées et images. L'utilisateur vérifie ses droits d'usage.

Ne télécharger, ouvrir ou extraire aucun stencil constructeur pour illustrer
ce skill. Aucune image ni stencil n'y est fourni. La rédaction du skill n'autorise
pas à traiter des fichiers réels. Voir les décisions de l'[issue #40](https://github.com/FlorianCasse/MCPExcaliDash/issues/40).
