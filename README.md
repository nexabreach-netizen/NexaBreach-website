# 🚀 NEXA BREACH - NOUVEAU SITE

## ✅ CE QUI A ÉTÉ FAIT

### Design & Structure:
- ✅ Refonte esthétique complète (moderne, clean, pro)
- ✅ Positionnement "Agence digitale complète" (pas juste chatbot)
- ✅ 4 services: Chatbot IA, Sites Web, SEO, Automatisation
- ✅ Page À propos (ton histoire, tes valeurs)
- ✅ Intégration Calendly pour booking calls
- ✅ Responsive mobile optimisé
- ✅ Animations smooth

### Fichiers créés:
```
/
├── index.html          → Homepage
├── a-propos.html       → Page À propos
├── style.css           → CSS moderne complet
├── script.js           → Interactions JS
├── GUIDE_CALENDLY.md   → Setup Calendly + Outlook
└── logo.png            → (à ajouter)
```

---

## 🎯 PROCHAINES ÉTAPES (TOI)

### 1. CALENDLY (15 min)
📖 **Suis le guide:** `GUIDE_CALENDLY.md`

**Actions:**
1. Créé compte Calendly gratuit
2. Connecte ton Outlook Calendar
3. Configure "Appel Découverte" (30 min)
4. Récupère ton lien (ex: `calendly.com/nexabreach/appel-decouverte`)
5. Remplace dans `index.html` ligne 207:
```html
<!-- AVANT -->
data-url="https://calendly.com/votre-lien-calendly?..."

<!-- APRÈS -->
data-url="https://calendly.com/nexabreach/appel-decouverte?..."
```

### 2. LOGO (5 min)
- Ajoute `logo.png` (45x45px min, format PNG transparent)
- Place-le à la racine du projet

### 3. DÉPLOIEMENT (10 min)

#### Option A: Hébergement gratuit (GitHub Pages)
```bash
# 1. Créé repo GitHub
git init
git add .
git commit -m "Nouveau site Nexa Breach"
git branch -M main
git remote add origin https://github.com/TON-USERNAME/nexa-breach-site.git
git push -u origin main

# 2. Active GitHub Pages
# Va dans Settings → Pages → Source: main branch → Save
# Ton site sera live sur: https://TON-USERNAME.github.io/nexa-breach-site
```

#### Option B: Hébergement custom (Vercel - gratuit)
```bash
# 1. Install Vercel CLI
npm install -g vercel

# 2. Déploie
vercel

# Suis les instructions, c'est ultra simple
# Ton site sera live en 2 min
```

#### Option C: Ton hébergement actuel
Si tu as déjà un hébergement (o2switch, OVH, etc.):
1. Upload tous les fichiers via FTP
2. Pointe ton domaine vers le dossier

---

## 📝 CHECKLIST AVANT MISE EN LIGNE

- [ ] Lien Calendly configuré dans index.html
- [ ] Logo ajouté (logo.png)
- [ ] Test sur mobile (Chrome DevTools → Toggle Device)
- [ ] Test booking Calendly (avec ton email perso)
- [ ] Email de confirmation Calendly personnalisé
- [ ] Toutes les pages chargent correctement

---

## 🎨 PERSONNALISATIONS FUTURES (Optionnel)

### 1. Ajouter ton domaine custom
Si tu as `nexabreach.com`:
- GitHub Pages: Settings → Pages → Custom domain
- Vercel: Dashboard → Domains → Add

### 2. Google Analytics
Ajoute tracking pour voir ton trafic:
```html
<!-- À ajouter avant </head> dans index.html -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXX');
</script>
```

### 3. Favicon
Créé favicon (16x16px):
```html
<!-- À ajouter dans <head> -->
<link rel="icon" type="image/png" href="favicon.png">
```

---

## 🔧 MODIFICATIONS RAPIDES

### Changer les prix:
Ouvre `index.html`, cherche les sections `.price` et modifie:
```html
<span class="amount">39€/mois</span>  <!-- Chatbot -->
<span class="amount">990€</span>       <!-- Site Web -->
<span class="amount">290€/mois</span> <!-- SEO -->
```

### Changer les couleurs:
Ouvre `style.css`, modifie les variables:
```css
:root {
  --gold: #d4af37;        /* Ta couleur principale */
  --gold-light: #f4d03f;  /* Variante claire */
  --gray-900: #18181b;    /* Texte foncé */
}
```

### Ajouter un service:
Copie une `<div class="service-card">` dans `index.html` et modifie le contenu.

---

## 📊 MÉTRIQUES À TRACKER

### Semaine 1:
- Nombre de visiteurs
- Taux de clic "Réserver un appel"
- Nombre de bookings Calendly

### Mois 1:
- Calls réalisés
- Taux conversion calls → devis
- Taux conversion devis → clients signés

**Objectif réaliste mois 1:**
- 50-100 visiteurs
- 2-5 bookings Calendly
- 1-2 clients signés

---

## 🚨 TROUBLESHOOTING

### "Calendly ne s'affiche pas"
→ Vérifie que le script Calendly est bien dans index.html:
```html
<script src="https://assets.calendly.com/assets/external/widget.js" async></script>
```

### "Le menu mobile ne marche pas"
→ Vérifie que `script.js` est bien chargé:
```html
<script src="script.js"></script>
```

### "Les fonts ne chargent pas"
→ Vérifie ta connexion internet. Les fonts Google doivent se charger.

---

## 💡 TIPS POUR MAXIMISER LES CONVERSIONS

### 1. Partage ton site partout:
- Signature email: "nexabreach.com"
- LinkedIn bio
- Instagram bio
- Groupe Facebook entrepreneurs Toulouse

### 2. Crée du contenu:
- Post LinkedIn: "Comment j'ai aidé une bijouterie à augmenter ses ventes de 40%"
- Carrousel Instagram: "4 raisons d'automatiser ton business en 2025"

### 3. Prospection directe:
- Email froid avec lien Calendly
- Message LinkedIn: "Salut [prénom], j'ai vu que tu gères [business]. J'aide des entrepreneurs comme toi à automatiser leur croissance avec l'IA. Ça t'intéresse qu'on en discute 15 min ? [Lien Calendly]"

---

## 🔥 PROCHAINES ÉVOLUTIONS (Roadmap)

### Court terme (1-2 semaines):
- [ ] Portfolio page (projets réalisés)
- [ ] Blog (1 article SEO par semaine)
- [ ] Témoignages clients (quand tu en auras)

### Moyen terme (1-2 mois):
- [ ] Formulaire contact (alternative à Calendly)
- [ ] Chat en direct (Crisp.chat gratuit)
- [ ] Landing pages spécifiques par service

### Long terme (3-6 mois):
- [ ] Espace client (dashboard)
- [ ] Programme affiliation
- [ ] App mobile ?

---

## 📞 BESOIN D'AIDE?

Si un truc bloque, ping-moi. On debug ensemble.

**Let's go capturer ces clients! 🚀**
