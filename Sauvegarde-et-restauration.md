# Sauvegarde, restauration et apport sélectif

## Sauvegarder

**Fichiers → Exporter projet** permet de sélectionner les événements à sauvegarder, ou de tout sauvegarder. Chaque événement choisi est exporté avec son contenu complet. L’export de projet ne demande pas de séparer le mobilier des réservations.

Conservez ce fichier dans un emplacement indépendant de l’installation. Il contient vos données d’organisation ; il n’est pas destiné à être publié sur GitHub.

## Deux façons d’importer

| Mode | Destination et contenu |
| --- | --- |
| Restauration complète | Réimporte les événements sélectionnés avec leur contenu complet |
| Apport sélectif | Ajoute les catégories choisies dans l’événement actuellement ouvert |

### Restauration complète

Choisissez les événements de la sauvegarde à restaurer. Le contenu comprend les salles, le mobilier, les réservations, les attributions, les zones, obstacles, entrées, sorties, portes et paramètres du plan.

Cette opération restaure les événements de la sauvegarde. Ce n’est pas un simple apport de quelques objets dans l’événement courant.

### Apport sélectif

Choisissez **salles**, **mobilier**, **réservations** ou une combinaison. La destination est l’événement ouvert dans l’application.

Si la sauvegarde contient plusieurs événements, choisissez les sources à utiliser. Vous pouvez reprendre une source ou fusionner plusieurs sources. Lorsque des éléments communs sont détectés, vérifiez les choix proposés pour déterminer lesquels conserver.

Les zones et le placement complet sont restaurés par le mode complet ; cocher seulement le mobilier ne restaure pas tout le plan. Les liens vers des objets absents de l’import partiel ne peuvent pas être conservés comme s’ils existaient.

## Annuler ou sauvegarder ?

Annuler/rétablir permet de revenir sur les opérations récentes pendant la préparation. Une sauvegarde exportée sert à conserver une copie indépendante, à transférer des événements ou à les restaurer plus tard. Ces usages sont complémentaires.

Après un import, vérifiez les compteurs, le plan et les attributions avant de continuer.
## Contenu de la version 1.2.0

La restauration complète conserve les stands et portions de métrage, sièges numérotés, chaises enfant demandées, coordonnées, liste d’attente, icônes et verrous. Images intégrées, annotations et ordre d’affichage sont restaurés même si les fichiers images d’origine ne sont plus présents. Un apport partiel conserve les liens correspondant aux éléments effectivement importés.


## Copies de secours — version 1.3.0

**Fichiers → Récupérer une version précédente** affiche les copies locales. La récupération crée un événement séparé et conserve les événements actuels. Jusqu’à cinq copies par événement, cinquante au total, sont conservées avant modification, au plus une toutes les quinze minutes ; une dernière copie est gardée avant suppression. Ce menu permet également de supprimer ces copies définitivement.

Ces copies sont sur le même disque : exportez aussi une sauvegarde sur un autre support. Une erreur d’enregistrement laisse une alerte avec **Réessayer** et **Sauvegarder une copie**. La fermeture normale attend les écritures ; un événement illisible est conservé sans bloquer les autres.

La lecture d’un import est annulable avant toute écriture. Le mobilier d’un plan verrouillé ne peut pas être modifié par un import partiel ; les réservations restent importables. Les images et dimensions invalides sont rejetées.

---

[Retour à l’accueil du wiki](https://github.com/LC-Soft-Workshop/Sallunio/wiki/)
