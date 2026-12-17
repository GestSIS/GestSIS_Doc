---
label: Facturation
icon: 🧾
order: 48
---

# Facturation

Le module `Facturation` permet de facturer une intervention à un tiers, par exemple à la personne propriétaire d'un bâtiment ou responsable d'un accident, puis de suivre la facture jusqu'à son paiement.

Une facture passe par 4 étapes :

1. **Décision** : choisir si l'intervention est facturée ou non
2. **Préparation** : choisir le débiteur et ce qui est facturé
3. **Émission** : la facture reçoit son numéro et peut être envoyée
4. **Suivi** : comptabilisation, paiement et rappels éventuels

Les trois premières étapes se font depuis l'intervention, le suivi depuis la facture.

## Décision de facturer

Le statut de facturation est affiché en haut à droite de l'intervention, à côté du statut du rapport. Un clic dessus permet de choisir **A facturer** ou **Non facturée**. Tant que rien n'est choisi, il indique **A choisir**. Il peut aussi être choisi dans l'onglet **Facturation** de l'intervention, tant que la facture n'est pas en préparation.

La décision peut être prise avant la validation du rapport. Jusqu'à l'émission de la facture, elle peut être changée ou remise à **A choisir** ; une préparation déjà commencée est conservée.

## Préparation de la facture

La préparation se fait dans l'onglet **Facturation** de l'intervention, avec le bouton **Préparer la facture**. Si rien n'a encore été décidé, ce bouton passe aussi l'intervention au statut **A facturer**. Chaque changement est enregistré directement : il est possible de s'interrompre et de reprendre plus tard.

### Informations de la facture

- **Facturer à** : nom et adresse du débiteur. Le champ est rempli avec la personne propriétaire indiquée dans le rapport ; **Reprendre le propriétaire** et **Reprendre le responsable** permettent de reprendre l'une ou l'autre.
- **Référence du débiteur** : par exemple un numéro de sinistre
- **Remarque** : imprimée au bas de la facture
- **Compte** : le compte de produit concerné
- **Délai de paiement** : en jours, à partir de la date de la facture

### Tarification

Le choix **Tarification** détermine le calcul du montant :

- **Forfait** : la facture contient une seule ligne, dont la désignation et le montant peuvent être adaptés.
- Une **grille de tarifs** : la facture est détaillée à partir des données saisies dans l'intervention.

Avec une grille de tarifs, les éléments suivants peuvent être facturés :

- **Personnel** : les heures de présence multipliées par un tarif horaire, ou le **coût effectif**, c'est-à-dire le total payé aux sapeurs pour leurs présences.
- **Véhicules et matériel** : un tarif est choisi pour chaque véhicule et chaque matériel engagé. Il peut réunir plusieurs prix, par exemple un montant de base, un prix par heure et un prix par km. Seuls les tarifs correspondant aux quantités saisies dans l'onglet **Matériels et véhicules** sont proposés.
- **Travaux internes** : les [fiches de travail](/guides/fiche-travail/) liées à l'intervention, selon un tarif ou au coût effectif.
- **Autres positions** : tout ce qui ne vient pas du rapport, voir ci-dessous.

Pour chaque élément, on choisit s'il est :

- **Facturé** : son montant est compté dans le total ;
- **Offert** : il figure sur la facture avec son montant barré, sans être compté dans le total ;
- **Non** : il ne figure pas sur la facture.

### Autres positions

Le bouton **Ajouter une position** propose 3 types de position :

- **Tarif SIS** : un tarif de la grille, par exemple un nettoyage de tenues. La désignation, la quantité et le prix peuvent être adaptés.
- **Position libre** : désignation, quantité, unité et prix au choix, par exemple pour refacturer la prestation d'une entreprise. Un prix négatif permet d'accorder un rabais.
- **Information** : un texte sans montant.

Un justificatif (PDF ou image) peut être ajouté à chaque position. Il est conservé dans GestSIS et n'est pas imprimé avec la facture.

### Récapitulatif

Le récapitulatif affiche le total de la facture et la valeur offerte. **Aperçu de la facture** génère le PDF avec la mention « Brouillon », sans numéro ni bulletin de versement.

## Émission

Le bouton **Émettre la facture…** demande la date de la facture. Celle-ci reçoit alors le numéro suivant de l'année, par exemple `2026-0042`, et son contenu est figé. L'intervention passe au statut **Facturée** et ne peut plus être modifiée.

Avant l'émission :

- le rapport d'intervention doit être validé ;
- l'intervention doit être imputée si le personnel ou des travaux sont facturés au coût effectif, voir le guide [Comptabilité](/guides/comptabilite/).

## Liste des factures

Le menu **Facturation** contient 2 onglets :

- **Factures** : les factures de l'exercice comptable sélectionné, ainsi que celles des autres exercices qui restent à traiter. Elles peuvent être filtrées par statut et par compte. Après avoir sélectionné une facture, il est possible de l'ouvrir, de l'imprimer ou d'imprimer son dernier rappel.
- **À facturer** : les interventions de l'exercice comptable dont le statut de facturation est **A facturer**, avec un accès direct à leur préparation.

## Suivi d'une facture

La page d'une facture présente son contenu et son suivi : les étapes passées avec leur date, puis les prochaines.

Voici les statuts d'une facture :

- <Badge type="info" text="Émise" /> : la facture a reçu son numéro
- <Badge type="info" text="Comptabilisée" /> : elle a été reprise dans la comptabilité
- <Badge type="tip" text="Payée" /> : le paiement a été reçu
- <Badge type="tip" text="Paiement comptabilisé" /> : le paiement a été repris dans la comptabilité, la facture est terminée
- <Badge type="warning" text="Annulée" /> : plus rien n'est dû

La dernière étape peut être annulée, par exemple pour corriger un paiement.

### Impression

**Imprimer** génère la facture au format PDF, avec son bulletin de versement QR. Chaque rappel s'imprime depuis le suivi.

### Comptabilisation

La facture est comptabilisée avant l'enregistrement de son paiement, et le paiement est ensuite comptabilisé à son tour. Ces deux étapes demandent une date.

::: info
La comptabilisation sert au suivi de la facture : elle ne génère pas d'écriture dans le module [Comptabilité](/guides/comptabilite/).
:::

### Paiement

**Enregistrer le paiement…** permet de saisir la date, le montant reçu et une référence, par exemple celle du virement. Le montant dû est proposé, frais de rappel compris.

### Rappels

**Nouveau rappel…** fixe un nouveau délai de paiement et, si souhaité, des frais de rappel. Ceux-ci s'ajoutent au montant dû et au bulletin de versement du rappel. Plusieurs rappels peuvent être créés pour une même facture.

### Annuler ou refaire une facture

Le menu **Autres actions** propose, selon l'avancement de la facture :

- **Annuler la facture…** : plus rien n'est dû. La facture garde son numéro et reste dans la liste, et l'intervention redevient modifiable. Une facture annulée peut être rétablie.
- **Supprimer pour refaire…** : la facture et ses rappels sont supprimés, mais la préparation est conservée. Elle peut être corrigée, puis émise à nouveau. Cette action est réservée aux factures qui n'ont pas été comptabilisées.

## Configuration

Les paramètres du module se trouvent dans `Configuration` > `Facturation`.

### Général

Ces valeurs sont reprises au début de chaque préparation, et peuvent y être adaptées :

- **Montant du forfait**
- **Délai de paiement**
- **Grille de tarifs par défaut** : sans grille, les factures sont préparées au forfait
- **Compte de produit**

La **catégorie comptable** se choisit également ici.

L'adresse, l'IBAN et le logo imprimés sur les factures se règlent dans `Configuration` > `Général`.

### Tarifs

Une grille réunit les tarifs du SIS. Il est possible d'en créer plusieurs, par exemple une par type d'intervention, et de **dupliquer** une grille existante pour en adapter les prix.

Les tarifs d'une grille sont classés par section :

- **Personnel** : un prix par heure
- **Véhicules** : un montant forfaitaire, un prix par heure et/ou un prix par km
- **Matériel** : un prix par pièce et/ou par heure
- **Fiches de travail** : un prix, dans l'unité du type de travail ou au forfait
- **Divers** : un ou plusieurs prix, dans toutes les unités

Le **libellé sur la facture** permet de nommer chaque prix d'un tarif, par exemple « Heures d'engagement ».

Décocher **Actif** permet de ne plus proposer un tarif ou une grille sans le supprimer. Une modification des tarifs ne change pas les factures déjà émises.

## Permissions

Voici les 3 permissions existantes :

- Lecture : Visualisation des factures, des interventions à facturer et des préparations
- Modification : Permet de préparer et d'émettre les factures, d'enregistrer les paiements et les rappels, d'annuler ou de supprimer une facture
- Configuration : Pour configurer les paramètres et les grilles de tarifs

Certaines étapes dépendent aussi des permissions d'autres modules :

- La décision de facturer ou non peut être prise avec la validation des interventions ou la modification de la facturation.
- L'onglet **Facturation** d'une intervention demande également la lecture des interventions.
- La comptabilisation d'une facture et de son paiement demande la modification de la comptabilité. La lecture de la comptabilité donne accès aux factures.
