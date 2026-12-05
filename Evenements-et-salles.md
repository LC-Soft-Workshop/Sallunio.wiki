# Événements et salles

## L’événement porte les règles de l’activité

Les onglets en haut permettent de passer d’un événement à un autre. La vue **Événements** permet de gérer leurs propriétés, de les dupliquer et de les supprimer.

Les options de repas, les côtés où les personnes s’assoient et les préférences de confort appartiennent à l’événement. Une salle peut ainsi accueillir une soirée avec repas, puis un marché avec une seule face d’assise.

Les types **Personnalisé, Marché de Noël et Brocante** donnent aussi accès aux parcours des exposants. Les autres types conservent la disposition habituelle.

Dans les propriétés de l’événement, vous pouvez définir le **logo et message des fiches de table**. Ces éléments sont mémorisés pour les prochains exports de cet événement. Le réglage des côtés assis par défaut s’applique aux nouveaux modèles ; les tables existantes conservent leurs côtés assis.

## Dimensions de la salle

Renseignez la largeur et la profondeur en mètres. Le plan affiche les objets à l’échelle. Les dimensions des tables proviennent de leurs modèles de mobilier.

## Contour optionnel

Sans contour, la salle est rectangulaire. Un contour permet de représenter une salle en L ou une autre forme polygonale.

Le champ contient une liste de sommets `x,y`, séparés par des points-virgules. Chaque coordonnée est exprimée en mètres. Le contour se ferme automatiquement entre le dernier et le premier sommet.

Exemple :

```text
0,0;12,0;12,6;8,6;8,9;0,9
```

Cet exemple dessine une salle en L : 12 m de largeur dans sa partie supérieure et une partie inférieure limitée à 8 m. Utilisez **le point pour les décimales**, par exemple `12.5,0`, car la virgule sépare x et y. Saisissez les points dans l’ordre du contour, sans croiser les segments.

Après une modification de géométrie, vérifiez la disposition et les contrôles. Enregistrer une salle ne redispose pas automatiquement toutes les tables.

Suite : [Plan, zones et outils](https://github.com/LC-Soft-Workshop/Sallunio/wiki/Plan-zones-et-outils), [Confort](https://github.com/LC-Soft-Workshop/Sallunio/wiki/Confort-de-evenement).
## Organisation de l’événement

Les onglets sont réorganisables par glisser-déposer. Une icône suit l’activité par défaut ou peut être choisie dans les propriétés. Attribution permet de choisir places assises ou stands, tables ou mètres et placement libre ou attribué ; un événement peut mêler les usages. Le verrou d’événement passe en lecture seule.


## Supprimer le dernier événement

Les événements peuvent être supprimés un par un jusqu’au dernier, après confirmation. L’application affiche alors **Aucun événement** avec les actions de création, d’import et de récupération ; elle reste vide au redémarrage.

Un événement verrouillé ne peut pas être supprimé. Sa fiche propose **Déverrouiller pour modifier ou supprimer**. Il n’existe pas de suppression globale en un clic.

---

[Retour à l’accueil du wiki](https://github.com/LC-Soft-Workshop/Sallunio/wiki/)
