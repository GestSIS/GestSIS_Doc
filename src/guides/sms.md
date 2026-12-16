---
label: SMS
icon: 📲
order: 99
---

# SMS

Il est possible à travers plusieurs modules de GestSIS d'envoyer des SMS. La page `SMS` du menu principal donne accès à l'historique des SMS envoyés, par exercice comptable.

## Annulation d'un SMS planifié

Un SMS dont l'envoi est différé peut être annulé depuis la liste des SMS, tant que sa date d'envoi n'est pas dépassée. L'annulation s'applique à tous ses destinataires.

Les SMS planifiés d'un exercice sont aussi annulés pour les personnes qui en sont retirées, voir le guide [Exercices & séances](/guides/exercice-seances/).

## Configuration

GestSIS utilise en arrière plan le service ASPSMS. Pour l'utiliser, il est nécessaire de charger des crédits, qui seront débités à chaque envoi.

::: info
Pour recharger des crédits, vous pouvez vous connecter avec votre compte ASPSMS ici :
- https://www.aspsms.com/en/login/
:::

Votre compte ASPSMS est configurable dans configuration et vous pourrez également y consulter votre solde.

## Permissions

Voici les 3 permissions existantes :

- Lecture : Visualisation de l'historique des SMS envoyés
- Envoi : Permet l'envoi de SMS à travers les différents modules de GestSIS, ainsi que l'annulation des SMS planifiés
- Configuration : Permet la modification et configuration du compte ASPSMS

