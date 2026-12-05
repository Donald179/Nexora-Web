# NEXORA

NEXORA est une application web de gestion des objectifs et du temps, accompagnée d'une vitrine publique qui présente l'Option B. La vitrine est le point d'entrée; ses boutons conduisent vers la création de compte ou la connexion. Après connexion, les vues Tableau de bord, Objectifs, Agenda, Assistant, Progression et Profil partagent le même espace de données.

## Structure

- `index.html` : structure HTML, styles CSS, vues de l'application, logique JavaScript, formulaires et navigation par hash.
- `README.md` : instructions, fonctionnalités et limites du MVP.

La vitrine est accessible à `index.html#/option-b`. Le MVP est regroupé dans un seul fichier HTML. Les styles CSS de la vitrine, les vues HTML, le dessin des aperçus et les interactions JavaScript sont organisés par responsabilité.

## Technologies

- HTML5, CSS3 et JavaScript Vanilla ES6+.
- Bootstrap 5.3.3 et Bootstrap Icons chargés par CDN.
- Tailwind CSS Browser CDN inclus dans le document. La galerie utilise le CSS de la vitrine, les boutons et la fenêtre modale Bootstrap, et du JavaScript natif.
- Chart.js 4 pour les graphiques.
- LocalStorage pour les comptes locaux, les sessions, les objectifs, les tâches, les activités et les préférences.

Une connexion Internet est nécessaire pour charger les bibliothèques CDN et la police distante. Les fonctionnalités de base restent écrites en JavaScript Vanilla, sans framework ni serveur applicatif.

## Lancer l'application

1. Ouvrir le dossier dans Visual Studio Code.
2. Lancer `index.html` avec l'extension Live Server.
3. Depuis la vitrine, « Se connecter » ouvre la [connexion de l'application publiée](https://donald179.github.io/Nexora/#/login). « Créer mon espace » et « S'inscrire » ouvrent l'[inscription](https://donald179.github.io/Nexora/#/register).

Pour tester les formulaires du MVP local au lieu de l'application publiée, ouvrir directement `index.html#/login` ou `index.html#/register` avec Live Server.

La session et les données sont conservées dans le navigateur qui a servi à créer l'espace. Chaque nouveau compte commence avec un espace vide; aucune tâche ou donnée exemple n'est injectée dans le tableau de bord.

## Galerie de la vitrine

La galerie présente six aperçus en mode nuit : le tableau de bord, les objectifs, l'agenda, la progression, le profil et les préférences. Ils ont été reconstitués en SVG à partir des captures de référence, sans les barres du navigateur ni les informations personnelles des captures originales. Ces visuels ne sont pas liés à un compte et ne modifient pas les données de l'application.

- Pour parcourir la galerie, choisir une vue ou utiliser les flèches sous l'image. Le clavier fonctionne aussi lorsque les commandes de la galerie sont sélectionnées.
- Cliquer sur une image ouvre l'aperçu agrandi. Sur mobile, « Taille réelle » permet de faire défiler l'image pour lire les détails. Échap ferme la fenêtre.
- Pour remplacer un aperçu par un fichier original, placer une capture recadrée et anonymisée dans `assets/images/`, puis renseigner le chemin dans la propriété `src` de la vue correspondante dans `PRESENTATION_CAPTURES`, dans `index.html`. Sans `src`, la version SVG intégrée est utilisée.

## Fonctionnalités

- Création de compte, connexion et déconnexion simulées.
- Tableau de bord avec statistiques calculées depuis les données, prochaines tâches et graphiques hebdomadaires.
- Création, modification, filtrage, pause, reprise, clôture et suppression des objectifs.
- Création, modification, report d'un jour, suppression et suivi des tâches.
- Contrôle des horaires, détection des chevauchements et avertissement avant enregistrement.
- Agenda hebdomadaire de 06 h à 23 h, navigation par semaine, filtre par objectif et timeline mobile.
- Assistant sans IA connectée, proposition locale modifiable et ajout seulement après confirmation.
- Page de progression, historique des activités, préférences de profil, mode nuit accessible depuis la barre supérieure ou le profil, et rappels visuels.
- Notifications navigateur facultatives après demande de permission. Elles ne sont pas garanties lorsque le navigateur est fermé.

## Limites et sécurité

- LocalStorage n'est pas une base de données sécurisée et ne protège pas les données présentes sur l'appareil.
- L'authentification est une simulation locale. Le hash de mot de passe du MVP ne remplace ni un système de hachage côté serveur adapté, ni une authentification de production.
- Aucun espace de compte prérempli n'est fourni. L'assistant propose un exemple de programme local, explicitement signalé comme non généré par une IA.
- L'assistant n'utilise pas de modèle d'IA sans service externe configuré. Sa proposition locale suit des règles simples, pas une véritable analyse intelligente.
- Les rappels sont vérifiés pendant que l'application est ouverte. Ils ne constituent pas une alarme garantie en arrière-plan.
- Les bibliothèques CDN et certaines polices nécessitent un accès Internet.

## Évolution backend et IA

Remplacer les fonctions `getData`, `saveData`, `updateData` et `deleteData` par un client API authentifié, avec isolation des données et contrôles d'accès effectués côté serveur. L'identifiant de session de production doit être géré par un mécanisme sécurisé côté serveur, par exemple des cookies `HttpOnly`, `Secure` et `SameSite`.

Pour connecter l'assistant, configurer un endpoint backend de même origine via `window.NEXORA_CONFIG.assistantEndpoint` avant le script applicatif. L'endpoint reçoit une requête `POST` JSON `{ "prompt": "..." }` et renvoie un objet contenant `title` et un tableau `tasks`. Le serveur valide et normalise la proposition avant de la renvoyer. Ne jamais placer une clé API secrète dans le navigateur.