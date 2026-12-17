---
label: Intervention
icon: 🔥
order: 80
---

# Intervention

Le module `Intervention` a comme but principal la rédaction des rapports d'intervention.

L'interface principale du module permet la visualisation de l'ensemble des interventions effectuées.

## Validation

Le principe des 4 yeux est appliqué ainsi, une fois une intervention saisie, une validation est nécessaire afin de pouvoir l'imputer dans le module [Comptabilité](/guides/comptabilite/) et émettre sa facture dans le module [Facturation](/guides/facturation/).
Le bouton permettant de valider un événement se trouve en fin de ligne.
Une intervention validée mais pas encore imputée peut être repassée en saisie avec **Annuler la validation**, en haut de la page de l'intervention, par une personne disposant de la validation des interventions. Ses fiches de travail liées gardent leur statut.

## Rapport d'intervention

Il est possible de générer les rapports d'intervention au format pdf depuis la page `interventions` et de choisir le contenu de celui-ci.
Voici les différentes options disponibles :

- Informations générales
- Description de l'intervention
- Groupes alarmés
- Détails des présences des sapeurs _(ou, alternativement, un résumé simplifié des présences)_
- Véhicules mobilisé
- Matériel utilisé
- Sapeurs non-présent
- Indication du traitement du rapport
- Missions de l'intervention
- Appels durant l'intervention
- Jalons de l'intervention
- Informations financières (montant) _Si imputé_

## Saisie des présences et phases d'intervention

Les présences des sapeurs aux interventions sont saisies au quart d'heure afin de simplifier le processus de paiement.
La notion de phase a pour objet de différencier les heures d'intervention des heures de rétablissement.

Finalement, lors de l'ajout d'une présence, il est également possible de préciser qu'une présence correspond à du piquet.

Sous les présences, la carte **Travaux liés à l'intervention** regroupe les fiches de travail rattachées à l'intervention (rédition du matériel, administratif…). Elles doivent toutes avoir été examinées avant de valider l'intervention, et sont imputées avec elle, voir le guide [Fiche de travail](/guides/fiche-travail/).

## Véhicules engagés

Dans l'onglet **Matériels et véhicules**, cocher chaque véhicule présent à l'intervention. Pour chacun, il est possible d'indiquer :

- les **heures** d'engagement : le temps passé sur le lieu ;
- les **km** parcourus, aller-retour.

Ces deux valeurs sont facultatives.

## Matériel engagé

Le matériel engagé se saisit dans l'onglet **Matériels et véhicules**, ou depuis l'application mobile. Il se choisit parmi les types de matériel disponibles en intervention, avec :

- la **quantité** : le nombre d'éléments utilisés ;
- les **heures d'utilisation**, pour les types qui les demandent (par exemple une motopompe) : le total pour tous les éléments. Cette valeur est facultative.

## Facturation

Le statut de facturation, en haut à droite de l'intervention, indique si elle est facturée à un tiers. Il se choisit avec la validation des interventions ou la modification de la facturation.

La facture se prépare ensuite dans l'onglet **Facturation**, à partir des présences, des véhicules, du matériel et des travaux saisis. Une fois la facture émise, l'intervention ne peut plus être modifiée. Voir le guide [Facturation](/guides/facturation/).

## Configuration

Voici l'ensemble des paramètres disponible dans la configuration

- Véhicules : la colonne **Disponible en intervention** indique si le véhicule peut être engagé. Un véhicule non disponible, ou supprimé (bouton **Supprimer**), n'est plus proposé dans les interventions ; les interventions passées le conservent.
- Matériel : liste des types de matériel disponibles en intervention. Un nouveau type peut être ajouté depuis cette liste ; pour un type existant, cocher **Disponible en intervention** dans la configuration du module [Matériel](/guides/materiel/)
- Missions
- Téléphones
- Traitement (statut)
- Type d'intervention
- Statistique fédéral (sans modification)

## Permissions

Voici les 4 permissions existantes :

- Lecture : Visualisation de l'ensemble des interventions sans possibilité de modification
- Modification : Permet la création/modification des interventions
- Validation : Permet de valider une intervention et de choisir si elle est facturée
- Configuration : Pour configurer les options du module intervention
