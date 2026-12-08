# Réponses - TP 1

## A1
L'option `--global` applique la configuration à tous les dépôts de l'utilisateur courant. Git la range généralement dans `~/.gitconfig` ou via les fichiers de configuration du profil utilisateur.

## B1
`??` signifie que le fichier ou dossier n'est pas suivi par Git. `A` signifie qu'il a été ajouté à l'index. Les modifications sont d'abord dans le répertoire de travail, puis passent dans l'index avec `git add`, enfin dans un commit avec `git commit`.

## B2
`.gitignore` indique à Git les fichiers à ne pas suivre. `.env` est ignoré car il peut contenir des secrets ou des variables d'environnement sensibles.

## C1
`Fast-forward` signifie que `main` pouvait simplement avancer jusqu'au même commit que la branche sans fusion divergente. Git crée un commit de fusion lorsque les deux branches ont chacune évolué depuis leur ancêtre commun.

## D1
Un secret publié dans un commit reste visible dans l'historique Git et peut être récupéré par toute personne ayant accès au dépôt. Le supprimer ensuite ne suffit pas : il faut révoquer et remplacer le secret.

## E1
Le workflow est déclenché par un `push` sur `main` ou une `pull_request`. Il s'exécute sur une machine virtuelle GitHub hébergée avec `ubuntu-latest`. Sa durée dépend de chaque exécution et doit être relevée dans l'onglet Actions.

## E2
`permissions: contents: read` applique le principe des moindres privilèges : le workflow ne peut pas modifier le dépôt, les packages ou d'autres ressources sans autorisation. Des droits plus larges augmentent les dégâts possibles en cas de compromission.

## F1
Ligne exacte relevée dans le journal GitHub Actions : `AssertionError: 3 != 5`. Elle est précédée de `FAIL: test_haute (test_tickets.TestPriorite.test_haute)`. `git revert` est préférable à la suppression d'un commit déjà poussé : il crée un nouveau commit d'annulation, préserve l'historique partagé et permet à toute personne ayant récupéré le dépôt de comprendre la correction.

## G
Le schéma `commit -> test -> déploiement` et le tableau des étapes sont présents dans `PIPELINE.md`. L'analyse critique de l'utilisation de l'IA est présente dans `IA.md`.
