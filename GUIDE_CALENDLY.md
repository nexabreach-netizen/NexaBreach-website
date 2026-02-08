# 📅 GUIDE CALENDLY - SETUP COMPLET

## 🎯 OBJECTIF
Intégrer Calendly dans ton site avec synchronisation Outlook pour gérer automatiquement tes appels prospects.

---

## ÉTAPE 1: CRÉER COMPTE CALENDLY (Gratuit)

1. Va sur https://calendly.com
2. Créé compte avec ton email `nexabreach@gmail.com`
3. Choisis plan **GRATUIT** (largement suffisant pour commencer)

---

## ÉTAPE 2: CONNECTER OUTLOOK CALENDAR

### Option A: Sync Automatique (RECOMMANDÉ)
1. Dans Calendly, va dans **Account** → **Calendar Connection**
2. Clique sur **Connect Calendar**
3. Choisis **Microsoft Outlook**
4. Authentifie-toi avec ton compte Outlook
5. Autorise Calendly à accéder à ton calendrier

**✅ Résultat:** Calendly va:
- Bloquer automatiquement les créneaux où tu as déjà des events Outlook
- Ajouter les RDV Calendly dans ton Outlook Calendar
- Éviter les double-bookings

### Option B: Sync Manuelle (Si problème technique)
Si la sync auto ne marche pas:
1. Garde Calendly sans sync
2. Chaque dimanche soir, mets à jour tes dispos dans Calendly pour la semaine
3. Ajoute manuellement les RDV Calendly dans Outlook

---

## ÉTAPE 3: CONFIGURER TON EVENT TYPE

1. Dans Calendly, clique sur **+ New Event Type**
2. Choisis **One-on-One**
3. Configure:

### Paramètres principaux:
- **Event Name:** "Appel Découverte - Nexa Breach"
- **Location:** Google Meet (généré auto) OU Zoom OU Phone call
- **Duration:** 30 minutes
- **Description:**
```
Appel stratégique gratuit de 30 minutes pour discuter de votre projet digital.

On parlera de :
✓ Vos objectifs business
✓ Vos défis actuels
✓ Comment l'IA/automatisation peut vous aider
✓ Prochaines étapes concrètes

À bientôt ! 
Sofiane - Nexa Breach
```

### When can people book this event?
- **Date Range:** 60 days into the future
- **Duration:** 30 min
- **Buffer Time:** 15 min before (pour te préparer)

### What times are you available?
Configure selon TES disponibilités réelles:

**Exemple:**
- Lundi: 14h-18h
- Mardi: 14h-18h
- Mercredi: OFF (cours)
- Jeudi: 14h-18h
- Vendredi: 14h-18h
- Samedi/Dimanche: OFF

**IMPORTANT:** Sois réaliste. Ne te surcharge pas.

### Additional rules:
- **Minimum scheduling notice:** 2 hours (évite les RDV de dernière minute)
- **Event max per day:** 3 (pour pas cramer ton cerveau)

---

## ÉTAPE 4: PERSONNALISER LA PAGE

### Branding (Account settings):
1. **Profile Photo:** Upload ton logo ou ta photo
2. **Welcome Message:**
```
Salut ! 👋

Je suis Sofiane, fondateur de Nexa Breach.

Réserve un créneau qui te convient pour qu'on discute de ton projet digital. Appel gratuit, sans engagement.

À tout de suite !
```

### Theme:
- **Primary Color:** #d4af37 (ton gold)
- **Text Color:** #18181b (dark)

---

## ÉTAPE 5: RÉCUPÉRER TON LIEN CALENDLY

1. Dans ton event "Appel Découverte", clique sur **Copy Link**
2. Ton lien sera du type: `https://calendly.com/nexabreach/appel-decouverte`

**IMPORTANT:** Note ce lien, tu vas le mettre dans le site.

---

## ÉTAPE 6: INTÉGRER DANS TON SITE

1. Ouvre `index.html`
2. Trouve la ligne:
```html
data-url="https://calendly.com/votre-lien-calendly?hide_gdpr_banner=1&primary_color=d4af37"
```

3. Remplace par TON lien:
```html
data-url="https://calendly.com/nexabreach/appel-decouverte?hide_gdpr_banner=1&primary_color=d4af37"
```

---

## ÉTAPE 7: CONFIGURER LES NOTIFICATIONS

### Email Confirmations:
1. Dans Calendly → **Workflows** → **Email Notifications**
2. Active:
   - ✅ **Email confirmation to invitee** (au prospect)
   - ✅ **Email confirmation to you** (à toi)
   - ✅ **Email reminder** 1 day before
   - ✅ **Email reminder** 1 hour before

### Personnalise l'email au prospect:
```
Subject: ✅ RDV confirmé - Nexa Breach

Salut {invitee_name},

Ton appel avec Sofiane est confirmé ! 🎉

📅 {event_time}
📞 {location}
⏱️ Durée : 30 minutes

En attendant, tu peux jeter un œil à nos réalisations : https://nexabreach.com

À bientôt,
Sofiane
Nexa Breach
```

---

## ÉTAPE 8: PRÉPARER TES APPELS

### Checklist avant chaque call:
- [ ] 5 min avant: Relis les infos du prospect (email, nom entreprise)
- [ ] Prépare questions:
  - Quel est ton objectif principal ?
  - Qu'est-ce qui t'empêche de l'atteindre aujourd'hui ?
  - Tu as déjà essayé quoi ?
  - Budget approximatif ?
  - Deadline ?

### Structure appel (30 min):
- **0-5 min:** Small talk, mise en confiance
- **5-15 min:** Comprendre ses besoins (écoute active)
- **15-25 min:** Présenter comment tu peux l'aider
- **25-30 min:** Next steps (devis sous 48h, questions)

---

## 💡 TIPS PRO CALENDLY

### 1. Custom Questions
Dans Event Type → **Invitee Questions**, ajoute:
- "Parle-moi de ton projet en 2-3 phrases" (required)
- "Quel service t'intéresse ?" (Chatbot IA / Site Web / SEO / Autre)
- "Budget approximatif ?" (optionnel)

**Pourquoi?** Tu arrives préparé au call.

### 2. Confirmation Page
Personnalise la page après booking:
```
Merci {invitee_name} ! 🎉

Ton appel avec Sofiane est confirmé.

Tu vas recevoir un email de confirmation avec le lien Google Meet.

En attendant, découvre nos projets : https://nexabreach.com

À très vite !
```

### 3. Reminder SMS (Payant mais puissant)
Si tu upgrade vers plan payant (12$/mois):
- Active SMS reminders
- Réduit les no-shows de 50%

---

## 🚨 GESTION DES NO-SHOWS

### Si quelqu'un ne vient pas:
1. Attends 5 min
2. Envoie email:
```
Subject: On s'est raté !

Salut {nom},

Je t'ai attendu pour notre call de 14h mais tu n'étais pas là 😊

Pas de souci, ça arrive !

Tu veux qu'on reprogramme ? Voici mon Calendly : {lien}

Ou réponds directement à cet email.

Bonne journée,
Sofiane
```

3. Si pas de réponse sous 48h → Archive

---

## 📊 TRACKING PERFORMANCE

### Métriques à suivre (dans Calendly Analytics):
- **Booking rate:** % visiteurs qui bookent
- **No-show rate:** % qui ne viennent pas
- **Conversion rate:** % calls → clients signés

**Benchmark SaaS B2B:**
- Booking rate: 3-8%
- No-show rate: 10-20%
- Conversion rate: 20-40%

---

## ⚙️ PARAMÈTRES AVANCÉS (Optionnel)

### Routing Forms (Plan payant)
Créé un formulaire de qualification AVANT Calendly:
- "Tu es quel type d'entreprise ?" → Redirige vers event différent
- "Budget < 500€" → Pas de call, proposer offre self-service

### Team Scheduling (Si tu embauches)
Plus tard, tu pourras ajouter d'autres personnes à ton équipe Calendly.

---

## 🔥 CHECKLIST FINALE

Avant de passer en prod:
- [ ] Calendly connecté à Outlook
- [ ] Event type "Appel Découverte" créé
- [ ] Dispos configurées (réalistes!)
- [ ] Lien Calendly ajouté dans index.html
- [ ] Email confirmations activées
- [ ] Test booking (avec ton email perso pour vérifier)

---

## 💬 BESOIN D'AIDE?

Si un truc bloque:
1. Check FAQ Calendly: https://help.calendly.com
2. Ping-moi, on debugge ensemble

Let's go capturer ces leads! 🚀
