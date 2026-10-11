# Mobilier et écarts de jonction

## Définir le mobilier

Dans **Mobilier**, créez les modèles avec leur forme, leurs dimensions, leurs capacités et les quantités disponibles. Les tables du plan utilisent ces dimensions : elles ne se redimensionnent pas en tirant leurs bords.

Une capacité de **zéro place** permet de représenter une table de service. Elle n’accueille pas de réservation et reste exclue de la disposition automatique. Placez-la manuellement.

Lorsqu’une modification de modèle est propagée aux pièces existantes, leurs positions et rotations sont conservées. Une modification de dimensions peut toutefois créer un conflit : vérifiez le plan et redisposez si nécessaire.

## Autoriser les jonctions

Le réglage d’accolement autorise les petits côtés, les grands côtés, les deux ou aucun. Le magnétisme entre tables respecte ces bords. Les tables rondes ne forment pas ces jonctions.

Dans une jonction ordinaire, deux tables de tailles différentes s’alignent sur le même axe. En parcours, l’organisation tient également compte de la façade destinée aux visiteurs.

## Trois niveaux de réglage

L’écart de jonction suit cette priorité : **table du plan → modèle de mobilier → réglage général du mobilier**.

| Niveau | Où le régler | Effet |
| --- | --- | --- |
| Général | Bouton **Écart** dans Mobilier | Valeur utilisée si aucun réglage plus précis n’existe |
| Modèle | Propriétés du mobilier | Hériter du général ou personnaliser ce modèle |
| Table | Double-clic sur la table du plan | Hériter du modèle ou personnaliser cette pièce |

**Personnaliser à zéro** impose un contact direct. Ce n’est pas la même chose que **Hériter**.

Exemple : le général vaut 10 cm, le modèle 2 cm et une table 60 cm. Cette table utilise 60 cm ; les autres tables de ce modèle utilisent 2 cm. Les modèles sans valeur personnalisée héritent des 10 cm.

## Ouvrir une jonction déjà en place

1. Double-cliquez sur la table du plan.
2. Choisissez **Personnaliser** pour l’écart.
3. Renseignez la valeur en mètres : **0,60 signifie 60 cm**.
4. Choisissez le premier bord, le second ou les deux. Ces bords suivent la rotation de la table.
5. Activez **Appliquer l’écart aux jonctions existantes maintenant**, puis enregistrez.

La table éditée reste en place ; les voisines de la même rangée peuvent être décalées localement. Les branches perpendiculaires restent en place. Il n’est pas nécessaire de redisposer toute la salle. Si une pièce fixée, un mur ou un obstacle empêche le déplacement, l’ouverture est refusée sans appliquer seulement une partie des déplacements. L’opération peut être annulée.

Sur une même jonction, si les deux tables demandent des écarts différents, la valeur la plus grande est retenue **une seule fois**. Cet écart est distinct de la largeur des allées et de l’espace réservé aux assises.

---

[Retour à l’accueil du wiki](https://github.com/freakbn777/Tableo/wiki/)
