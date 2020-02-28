**Pour créer votre propre branche, 3 lignes de commande sont à rentrer**

git pull (pour vérifier que vous avez tous les fichiers présents sur master)

git checkout -b nomdevotrebranche (création de votre branche)

git push origin nomdevotrebranche (push votre local sur votre branche)


**Mettre en ligne la branche**

 git push --set-upstream origin nomdevotrebranche 

**Ajouter une modification quand je suis sur ma branche**

git add

git commit -m “message”

git checkout master

git pull sur la master,

git merge nomdevotrebranche 

git push de nomdevotrebranche 

git checkout nomdevotrebranche 

git merge master


**Afficher le schéma des push**

 git log --oneline --graph
