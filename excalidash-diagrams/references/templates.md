# Quatre recettes paramétrées

Ces modèles composent les outils existants ; ils ne désignent pas quatre outils
MCP supplémentaires. Commencer par une vue de décision, puis ses vues par réseau.
Les détails de ports vont en annexe. Les noms et nombres ci-dessous sont
synthétiques ; remplacer les paramètres par les
entrées fournies, sans inventer de capacité matérielle.

Socle commun : découvrir les outils, `get_theme({})`, puis `create_drawing`
ou `get_drawing({drawingId, mode:"full"})`. Construire par `patch_elements`
(`add`, `align`, `group`, puis `patch`), conserver les IDs retournés et exporter
avec `export_png({drawingId, scale:2})`. Les formes exactes des opérations et le
style selon le thème actif sont dans [recipes.md](recipes.md), les neuf règles dans
[style.md](style.md). Pour les façades : catalogue, pose, puis connexion de ports.
Sur un serveur ancien, rester en lecture selon [C34](recipes.md#découvrir-les-capacités-c34).

## Construire les vues d'un même modèle

- Nommer la décision dans le titre de la première vue ; montrer les faits connus,
  les hypothèses et les données manquantes qui empêchent de trancher.
- Dériver la synthèse et chaque vue réseau d'une même entrée versionnée. Garder
  une clé d'équipement commune entre vues et annexe, avec les IDs propres à chaque
  dessin. Couleurs et ordre de légende restent stables ; ne pas additionner les
  équipements répétés entre vues comme s'il s'agissait de matériel supplémentaire.
- Construire ensuite une vue par réseau fourni (fabric, frontal/`frontend`,
  backend, gestion selon le cas). Pour VCF, baie et flux, reprendre les réseaux
  réels de l'entrée sans inventer ceux qui manquent. Une vue non documentée reste
  signalée « données manquantes », pas transformée en topologie supposée.
- Reposer les composants et recalculer les liaisons de chaque sous-ensemble.
  Un recadrage conserve les détours de la vue globale. Ne pas chercher un réglage
  serveur de minimisation des croisements : sur le cas synthétique à 11 équipements,
  la sortie au bord proche passe de 88 à 128 croisements sur une seule vue ; quatre
  vues réseau recalculées donnent 9, 2, 2 et 2. Ce sont des mesures de ce cas,
  pas une promesse pour tout dessin ([#43](https://github.com/FlorianCasse/MCPExcaliDash/issues/43)).
- Garder les matrices de ports/débits et les façades détaillées en annexe, reliées
  par les mêmes clés. Vérifier chaque export, y compris les titres et tracés ratés.

## 1. Usine IA

**Vue de décision d'abord — « Où sont les chemins redondants ; quels débits et
quelle sursouscription restent hypothétiques ? »** Montrer spine/leaf, calcul GPU
et stockage sous forme agrégée. Un second chemin n'est redondant que si ses
dépendances sont documentées ; laisser débit et sursouscription « à confirmer »
sans vitesses de liens et hypothèses de charge fournies.

**Puis vues par réseau** : fabric, frontal, backend et gestion selon l'inventaire,
chacune recomposée avec ses seules liaisons ; ne pas confondre réseau de montées
et réseau de gestion. Ports et câblage complet restent en annexe.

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
   Pour une vue câblage, garder un sens de couleur stable entre vues, avec une
   couleur explicite si nécessaire, et demander la légende dérivée.

**Vue projetable** : décision en synthèse, deux ou trois niveaux de lecture et
quantités agrégées, puis les vues réseau ; les ports détaillés restent en annexe.

**Point de contrôle** : chaque relation fournie est représentée une fois dans la
bonne vue ; quantités, unités et totaux conformes à l'inventaire ; nombre de GPU
par serveur indiqué uniquement s'il est connu ; aucun réseau omis ou implicitement
fusionné ; pas de port occupé deux fois ; IDs et débits confirmés dans la vue
physique ; export lisible en projection.

**Suffisance** : recette suffisante pour cette représentation. Aucun outil serveur
dédié nécessaire. Un équipement absent du catalogue reste une boîte logique ;
sa façade précise relève du catalogue serveur, pas d'un outil « usine IA ».

## 2. VCF

**Vue de décision d'abord — « Que reste-t-il après la perte d'un hôte, sous quelle
politique ? »** Séparer domaine de gestion et workloads, agréger les hôtes par
cluster et afficher les hypothèses vSAN et frontières NSX. Pour N hôtes de capacité
brute identique C fournie, il reste (N−1)C bruts après perte d'un hôte, avant réservations
et politique de stockage ; sans ces données, capacité utile et tenue de charge
restent indéterminées. Ce calcul ne prouve pas la disponibilité des services.

**Puis vues par réseau** : décomposer les relations fournies (gestion, stockage
vSAN, flux de workloads/NSX, par exemple), sans les assimiler à des câbles physiques.
Recalculer chaque vue ; détails d'interfaces et de ports en annexe.

**Entrées minimales** : domaines de workload, clusters par domaine, nombre
d'hôtes, rôle de gestion s'il est présent, relations NSX et vSAN attendues,
liaisons externes, réseaux et séparation logique/physique à expliquer ; capacité
par hôte, réservations et politique si un résultat chiffré est demandé. Ne pas déduire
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

**Vue projetable** : état après perte d'un hôte et limites du calcul en synthèse,
puis vues réseau avec domaines visibles et clusters agrégés « Hôtes × N » ; NSX
et vSAN lisibles sans détail par VM.

**Point de contrôle** : domaine/cluster/hôtes cohérents avec les entrées,
portée de NSX et vSAN explicite, frontières logiques non confondues avec le
physique. Le schéma ne constitue pas une validation de supportabilité VCF.

**Suffisance** : recette suffisante ; aucun outil serveur dédié nécessaire.
La validation technique de l'architecture exige ses sources, pas un générateur
de modèle qui inventerait les contraintes VCF.

## 3. Vue baie en U

**Vue de décision d'abord — « Un intervalle libre contigu suffit-il pour ce
matériel ? »** Montrer l'occupation en U et la hauteur demandée, pas seulement le
total libre. Exemple synthétique : dans 12U, U1–4 et U8–12 occupés laissent U5–7 ;
3U tiennent, 4U ne tiennent pas. Si une réservation ou une hauteur manque, le
verdict reste à valider. Les faces avant/arrière partagent la même occupation.

**Puis vues par réseau** : élévation de référence, puis brassage éclaté pour
chaque réseau fourni ; conserver les clés d'équipement et recalculer les câbles
hors de la synthèse. Les ports détaillés vont en annexe.

**Entrées minimales** : capacité `H` en U, numérotation (par défaut U1 en bas,
à confirmer si ambiguë), liste `{nom, uBas, hauteurU}`, face représentée,
réservations, hauteur du matériel à ajouter, réseaux de brassage, modèle facultatif
du catalogue et emplacements libres à montrer.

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

**Vue projetable** : intervalle libre et hauteur demandée sur la première vue,
puis brassage par réseau ; façades et ports détaillés en annexe. Une baie 42U
complète n'est pas une vue de lecture port par port.

**Point de contrôle** : inventaire complet, U libres explicites, pas de débordement
ni chevauchement, numérotation et face correctes, largeur et échelle communes,
colonne de noms lisible sans empiètement sur les équipements ou les repères U.
Ne pas certifier puissance, refroidissement, charge ou profondeur à partir du dessin.

**Suffisance** : recette suffisante pour l'occupation en U ; aucun outil serveur
dédié nécessaire. Le catalogue actuel ne couvre pas toutes les faces ni tous les
modèles ; le slot d'images est livré, mais sa configuration et les vues disponibles
doivent être vérifiées dans la connexion courante.

## 4. Flux réseau

**Vue de décision d'abord — « Quel trajet est observé, lequel reste à valider ? »**
Une source, une cible, un sens et les zones traversées ; nommer le statut de chaque
segment. Exemple synthétique : source A → service B observé à la date fournie,
puis B → stockage C à valider. Un trajet projeté n'est pas une observation.

**Puis vues par réseau** : décomposer ce trajet selon les réseaux réellement
traversés, avec les mêmes numéros d'étape et des liaisons recalculées. Les numéros
renvoient aux protocoles et ports de l'annexe ; pas de détail de ports dans la synthèse.

**Entrées minimales** : sources, destinations, zones traversées, ordre des
étapes, sens, protocole/port ou libellé métier fourni et flux à mettre en avant.
Préciser les réseaux, les segments observés (source/date) ou à valider, et si la
demande porte sur un flux logique ou du câblage physique.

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
   animée suit [six étapes explicites au plus](recipes.md#scénario-danimation-explicite-44-lot-1-livré).
   `set_animation` et `export_animation` livrent les étapes en images et la page
   HTML (lot 1) ; découvrir leurs schémas avant usage. MP4/GIF, SVG animé et
   étapes PowerPoint restent **à venir**.

**Vue projetable** : statut observé/à valider sur le parcours principal en première
vue, puis vues réseau ; quelques zones et étapes lisibles, avec les retours
dessinés seulement s'ils apportent une information.

**Point de contrôle** : sens et ordre conformes aux entrées, labels lisibles,
pas de confusion entre port de protocole et port de façade, aucune règle
pare-feu ou liaison déduite sans information fournie.

**Suffisance** : recette suffisante pour les flux fixes ; aucun outil serveur
dédié nécessaire. Le lot 1 d'animation utilise les outils génériques de #44 ;
il ne nécessite pas d'outil de modèle « flux réseau ».
