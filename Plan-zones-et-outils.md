# Plan de salle, zones et outils

Le plan conserve l’échelle et les dimensions réelles du mobilier. Glisser le fond déplace la vue ; la molette et les commandes de zoom permettent de l’agrandir.

## Sélection et manipulation

L’icône de Sélection indique le mode actif : multiple, rectangle ou groupée. Ctrl permet d’ajouter ou retirer des objets ou groupes de la sélection. La sélection par rectangle permet de traiter un ensemble.

Un premier clic sélectionne l’objet. Un second clic espacé affiche les ancres de rotation ; un clic supplémentaire revient aux poignées habituelles. Le double-clic rapide ouvre les propriétés. Les poignées restent au-dessus du mobilier.

Maintenir **Maj** pendant un redimensionnement conserve les proportions, même pour un objet incliné. Pendant une rotation, Maj impose des pas de 15°. Les dimensions physiques des modèles ne changent pas lorsque l’on tourne le mobilier.

**Suppr** et **Retirer** enlèvent directement les objets sélectionnés, sans confirmation. **Annuler** permet de les restaurer avec leurs assignations. L’inventaire reste conservé et les objets fixés sont protégés.

## Ajouter et organiser

Le menu **Ajouter** rassemble mobilier, emplacements PMR, zones, obstacles, accès et objets décoratifs. Pour le mobilier, choisir un modèle puis la quantité dans la limite autorisée restante. La dernière pièce disponible est ajoutée directement ; un modèle épuisé est grisé.

Les outils complémentaires proposent recherche, alignement, répartition, duplication et renumérotation. Les flèches du clavier permettent un déplacement précis. La duplication respecte le stock.

La renumérotation reste volontaire : examiner l’aperçu et l’avertissement si des étiquettes sont déjà imprimées. Protéger les numéros à conserver ; l’opération est annulable.

## Affichage et filtres

**Filtrer** adapte les catégories au mobilier présent. Les états libre, partiellement attribué, entièrement attribué et disponibilité restante fonctionnent pour les places assises comme pour les stands, y compris les portions de métrage. Sans mobilier, l’outil est désactivé.

**Affichage** commande le parcours et les noms sur le mobilier. Masquer les noms conserve les numéros et couleurs des stands. La légende du plan reste disponible ; son masquage se choisit séparément dans l’export PDF.

L’ordre d’affichage se règle dans les outils ou au clic droit : avancer/reculer d’un niveau, premier/arrière-plan. Il est sauvegardé et repris dans les PDF ; il ne change pas les collisions.

## Zones et annotations

Les zones libres représentent un bar, une cuisine, une scène, des toilettes ou tout autre lieu. Régler nom, dimensions, couleur, remplissage et participation aux préférences de proximité. Entrées et sorties restent des types distincts utilisés par les parcours.

Les **espaces informatifs** n’influencent pas les placements : rectangle, carré, cercle, ovale ou triangle, plein ou contour. Le nom est centré près du bord inférieur et peut être déplacé séparément à l’intérieur ou à l’extérieur.

Les **textes** proposent taille, gras, italique, souligné, orientation et rotation. Les **flèches** permettent d’indiquer un élément. Les **images** PNG/JPEG, jusqu’à 10 Mo par fichier, sont intégrées au projet : répéter l’ajout pour en mettre plusieurs. Elles restent disponibles après suppression du fichier source.

Annotations et images sont déplaçables, redimensionnables, pivotables, fixables, supprimables et exportées dans le PDF. Elles ne bloquent ni disposition ni parcours.

## Protéger et vider

**Verrouiller le plan** empêche les changements de disposition tout en permettant les réservations et assignations. Le verrou d’événement protège toutes les modifications ; navigation et exports restent accessibles.

**Vider la salle**, dans les outils, ouvre le choix des catégories. Le mobilier placé se sélectionne par modèle ; assignations, zones, textes, images et autres annotations peuvent être retirés séparément. Les modèles et quantités de l’inventaire sont conservés.

Après modification d’un parcours, le dernier tracé peut apparaître en pointillés. Le recalcul est facultatif : conserver le plan actuel reste possible.


## Navigation du plan — version 1.3.0

Le clic gauche sélectionne et déplace les objets. La sélection par rectangle est activée par défaut et fonctionne aussi sur le mobilier hors salle. Les modes rectangle, multiple et groupé permettent tous de déplacer la sélection.

Le bouton central maintenu ou **Espace + glisser** déplace la vue. Le bouton main active un mode déplacement permanent. La touche peut être changée dans les réglages de navigation ; Ctrl, Alt et Maj ont déjà d’autres usages, signalés dans le formulaire.

Les compteurs sont repliables et le bouton **Plan agrandi** réduit les panneaux. L’outil actif est indiqué près du plan. Le double-clic ouvre les propriétés ; un clic droit sur une zone aménageable propose son aménagement.

## Sélection et messages — 1.3.1

Un clic dans le vide désélectionne les objets. Ajouter une zone, une image ou du mobilier remplace l’ancienne sélection par le nouvel objet. En cas de superposition, le clic et le glissement ciblent l’élément situé au-dessus selon l’ordre des calques. Ctrl + clic et le rectangle permettent toujours de sélectionner explicitement plusieurs objets pour les déplacer ensemble.

Un résultat de disposition disparaît après six secondes et peut être fermé avec sa croix. Le bouton **Détails** conserve l’accès au bilan pendant son affichage.

---

[Retour à l’accueil du wiki](https://github.com/LC-Soft-Workshop/Sallunio/wiki/)
