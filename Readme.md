# Portfolio de Gaïus Chanis HONTONWAKOU

Portfolio d'un étudiant en Licence 3 Internet & Multimédia à l'IFRI (UAC, Cotonou), développeur web orienté produit : Laravel, React, Figma.

Site : https://gaiuschanis.vercel.app

## À qui il s'adresse

Aux recruteurs, maîtres de stage et clients qui veulent voir en quelques minutes ce que je sais faire, avec des preuves : projets en ligne, code consultable quand il est public, limites écrites.

Chaque projet a une étude de cas : contexte, problème, contraintes, décision, résultat, ce qui reste à faire, ce que j'en retiens. Les projets d'équipe disent clairement ma part.

## Ce que contient le site

- Accueil, projets, parcours (expériences, formation, certifications), compétences, contact.
- Français et anglais.
- Projets : CAVI-Alibori (phare), DigiMama, Wura, Africa Pulse, KAUD, FarmFresh Benin, et des créations graphiques.
- CV en PDF, en français et en anglais, dans `public/`.
- Formulaire de contact (Formspree) avec un champ piège anti-spam, et lien WhatsApp.
- Animations qui respectent `prefers-reduced-motion`.

## Stack

React 18, Vite 6, CSS Modules, lucide-react et react-icons. Polices : Wúrà mi by GemmaS (titres), Google Sans Flex (texte) et Fira Code. Hébergement : Vercel.

Pas de serveur ni de base de données : le contenu est dans `src/data/index.js`.

## Lancer en local

```bash
npm install
npm run dev
```

Autres commandes : `npm run build` (génère `dist/`) et `npm run preview`.

## Structure

```
src/
  components/   Une section = un dossier (Hero, Projects, Experience, Contact…)
  data/         Tout le contenu : textes FR/EN, projets, expériences, formation
  hooks/        Hooks partagés
  styles/       Jetons de design et styles globaux
  assets/       Polices
public/         Images en .webp, CV en PDF, favicon, image de partage
```

Pour ajouter un projet : une entrée dans `PROJECTS` (`src/data/index.js`), une image dans `public/images/`. Aucun composant à écrire.

## Choix techniques

- **Contenu séparé du code.** Modifier un texte ou un projet ne demande pas de toucher aux composants.
- **CSS Modules.** Les styles restent à côté de leur composant, sans collision de noms.
- **Images en .webp.** La plus lourde fait moins de 80 Ko, pour les connexions lentes.
- **Pas de cookies, pas de traceur.**

## Limites

- Pas de tests automatisés.
- Le formulaire de contact dépend d'un service tiers (Formspree) ; le lien WhatsApp sert de secours.
- Le contenu est écrit à la main dans un fichier de données, sans CMS.

## Licence

Code et contenu : tous droits réservés. Polices : SIL OFL (voir `src/assets/fonts`).
