# Mission NIRD : Le Dernier Bastion

 <!-- Pensez à remplacer par une vraie capture d'écran du jeu -->

Bienvenue dans **Mission NIRD**, un jeu de simulation et de stratégie où vous incarnez le Proviseur d'un lycée face à un défi de taille : moderniser votre parc informatique tout en résistant à la pression des GAFAM.

Ce projet a été développé dans le cadre de la [Nuit de l'Info 2023](https://www.nuitdelinfo.com/).

## 🚀 Le Contexte

Le parc informatique de votre établissement est vieillissant. Les ordinateurs tombent en panne, le moral des équipes pédagogiques est en baisse, et une offre alléchante mais dangereuse de la part des géants de la tech (les "Goliath") menace l'indépendance numérique de votre lycée. Votre mission : tenir bon pendant 40 semaines en faisant les bons choix stratégiques pour migrer votre parc vers des solutions libres (Linux) tout en gérant un budget serré.

## 🎮 Comment Jouer ?

Le jeu se joue entièrement à la souris.

1.  **Analysez la situation** : Observez l'état de vos 18 ordinateurs, votre budget, le moral de l'équipe et le niveau de la menace GAFAM.
2.  **Choisissez un outil** : Dans la barre d'outils en bas, sélectionnez une action (Installer Linux, Réparer, etc.).
3.  **Agissez** : Cliquez sur un ordinateur pour appliquer l'outil sélectionné.
4.  **Passez à la semaine suivante** : Une fois vos actions terminées, cliquez sur "SEMAINE SUIVANTE" pour voir les conséquences de vos choix et l'évolution de la situation.

### Objectif

**Survivre pendant 40 semaines** en maintenant les indicateurs vitaux de votre établissement à flot.

### Conditions de Défaite

La partie se termine si :
*   📉 **Le Moral tombe à 0%** : L'équipe enseignante se met en grève.
*   💸 **Le Budget est trop négatif** : Vous êtes en faillite.
*   🤖 **La Menace GAFAM atteint 100%** : Le lycée est privatisé et perd son indépendance.

## 🛠️ Les Actions du Joueur

| Action | Coût | Description |
| :--- | :--- | :--- |
| **Installer Linux** | 50€ | Convertit un PC Windows ou en panne en PC Linux. Réduit la menace GAFAM. |
| **Réparer** | 150€ | Répare un PC en panne ou effectue la maintenance sur un PC fonctionnel (Windows ou Linux) pour restaurer sa santé. |
| **Former l'équipe** | 300€ | Augmente significativement le moral et améliore la compétence de l'équipe pour les futures installations Linux. |
| **Acheter Neuf** | 800€ | Remplace un PC par un modèle "Goliath" neuf. Augmente le moral à court terme mais accroît la menace GAFAM. |

## 🎲 Mécaniques de Jeu

*   **Obsolescence** : Chaque semaine, les PC s'usent. Les PC Windows s'usent beaucoup plus vite que le matériel des PC Linux.
*   **Moral** : Les pannes d'ordinateurs ont un impact négatif direct sur le moral de vos équipes. La formation et l'achat de matériel neuf le rehaussent.
*   **Menace GAFAM** : Elle augmente naturellement avec le temps et en fonction du nombre de PC Windows. Seuls les PC sous Linux permettent de la contrer.
*   **Événements Aléatoires** : Attention ! Des événements imprévus (canicule, audit financier, attaque virale...) viendront pimenter votre gestion à des moments clés.

## 💻 Technologies Utilisées

*   **HTML5**
*   **CSS3** avec **TailwindCSS** pour un design rapide et moderne.
*   **JavaScript (ES6)** pour toute la logique du jeu, sans aucune dépendance externe.

## 🔧 Installation et Lancement

Aucune installation n'est requise ! Le jeu est un simple fichier `mission.html`.

1.  Clonez ou téléchargez ce dépôt.
2.  Ouvrez le fichier `mission.html` dans n'importe quel navigateur web moderne (Chrome, Firefox, Edge...).
3.  Jouez !

---

Bonne chance, Proviseur !

