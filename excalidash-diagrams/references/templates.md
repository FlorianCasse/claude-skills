# Quatre recettes paramétrées

Ces modèles composent les outils existants ; ils ne désignent pas quatre outils
MCP supplémentaires. Choisir la vue avant de développer l'inventaire. Les noms
et nombres ci-dessous sont synthétiques ; remplacer les paramètres par les
entrées fournies, sans inventer de capacité matérielle.

Socle commun : découvrir les outils, `get_theme({})`, puis `create_drawing`
ou `get_drawing({drawingId, mode:"full"})`. Construire par `patch_elements`
(`add`, `align`, `group`, puis `patch`), conserver les IDs retournés et exporter
avec `export_png({drawingId, scale:2})`. Les formes exactes des opérations et le
style explicite sont dans [recipes.md](recipes.md), les neuf règles dans
[style.md](style.md). Pour les façades : catalogue, pose, puis connexion de ports.

## 1. Usine IA

**Entrées minimales** : nombre de spines et de leafs, serveurs GPU et stockage
(ou groupes et quantités), appartenance aux réseaux `fabric`, `frontend`,
`backend`, `gestion`, matrice des relations et chemin à expliquer. Pour une vue
physique : modèles du catalogue et matrice des ports/débits confirmés. Le sens
de chaque réseau est celui fourni par l'utilisateur, pas une topologie présumée.

**Recette** :

1. Paramétrer `S` spines, `L` leafs et les listes de groupes GPU et stockage.
   Conserver pour chaque groupe son nom, sa quantité et son unité (serveurs GPU,
   nœuds de stockage, baies…) quand elles sont fournies ; conserver aussi le
   nombre de GPU par serveur s'il est connu. Définir largeur de boîte `w`,
   hauteur `h`, écart `g` et marge de zone `m`. Poser les spines en rangée,
   les leafs dessous, puis GPU et stockage dans des zones distinctes. Utiliser
   `x = x0 + i × (w + g)` et une même taille par catégorie.
2. Ajouter les zones et boîtes avec `patch_elements({drawingId, operations})`.
   Deux groupes de quatre serveurs donnent « Serveurs GPU × 8 » ou « 2 groupes
   de 4 serveurs GPU ». Indiquer les GPU par serveur seulement si ce nombre
   est fourni. Si seule la quantité de groupes est connue, écrire « Groupes de
   serveurs GPU × 2 — taille non précisée ». Appliquer la même distinction au
   stockage : « Nœuds de stockage × 6 » ou « 2 groupes de 3 nœuds de stockage »,
   selon les entrées. Ne pas additionner des quantités d'unités différentes.
   Réserver des couloirs entre rangées, séparer gestion et trafic de données.
3. Tracer seulement les relations de la matrice : flèches logiques par `add`
   avec `label.text` portant le réseau ; en physique, appeler
   `list_faceplate_models`, puis `edit_faceplates` avec `place` et `connect`.
   Ne pas déduire un maillage complet, une redondance ou un débit du seul nom spine/leaf.
4. Garder le chemin étudié en corail ; les autres restent navy/gris et sont nommés.
   Pour une vue câblage, fournir une couleur sobre explicite par réseau et demander
   la légende dérivée. Découper en vues fabric/frontend/backend/gestion si nécessaire.

**Vue projetable** : une vue logique avec quatre zones réseau identifiables,
deux ou trois niveaux de lecture et des quantités agrégées ; les ports détaillés
vivent dans des vues de câblage séparées.

**Point de contrôle** : chaque relation fournie est représentée une fois dans la
bonne vue ; quantités, unités et totaux conformes à l'inventaire ; nombre de GPU
par serveur indiqué uniquement s'il est connu ; aucun réseau omis ou implicitement
fusionné ; pas de port occupé deux fois ; IDs et débits confirmés dans la vue
physique ; export lisible en projection.

**Suffisance** : recette suffisante pour cette représentation. Aucun outil serveur
dédié nécessaire. Un équipement absent du catalogue reste une boîte logique ;
sa façade précise relève du catalogue serveur, pas d'un outil « usine IA ».

## 2. VCF

**Entrées minimales** : domaines de workload, clusters par domaine, nombre
d'hôtes, rôle de gestion s'il est présent, relations NSX et vSAN attendues,
liaisons externes et séparation logique/physique à expliquer. Ne pas déduire
une architecture ou des minima de support d'une simple version VCF.

**Recette** :

1. Paramétrer la liste `domaines[{nom, clusters[{nom, hotes}], nsx, vsan}]` et
   les relations fournies. Avec `patch_elements`/`add`, créer un rectangle clair
   par domaine, des rectangles pointillés par cluster et des composants hôtes
   de même taille à l'intérieur. Placer les titres au-dessus de leurs cadres.
2. Ajouter NSX et vSAN à leur portée réelle : zone partagée si fournie, composant
   ou annotation de cluster sinon. Ne pas dessiner NSX comme un câble matériel
   ni vSAN comme une baie externe par défaut.
3. Ajouter les relations logiques en flèches pointillées, étiquetées ; garder les
   liaisons physiques éventuelles dans une vue distincte. Employer `group` avec
   les `ids` du domaine pour faciliter les manipulations.
4. Exporter avec `export_png` et `export_svg`. Pour un dessin existant, modifier
   les éléments ciblés avec `patch` au lieu de remplacer tous les domaines.

**Vue projetable** : une instance ou un périmètre fourni, domaines visibles,
clusters agrégés « Hôtes × N », NSX et vSAN lisibles sans détail par VM.

**Point de contrôle** : domaine/cluster/hôtes cohérents avec les entrées,
portée de NSX et vSAN explicite, frontières logiques non confondues avec le
physique. Le schéma ne constitue pas une validation de supportabilité VCF.

**Suffisance** : recette suffisante ; aucun outil serveur dédié nécessaire.
La validation technique de l'architecture exige ses sources, pas un générateur
de modèle qui inventerait les contraintes VCF.

## 3. Vue baie en U

**Entrées minimales** : capacité `H` en U, numérotation (par défaut U1 en bas,
à confirmer si ambiguë), liste `{nom, uBas, hauteurU}`, face représentée,
modèle facultatif du catalogue et emplacements libres à montrer.

**Recette** :

1. Vérifier `1 ≤ uBas`, `uBas + hauteurU - 1 ≤ H` et l'absence de recouvrement
   des intervalles. Définir une largeur commune 19 pouces **schématique** `W`
   et une échelle verticale `p` unités de dessin par U. Le bord gauche des
   châssis est `x0`, le haut de l'espace U est `y0`. Un équipement a
   `y = y0 + (H - uBas - hauteurU + 1) × p` et
   `height = hauteurU × p`. Exemple : H=42, uBas=1, hauteurU=2 → y=y0+40p.
2. Avec `patch_elements`/`add`, créer le contour de baie, les repères U en texte
   libre, les blocs d'équipement et leurs labels. Ajouter une ligne horizontale
   à chaque U si elle reste lisible. Les positions viennent de la grille U,
   pas d'un calcul de connectique.
3. Si des façades sont souhaitées, appeler `list_faceplate_models({model})` :
   les quatre modèles actuels font 640 de large et 60 unités par U. Utiliser
   `W=640`, `p=60`, puis `edit_faceplates`/`place` aux positions calculées.
   Vérifier `rackUnits` et `face` ; ne pas prétendre montrer la face opposée.
   Ne pas redimensionner séparément châssis, ancres et câbles. Un modèle absent
   reste un bloc nommé à la bonne hauteur U, sans ports fictifs.
   Réserver une colonne de noms à droite, distincte des repères U et des câbles :
   [compile.ts sur main](https://github.com/FlorianCasse/MCPExcaliDash/blob/bd7142dbc7db6e4ed397d11f0dd3f29050d70d25/src/faceplates/compile.ts#L85-L86)
   crée toujours le texte `fp:<instance>#label` à `y - 24`, même sans `label`.
   Après la pose, lire `get_drawing({drawingId, mode:"full"})` pour vérifier ces
   IDs et leurs dimensions, puis déplacer **seulement ces textes** avec
   `patch_elements`/`patch` : `properties:{x:x0 + W + 40, y:y + (hauteurU × p - hauteurTexte) / 2}`.
   Dimensionner la colonne selon la largeur des textes ; conserver châssis,
   ports et échelle U à leur place, et inclure les noms dans les exports partiels.
4. Exporter une baie entière comme référence et un détail par plage U pour la
   projection. Sélectionner les IDs d'équipements **et** leurs repères via
   `elementIds` si un export partiel est demandé. Vérifier notamment deux U
   contigus : pour deux S5232F-ON en U2 et U1 d'une baie 2U, `x0=y0=0`,
   les châssis restent à `y=0` et `y=60` ; leurs noms de hauteur 20 passent
   dans la colonne `x=680`, à `y=20` et `y=80`, au lieu de `-24` et `36`.
   Contrôler au PNG que les noms ne recouvrent ni les ports ni les U voisins.

**Vue projetable** : occupation par blocs et plages U sur une diapositive ;
façades détaillées en vues supplémentaires. Une baie 42U complète n'est pas une
vue de lecture port par port.

**Point de contrôle** : inventaire complet, U libres explicites, pas de débordement
ni chevauchement, numérotation et face correctes, largeur et échelle communes,
colonne de noms lisible sans empiètement sur les équipements ou les repères U.
Ne pas certifier puissance, refroidissement, charge ou profondeur à partir du dessin.

**Suffisance** : recette suffisante pour l'occupation en U ; aucun outil serveur
dédié nécessaire. Le catalogue actuel ne couvre pas toutes les faces ni tous les
modèles ; le slot d'images **à venir** ne doit pas être supposé disponible.

## 4. Flux réseau

**Entrées minimales** : sources, destinations, zones traversées, ordre des
étapes, sens, protocole/port ou libellé métier fourni et flux à mettre en avant.
Préciser si la demande porte sur un flux logique ou du câblage physique.

**Recette** :

1. Paramétrer `zones[]`, `noeuds[{id, zone, nom}]` et
   `flux[{source, destination, ordre, libelle}]`. Créer les zones puis les nœuds
   avec `patch_elements`/`add`, dans l'ordre gauche → droite du parcours.
2. Ajouter une `arrow` par flux avec `start:{id}`, `end:{id}`, `label:{text}`,
   `strokeStyle:"dashed"` et le style fin/net. Ces cibles lient les extrémités,
   mais le tracé automatique est direct. Pour des coudes, fournir `points`
   explicites comme dans [la recette de flux](recipes.md#flux-logiques).
3. Numéroter les libellés « 1 · API », « 2 · Stockage » si le sens de lecture
   ne suffit pas. Corail pour un seul parcours ; autres flux navy/gris.
   Pour des câbles de ports physiques, basculer vers `edit_faceplates`/`connect`.
4. Exporter le résultat fixe avec `export_png` ou `export_svg`. Une demande
   animée reste un scénario textuel tant que `set_animation` et
   `export_animation` sont **à venir** ; ne pas promettre de vidéo produite.

**Vue projetable** : un parcours principal, quelques zones et des étapes lisibles,
avec les retours dessinés seulement s'ils apportent une information.

**Point de contrôle** : sens et ordre conformes aux entrées, labels lisibles,
pas de confusion entre port de protocole et port de façade, aucune règle
pare-feu ou liaison déduite sans information fournie.

**Suffisance** : recette suffisante pour les flux fixes ; aucun outil serveur
dédié nécessaire. L'animation attend les outils génériques de #44, pas un outil
de modèle « flux réseau ».
