# 06 — Charte UX/UI ("Clouds"), Tokens & Accessibilité

> **Chapitre 6** | **Statut :** Obligatoire (synchro `frontend/src/constants/theme.ts`) | **Maj :** 2026-11-27
> **Usage :** Appliquer à tout écran ou composant React Native / Web.

## 1. Design Tokens réels (`frontend/src/constants/theme.ts`)

| Token | Clair (`Colors.light`) | Sombre (`Colors.dark`) | Rôle |
| :--- | :--- | :--- | :--- |
| `background` | `#f3f9ff` | `#0f172a` | Fond général nuancé (JAMAIS `#fff` / `#000` purs) |
| `backgroundElement` | `#e3f2ff` | `#1e293b` | Fonds de sections / inputs |
| `backgroundSelected` | `#cfe8ff` | `#334155` | Survols, badges, tags sélectionnés |
| `text` | `#1f3a56` | `#e8f3ff` | Texte principal (contraste ≥ 4,5:1) |
| `textSecondary` | `#476582` | `#9fb8d4` | Texte secondaire |
| `accent` / `accentSoft` | `#3b82c4` / `#5aa9e6` | `#5aa9e6` / `#3b82c4` | CTA, focus, liens |
| `glass` | `rgba(255,255,255,0.72)` | `rgba(30,41,59,0.82)` | Surface translucide principale |
| `glassBorder` | `rgba(148,197,240,0.55)` | `rgba(90,169,230,0.28)` | Bordure fine translucide |
| `danger` / `dangerSoft` | `#b91c1c` / `#fee2e2` | `#fca5a5` / `rgba(185,28,28,0.25)` | Erreurs / alertes |
| `success` / `successSoft` | `#15803d` / `#dcfce7` | `#86efac` / `rgba(21,128,61,0.25)` | Confirmations |

- **Spacing :** `half: 2`, `one: 4`, `two: 8`, `three: 16`, `four: 24`, `five: 32`, `six: 64`. `MaxContentWidth: 800`.
- **Radius (ZÉRO angle droit / < 10px interdit) :** `input: 14`, `tag: 16`, `card: 20`, `pill: 9999` (plage autorisée : `12px`–`24px` ou `9999px`).

## 2. Glassmorphisme Bleu Clair & Effet "Nuages"

- **Recette Web :** dégradé diagonal blanc/bleu doux (`rgba(255,255,255,0.58)` → `rgba(214,236,255,0.38)`), `backdrop-filter: blur(12px..14px) saturate(115%)`, ombre bleutée douce `0 10px 30px rgba(74,159,232,0.12)`.
- **Superpositions nuageuses :** grands `radial-gradient` peu contrastés avec `pointer-events: none`.
- **Limites performance :**
  - **Max 2 couches floutées superposées** dans une même zone ; couches profondes sans blur.
  - Repli opaque obligatoire (`@supports not (backdrop-filter: blur(14px)) { background: #eef6ff; }`).
  - Respecter `prefers-reduced-transparency: reduce` (surface opaque) et `prefers-reduced-motion: reduce`.
  - Appareils modestes : réduire blur à `6–8px` ou désactiver ; **jamais** animer `backdrop-filter`.

## 3. Ergonomie, Hiérarchie & Design TDAH-Friendly

1. **Priorité spatiale :** élément crucial = en haut, devant, contrasté, 1 seule action principale par écran/card.
2. **Proximité & Tags :** actions (ajouter/modifier/supprimer) en petit tag/pilule (`borderRadius: 14..20`) **collées à la valeur cible** ; actions liées regroupées dans une même bulle contextuelle (pas d'icônes orphelines).
3. **Aération & Cards :** encapsuler les informations connexes dans des cards unitaires avec padding généreux (`Spacing.three`/`four`), 1 intention par card.
4. **Formulaires progressifs :** **jamais** de formulaire monolithique ouvert en permanence. Un tag contextuel (`+ Ajouter`, `+ Compléter`) ouvre une bulle locale de **1 à 2 champs max**, donnée maîtresse en premier, placeholders évocateurs (`"Ex : lieu-42"`).
5. **Zones destructives dissimulées :** suppression de compte/entité masquée par défaut dans un accordéon discret ouvert sous son déclencheur.

## 4. Accessibilité Intergénérationnelle (Personnes Âgées & WCAG AA)

- **Typographie :** corps **≥ 17–18px**, titres `24–32px`, interligne `1.5–1.6`.
- **Contraste :** WCAG AA (`≥ 4.5:1` texte courant, `≥ 3:1` grands titres) ; jamais de bleu pâle pour le texte ni d'information portée uniquement par la couleur.
- **Cibles tactiles :** **≥ 48 × 48 px** avec ≥ `8px` d'écart entre deux actions. Aucun geste caché indispensable.
- **Clarté :** vocabulaire courant sans jargon ni acronyme ; libellés explicites (`Enregistrer mes informations` plutôt que `OK`), icônes accompagnées de texte, bouton retour visible, fil d'Ariane sur parcours longs.
- **Navigation & Zoom :** contour focus clavier contrasté sur tout interactif ; utilisable à **200 % de zoom** sans chevauchement ; aucune action chronométrée ; confirmation textuelle systématique.
