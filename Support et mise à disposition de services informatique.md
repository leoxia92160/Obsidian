Pour crée un dépot GitHub il faut:
1. Aller sur Github 
2. cliquer sur le petit plus 
3. New Repository
4. Mettre le repository name
5. Le mettre en privée ou en public 
6. Ajouter un README ou non 
7. Et finalement crée le reposittory 
git config --global user.name "Prénom Nom"
git config --global user.email "ton.email@exemple.com"
cd chemin/vers/mon-projet
git init
git add .
git commit -m "Premier commit"
git branch -M main
git remote add origin https://github.com/utilisateur/nom-du-depot.git
git push -u origin main