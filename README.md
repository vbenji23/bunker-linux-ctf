# 🐧 Bunker Linux — CTF d'élévation de privilèges

> Wargame Linux jouable directement dans le navigateur. Tu arrives dans le bunker **BUNKER-7** avec le compte le plus bas, `recrue`, et tu dois remonter toute la chaîne de commandement jusqu'à **root**.

**▶️ Jouer :** `https://vbenji23.github.io/bunker-linux-ctf/`

![Niveaux](https://img.shields.io/badge/niveaux-6-green) ![Catégorie](https://img.shields.io/badge/catégorie-privesc%20Linux-blue) ![Stack](https://img.shields.io/badge/stack-HTML%2FJS%20sans%20dépendance-lightgrey)

---

## 🎯 Le principe

Chaque membre du personnel du bunker a laissé une erreur de configuration classique sous Linux. Pour chaque niveau :

1. Tu trouves le drapeau `BUNKER{...}` et tu le valides avec `valider BUNKER{...}`.
2. Le même fichier te donne le mot de passe du compte suivant.
3. Tu changes de compte avec `su <utilisateur>`.

| Niveau | Compte | Notion travaillée |
|:-:|---|---|
| 0 | `recrue` | Se repérer : `ls`, `cat` |
| 1 | `sentinelle` | Fichiers et dossiers cachés |
| 2 | `operateur` | Fuite d'informations dans `.bash_history` |
| 3 | `technicien` | Règle `sudo` trop permissive (joker `*`) |
| 4 | `ingenieur` | Binaire **SUID** détourné |
| 5 | `commandant` | Script **cron** exécuté par root et modifiable par tous |
| 🏁 | `root` | Prise de contrôle totale |

## 🖥️ Le terminal

Le faux terminal simule un vrai système Linux :

- un système de fichiers avec propriétaires et droits `rwx` réellement vérifiés ;
- les comptes et `su`, `sudo -l` / `sudo -u`, le bit SUID, et une tâche cron qui tourne toute seule (ou avec `sleep`) ;
- les commandes `ls -la`, `cd`, `cat`, `grep`, `find -perm -4000 / -writable`, `file`, `echo > / >>`, `cp`, `chmod`, `head`, `tail`… ;
- la complétion avec `Tab`, l'historique avec `↑ ↓`, `Ctrl+C` et `Ctrl+L`.

Tape `help` pour la liste complète et `indice` si tu bloques : les indices sont progressifs.

> 💡 Le dernier niveau a **plusieurs solutions**. Lire le drapeau directement, ou faire travailler le cron pour obtenir un vrai shell root… À toi de voir.

## 📚 Objectif pédagogique

Ces six failles font partie des vérifications de base d'un pentest interne sous Linux (ce que des outils comme LinPEAS recherchent automatiquement). Le jeu permet de les comprendre **sans aucune machine virtuelle**, dans un environnement 100 % fictif et sans risque.

Après chaque niveau, une bonne question à se poser : *comment l'administrateur aurait-il dû corriger ça ?* Cherche-la, ça fait partie du jeu.

## 🗂️ Structure du dépôt

```
bunker-linux-ctf/
├── index.html   ← le jeu complet (moteur du terminal + données encodées)
├── README.md
└── LICENSE
```

Aucune dépendance : ouvre `index.html` dans un navigateur et c'est parti.

Les données du jeu sont encodées dans `index.html` pour que les drapeaux ne soient pas lisibles d'un coup d'œil dans le code source. **Ce n'est pas une vraie protection** : tout s'exécute côté client. Le but, c'est de jouer le jeu 😉

Pas de write-up publié : bloqué ? Tape `indice` dans le terminal.

## 🚀 Publier sur GitHub Pages

`Settings` → `Pages` → Source : `Deploy from a branch` → branche `main`, dossier `/ (root)`.

## ⚖️ Avertissement

Projet éducatif. Le bunker, les comptes et les systèmes sont entièrement fictifs et simulés dans le navigateur. Les techniques présentées ne doivent être utilisées que sur des systèmes pour lesquels tu as une autorisation explicite.

---

Réalisé par **Benjamin Vincenti**, étudiant en cybersécurité à Guardia Cybersecurity School · [GitHub](https://github.com/vbenji23) · [TryHackMe](https://tryhackme.com/p/bvincenti)
