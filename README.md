# LoupGarou
Un Loup Garou en ligne !

🧩 **1. Définir les fonctionnalités principales**
Voici les bases du gameplay à recréer :

Création de parties (publique ou avec mot de passe)

Système de lobby pour que les joueurs se regroupent avant de lancer la partie

Attribution aléatoire des rôles (Loup-Garou, Villageois, Voyante, etc.)

Phases de jeu : nuit (loups + pouvoirs spéciaux) / jour (discussion + vote)

Système de chat (privé pour les loups, public pour le village)

Gestion de la mort et de la fin de partie

🛠️ **2. Choisir ta stack technique**
Voici une proposition adaptée à un projet web interactif :

Frontend : React.js (pour l'interactivité) + Tailwind CSS

Backend : Node.js avec Express

Temps réel : Socket.io (pour les échanges en direct entre joueurs)

Base de données : MongoDB ou PostgreSQL (pour les utilisateurs, parties, scores...)

Déploiement : Vercel (frontend) + Render / Railway (backend)

🗂️ **3. Organiser ton développement**
Tu peux découper en étapes :

Interface de base + création de partie

Gestion des rôles et des phases

Intégration du chat + vote

Fin de partie + relance

Connexion / inscription (facultatif au début)

Design et animations
