══════════════════════════════════════════
  ÉTAPES POUR DEPLOYER
══════════════════════════════════════════

ÉTAPE 1 — Créer une base de données gratuite (JSONBin)
───────────────────────────────────────────────────────
1. Va sur https://jsonbin.io
2. Crée un compte gratuit
3. Clique "CREATE BIN"
4. Mets ce contenu dans le bin :
   {"photos":[],"messages":[]}
5. Clique Save
6. Copie le BIN ID (ex: 64abc123...)
7. Va dans "API Keys" → copie ta Master Key

ÉTAPE 2 — Variables sur Vercel
───────────────────────────────
Dans ton projet Vercel → Settings → Environment Variables, ajoute :

  ADMIN_PASSWORD  →  ton-mot-de-passe
  JSONBIN_ID      →  (le bin ID de l'étape 1)
  JSONBIN_KEY     →  (la master key de l'étape 1)

ÉTAPE 3 — Push sur GitHub et déployer
───────────────────────────────────────
Dans le dossier love_vercel2 :

  git init
  git add .
  git commit -m "love gift"
  git branch -M main
  git remote add origin https://github.com/TON_NOM/Gift.git
  git push -u origin main --force

Puis sur Vercel → importe le repo → Deploy.
