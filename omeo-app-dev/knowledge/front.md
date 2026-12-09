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

---

## Une clé `x-for` en double fait planter toute la boucle : « Cannot read properties of undefined (reading 'after') »

**Où** : `src/apps/project/templates/project/index.html`, colonne « Types d'AS » de la liste des projets :
`x-for="asType in (project.open_as_types || [])" :key="asType.label"` (présent sur develop au 09/12/2026).

**Preuve** : ticket #1554, 09/12/2026. Le projet `e80fad6b…` de la base de dev a deux AS ouvertes « AS Audit » et deux
« Autorisation mairie ». Au chargement de 127.0.0.1:8000/project/, la console affichait
`TypeError: Cannot read properties of undefined (reading 'after')` (alpinejs 3.10.5, ligne 2797) et l'avertissement
`Alpine Expression Error … Expression: "(project.open_as_types || [])"`. Avec `(asType, index) in … :key="index"`,
l'erreur a disparu sur la même page.

**À faire** : une clé `x-for` doit être unique dans la liste, même avec des données en double. Prendre un identifiant
(`id`) ou l'index, jamais un libellé. Pour retrouver la boucle fautive, chercher l'avertissement « Alpine Expression
Error » juste avant l'exception : il donne l'expression. Ne pas conclure sur la seule pile d'appel, qui ne nomme pas la
boucle (cas vécu : le défaut a d'abord été attribué à tort à un `x-for` imbriqué dans un `<select>`).
