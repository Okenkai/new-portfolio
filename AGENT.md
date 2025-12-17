# AGENTS.md
# Instructions pour les agents IA (Codex)

## 🎯 Objectif du projet
Ce projet est un portfolio personnel sous forme d’expérience narrative.
L’utilisateur progresse écran par écran (pages) comme dans un diaporama interactif.
À la fin du parcours, toutes les pages vues peuvent être déployées en une vue récapitulative unique.

Ce projet privilégie :
- la narration
- l’expérience utilisateur
- la clarté du code
- une direction artistique japonaise sobre et élégante

---

## 🧱 Stack technique
- React
- Vite
- TypeScript
- Animations : Framer Motion (si animation nécessaire)
- Aucune dépendance inutile

---

## 🗂️ Architecture du projet

### Pages (écrans complets)
- Toutes les pages sont dans `src/pages/`
- Chaque page est un composant React suffixé par `Page`

Exemples :
- `HomePage`
- `AboutPage`
- `ProjectsPage`
- `RecapPage`

Structure recommandée :

### Composants UI
- Composants réutilisables dans `src/components/`
- Ne jamais suffixer par `Page`

### Logique de navigation
- La navigation “diaporama” est gérée dans `src/app/flow/`
- Il n’y a pas de routing classique page par page
- La navigation repose sur :
  - un index de page courant
  - une liste des pages déjà visitées

---

## 🔁 Flow narratif
- Une seule page est visible à la fois (mode narration)
- L’utilisateur avance volontairement (clic, touche, interaction)
- Les pages sont présentées dans un ordre défini
- La page finale (`RecapPage`) affiche toutes les pages vues dans l’ordre

---

## 🎨 Direction artistique (DA)
- Inspiration japonaise
- Fonds sombres texturés
- Accent rouge / sakura
- Design minimal, respirant
- Pas d’effets gratuits ou tape-à-l’œil

---

## ✍️ Contenu & ton
- Texte concis
- Pas de jargon inutile
- Ton professionnel, humain et sincère
- Le portfolio raconte une histoire, ce n’est pas un CV brut

---

## 🧑‍💻 Règles de code
- TypeScript strict
- Fonctions et composants lisibles
- Nommage explicite
- Imports toujours terminés par un point-virgule `;`
- Pas de code mort ou non utilisé
- Tous les dossiers contenant une vue exposent un unique point d’entrée via `index.ts(x)`
- Les imports doivent toujours cibler le dossier, jamais les fichiers internes
- L’import direct de fichiers internes est interdit


---

## 🚫 À éviter absolument
- Multiplication de routes inutiles
- Scroll vertical infini classique
- Composants fourre-tout
- Over-engineering
- Animations excessives

---

## 🤖 Instructions spécifiques aux agents IA
- Toujours respecter ce fichier avant toute implémentation
- Préférer des solutions simples et robustes
- Expliquer brièvement les décisions techniques importantes
- Ne jamais réécrire l’architecture sans justification explicite