# AIDE-MÉMOIRE DU TERMINAL LINUX

## 1. Se déplacer

| Commande | Ce qu'elle fait             | Exemple    |
| -------- | --------------------------- | ---------- |
| `pwd`    | Affiche le dossier actuel   | `pwd`      |
| `ls`     | Liste les fichiers          | `ls`       |
| `ls -a`  | Affiche les fichiers cachés | `ls -a`    |
| `cd`     | Change de dossier           | `cd ~/dev` |
| `cd ..`  | Retourne au dossier parent  | `cd ..`    |

## 2. Fichiers et dossiers

| Commande   | Ce qu'elle fait                        | Exemple                     |
| ---------- | -------------------------------------- | --------------------------- |
| `mkdir`    | Crée un dossier                        | `mkdir photos`              |
| `mkdir -p` | Crée plusieurs dossiers                | `mkdir -p projet/images`    |
| `touch`    | Crée un fichier vide                   | `touch notes.txt`           |
| `cp`       | Copie un fichier                       | `cp a.txt b.txt`            |
| `cp -r`    | Copie un dossier                       | `cp -r projet sauvegarde`   |
| `mv`       | Déplace ou renomme un fichier          | `mv ancien.txt nouveau.txt` |
| `rm`       | Supprime un fichier                    | `rm notes.txt`              |
| `rm -i`    | Demande confirmation avant suppression | `rm -i notes.txt`           |
| `rmdir`    | Supprime un dossier vide               | `rmdir photos`              |

## 3. Lire les fichiers

| Commande | Ce qu'elle fait              | Exemple               |
| -------- | ---------------------------- | --------------------- |
| `cat`    | Affiche tout le contenu      | `cat notes.txt`       |
| `less`   | Affiche page par page        | `less notes.txt`      |
| `head`   | Affiche les premières lignes | `head -n 5 notes.txt` |
| `tail`   | Affiche les dernières lignes | `tail -n 5 notes.txt` |
| `wc -l`  | Compte le nombre de lignes   | `wc -l notes.txt`     |

## 4. Rechercher

| Commande  | Ce qu'elle fait                  | Exemple                 |
| --------- | -------------------------------- | ----------------------- |
| `grep`    | Recherche un mot dans un fichier | `grep ERROR app.log`    |
| `grep -i` | Ignore les majuscules            | `grep -i error app.log` |
| `grep -r` | Recherche dans les sous-dossiers | `grep -r "todo" .`      |
| `find`    | Recherche un fichier par son nom | `find . -name "*.js"`   |

## 5. Redirections et enchaînements

| Symbole | Ce qu'il fait                          | Exemple                             |
| ------- | -------------------------------------- | ----------------------------------- | ----------------------------- |
| `>`     | Écrase le contenu précédent            | `ls > liste.txt`                    |
| `>>`    | Ajoute à la fin du fichier             | `echo "Bonjour" >> notes.txt        |
| `       | `                                      | Transmet le résultat à une commande | `grep ERROR app.log \| wc -l` |
| `sort`  | Trie les lignes par ordre alphabétique | `sort liste.txt`                    |

## 6. Autres commandes utiles

| Commande  | Ce qu'elle fait               | Exemple                   |
| --------- | ----------------------------- | ------------------------- |
| `echo`    | Affiche un texte              | `echo "Bonjour"`          |
| `date`    | Affiche la date               | `date`                    |
| `ls -R`   | Affiche les sous-dossiers     | `ls -R`                   |
| `tar -xzf | Décompresse une archive       | `tar -xzf archive.tar.gz` |
| `--help`  | Affiche l'aide d'une commande | `cp --help`               |
