# Déploiement prod : Vercel + Cloudflare (sans transfert de domaine)

Guide **pas à pas** pour publier le site vitrine MSK Création sur Vercel, en gardant le domaine sur **Cloudflare** (DNS seulement : pas de transfert registrar, pas de changement de nameservers vers Vercel).

**Canonique cible :** `https://www.mskcreation.net`  
**Apex :** `mskcreation.net` → redirige vers `www`  
**Preview :** branche `dev`  
**Production :** branche `main`

Références :

- Checklist mémoire : [`PROD_GO_LIVE_CHECKLIST.md`](./PROD_GO_LIVE_CHECKLIST.md)
- Preview : [`VERCEL_PREVIEW.md`](./VERCEL_PREVIEW.md)
- Contact / Resend : [`../design/CONTACT_BACKEND.md`](../design/CONTACT_BACKEND.md)
- Search Console : [`GOOGLE_SEARCH_CONSOLE.md`](./GOOGLE_SEARCH_CONSOLE.md)

---

## 0. Ce que « redirection » veut dire ici

| Action | On le fait ? | Pourquoi |
|--------|--------------|----------|
| Transférer le domaine (registrar → Vercel) | **Non** | Cloudflare / registrar restent propriétaires |
| Changer les nameservers vers Vercel | **Non** | DNS Setup Cloudflare = **Full** : on garde Cloudflare |
| Pointer DNS (A / CNAME) vers Vercel | **Oui** | Le trafic web arrive sur le déploiement Vercel |
| Redirection apex → `www` | **Oui** (recommandé) | Aligné avec `VITE_SITE_ORIGIN=https://www.mskcreation.net` |

Analogie : Cloudflare reste le « carnet d’adresses » ; Vercel est l’adresse où le site habite.

---

## 1. État actuel (audit 2026-11-27)

### 1.1 Vercel (projet `site-web-msk`)

| Élément | État |
|---------|------|
| Projet | `site-web-msk` (team MSK) · framework React Router |
| Domaine custom | **Aucun** (seulement `site-web-msk.vercel.app`) |
| Env **Preview** | Présentes : `VITE_SITE_ORIGIN`, `CONTACT_EMAIL_*`, `RESEND_API_KEY` |
| Env **Production** | **Absentes** → à créer avant cutover |
| Dernier deploy | Branche `dev` READY (preview) |
| Production Branch | Doit rester / être **`main`** |

### 1.2 Cloudflare (`mskcreation.net`)

| Élément | État |
|---------|------|
| DNS Setup | **Full** (OK : on ne touche pas aux NS) |
| Apex `mskcreation.net` | A → `75.2.60.5` (IP type Vercel) · **DNS only** |
| Sous-domaines Vercel déjà | `kotiz`, `lakou` → `*.vercel-dns-017.com` |
| Mail / Hostinger / Outlook | CNAME / enregistrements mail présents → **ne pas supprimer** |
| `app.`, `courrier.` | Autres services → **ne pas toucher** |

### 1.3 Git

| Branche | Rôle |
|---------|------|
| `dev` | Preview continue |
| `main` | Production (à aligner via merge `dev` → `main` au cutover) |

---

## 2. Prérequis (humain)

Avant de commencer :

1. Accès **Vercel** team MSK (`mskcreations-projects`) sur le projet `site-web-msk`
2. Accès **Cloudflare** sur `mskcreation.net` → DNS → Records
3. Accès **Resend** : domaine `mskcreation.net` = Verified
4. Accès **GitHub** repo `MSKCREATION-DEV/site_web_msk`
5. Machine locale avec Node 22+ pour `npm run check` / `build`

**Ne jamais coller** `RESEND_API_KEY` dans le chat, un ticket, ou git.

---

## 3. Phase A — Préparer le code (avant DNS)

### A1. Vérifier localement la révision à publier

Sur la branche `dev` (révision validée Desktop) :

```bash
cd /chemin/vers/site_web_msk
git checkout dev
git pull origin dev
npm ci
npm run check
npm run build
```

Tout doit être vert. Sinon : corriger avant toute suite.

### A2. Smoke Preview (déjà sur Vercel)

1. Ouvrir le dernier Preview `dev` (URL `*.vercel.app` du projet)
2. Tester :
   - `/fr` et `/en`
   - Ancres nav (`#travaux`, `#services`, `#equipe`, `#approche`, `#contact`)
   - 1 fiche `/fr/travaux/prosperity`
   - Formulaire contact FR + EN → e-mail reçu + message Figma « Brief reçu »
3. Si contact échoue : vérifier env **Preview** + Redeploy (voir [`VERCEL_PREVIEW.md`](./VERCEL_PREVIEW.md))

### A3. Clé Resend **Production** (nouvelle, dédiée)

1. [Resend → API Keys](https://resend.com/api-keys) → **Create API Key**
2. Nom : `site-web-msk-prod`
3. Permission : **Sending access**
4. Stocker dans 1Password / gestionnaire d’équipe (pas dans git)

Ne pas réutiliser la clé Preview en Production.

---

## 4. Phase B — Variables d’environnement Production (Vercel)

Dashboard → projet **`site-web-msk`** → **Settings → Environment Variables**.

Ajouter / dupliquer en scope **Production** uniquement (pas Preview) :

| Name | Value | Notes |
|------|--------|-------|
| `VITE_SITE_ORIGIN` | `https://www.mskcreation.net` | **Sans** `/` final. Injecté au **build** |
| `CONTACT_EMAIL_ENABLED` | `1` | Active l’envoi |
| `RESEND_API_KEY` | `(clé site-web-msk-prod)` | Sensitive |
| `CONTACT_EMAIL_FROM` | `MSK Création <noreply@mskcreation.net>` | Domaine Verified |
| `CONTACT_EMAIL_TO` | `contact@mskcreation.net` | Aligné footer |

Contrôles :

- [ ] Scope = **Production** (pas seulement Preview)
- [ ] Aucune typo sur `VITE_SITE_ORIGIN` (https, `www`, pas de slash)
- [ ] Preview conserve ses propres valeurs (URL `*.vercel.app`)

**Important :** après création / modification des env Production, il faudra un **Redeploy Production** (sinon le build garde d’anciennes valeurs `VITE_*`).

Gate locale (simulation) :

```bash
VITE_SITE_ORIGIN=https://www.mskcreation.net npm run check:origin -- --strict
```

---

## 5. Phase C — Branches Vercel + merge `dev` → `main`

### C1. Settings Git du projet

Dashboard → **Settings → Git** :

| Setting | Valeur |
|---------|--------|
| Production Branch | **`main`** |
| Preview | déploiements sur `dev` (et PR) |

### C2. Merge vers `main` (humain, depuis une machine avec SSH Git)

```bash
git checkout main
git pull origin main
git merge origin/dev   # ou PR GitHub : base main ← compare dev
# résoudre conflits si besoin
npm run check
npm run build
git push origin main
```

Alternative UI : GitHub → Pull Request `dev` → `main` → Merge.

Conséquence : Vercel déploie **Production** depuis `main`.

### C3. Vérifier le déploiement Production (URL `.vercel.app` temporaire)

Avant de toucher le DNS public :

1. Dashboard → Deployments → dernier deploy **Production** = READY
2. Ouvrir l’URL Production Vercel (alias projet)
3. Smoke rapide `/fr` (le `VITE_SITE_ORIGIN` pointe déjà vers `www` : canonical / OG diront `www` même si l’host est encore `*.vercel.app` — normal jusqu’au DNS)

Si le build Production échoue : lire les logs, corriger sur `dev`, re-merger.

---

## 6. Phase D — Ajouter le domaine dans Vercel (sans transfert)

### D1. Ajouter `www` (domaine principal)

1. Vercel → projet `site-web-msk` → **Settings → Domains**
2. **Add** → `www.mskcreation.net`
3. Noter exactement les instructions DNS affichées (souvent) :

| Type | Name | Value (exemple — **prendre la valeur UI Vercel**) |
|------|------|-----------------------------------------------------|
| CNAME | `www` | `cname.vercel-dns.com` **ou** `xxxx.vercel-dns-017.com` |

Comme `kotiz` / `lakou`, MSK utilise déjà des cibles `vercel-dns-017.com` : suivez **la cible affichée pour ce projet**.

### D2. Ajouter l’apex `mskcreation.net`

1. **Add** → `mskcreation.net`
2. Configurer la redirection Vercel :
   - Redirect **`mskcreation.net` → `www.mskcreation.net`** (301)
3. Noter l’enregistrement A demandé (exemples courants Vercel) :

| Type | Name | Value (exemple — **prendre la valeur UI Vercel**) |
|------|------|-----------------------------------------------------|
| A | `@` / `mskcreation.net` | `76.76.21.21` **ou** autre IP listée |

Aujourd’hui Cloudflare a déjà un A apex → `75.2.60.5`.  
**Action :** remplacer / aligner sur **exactement** l’IP que Vercel affiche pour *ce* projet (ne pas inventer).

### D3. Ne pas faire

- Ne pas « Transfer domain to Vercel »
- Ne pas changer les nameservers Cloudflare
- Ne pas supprimer les CNAME mail / Hostinger / Outlook
- Ne pas modifier `kotiz`, `lakou`, `app`, `courrier` sauf besoin métier explicite

---

## 7. Phase E — Cloudflare DNS (pointage uniquement)

Cloudflare → `mskcreation.net` → **DNS → Records** → **Add** / **Edit**.

### E1. Enregistrement `www`

| Champ | Valeur |
|-------|--------|
| Type | **CNAME** |
| Name | `www` |
| Target | *(valeur Vercel Domains pour www)* |
| Proxy status | **DNS only** (nuage gris) au départ |
| TTL | Auto |

Si un ancien `www` pointe ailleurs : le **modifier**, ne pas en créer un doublon.

### E2. Enregistrement apex `@`

| Champ | Valeur |
|-------|--------|
| Type | **A** |
| Name | `@` (ou `mskcreation.net`) |
| IPv4 | *(IP Vercel Domains pour apex)* |
| Proxy status | **DNS only** (gris) au départ |
| TTL | Auto |

Éditer l’A existant (`75.2.60.5` → IP demandée) plutôt que d’empiler plusieurs A conflictuels.

### E3. Proxy Cloudflare (orange) — stratégie MSK

| Étape | Recommandation |
|-------|----------------|
| Première validation SSL Vercel | **DNS only** (gris) sur `www` + apex |
| Après certificat Vercel Valid | Optionnel : passer en **Proxied** (orange) |
| Si Proxied | SSL/TLS Cloudflare → mode **Full (strict)** |

Éviter Proxied + SSL « Flexible » (boucles / mixed content).

### E4. Vérifier la propagation

```bash
dig CNAME www.mskcreation.net +short
dig A mskcreation.net +short

# Doit coller aux valeurs affichées dans Vercel → Domains
curl -IL https://www.mskcreation.net
curl -IL https://mskcreation.net
# apex doit finir en 301/308 vers https://www.mskcreation.net/...
```

Dans Vercel → Domains : statut **Valid** + certificat SSL provisionné.

Délai typique : quelques minutes → quelques heures (TTL).

---

## 8. Phase F — Redeploy Production après DNS

Une fois le domaine Valid :

1. Vercel → Deployments → dernier Production → **⋯ → Redeploy**  
   (garantit `VITE_SITE_ORIGIN=https://www.mskcreation.net` dans le build servi sur le domaine)
2. Attendre READY

---

## 9. Phase G — Smoke tests prod (bloquant)

### G1. Pages

Ouvrir et vérifier :

- [ ] `https://www.mskcreation.net/` → redirect `/fr`
- [ ] `https://www.mskcreation.net/fr`
- [ ] `https://www.mskcreation.net/en`
- [ ] `https://www.mskcreation.net/fr#equipe` (pas de chevauchement nav / eyebrow)
- [ ] Une fiche : `https://www.mskcreation.net/fr/travaux/prosperity`
- [ ] Apex `https://mskcreation.net` → redirige vers `www`

### G2. Contact

- [ ] Envoi FR → mail sur `contact@mskcreation.net` + UI « Brief reçu »
- [ ] Envoi EN idem
- [ ] Reply-To = e-mail du visiteur

Rollback immédiat si spam / panne :

1. Retirer `CONTACT_EMAIL_ENABLED` (Production) **ou** le mettre ≠ `1`
2. Redeploy Production → UI « bientôt disponible » (pas de faux succès)

### G3. SEO runtime

```bash
ORIGIN=https://www.mskcreation.net

curl -sS "$ORIGIN/robots.txt"
# → Sitemap: https://www.mskcreation.net/sitemap.xml

curl -sS "$ORIGIN/sitemap.xml" | head -80
# → URLs en https://www.mskcreation.net/...

# Meta : View Source sur /fr → canonical + hreflang vers www
```

---

## 10. Phase H — Juste après prod (SEO / ops)

### H1. Google Search Console

Suivre [`GOOGLE_SEARCH_CONSOLE.md`](./GOOGLE_SEARCH_CONSOLE.md) :

1. Propriété **domaine** `mskcreation.net` (TXT DNS Cloudflare) **ou** préfixe URL `https://www.mskcreation.net`
2. Vérifier
3. Soumettre `https://www.mskcreation.net/sitemap.xml`
4. Inspection URL : `/fr`, `/en`, 1 fiche

### H2. Partage social (smoke)

- LinkedIn / Facebook Sharing Debugger / Slack : coller `https://www.mskcreation.net/fr`
- Note connue : OG = PNG hero lourd (~8 Mo) → P2 export Figma 1200×630

### H3. Mettre à jour la checklist

Dans [`PROD_GO_LIVE_CHECKLIST.md`](./PROD_GO_LIVE_CHECKLIST.md), passer les lignes concernées à **fait** (commit doc OK).

---

## 11. Ce qui était prévu « avant prod » — statut d’intégration

### 11.1 Bloquant (à faire dans ce guide)

| Item | Où | Statut guide |
|------|-----|--------------|
| Env Production Resend + `VITE_SITE_ORIGIN` | Phase B | **à faire** humain |
| Merge `dev` → `main` | Phase C | **à faire** humain |
| Domaine Vercel + DNS Cloudflare | Phases D–E | **à faire** humain |
| Redeploy + smoke + robots/sitemap | Phases F–G | **à faire** humain |
| Search Console | Phase H | **à faire** humain |

### 11.2 Déjà en place (ne pas refaire)

| Item | Statut |
|------|--------|
| Resend choisi + domaine e-mail Verified | fait |
| Honeypot + rate-limit contact | fait |
| robots.txt + sitemap SSR | fait |
| Gate `check:origin` | fait |
| Projet Vercel + Preview `dev` + env Preview | fait |
| UX contact honnête si env absente | fait |

### 11.3 Recommandé bientôt (non bloquant cutover DNS)

| Item | Note |
|------|------|
| **Page confidentialité RGPD (Q29)** | Validation copy produit avant code ; liens footer / contact |
| QA Desktop vs Figma (home + fiches) | Go-live possible avec dette visuelle documentée |
| Options Service / Budget (Q03) | Livrées ; validation designer |

### 11.4 Plus tard / optionnel

| Item | Quand |
|------|-------|
| Bandeau cookies | Seulement si Analytics / pixels (V1 = N/A) |
| Captcha (Turnstile) | Si spam formulaire |
| Upstash rate-limit | Si multi-instance / abus |
| OG 1200×630 Figma | P2 partages sociaux |
| CDN R2 / `VITE_ASSET_BASE_URL` | Quand volume assets le justifie |
| Mobile Figma (Q31) | Quand frames livrés |

---

## 12. Ordre chronologique (checklist condensée)

```text
□ A1  npm run check + build sur dev
□ A2  Smoke Preview contact FR/EN
□ A3  Créer clé Resend site-web-msk-prod
□ B   Env Production Vercel (5 variables)
□ C1  Production Branch = main
□ C2  Merge / PR dev → main + push
□ C3  Deploy Production READY (URL vercel.app)
□ D   Add www + apex dans Vercel Domains (redirect apex→www)
□ E   Cloudflare : CNAME www + A @ (DNS only) — valeurs = UI Vercel
□ E   dig / curl OK · Domains = Valid · SSL OK
□ F   Redeploy Production
□ G   Smoke www + contact + robots/sitemap
□ H   Search Console + sitemap + inspections
□     (Bientôt) Q29 confidentialité
```

---

## 13. Dépannage rapide

| Symptôme | Piste |
|----------|--------|
| Domaine Vercel « Invalid Configuration » | Comparer `dig` aux valeurs UI ; supprimer doublons A/CNAME |
| SSL pending longtemps | Rester en DNS only ; attendre ; vérifier pas de conflit proxy Flexible |
| Site OK en `*.vercel.app` mais pas sur `www` | DNS pas propagé / mauvais CNAME / mauvais projet Vercel |
| Canonical encore en localhost / preview | `VITE_SITE_ORIGIN` Production manquant ou Redeploy oublié |
| Formulaire « bientôt disponible » | `CONTACT_EMAIL_ENABLED` ≠ `1` ou clé absente en Production |
| Mail non reçu | Resend logs ; From domaine Verified ; spam |
| Apex ne redirige pas vers www | Redirect manquant dans Vercel Domains |
| Mail Hostinger cassé | On a touché un MX/TXT/CNAME mail par erreur → restaurer |

---

## 14. Rollback / urgence

| Situation | Action |
|-----------|--------|
| Bug UI critique | Rollback deployment Vercel (Deployments → Promote previous) |
| Spam contact | Retirer `CONTACT_EMAIL_ENABLED` + Redeploy |
| DNS catastrophique | Remettre l’ancien A/CNAME Cloudflare (noter les valeurs **avant** édition) |
| Besoin de couper le site public | Sur Cloudflare : Pause / page maintenance **ou** retirer le domaine du projet Vercel (dernier recours) |

---

*Dernière révision : 2026-11-27 · Projet Vercel `site-web-msk` · Domaine Cloudflare `mskcreation.net` (DNS Full, sans transfert).*
