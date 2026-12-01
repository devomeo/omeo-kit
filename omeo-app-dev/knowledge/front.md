# Pièges — front (gabarits, Tailwind, Alpine)

> Statut : partiel
> Dernière mise à jour : 2026-12-01

Lire `README.md` avant d'ajouter une entrée : clause d'évolution et clause de preuve.

---

## Une classe utilitaire Tailwind ne surcharge pas `.input` ni `.btn` : la classe maison gagne

**Où** : `src/apps/theme/static_src/src/styles.css:3-5` (les trois `@tailwind`) puis `:39` (`.input`)
et `:11` (`.btn`), déclarées après `@tailwind utilities` et hors de tout `@layer`.

**Preuve** : ticket #1547, 01/12/2026. Une zone de saisie `class="input … bg-transparent"` gardait
le fond opaque de `.input` : `getComputedStyle(textarea).backgroundColor` valait
`rgb(253, 253, 253)` dans le navigateur (127.0.0.1:8000/project/). Le calque placé derrière était
masqué, donc la saisie était invisible pour l'utilisateur. Avec `style="background-color: transparent"`,
la valeur est passée à `rgba(0, 0, 0, 0)` et le calque est réapparu. `text-transparent`, lui,
s'appliquait : `.input` ne définit pas de couleur de texte.

**À faire** : pour changer sur un élément `.input` ou `.btn` une propriété que ces classes
définissent (fond, bordure, marges internes, arrondi, ombre…), ne pas compter sur une classe
utilitaire. Passer par un style inline, ou ne pas mettre la classe maison. Vérifier la valeur
calculée dans le navigateur, pas la présence de la classe dans le HTML.
