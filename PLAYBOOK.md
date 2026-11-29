# PLAYBOOK

Mon aide-mémoire pour démarrer un projet proprement.

> Il faut utiliser comme terminal Ubuntu et non Gitbash car le Gitbash est dans Windows et ne voit ni mon dépôt dans Linux, ni ma clé SSH, ni ma configuration Git.

## Environnement
- Je travaille dans `~/dev` (Linux), pas dans `/mnt/c` : pour plus de rapidité, pour éviter des erreurs de droits d'accès (pas de conservation des droits d'accès `chmod` ignoré) (`/mnt/c` est le couloir qui mène de Windows à Linux(`~/dev`) et au milieu duquel il y a une porte qui fait des contrôles à chaque fois qu'on quitte de Windows à Linux et vice versa)
- Docker  : corriger l'erreur « permission denied » : il faut que je me rajoute à la liste des membres du groupe docker avec `sudo usermod -aG docker $USER` puis fermer ma session actuelle avec `wsl --shutdown` dans powershell puis rouvrir Ubuntu sinon quand je ferai le `docker run hello-world` on m'affichera "permission denied" car cette commande en l'exécutant, Linux me refusait l'accès au fichier `/var/run/docker.sock`.

## Git et GitHub
- Git a besoin de mon nom et e-mail pour : afin de savoir qui est à l'origine de chaque commit émis (traçabilité) -> `git config --global user.name leslienguiamba6-sudo` `git config --global user.email leslienguiamba6@gmail.com` `git config --global init.defaultBranch main` `git config --global core.autocrlf input`
- Je clone en SSH parce que : déjà pour plus de sécurité mais plus précisement parce qu'avec ssh la clé privée utilisée reste sur ma machine et je dois juste déverrouiller cette clé grâce à une phrase secrète qui par la suite prouvera à git que je l'ai en générant une signature alors qu'avec https, on utilise un jeton qui reste sur ma machine et s'il est volé, il donne accès à mon compte car il n'est pas protégé par une phrase secrète
- Avant de répondre yes à SSH : il faut se rassurer que non seulement le nom de domaine affiché est bien celui de git (car tout faute peut entrainer un attaque appelée typosquatting) mais aussi que l'empreinte est bien celle qui apparait sur le site officiel de github sinon on peut subir une attaque du type man in the middle.

## SSH
- `ssh-keygen -t ed25519 -C "felicie-wsl-ubuntu"` : création des paires de clé
- `ls -l ~/.ssh` : vérification des droits d'accès aux fichiers .ssh
- `cat ~/.ssh/id_ed25519.pub` : récupération de la clé public pour le dépôt git ; la clé publique se colle dans GitHub, Settings, SSH and GPG keys.
- `ssh -T git@github.com` : teste la connexion à GitHub ; à la première fois, vérifier l’empreinte avant de répondre yes
- `ssh-keygen -R githuh.com` : suppression du faux serveur à la liste des hôtes ssh
- `ssh-keygen -p -f ~/.ssh/id_ed25519` : création d'une nouvelle phrase secrète


## Python
- Au début de chaque projet Python, je crée un environnement virtuel dans le dossier du projet : `python3 -m venv .venv`, puis je l'active avec `source .venv/bin/activate` (le prompt affiche `(.venv)`).
- Je ne lance jamais `pip install` sans `(.venv)` actif, sinon le paquet va dans le système (dans ce cas, les projets se mélangent, je risque de perturber les outils du système, et mon requirements-dev.txt n’est plus fiable.).
- requirements.txt contient ce dont l’application a besoin pour tourner (fastapi, uvicorn) ; requirements-dev.txt commence par `-r requirements.txt` et ajoute les outils de développement (pytest, httpx). `pip freeze` liste tout ce qui est installé, donc je trie les paquets à la main entre les deux fichiers.
- `.venv` n'est pas dans Git (le `.gitignore` Python l'exclut) : il se recrée à partir de `requirements-dev.txt`. 

> Dans mon cas, `python3 -m venv` a échoué avec "ensurepip is not available", j’ai dû d'abord installer le module qui permet de créer des environnements virtuels avec `sudo apt install python3-venv`.

> Il ne faut pas confondre `apt` qui la commande qui permet d'installer des logiciel dans le système grâce à sudo et `pip` qui est la commande qui permt d'installer des paquets python dans l'environnement virtuel (Venv)

## API et tests
- L'API reçoit une demande HTTP, appelle la logique (service concerné) et renvoie une réponse (que la logique lui aura donné) avec un code de statut.
- Je lance l'API avec `uvicorn app.main:app --port 8000` : ce sera la commande du conteneur.
- `/sante` répond « ok » : c'est la route que Docker et Kubernetes interrogent pour savoir si l'application vit.
- Codes : `2xx` ça a marché, `4xx` le client s'est trompé, `5xx` le serveur a un problème. L'API traduit les exceptions Python en codes HTTP.
- `curl -i <adresse>` : tester qu'un service répond, et voir le code.
- `/docs` expose toutes les routes : à désactiver ou protéger en production.
- Les tests doivent être indépendants et reproductibles, sinon ils cassent le pipeline.

## Docker
Un conteneur vient vide : il lui faut un environnement (un interpréteur) pour exécuter l’application. Il est identique partout où on le lance : sur ma machine, dans un pipeline, sur un serveur.

- Dockerfile : C’est la recette (le fichier), mais c’est `docker build -t pharma-reservation:dev .` qui construit l’image à partir de lui, et c’est `docker run` qui lance un conteneur à partir de l’image.
```
Dockerfile -> docker build -> image -> docker run -> conteneur
```
- .dockerignore : la liste des fichiers que Docker ne doit pas recevoir. Les avantages : la rapidité de construction de l'image, la légèreté de l'image et aussi un projet sécurisé (les secrets ne risquent pas de s’y glisser par erreur)
- Sans nom ni étiquette (-t), l’image est difficile à identifier ; sans étiquette, Docker met latest, qui ne dit pas quelle version se cache derrière.
- Lancer l'application : `docker run --rm -p 8000:8000 pharma-reservation:dev`. L'option `-p 8000:8000` sert à ouvrir une porte qui fera communiquer le port 8000 de ma machine et le port 8000 du conteneur car le conteneur est isolé et personne ne peut lui parler de l'extérieur.
- Dans le `CMD`, j'écris `--host 0.0.0.0` parce que l'extérieur du conteneur doit communiquer avec lui (`127.0.0.1` dans un conteneur désigne l'intérieur du conteneur et si uvicorn n'écoute que là, curl ne pourra l'atteindre).
- Dans le Dockerfile, je copie d'abord `requirements.txt` et j'installe les paquets, puis je copie le code, parce que Docker garde en mémoire le résultat de chaque étape (le cache). Donc un changement de code ne refait pas l'installations des paquets.
- Seul `requirements.txt` entre dans l'image, donc `pytest` n'y est pas.
- Avant de choisir une image de base, je vérifie s'il y a un préfixe devant le nom de l'image (le nom, devant les deux-points). L'image officielle n'a aucun préfixe.

## Pipeline CI
Un pipeline c'est une suite d'étapes qui s'exécute à chaque `push` ou `pull_request` sur une machine vide chez GitHub (machine virtuelle).

- `ci.yml` est le fichier qui me permet de créer mon pipeline (ma recette) et l'exécution de ce fichier est mon pipeline
- Lors de l'écriture du fichier ci.yml il n'y a jamais de tabulations juste des espaces, on met deux espaces par niveaux, un tiret par élément listé et des valeurs de version entre guillemets pour éviter qu'ils ne soient confondues avec des nombres ordinaires (sans guillemets, 3.10 est lu comme 3.1)
- Certains mots sont imposés par GitHub directement (`pull_request`, `name`, etc) ou par les actions (`actions/setup-python` qui impose `python-version`) et pour éviter les erreurs ils sont à copier depuis la documentation
- Il est important de vérifier que le pipeline réagit bien face aux erreurs. un pipeline qui n’a jamais échoué n’a rien prouvé ; j’ai donc cassé un test volontairement (croix rouge), puis j’ai réparé avec git revert (coche verte).
- `actions/checkout` télécharge le code depuis GitHub : sans lui, la machine est vide.
- Le pipeline fait `docker build` mais pas `docker run`.
- Après un échec, GitHub arrête les étapes suivantes.

## Pytest
- Je lance mes tests avec `python -m pytest`, pas `pytest` seul : `python -m` met la racine du projet dans les chemins de recherche de Python (c'est-à-dire pharma-reservation, donc il trouve app). J'ai testé : `pytest` seul donne `No module named 'app'` (il ajoute plutôt le dossier `tests/` uniquement et ce dossier ne contient pas app).

## Gitleaks (détection de secrets)
- Ce qu'il fait : il cherche tout ce qui ressemble à un secret
- `--redact` sert à cacher le secret et écrit `REDACTED`. Sans lui, le pipeline republierait le secret dans ses propres journaux.
- `--exit-code=2` : le `2` veut dire que Gitleaks a trouvé des secrets dans le code. Si c'est `0` ça veut dire que Gitleaks n'a pas trouvé de secrets. Tout nombre différent de 0 fait passer l'étape au rouge et les étapes suivantes ne sont pas exécutées.
- L'entropie : c'est ce qui permets de voir si mon secret est assez aléatoire et difficile à deviner. L'entropie ne mesure pas la longueur. Elle mesure à quel point les caractères sont imprévisibles. Une suite très longue comme aaaaaaaaaaaaaaaa a une entropie basse, alors qu'une suite courte tirée au hasard en a une plus haute. Elle permet d'éviter les fausses alertes sur des valeurs prévisibles, avec la limite que ça peut laisser passer un secret trop régulier.
- Test du faux secret : j'ai créé une branche jetable `test/faux-secret` et via cette branche j'ai créé un fichier qui contenait un faux secret puis j'ai pousser cette branche vers mon dépôt distant et le pipeline avait une croix rouge signe que le Gitleaks a bien détecter le secret et les étapes suivantes ont été ignorées. Un secret ne peut plus passer sans être signalé.
- Un secret commité : il ne suffit pas de d'effacer le commit car il sera toujours présent dans l'historique, il faut le révoquer (on révoque d'abord, on nettoie l'historique ensuite si c'est possible.).

## pip-audit (failles dans les dépendances)
- Ce qu'il fait : il cherche les failles (vulnérabilités) dans les dépendances que mon app utilise
- Je lui donne `requirements.txt` parce que c'est le fichier qui contient tous les paquets que mon app utilise pour fonctionner et c'est ce fichier que `Dockerfile` lit pour construire mon image
- Ses limites : il ne voit que les failles qui sont déjà déjà publiées dans une base de vulnérabilités et il ne ragrde pas aussi mon code, et le système de base de l'image
- Test : avec `flask==0.5`, afin de vérifier si `pip-audit` fonctionne bien, j'ai créé un dossier contenant un fichier texte dans lequel il y avait écrit un paquet réputé pour ses failles, j'ai lancé `pip-audit` avec ce fichier .txt et il a détecté 8 vulnérabilités avec un code de sortie de `1`; avec une version corrigée, c'est-à-dire `flask==3.1.3` tout a bien fonctionné avec un code de sortie de `0` car il n'y avait aucune vulnérabilité connue.

## Pipeline et Pull Request
- Une PR sert à faire une demande de fusion : je propose les changements d'une branche pour main, le pipeline les vérifie, et une personne peut les relire avant que je fusionne.
- Le pipeline se lance sur `pull_request` pour vérifier que les tests passent et que le code est sûr avant qu'il ne soit fusionné dans `main`. Il se lance aussi sur `push` parce que la fusion produit un résultat qui n'a pas été testé, et parce que chaque `push` de ma branche déclenche le pipeline.
- Après une fusion, je resynchronise ma branche avec `git checkout main`, `git pull origin main`, `git checkout home`, `git merge main`. Après la fusion, main contient un commit que home n'a pas, c'est pour cela qu'il faut mettre les deux branches au même niveau.

## Réflexes
- Un contrôle qui n'a jamais échoué n'a rien prouvé : il faut le tester
- Avant d'utiliser une action ou un outil, je vérifie Qui est l'auteur?, Comment l'utiliser? et Comment mes données sont-elles utilisées?
- `~` désigne mon dossier personnel (raccourci), et `/tmp` est un dossier du système