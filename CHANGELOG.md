# 🏋️ Glot'in Shape — Journal des versions

Coach : Dwayne "The Rock" Johnson inspire Coach Rock. App HTML autonome, hébergée sur GitHub Pages (laglote.github.io/glotin-shape), installable sur iPhone via Safari → « Sur l'écran d'accueil ».

---

## v2.1 — 27 déc. 2026 · Suivi des versions
- 📜 Journal des versions intégré à l'appli (onglet Réglages), version courante affichée.
- 📄 Ce fichier CHANGELOG.md pour suivre les évolutions côté projet.

## v2.0 — 27 déc. 2026 · Esprit famille
- 🎖️ **Badges** : 8 badges par membre (🥊 première séance, 💪 10 séances, 🏆 premier record, 🏅 5 records, ⚖️ premier relevé de poids, 📸 première photo d'assiette, 🥗 10 assiettes journalisées, 🎯 objectif hebdo atteint), affichés dans l'onglet Famille avec compteur X/8.
- 👑 **Glotin du mois** : bannière désignant le membre le plus actif du mois.
- 📣 **Récap Famille** : Coach Rock génère un récap hebdo des stats de chacun, copiable en un bouton pour WhatsApp (rédigé par l'IA si la clé Mistral est configurée).
- 📈 **Historique des charges** : chaque fiche tuto affiche les 6 dernières perfs de l'exercice.
- ⏱️ **Minuteur de repos automatique** au cochage d'un exercice + **vibration iPhone** et bip à la fin.
- 🖼️ **Icône iPhone Coach Rock** (apple-touch-icon-rock.png) : portrait en médaillon, liseré ambre, à renommer apple-touch-icon.png sur le repo pour l'activer.

## v1.4 — 27 déc. 2026 · Réglages fins
- 📊 Suivi des macros sur la semaine.
- 📸 Photos de progression.
- 🐛 Correction du bug majeur « plus aucun bouton ne répond » (modale tuto qui bloquait tous les clics).
- 📱 Compatibilité iPhone : grille d'onglets 4×2, saisie photo fiabilisée, pas de débordement horizontal.

## v1.3 — 26 déc. 2026 · Coach Rock arrive
- 🗿 Coach Rock : portrait (médaillon clair, bordure ambre, conservé en thème sombre), panneau de discussion, réponses contextuelles selon l'onglet actif.
- 🤖 Mode IA (clé API Mistral personnelle) : chat en langage naturel + analyse des photos d'assiettes (pixtral-12b).

## v1.2 — 26 déc. 2026 · Sérieux et mesures
- 📖 Fiches tutos par exercice (positions, risques à éviter) + recherche de vidéo YouTube.
- 🏆 Détection automatique des records (PR) et estimation du 1RM (w×(1+r/30)).
- ⚖️ Suivi du poids et export CSV.

## v1.1 — 26 déc. 2026 · Confort
- 🌙 Thème sombre.
- ⏱️ Minuteur de repos avec bip.
- 📲 Installation en PWA sur iPhone, 8 onglets en grille 4×2.

## v1.0 — 26 déc. 2026 · Fondations
- 👨‍👩‍👧‍👦 Profils famille, questionnaire, programmes 6 jours Fit 4 Family (Push / Pull / Jambes / Full body…).
- 🏋️ Journal de séances avec charges × reps.
- 🥗 Nutrition : assiettes par repas, macros, stock de compléments.
- 📋 Bilan quotidien (fringales, cheat, hydratation).
- 💾 Données 100% locales (localStorage) + export JSON de sauvegarde.

---

## 🚀 Déploiement
1. Remplacer `glotin-shape.html` sur le repo GitHub `glotin-shape`.
2. (Optionnel) Renommer `apple-touch-icon-rock.png` en `apple-touch-icon.png`.
3. Sur iPhone : fermer complètement l'app (swipe up) avant de la rouvrir.
