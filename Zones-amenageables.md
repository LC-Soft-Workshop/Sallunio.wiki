# Disposer le mobilier dans plusieurs espaces

Guide de Sallunio 1.3.0.

## Exemple : repas et spectacle dans la même salle

1. Dans Ajouter, créez une **Zone**, nommez-la Repas et activez **Zone aménageable**.
2. Dans Mobilier ou dans l’outil Ajouter, choisissez un modèle de table et **Ajouter dans : Repas**. Vous pouvez aussi glisser du mobilier existant dans cette zone.
3. Ouvrez **Disposer mobilier**, puis choisissez Repas comme périmètre. Dans **Zone et mobilier à disposer**, cochez les modèles voulus et choisissez votre disposition. Les autres objets restent en place.
4. Ajoutez les chaises dans **Espace général**, puis choisissez **Hors zones d’aménagement** et le mode Scène. Les tables et la surface de Repas sont préservées.
5. La distance devant la scène et les espacements se règlent dans **Confort**. Les angles et le mode se règlent dans la disposition.

## Quel périmètre choisir ?

- **Toute la salle** : redispose les modèles cochés. Les zones aménagées pour d’autres modèles restent réservées. Par exemple, une disposition de tables évite une zone Spectacle configurée pour des chaises.
- **Hors zones d’aménagement** : redispose seulement le mobilier dont le centre est extérieur aux zones, sans entrer dans leur surface. Cette option apparaît seulement si une zone d’aménagement existe.
- **Une zone nommée** : redispose seulement les modèles cochés dont le centre est dans cette zone. Les réglages sont mémorisés par zone.

Sans zone d’aménagement, utilisez Toute la salle. Les zones d’exclusion restent des obstacles et sont toujours évitées. Le mobilier verrouillé reste en place et les modèles non cochés ne bougent pas. Les réservations et les stocks ne sont pas supprimés par une disposition.

## Deux rôles de zones

Double-cliquez sur une zone pour ouvrir ses propriétés. Le réglage **Zone aménageable** définit son rôle.

- **Non** : zone d’exclusion, interdite à la disposition automatique.
- **Oui** : zone d’aménagement, que vous pouvez choisir comme périmètre.

Le menu contextuel **Aménager cette zone…** ouvre la disposition avec la zone déjà sélectionnée.

Une disposition locale nécessite actuellement une zone rectangulaire non pivotée et entièrement dans la salle. Le réglage **Appui sur les limites de la zone** autorise un appui à gauche, à droite, en haut, en bas, sur deux côtés opposés ou sur toutes les limites. Les dégagements restent appliqués sur les autres côtés. Évitez les zones d’aménagement superposées pour garder une appartenance lisible.

## Ajouter du mobilier

Avec des zones d’aménagement, le formulaire propose **Ajouter dans**. L’espace général est le choix par défaut et reste hors de ces zones. Vous pouvez choisir une zone nommée pour y placer directement les pièces. L’ajout ne redispose pas le mobilier existant. En cas de manque de place, les pièces non ajoutées restent dans le stock ; il n’y a pas de report silencieux vers un autre espace.

**Autre mobilier** permet de déclarer des grilles, portants ou autres équipements, avec leurs propres dimensions et quantités. Ils n’ont ni places ni réservations. Cochez leur modèle si vous souhaitez les inclure dans une disposition.

## Conseils

Un parcours local sans entrée ni sortie dans la zone utilise des accès internes à gauche et à droite : vérifiez leur raccord avec les circulations de la salle. Plusieurs dispositions locales peuvent coexister, mais une disposition de toute la salle peut les remplacer. Utilisez Annuler avant validation ou le retour arrière pour revenir sur une modification.

## Sièges et allées intérieures

En rangées droites, en éventail ou en arc de cercle, **Nombre d’allées intérieures** permet de choisir **0 à 10**. Zéro enlève les allées imposées entre les blocs ; les distances entre rangées, les obstacles et les contrôles de collision restent appliqués. Le logiciel ne suppose pas qu’un passage existe autour d’une zone.

Les largeurs des allées et les espacements restent dans **Confort**. Les anciens réglages conservent leur comportement jusqu’à modification. Chaque zone mémorise ses propres réglages.
