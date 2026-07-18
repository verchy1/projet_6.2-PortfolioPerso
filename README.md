# Projet 6.2 — Portfolio personnel (OBA VERCHY)

> Semaine 6 · Niveau **Intermédiaire** · Durée estimée : 7-8 heures
> **HTML + CSS uniquement — zéro JavaScript.**

## Description
Portfolio personnel une page, pensé pour être envoyé à un recruteur ou un client : qui je suis,
ce que je sais faire, ce que j'ai construit, et comment me joindre.

## Les 7 sections
1. **Hero** — nom, rôle, photo, deux appels à l'action
2. **À propos** — parcours en 3 paragraphes + 4 chiffres clés
3. **Compétences** — 6 barres de progression animées
4. **Projets** — 6 projets, filtrables par technologie, description longue au survol
5. **Expérience** — timeline verticale
6. **Contact** — formulaire validé + liens directs
7. **Footer** — réseaux sociaux

## Contenu
- `index.html` — une page, 7 sections
- `style.css` — mobile-first, 2 breakpoints, dark mode complet
- `images/` — portrait + 6 miniatures de projets (SVG)

## Design
| | |
| --- | --- |
| Encre `#0f1c30` | texte, overlays |
| Indigo `#3352d6` | boutons, liens, barres |
| Menthe `#17a67c` | accents, labels de section |
| Typo | Inter 400 → 800 |

## Quatre mécanismes CSS qui remplacent le JavaScript

**Le dark mode** — `:has()` permet au `<body>` de réagir à une case cochée :
```css
body:has(#theme-switch:checked) { --bg: #0b1220; --text: #eaf1ff; /* … */ }
```

**Le menu burger** — une case à cocher et `:checked` :
```css
#nav-switch:checked ~ .menu { max-height: 320px; }
```

**Le filtre par technologie** — des boutons radio et `:has()` :
```css
#projects:has(#t-grid:checked) .project:not([data-tech~='grid']) { display: none; }
```
`[data-tech~='grid']` teste la présence du mot `grid` dans une liste séparée par des espaces —
exactement ce qu'il faut pour un projet qui a plusieurs technos.

**Les barres de compétences** — une `@keyframes` qui part de 0 jusqu'au niveau déclaré :
```css
@keyframes fill-bar { from { width: 0; } to { width: var(--level); } }
.bar span { animation: fill-bar 1.1s both; }
```

## Les animations au scroll
Elles utilisent `animation-timeline: view()` — l'animation liée au scroll, en CSS pur. Comme la
propriété n'est pas encore supportée partout, elle est enfermée dans un `@supports` :

```css
@supports (animation-timeline: view()) {
  @media (prefers-reduced-motion: no-preference) {
    .reveal { animation: fade-up linear both; animation-timeline: view(); }
  }
}
```
Là où le navigateur ne sait pas faire, **tout reste simplement visible** : c'est le comportement
sûr, jamais du contenu invisible. Et les utilisateurs qui ont désactivé les animations n'en voient
aucune.

## Critères couverts
- ✅ Design unique et personnel (palette, typo, timeline, overlays)
- ✅ Les 7 sections présentes
- ✅ 6 projets présentés (tags, liens, description au hover)
- ✅ Responsive 3 breakpoints (mobile / 768 / 1024)
- ✅ Performance : SVG, `loading="lazy"`, **aucun script à télécharger**
- ✅ Accessible : `prefers-reduced-motion` respecté, commandes focusables au clavier, focus visible

## Bonus réalisés
- ✅ Mode dark (CSS pur)
- ✅ Animations au scroll (`animation-timeline`, avec repli propre)
- ✅ Filtrage par technologie

## À savoir
La préférence de thème **n'est pas mémorisée** entre deux visites : cela demanderait
`localStorage`, donc du JavaScript. Le formulaire de contact utilise la validation native du
navigateur ; son `action` pointe vers `mailto:` — à remplacer par un service type Formspree pour
une vraie mise en production.

## Comment lancer
```bash
python3 -m http.server 8000
```

## Git & déploiement
Objectif : **20+ commits**, puis GitHub Pages → `https://verchy1.github.io/portfolio/`.

## À personnaliser avant publication
- Remplacer `images/avatar.svg` par une vraie photo (WebP, < 150 Ko)
- Mettre les vrais liens GitHub / démo dans les cartes projets
- Compléter les liens LinkedIn et Twitter du footer
