# Contrôles de préparation et dépannage

La vue **Contrôles** rassemble les points à examiner. Le menu de gauche indique le nombre d’alertes. Les contrôles se recalculent avec l’état de l’événement : un problème corrigé ne doit pas rester affiché comme une ancienne alerte.

## Comprendre les messages

| Message ou situation | Vérification utile |
| --- | --- |
| Chevauchement | Deux objets occupent-ils réellement le même espace ? |
| Hors salle / manque de place | Les dimensions, quantités ou réserves permettent-elles de placer toutes les tables ? |
| Confort insuffisant | La largeur disponible correspond-elle aux places attribuées et aux réglages de confort ? |
| Places à attribuer | Les personnes réservées ont-elles toutes une attribution ? |
| Parcours non réalisable | Les accès, zones, pièces fixées et fermetures permettent-ils le mode demandé ? |

Le **confort par place** concerne l’espace à table. Ce n’est pas le même contrôle que la largeur d’une allée ou la distance au mur. Une attribution peut révéler une insuffisance de largeur qui n’était pas sollicitée lorsque la table était vide.

Les résultats sont des aides de préparation. Ils doivent être confrontés aux conditions réelles de la salle.

## Un réglage semble ne rien changer

La plupart des réglages enregistrent une valeur sans réorganiser immédiatement toutes les pièces. Relancez **Disposer mobilier** pour une nouvelle géométrie ou un nouveau confort, et relancez l’attribution pour de nouvelles préférences de placement.

Pour un écart de jonction sur une table déjà placée, utilisez l’option d’application immédiate décrite dans [Mobilier et jonctions](https://github.com/LC-Soft-Workshop/Sallunio/wiki/Mobilier-et-jonctions). Si le déplacement est bloqué, vérifiez les pièces fixées et l’espace disponible.

## Des noms ne sont pas visibles

Activez l’affichage des groupes/personnes par place puis zoomez davantage. Vérifiez également que les personnes sont attribuées à la table, et pas seulement enregistrées dans les réservations.

## Une zone est invisible

C’est un choix de remplissage. Elle reste sélectionnable et réservée dans l’éditeur, mais elle ne s’imprime pas dans le PDF. Les zones superposées entre elles ne créent pas d’alerte de chevauchement.

## Signaler un problème reproductible

Précisez la version, le type d’événement, les options choisies, le résultat attendu et les étapes pour reproduire le problème. Utilisez un petit exemple fictif dans les [issues GitHub](https://github.com/LC-Soft-Workshop/Sallunio/issues), plutôt qu’une sauvegarde contenant des réservations réelles.

## Ignorer une remarque — 1.3.1

Le bouton **Ignorer** est réservé aux superpositions d’objets sans mobilier qui ne correspondent pas à un obstacle bloquant un accès. Ce choix n’enlève et ne déplace aucun objet. Il est enregistré dans l’événement et dans sa sauvegarde complète.

Les remarques écartées restent consultables sous **Remarques ignorées**, avec **Rétablir**. Si la géométrie des objets change, la remarque réapparaît pour une nouvelle vérification.

Les chevauchements de mobilier, les dégagements de confort insuffisants et les obstacles bloquant un accès restent **rouges et non ignorables**. Le libellé « boîtes englobantes » ne suffit donc pas à rendre une erreur ignorable.

---

[Retour à l’accueil du wiki](https://github.com/LC-Soft-Workshop/Sallunio/wiki/)
