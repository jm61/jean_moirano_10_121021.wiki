# Wiki projet 10 (Learn@Home) Openclassrooms formation développeur applications front-end

Learn@Home est une application qui met en relation des enfants en difficulté scolaire avec des enseignants bénévoles. L'objectif est de permettre à tout élève, où qu’il soit, d’accéder à un soutien scolaire à distance.
Learn@Home souhaite travailler avec nous sur toute la conception de son site web. 
Suite à la réunion de lancement de projet, voici les objectifs assignés:

Création des pages suivantes:
1. [page de connexion](connection)
2. [page tableau de bord](dashboard)
3. [page interface de chat](chat)
4. [page de calendrier](calendar)
5. [page de gestion des tâches](tasks)

## Description technique
pour la partie front-end le client est d'accord pour réaliser une maquette supporté par le framework Javascript [SvelteKit](https://kit.svelte.dev/) et [TailwindCSS](https://tailwindcss.com/) pour la partie CSS. l'UX/UI sera nativement mobile first, réactive et l'option Typescript peut-être envisagée pour une plus grande robustesse du code.

Le back-end peut être effectué par une API réalisée en interne. Cette API assurera l'interface pour les tables de la database: utilisateurs avec leur profil, le calendrier, les tâches et évènements. Le choix se fera en fonction des compétences de l'équipe de développement.

Le back-end du Chat sera indépendant comme il convient de nos jours, une application genre [Sendbird](https://sendbird.com/) peut être utilisée.

La Database de type MongoDb en mode cloud (Atlas) ou Firebase/Firestore semble un modèle cohérent.

## [Diagramme logique de l'application](https://github.com/jm61/jean_moirano_10_121021/blob/main/diagrammes/app.drawio.png)

L'application se compose pour l'instant d'une [page de connection](Page-de-connection.md) menant à un [tableau de bord](Page-tableau-de-bord.md). Une sidebar permet ensuite de naviguer entre le tableau de bord, un [calendrier](https://github.com/GoulvenC/GoulvenClech_10_02082021/wiki/Page-tableau-de-bord), la [liste des tâches](https://github.com/GoulvenC/GoulvenClech_10_02082021/wiki/Page-tableau-de-bord) et le [messagerie instantanée](https://github.com/GoulvenC/GoulvenClech_10_02082021/wiki/Page-tableau-de-bord) (chat). Deux types d'utilisateurs sont possibles, enseignants ou apprenants, les utilisateurs non enregistrés n'ont pas accès à l'application au delà de la page de connection.










