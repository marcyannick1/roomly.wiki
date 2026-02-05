## 1. Pré-requis

- Git installé (`git --version`)
- Accès au repository GitHub
- Clé SSH configurée **ou** authentification HTTPS

---

## 2. Récupérer le projet

### Cloner le dépôt
```bash
git clone git@github.com:organisation/projet.git
cd projet
```

### Vérifier les branches
```bash
git branch -a
```

Branches principales attendues :
- `main` : version stable / production
- `develop` : branche d’intégration

---

## 3. Règles fondamentales

❌ **Interdictions**
- Ne jamais commit directement sur `main`
- Ne jamais push directement sur `develop`
- Ne jamais réécrire l’historique partagé

✅ **Obligations**
- Toujours travailler sur une branche dédiée
- Une branche = un sujet
- Toujours passer par une Pull Request

---

## 4. Workflow standard

### 1️⃣ Se mettre à jour
```bash
git checkout develop
git pull origin develop
```

---

### 2️⃣ Créer une branche de travail

#### Convention de nommage
```text
type/description-courte
```

Types autorisés :
- `feat/` : fonctionnalité
- `fix/` : bug
- `refactor/` : refonte
- `chore/` : maintenance
- `docs/` : documentation

Exemple :
```bash
git checkout -b feat/authentication
```

---

### 3️⃣ Développer

- Commits petits et cohérents
- Tester avant commit
- Un sujet par branche

---

### 4️⃣ Commit
```bash
git add .
git commit -m "feat(auth): ajout du login utilisateur"
```

---

## 5. Convention de messages de commit

```text
type(scope): message clair
```

Types : `feat`, `fix`, `refactor`, `docs`, `test`, `chore`

Exemples :
```text
feat(api): ajout endpoint utilisateur
fix(ui): correction navbar
```

---

## 6. Push
```bash
git push origin feat/authentication
```

---

## 7. Pull Request

- Base : `develop`
- Description claire
- Lien ticket si existant

Checklist :
- Code OK
- Tests OK
- Conventions respectées

---

## 8. Revue & merge

- Corrections sur la même branche
- Merge via Squash
- Suppression de la branche après merge

---

## 9. Synchronisation
```bash
git checkout develop
git pull origin develop
```

---

## 10. Bonnes pratiques

- Pull régulièrement
- Une PR = un sujet
- Supprimer les branches inutiles

```bash
git branch -d feat/authentication
```

---
