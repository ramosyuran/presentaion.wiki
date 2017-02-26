# Presentation Git

- ### Qu'es ce que le Git ?
  - logiciel de gestion de versions qui permet de stocker un ensemble de fichiers en conservant la chronologie de toutes les modifications qui ont été effectuées dessus. Il permet notamment de retrouver les différentes versions d'un lot de fichiers connexes.

- ## A quoi sert Git ?
  - Sert a assurer un développement. Par example  un groupe de développeurs qui travaille sur meme projet, se sert de l'outil pour stocker toute évolution du code source. Le système gère les mises à jour des sources pour chaque développeur, garde chaque changement, accompagnés d'un commentaire. Le système travaille par fusion de copies locale et distante, et non par écrasement de la version distante par la version locale.

- ## Quelles sont les commands basiques de Git?
  - *git init* pour créer un nouveau dépôt
  - *git clone* créez une copie de votre dépôt
  - *git status* lister les fichiers
  - *git add -A*  pour ajouter les fichiers
  - *git commit* pour valider les changement
  - *git push* pour les envoyer à votre dépôt distant
  - *git pull*
  - *git remote* connecter à votre dépôt sur un serveur distant
  - Les branches sont utilisées pour développer des fonctionnalités isolées des autres. La branche master est la branche par défaut quand vous créez un dépôt.
    - *git branch* pour lister les branche
    - *git branch nom_du_branch* pour creer une nouvelle branche
    - *git checkout nom_du_branche* pour change de branche
    - *git checkout -b nom_du_branche* pour creer et passer dessus pour l'utilizer
    - *git branch -d nome-du-branche* pou supprimer une branche
    - *git push origin nome_du_branch* pour envoyer vers le depot distant
    - *git merge nome_du_branch* pour fusionner une autre branche avec la branche active
    - *git log* pour lister les deniers commits