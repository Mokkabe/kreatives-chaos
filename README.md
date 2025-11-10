# kreatives-chaos

main
│
├── develop
│   ├── feature/login
│   ├── feature/dashboard
│   └── release/1.0
│
└── hotfix/1.0.1

| Branch-Typ   | Zweck                                    | Basis   | Merge zurück in | Benennung       |
| ------------ | ---------------------------------------- | ------- | --------------- | --------------- |
| **main**     | Produktionscode (immer stabil)           | —       | —               | `main`          |
| **develop**  | Aktueller Entwicklungsstand              | main    | main            | `develop`       |
| **feature/** | Neue Features oder Tasks                 | develop | develop         | `feature/login` |
| **release/** | Vorbereitung eines Releases              | develop | main & develop  | `release/1.0`   |
| **hotfix/**  | Dringende Fehlerbehebungen in Produktion | main    | main & develop  | `hotfix/1.0.1`  |



🧩 Bonus: Typische Git-Befehle im Alltag
| Zweck                     | Befehl                                 |
| ------------------------- | -------------------------------------- |
| Aktuellen Branch anzeigen | `git branch`                           |
| Branch wechseln           | `git checkout <branch>`                |
| Änderungen holen          | `git pull`                             |
| Änderungen hochladen      | `git push`                             |
| Status prüfen             | `git status`                           |
| Commits anzeigen          | `git log --oneline --graph --decorate` |



⚙️ Schritt-für-Schritt Git-Workflow

für uns sind 1-4 wichtig! ab 5 übernimmt Pascal (bzw. in der Praxis der lead developer)

1️⃣ Repository klonen oder erstellen
git clone <repo-url>
cd <repo-name>

# oder:
git init

2️⃣ Basis-Branches einrichten (einmalig)

git checkout -b main
git checkout -b develop
git push -u origin main
git push -u origin develop

3️⃣ Neues Feature beginnen

git checkout develop
git pull
git checkout -b feature/login

→ Du arbeitest jetzt an deinem neuen Feature.

4️⃣ Änderungen machen und committen

git add .
git commit -m "Add login form"

→ Wiederhole das so oft du willst.

----hier fängt Pascals Workflow an-----
5️⃣ Feature abschließen

git checkout develop
git pull
git merge --no-ff feature/login -m "Merge feature/login"
git branch -d feature/login
git push origin develop

(--no-ff sorgt für nachvollziehbare Merge-Historie.)

6️⃣ Release vorbereiten

Wenn du z. B. Version 1.0 veröffentlichen willst:

git checkout develop
git pull
git checkout -b release/1.0

→ Jetzt kannst du nur noch Fehler beheben, keine neuen Features.

git commit -am "Fix minor bugs"

7️⃣ Release abschließen

git checkout main
git merge --no-ff release/1.0 -m "Release version 1.0"
git tag -a v1.0 -m "Version 1.0"
git checkout develop
git merge --no-ff release/1.0
git branch -d release/1.0
git push origin main develop --tags

8️⃣ Hotfix (z. B. Notfall-Bugfix in Produktion)

git checkout main
git checkout -b hotfix/1.0.1

→ Fix einfügen und committen:

git commit -am "Fix critical bug in login"
git checkout main
git merge --no-ff hotfix/1.0.1
git tag -a v1.0.1 -m "Hotfix 1.0.1"
git checkout develop
git merge --no-ff hotfix/1.0.1
git branch -d hotfix/1.0.1
git push origin main develop --tags

