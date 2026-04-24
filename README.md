# Hero Landing Page — Diarrassouba Nayerehoua

Page d'atterrissage à section unique générée dans le cadre d'un exercice pédagogique sur les outils d'IA (Lovable + amélioration manuelle).

---

## Aperçu

Page héros personnelle présentant :

- Le nom complet de l'auteur
- Un sous-titre décrivant son profil (graphiste certifié & développeur frontend)
- Un bouton d'appel à l'action : **"Voir mes projets"**
- Un badge de disponibilité animé
- Des statistiques de profil (projets, disciplines, curiosité)

---

## Structure du projet

```
hero-landing/
├── hero-landing.html   — page principale (HTML + CSS intégré)
└── README.md           — ce fichier
```

---

## Technologies utilisées

| Outil | Rôle |
|---|---|
| HTML5 sémantique | Structure de la page |
| CSS3 (variables, animations, grid) | Mise en page et style |
| Google Fonts | Typographie (Syne + Outfit) |
| Lovable (IA) | Génération du prototype initial |
| VS Code | Amélioration manuelle du code exporté |

---

## Améliorations manuelles apportées

Les modifications suivantes ont été effectuées manuellement après l'export Lovable :

1. **Polices** — remplacement d'Inter (défaut Lovable) par **Syne** (display, poids 800) et **Outfit** (corps, poids 300) pour un rendu plus distinctif.
2. **Typographie du titre** — ajout de `letter-spacing: -0.03em` et `line-height: 0.95` pour un impact visuel fort.
3. **Contraste titre / sous-titre** — `font-weight: 800` sur le nom vs `font-weight: 300` sur le sous-titre.
4. **Bouton CTA** — ajout de `letter-spacing: 0.04em` pour un rendu plus soigné.
5. **Espacement** — `margin-top: 1.4rem` sur le sous-titre pour aérer la hiérarchie visuelle.

---

## Thème de couleurs

| Variable CSS | Valeur | Usage |
|---|---|---|
| `--bg` | `#07090f` | Fond principal |
| `--primary` | `#3d6bff` | Accent bleu électrique |
| `--secondary` | `#00e5c3` | Accent cyan (badge) |
| `--text` | `#e8eaf2` | Texte principal |
| `--muted` | `#7a7f9a` | Texte secondaire |

---

## Lancer le projet

Aucune dépendance. Ouvrir directement dans un navigateur :

```bash
# Depuis le terminal (Git Bash / WSL)
open hero-landing.html

# Ou double-cliquer sur le fichier dans l'explorateur Windows
```

---

## Auteur

**Diarrassouba Nayerehoua**
Graphiste certifié · Développeur frontend en formation
Abidjan, Côte d'Ivoire
GitHub : [GhostSory](https://github.com/GhostSory)
