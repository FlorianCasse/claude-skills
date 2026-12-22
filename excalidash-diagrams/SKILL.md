---
name: excalidash-diagrams
description: >
  Créer, modifier et présenter dans ExcaliDash des schémas d'architecture ou de
  topologie, des façades d'équipements, du câblage et des vues de baie en U,
  avec le serveur MCP ExcaliDash. Utiliser pour les architectures usine IA,
  VCF et les flux réseau, ainsi que leurs exports PNG/SVG et leur mise à jour
  dans PowerPoint.
---

# Schémas ExcaliDash

Le skill porte le savoir de composition et de lisibilité. Le serveur MCP garde
les valeurs du thème, le contrôle de style, l'accès aux dessins, la géométrie
des façades, le routage, le rendu et PowerPoint.

## Choisir les références

- Lire [references/style.md](references/style.md) pour composer ou relire un dessin :
  neuf règles, exemples bons/mauvais et charte `itq`.
- Lire [references/templates.md](references/templates.md) pour une usine IA, VCF,
  une baie en U ou des flux réseau : entrées minimales et recettes paramétrées.
- Lire [references/recipes.md](references/recipes.md) pour les appels MCP : création,
  façades, câbles, export, téléchargement, PowerPoint et profils.
- Consulter [references/examples.md](references/examples.md) pour des demandes types.

## Conduire le travail

1. Identifier le dessin cible (nouveau ou existant), le public, la question à
   trancher et le support attendu. Chaque modèle commence par une **vue de décision**
   dont le titre nomme la décision, puis ses vues par réseau ; les ports vont en annexe.
   Demander seulement les informations manquantes qui changent le résultat.
2. Découvrir d'abord les outils **et leurs schémas** exposés par le profil courant,
   puis appeler `get_theme` s'il est disponible. Ne fournir que les champs proposés :
   le serveur actuel refuse toute option inconnue avant écriture (C34), mais un
   ancien serveur peut l'ignorer et écrire quand même.
   Sur un serveur ancien ou de contrat incertain, **s'en tenir à la lecture** ;
   voir [la découverte des capacités](references/recipes.md#découvrir-les-capacités-c34).
3. Pour un dessin existant, lire `get_drawing` avant de modifier. Préserver les
   éléments hors demande ; ne remplacer la scène entière que si c'est demandé.
4. Choisir une recette et expliciter les hypothèses. Dériver synthèse et vues réseau
   de la même entrée versionnée ; recalculer les liaisons par vue, sans simple recadrage.
   Créer zones et composants avant les liaisons. Conserver les IDs pour les retouches.
   Confier façades et câbles physiques au serveur ; ne recalculer ni ports ni routes.
   For equipment name spacing, routing diagnostics and existing labels, see
   [Equipment names and spacing](references/recipes.md#equipment-names-and-spacing).
5. Appeler `check_style` après les écritures : disponible dans les trois profils,
   il lit le dessin et renvoie des avertissements, sans le corriger. Exiger
   `checked: true` ; sinon, signaler `reason` et l'état inconnu, jamais « conforme ».
   Si `checked: true`, lire `coverage`, `expectedWarnings` et `guidance`, sans
   réécrire en boucle pour un écart attendu. Comparer alors la `version` contrôlée
   à celle de `get_drawing` et l'utiliser comme `expectedVersion` du PNG.
   En cas d'échec, `version` et `coverage` valent `null` : si `get_drawing` réussit,
   utiliser sa version pour le PNG, en gardant le contrôle automatique « inconnu ».
   Ne jamais passer `expectedVersion: null`. Contrôler les neuf règles et inspecter
   ce PNG à la taille de présentation avant de livrer : le contrôle
   ne valide ni le style des façades ni la lisibilité ; voir [sa portée](references/recipes.md#contrôler-le-style).

Ne pas inventer de topologie, de débit, de port, de dimension ou de capacité
matérielle. Séparer les faits fournis des hypothèses. Une boîte logique peut
représenter un équipement absent du catalogue ; elle n'a pas de ports physiques.

Avant `replace_scene`, `write_mermaid` en `mode:"replace"`, `restore_snapshot`
ou toute suppression en cascade, demander à l'utilisateur de laisser finir les
sauvegardes, suspendre l'édition et **fermer ou recharger tous les onglets ouverts
sur ce dessin** (C35). Appeler `preview_changes`, obtenir l'accord, puis écrire avec
les mêmes arguments et les `previewId` et `baseVersion` renvoyés. Après l'écriture,
faire rouvrir depuis le serveur ou recharger avant toute reprise d'édition, puis
vérifier avec `get_drawing` en `mode:"full"`. Un élément retiré qui revient sans
erreur 409 peut signaler ce défaut ; le succès du MCP ne garantit pas la synchronisation.
Voir [la procédure détaillée](references/recipes.md#onglets-ouverts-c35).

Pour une animation, choisir explicitement **six étapes au plus** racontant le trajet,
sur une copie de présentation. Le scénario implicite du cas étudié durerait environ
33 s. Le lot 1 d'animation (#44) est livré : `set_animation` et `export_animation`
permettent les étapes en images et la page HTML. Découvrir les schémas avant usage ;
voir [le scénario en six temps](references/recipes.md#scénario-danimation-explicite-44-lot-1-livré).

## Disponibilité des fonctions

`check_style` est disponible en lecture seule dans les trois profils.
Le lot 1 de #44 (étapes en images et HTML), les images de façades via le slot
`FACEPLATE_IMAGES_DIR` et la CLI `import-vssx` (#40) sont livrés. La CLI n'est pas
un outil MCP ; découvrir les schémas et lire l'aide avant usage. La vidéo MP4/GIF,
le SVG animé et les étapes PowerPoint restent **à venir** ; ne pas les promettre.
Le long guide de style reste ici ; le serveur porte les valeurs du thème et le contrôle.

## Si le serveur n'est pas joignable

Dire : « Je peux préparer la structure et le style, mais je ne peux ni enregistrer
dans ExcaliDash ni produire ses exports tant que la connexion MCP est indisponible. »

- Vérifier la connexion MCP configurée et sa découverte d'outils. Un outil absent
  peut venir du profil ; ce n'est pas une preuve d'indisponibilité du backend.
  `get_theme` et le catalogue des façades sont locaux : leur succès ne prouve pas
  que les dessins sont accessibles. Utiliser une lecture autorisée pour le vérifier.
- Si une écriture a expiré, relire le dessin ou rechercher la création avant toute
  nouvelle tentative : ne pas créer un doublon ni rejouer aveuglément des câbles.
- Signaler l'erreur utile sans identifiant sensible. Demander à l'utilisateur de
  rétablir sa connexion ou de faire vérifier l'accès par l'exploitant, sans demander
  de jeton dans la conversation et sans modifier le service de sa propre initiative.
- Continuer avec un plan textuel, un tableau de ports/U ou un source Mermaid,
  clairement étiqueté « brouillon non enregistré ». Garder les entrées pour reprendre.

## Livrer

Donner l'identifiant ou le lien renvoyé, les exports réellement obtenus, les
hypothèses et les limites restantes. Un lien temporaire de téléchargement exige
une authentification distincte ; ne pas le présenter comme un partage public.
N'inclure aucun secret, nom de client, URL d'instance réelle, image ou stencil
constructeur dans les exemples ou les ressources du skill.
