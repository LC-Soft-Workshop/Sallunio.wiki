# Disposition automatique du mobilier

**Disposer mobilier**, au-dessus de la légende, ouvre les options adaptées aux pièces et à l’événement. Le calcul affiche son activité et empêche les clics répétés. Annuler permet de restaurer une disposition.

## Tables

Choisir les réglages de disposition, orientation et point de départ. Les dimensions restent celles du mobilier. La disposition respecte autant que possible l’ordre naturel des numéros lorsque les contraintes de dimensions, jonctions et accessibilité le permettent.

Les modèles de stands sont regroupés selon les contraintes disponibles. Les objets fixés, les accès et les tables de service conservent leur position.

## Tables en oblique

Dans **Disposer mobilier**, choisir **Tables en oblique**, puis l’une des trois dispositions :

- **Éventail à trois blocs** : centre droit et côtés inclinés en sens opposés.
- **Deux blocs en miroir** : deux ensembles avec des inclinaisons opposées.
- **Inclinaison uniforme** : toutes les tables suivent la même inclinaison.

L’angle proposé est **45°**, réglable de **0 à 75°**. Choisir éventuellement une **zone de référence** (une scène, par exemple), puis le côté à aménager : haut, bas, gauche ou droite. Sans zone, le calcul se base sur la salle.

Les dimensions des tables rectangulaires ou carrées restent celles du mobilier. Les tables fixées et de service sont conservées. Les angles se règlent dans Disposer mobilier ; les distances restent dans **Confort**. Les stands utilisent les distances de circulation et d’exposants, sans réserve d’assise de repas ajoutée à chaque table. Les accolements autorisés et les écarts personnalisés sont respectés.

Un appui autorisé ne permet pas de coller une face utilisée au mur : les côtés nécessaires aux assises, aux exposants et aux visiteurs gardent leur dégagement. Les contours réels après rotation sont contrôlés. Si un appui oblique bloque une place d’assise, la capacité utilisable est ajustée et signalée, sans changer la capacité déclarée du modèle.

Les tables trop longues ou impossibles à intégrer sont détaillées avant application : **Annuler** conserve le plan précédent ; **Continuer** garde le mobilier non placé hors du plan, en rouge. Les réservations restent conservées ; revoir leurs assignations après une redisposition.

## Sièges devant une scène

Avec chaises, bancs ou emplacements PMR, choisir une zone représentant la scène et l’un des modes :

- Rangées droites.
- Éventail à trois blocs.
- Arc de cercle partiel.

Les angles appartiennent aux options de déploiement. Les distances entre sièges, entre rangées et devant la scène se règlent dans **Confort**. L’éventail oriente les côtés vers la scène et écarte individuellement les sièges incompatibles près des angles.

## Parcours des exposants

Personnalisé, Marché de Noël et Brocante proposent le parcours en S, ouvert ou fermé. Il utilise uniquement les tables **Stand / exposition** ; un message explicite apparaît si aucun mobilier compatible n’est disponible.

Le parcours ouvert accepte des raccourcis. Le parcours fermé recherche un chemin imposé ; l’échec n’est pas remplacé silencieusement par un parcours ouvert. Voir [Parcours des exposants](https://github.com/LC-Soft-Workshop/Sallunio/wiki/Parcours-des-exposants).

Les pièces sans emplacement restent signalées hors salle. Elles peuvent être retirées avec l’outil dédié, sans modifier le stock.


## Périmètre et allées — version 1.3.0

Le formulaire distingue **où**, **quel mobilier** et **quelle disposition**. Le périmètre est toujours visible ; les modèles se choisissent dans la section repliable. [Guide des zones aménageables](https://github.com/LC-Soft-Workshop/Sallunio/wiki/Zones-amenageables).

Les sièges proposent **Nombre d’allées intérieures : 0 à 10**, en rangées droites, éventail ou arc. Zéro supprime les séparations intérieures imposées, sans supprimer les dégagements entre rangées. Les largeurs se règlent dans Confort. Les réglages sont propres à chaque zone.

Après le calcul, **Détails** dans le message de résultat donne le bilan du plan, le mobilier hors salle, les dimensions et les raisons disponibles, avec accès à Confort. Aucun recalcul n’est lancé automatiquement.

## Remplissage depuis un coin — 1.3.1

Le côté de départ reste prioritaire pendant le remplissage selon l’orientation des rangées, y compris au-dessus et au-dessous d’une allée centrale. Les appuis et jonctions ne doivent pas faire sauter une place libre plus proche de ce côté. Les quatre coins et le départ au centre restent disponibles. Les dimensions, accolements et dégagements peuvent limiter les places réellement utilisables.

---

[Retour à l’accueil du wiki](https://github.com/LC-Soft-Workshop/Sallunio/wiki/)
