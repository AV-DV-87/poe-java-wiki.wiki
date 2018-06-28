# Synchroniser un fork : 
https://help.github.com/articles/syncing-a-fork/
* `git add .`
* `git commit`
* `git push`
* `git remote add upstream https://github.com/AV-DV-87/modele-en-couche-v2`
* `git fetch upstream`
* `git add .`
* `git commit`
* `git fetch upstream`
* `git merge upstream/master`

# Se connecter à GIT 
* `git remote add origin https//github.com/USER/xxxx.git`
* `git remote -v (vérifier la connexion au git)`

# Charger fichier(s) à envoyer
* `git add nomfichier`
* `git status (voir ce qui est "add")`
* `git commit -m "xxxxxx" (commit le/les fichiers avec le message "xxxxxx")`

# Récupérer git de quelqu'un
`git clone https://github.com/USER/XXX.git`

# Envoyer
`git push origin master`

# Si conflit, une solution : 
* `git stash (mise de coté de vos modifs)`
* `git pull (rapatriement des modification du server)`
* `git stash pop ( fusion de la version pullé et de la votre)`
* `Ensuite sur Eclipse, il reste plus qu'à faire le tri/supprimer les doublons éventuels.`

# DOCUMENTATION OFFICIELLE
[GIT-DOC](https://git-scm.com/book/fr/v2)