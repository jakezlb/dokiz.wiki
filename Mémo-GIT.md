_$branchName = nom de votre branche_


**Pour créer votre propre branche, 3 lignes de commande sont à rentrer**

git pull (pour vérifier que vous avez tous les fichiers présents sur master)

git checkout -b $branchName (création de votre branche)

git push origin $branchName (push votre local sur votre branche)


**Mettre en ligne la branche**

 git push --set-upstream origin $branchName

**Ajouter une modification quand je suis sur ma branche**

git add

git commit -m “message”

git checkout master

git pull sur la master,

git merge $branchName

git push de $branchName

git checkout $branchName

git merge master


**Afficher le schéma des push**

 git log --oneline --graph
