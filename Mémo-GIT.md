**Pour créer votre propre branche, 3 lignes de commande sont à rentrer **

git pull (pour vérifier que vous avez tous les fichiers présents sur master)

git checkout -b nomdevotrebranche (création de votre branche)

git push origin nomdevotrebranche (push votre local sur votre branche)


**Mettre en ligne la branche**

 git push --set-upstream origin adeline

**Ajouter une modification quand je suis sûr ma branche **

git add

git commit -m “message”

git checkout master

git pull sur la master,

git merge NomBranche 

git push de NomBranche  

git checkout NomBranche

git merge master


**Afficher le schéma des push **

 git log --oneline --graph
