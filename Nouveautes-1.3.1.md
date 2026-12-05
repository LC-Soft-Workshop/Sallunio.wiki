# Sallunio 1.3.1

Publication du 5 décembre 2026.

- Contrôles : les superpositions d’objets sans mobilier peuvent être ignorées puis rétablies, avec un choix enregistré par événement et invalidé si la géométrie change. Les collisions de mobilier, dégagements de confort insuffisants et obstacles bloquant un accès restent rouges et ne peuvent pas être ignorés.
- Confort PMR : la présence d’une personne PMR ne remplace plus la largeur ordinaire des allées dans toute la salle. Les dégagements PMR restent locaux aux emplacements adaptés prévus sur le plan ; la préférence pour les allées principales guide l’attribution sans écarter toutes les autres tables.
- Disposition standard depuis un coin : remplissage progressif du côté choisi selon l’orientation des rangées, y compris de part et d’autre d’une allée centrale. Les appuis au mur et les accolements ne prennent plus la priorité sur une place libre plus proche de ce côté.
- Liste des événements : indication explicite du verrou empêchant la suppression, avec un bouton de déverrouillage sur l’événement concerné. La suppression un par un reste possible jusqu’au dernier ; l’état sans événement est conservé au redémarrage.
- Sélection du plan : un nouvel objet remplace l’ancienne sélection ; clic dans le vide pour désélectionner dans tous les modes. Les objets et libellés superposés respectent l’ordre des calques, et une zone peut être déplacée directement sans sélectionner les objets situés derrière.
- Attribution des réservations : regroupement sur des tables voisines avant les préférences entre groupes. Priorité aux emplacements PMR définis sur les tables ; sans emplacement adapté, préférence pour les assises existantes proches d’une extrémité dégagée, des allées et d’une entrée compatible. Les choix de places fixés manuellement sont conservés.
- Disposition automatique : l’espace des assises, des exposants et des passages est préservé devant les zones excluantes, obstacles et entrées-sorties, y compris pour les tables pivotées. Seuls les bords où l’accolement est autorisé peuvent toucher ces éléments, sans empiètement. Les contrôles signalent également un obstacle dans cet espace de confort.
- Les messages de résultat, notamment après une disposition automatique, disparaissent après six secondes et disposent d’une croix de fermeture. Un nouveau message remplace les précédents pour éviter l’accumulation de bandeaux masquant les outils du plan.

[Retour au guide](https://github.com/LC-Soft-Workshop/Sallunio/wiki/Home)
