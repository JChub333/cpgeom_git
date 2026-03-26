# Découverte GIT
![logo png](images/GitHub_revisite.png)

Prise en main de GIT.

![logo png](images/fme_lizard_upscaled.png)

## Démonstration

> Création d'un repo local

```bash
mkdir 00-git-local
cd 00-git-local
```

> Edition d'un (ce) fichier readme.md, en guise de page d'accueil de mon futur repo

```bash
touch readme.md
```

## Les branches

On crée une branche idego

On va dessus

On fait des modifs et on ajoute un fichier tree.md

On commit le tout

On revient sur la branche main et on merge


## Ajouter une clé SSH

Vérifier si tu as déjà une clé SSH
```bash
ls ~/.ssh
```

Générer une clé SSH
```bash
ssh-keygen -t ed25519 -C "ton_email@example.com"
```

Ajouter la clé à l’agent SSH
```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

Ajouter la clé à GitHub
```bash
cat ~/.ssh/id_ed25519.pub
```

Tester la connexion SSH
```bash
ssh -T git@github.com
```

Vérifier ton remote Git
```bash
git remote -v
```
