# Onini Events — site web

Site vitrine one-page pour Onini Events (organisation de mariage, traiteur et événements, Paris — France & pays voisins).

Hébergement : **GitHub Pages**, avec le domaine **www.onini-events.fr** (acheté chez IONOS).

## Contenu du dépôt

```
index.html                     → le site (une seule page)
assets/onini-events-logo.svg   → logo complet (icône + nom)
assets/onini-events-icone.svg  → icône seule
CNAME                          → domaine personnalisé pour GitHub Pages
.nojekyll                      → demande à GitHub de publier les fichiers tels quels
```

---

## Étape 1 — Envoyer le site sur GitHub

1. Sur [github.com](https://github.com), clique sur **New repository**.
   - Nom : `onini-events`
   - Visibilité : **Public** (GitHub Pages gratuit exige un dépôt public, sauf offre payante)
   - Ne coche aucune case d'initialisation.

2. Dans le dossier du projet, lance :

```bash
git init
git add .
git commit -m "Site Onini Events"
git branch -M main
git remote add origin https://github.com/TON-COMPTE/onini-events.git
git push -u origin main
```

Remplace `TON-COMPTE` par ton nom d'utilisateur GitHub.

---

## Étape 2 — Activer GitHub Pages

1. Dans le dépôt : **Settings → Pages**.
2. **Source** : *Deploy from a branch*.
3. **Branch** : `main`, dossier `/ (root)` → **Save**.
4. Au bout d'une à deux minutes, le site est visible sur `https://TON-COMPTE.github.io/onini-events/`.
5. Dans la même page, champ **Custom domain** : saisis `www.onini-events.fr` → **Save**.
   (Le fichier `CNAME` du dépôt contient déjà ce domaine.)

---

## Étape 3 — Pointer le domaine IONOS vers GitHub

Dans ton espace client IONOS : **Domaines & SSL → onini-events.fr → DNS** (gestion des enregistrements DNS).

### 3.1 Le sous-domaine `www` (obligatoire)

Crée ou modifie l'enregistrement :

| Type  | Nom / Hôte | Valeur / Pointe vers        | TTL    |
|-------|------------|-----------------------------|--------|
| CNAME | `www`      | `TON-COMPTE.github.io`      | 1 heure |

> Si IONOS a déjà un enregistrement `www` (CNAME ou A) créé par défaut, supprime-le ou modifie-le : il ne peut y en avoir qu'un seul pour `www`.

### 3.2 Le domaine sans `www` (conseillé)

Pour que `onini-events.fr` redirige aussi vers le site, crée ces enregistrements **A** (hôte `@`) :

| Type | Nom / Hôte | Valeur            |
|------|------------|-------------------|
| A    | `@`        | `185.199.108.153` |
| A    | `@`        | `185.199.109.153` |
| A    | `@`        | `185.199.110.153` |
| A    | `@`        | `185.199.111.153` |

Supprime les anciens enregistrements A / AAAA de `@` qui pointent vers un hébergement IONOS (page « domaine parqué » par exemple).

> Ces quatre adresses sont celles publiées par GitHub pour Pages. Vérifie qu'elles sont toujours à jour dans la documentation GitHub (« Managing a custom domain for your GitHub Pages site ») avant de les saisir.

### 3.3 Attendre la propagation

Compter de quelques minutes à 24 h. Tu peux vérifier avec [dnschecker.org](https://dnschecker.org) en saisissant `www.onini-events.fr`.

---

## Étape 4 — Activer le HTTPS

1. Retourne dans **Settings → Pages** du dépôt GitHub.
2. Quand le DNS est reconnu, la mention « DNS check successful » apparaît.
3. Coche **Enforce HTTPS** (la case devient disponible une fois le certificat généré, parfois après quelques minutes).

Le site est alors en ligne sur **https://www.onini-events.fr**.

---

## Mettre à jour le site ensuite

Modifie `index.html`, puis :

```bash
git add .
git commit -m "Mise à jour du site"
git push
```

GitHub Pages republie automatiquement en une à deux minutes.

## Dépannage rapide

- **« Domain does not resolve »** : le CNAME `www` n'est pas encore pris en compte ou pointe vers la mauvaise valeur (`TON-COMPTE.github.io`, sans `https://` ni chemin).
- **Page IONOS « bientôt disponible »** : un ancien enregistrement A/AAAA ou CNAME d'IONOS est resté, supprime-le.
- **Le domaine disparaît de GitHub après un push** : le fichier `CNAME` n'est plus à la racine du dépôt.
