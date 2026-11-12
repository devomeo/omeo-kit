# Attentes du développeur senior — y compris là où elles contredisent la doc

> Statut : partiel
> Dernière mise à jour : 2026-11-12

Lire `README.md` avant d'ajouter une entrée : clause d'évolution et clause de preuve.

Ce fichier consigne ce que le senior applique en revue et qui **n'est écrit nulle part**, ou qui
**contredit** `CLAUDE.md` ou `docs/`. En cas de conflit, c'est ce fichier qui l'emporte — mais
toute entrée doit citer sa preuve.

---

## Aucun commentaire dans le code — contredit `docs/code-review.md`

**Preuve** : consigne explicite et répétée — « Même à l'avenir, je veux que tu arrêtes de mettre
des commentaires ». Elle couvre aussi toute référence à un numéro de MR dans le code.

**Ce que dit la doc** : `docs/code-review.md` demande « Add comments for complex logic ».

**À faire** : ne pas ajouter de commentaire. Si une ligne a besoin d'être expliquée, c'est la
ligne qu'il faut changer. Le signal en revue est direct : un « c'est quoi ? » sur un identifiant
ou une ligne signifie que le code n'est pas lisible, pas qu'il manque un commentaire.

---

## Pas de nouvelle abstraction dans une MR feature

**Preuve** : consigne du senior après revue — reproduire le motif en place, **même dupliqué** ; la
déduplication fait l'objet d'une MR dédiée.

**À faire** : ne pas introduire de helper, de flag ou de couche partagée « tant qu'on y est ». Un
helper privé de module est acceptable s'il imite un motif déjà présent dans le même fichier
(`case/cart/services.py` en contient plusieurs : `_normalize_amount`, `_collect_cart_products`).

**Frontière de la règle — important** : elle interdit d'introduire une abstraction nouvelle
**par-dessus du code existant**. Elle n'autorise pas à laisser **deux méthodes identiques qu'on
vient d'écrire soi-même** dans la même MR.

**Preuve de la frontière** : sur une autre MR du même projet (Bilan V4), le senior a demandé de
factoriser deux managers dont les `save` et `next_step_url` étaient strictement identiques et
tous deux introduits par la MR. Les deux consignes ne se contredisent pas — l'une porte sur
l'existant qu'on ne touche pas, l'autre sur ce qu'on ajoute.

En cas de doute sur le côté de la frontière où l'on se trouve : le signaler plutôt que trancher.

**Ce qui n'est pas une abstraction** : une route dédiée à un usage distinct. La règle avait été
opposée à la création d'une route « detail » à côté d'une liste paginée ; le senior l'a demandée
(voir l'entrée « Une route par usage »).

---

## Pas de vocabulaire inventé

**Preuve** : `usesParentConsumption`, introduit pour exprimer une distinction absente du reste du
code. Commentaire du senior : « c'est quoi ». Supprimé.

**À faire** : `grep` tout identifiant nouveau avant de l'écrire. S'il n'a aucun précédent, soit le
concept existe sous un autre nom, soit on introduit un concept nouveau — et cela se signale.

---

## Le calcul d'affichage va dans le template, pas dans le back

**Preuve** : sur le préremplissage de la capacité d'investissement, commentaire du senior
« Pourquoi ne pas le faire au niveau du template ? », puis la ligne écrite par lui :
`this.form.investment_capacity ||= this.investment_capacity.amount.toFixed(0)`. La V6 le faisait
déjà en template.

**Limite à connaître** : ça ne s'applique qu'à ce qui est **calculable côté client**. Un montant
qui exige les prix n'est pas dans ce cas — `ProductListSchema` (`product/schemas.py:84`) n'expose
aucun prix, donc l'endpoint est obligatoire. Le dire d'emblée si la question revient.

---

## Un garde sur une valeur « qui ne devrait pas arriver vide » sera questionné

**Preuve** : commentaire du senior sur un garde de nullité — « Pareil, pas sûr que ça arrive vide ».

**À faire** : avant d'écrire un garde défensif, être capable de citer le chemin de code exact qui
produit la valeur vide. Si on ne le trouve pas, retirer le garde. Si on le trouve, l'énoncer —
et envisager que le vrai correctif soit en amont, dans le typage du schéma.

---

## Le mécanisme d'un nouveau document ne doit pas dépendre de celui du bon de commande

**Preuve** : commentaire du senior sur le PDF Tour de la maison — « Le mécanisme de génération de
ce document ne devrait pas être lié à celui du BDC ».

**À faire** : quand un livrable nouveau ressemble à un livrable existant, choisir sa dépendance
d'après ce qu'il **est**, pas d'après le chemin d'implémentation le plus court. Un document qui
n'est pas un bon de commande n'a pas à partager son cycle de vie.

---

## Ne pas créer un gabarit versionné identique à `common`

**Preuve** : commentaire du senior — « Pas utile pour le moment puisque contenu identique, tu peux
supprimer le template version_9 ».

**À faire** : comparer avant de créer. Voir la skill **omeo-step-version**.

---

## Ce qu'une version a hérité de sa copie et qui n'y sert plus doit partir

**Preuve** : commentaire du senior sur `version_9/solutions.html`, ligne `survey: "{{ survey_filters|safe }}"`
— « Plus la peine sur cette version ». La V9 n'a pas d'étape `survey` (`schemas/version_9.py`,
`StepsSchema`), le paramètre partait donc toujours vide. Il venait de la copie V6. Consigne
confirmée par le développeur : « je ne veux pas de code mort, si qqch ne sert plus dans cette
version, on le retire ».

**À faire** : en réécrivant un bloc d'une version copiée, vérifier chaque paramètre, clé de
contexte, méthode Alpine et bloc conditionnel contre le `StepsSchema` de la version et par `grep`
des usages. Le même héritage V6 contenait un bouton vers l'étape `survey` (manager introuvable,
`get_step_manager` renvoie `None`) et deux méthodes Alpine jamais appelées. Retirer, dans le
périmètre des fichiers touchés, même ce qu'on n'a pas écrit.

---

## Permissions Django par défaut d'abord, permission maison seulement si aucune ne convient

**Preuve** : MR Radar, retour 1 — « Je ne vois pas l'intérêt de créer 2 permissions ; Django en
crée 4 par défaut. Tu peux utiliser view_radartarget et change_radartarget ».

**À faire** : Django crée `add_`, `change_`, `delete_` et `view_<modèle>` pour chaque modèle. Les
utiliser en priorité (`view_radartarget` pour « accéder au Radar », `change_radartarget` pour
« corriger un statut »). Une entrée `Meta.permissions` reste légitime quand le droit ne correspond
à aucune des quatre actions — exemple en place : `view_team_marker` et `view_all_marker` sur
`Marker`, qui ne sont pas un simple « voir un marqueur ». Dans ce cas, le justifier dans le compte
rendu.

---

## Une valeur qui se déduit des autres champs est une `@property`, pas un champ

**Preuve** : MR Radar, retour 4 — « do_not_revisit est toujours recalculé depuis status ==
REFUSED et jamais écrit ailleurs. Une @property ne suffirait-elle pas ? »

**À faire** : si une valeur se déduit entièrement des champs du même objet, en faire une
`@property`. Un champ stocké se désynchronise (oubli, modification par l'admin), coûte une
colonne et une migration. Un champ ne se justifie que si la valeur sert à **filtrer ou trier en
base** (une `@property` est inutilisable dans `.filter()` / `.order_by()`), si c'est une **photo à
un instant** qui ne doit pas suivre les autres champs, ou si le calcul est **coûteux**. Le dire
dans ce cas.

---

## Hériter d'`AbstractModel` comme le reste de l'app, et filtrer les archivés s'ils existent

**Preuve** : MR #1412 (checklist projet), retour 2 — « le modèle n'hérite pas d'`AbstractModel`
comme le reste de l'app ». Le modèle avait été écrit en `models.Model` + UUID en appliquant
l'ancienne version de cette règle, tirée du retour 2 de la MR Radar : un logement archivé depuis
l'admin restait affiché sur la carte, faute de filtre sur `status`.

**Ce que dit la doc** : `CLAUDE.md` — « All models inherit from `AbstractModel` » ; idem
`docs/architecture.md` et `docs/domain.md`. Le senior le confirme.

**À faire** : tout nouveau modèle hérite d'`AbstractModel` (avec `class Meta:` simple, comme les
modèles voisins). Le piège Radar reste valable : si un objet peut être archivé (admin enregistré,
`delete()` appelé), chaque requête de lecture doit filtrer `status=ARCHIVE`. Si rien ne peut
l'archiver (modèle hors admin, suppression uniquement par CASCADE), le dire et ne pas ajouter de
filtre.

---

## Les imports vont en haut du fichier, jamais dans une fonction — contredit `docs/architecture.md`

**Preuve** : MR Radar, retour 35 — « Il faut faire attention à pas d'import dans les fonctions ».

**Ce que dit la doc** : l'exemple de signal de `docs/architecture.md` importe le service dans le
handler. Du code de `develop` fait de même (`build_team_marker_recap`, `dashboard/services.py`).

**À faire** : tout import ajouté va en haut du fichier, trié par `isort`, tests compris. Ne pas
recopier les imports locaux du voisinage, ni les déplacer s'ils sont hors périmètre. Seule
exception : `import <app>.signals` dans `apps.py::ready()`, que Django impose. Si l'import en haut
provoque une vraie erreur d'import circulaire, ne pas le remettre dans la fonction en silence : le
signaler avec le message d'erreur.

---

## Étendre la route existante plutôt que d'en créer une parallèle

**Preuve** : ticket #1485, retour 1. Une route `items_page` doublait `items_list`. Le senior :
« Pourquoi ne pas mettre la pagination dans item_list directement, avec un page_size=20 par
défaut ? », puis « Tu peux mettre à jour les autres versions ? ».

**À faire** : une ressource, une route, qu'on fait évoluer — en mettant à jour ses appelants,
**y compris dans les autres versions de déballe**. La règle de confinement d'une version porte sur
les fichiers d'étapes versionnés, pas sur une API partagée. Procédure : skill **omeo-endpoint**,
section « Avant de créer une route ».

---

## Une route par usage : liste paginée d'un côté, chargement par identifiants de l'autre

**Preuve** : ticket #1485, retour 3. Les produits sélectionnés étaient chargés par
`items_list?items_pk=`. Le senior : « Je suis partagé, sur avoir un endpoint detail à la place »,
puis « Oui, mais uniquement pour le detail ».

**À faire** : parcourir un catalogue (liste filtrée, paginée) et charger des éléments précis par
leurs identifiants (« detail », non paginée) sont deux routes. Sinon le chargement par
identifiants dépend de la pagination et peut être tronqué.

---

## Le natif du navigateur avant le JS

**Preuve** : ticket #1485, retour 4. Un swipe écrit à la main (`onTouchStart` / `onTouchEnd`) et
une piste `translateX`. Le senior : « Quel est l'intérêt de onTouchStart / onTouchEnd ? Le
conteneur est déjà scrollable nativement avec snap ».

**À faire** : avant d'écrire un gestionnaire JS, chercher l'équivalent natif — défilement
(`overflow-x-auto`) avec `scroll-snap`, `loading="lazy"`, `x-intersect` (déjà utilisé pour les
contrats et les prospects), `details` / `summary`. Le natif apporte molette, trackpad, clavier et
tactile sans code à maintenir.

---

## Une migration de la branche se régénère, elle ne s'empile pas

**Preuve** : consigne d'Ethan (08/10/2026). Sur la MR Radar, `prospect/0015_radar.py` a été
régénérée à chaque changement de modèle (retours 2, 4, 5, 6, 8, 9), et
`notification/0009_radar_recap_schedule.py` supprimée quand le mail Radar séparé a disparu
(retour 19).

**Ce que dit déjà la doc** : une migration par fonctionnalité (`CLAUDE.md`), un fichier par app
dans une MR (`docs/code-review.md`). Ce qui suit est la façon de s'y tenir quand le modèle bouge.

**À faire** : si l'app a déjà une migration propre à la branche
(`git diff --name-only origin/develop... -- src/apps/<app>/migrations/`), ne pas en ajouter une
autre : supprimer le fichier, relancer `python src/manage.py makemigrations <app> --name <suffixe>`,
passer `black`, vérifier avec `makemigrations --check`. Une migration de branche devenue sans
objet se supprime au lieu d'être annulée par une autre. Ne jamais modifier une migration présente
sur `develop` : elle est peut-être appliquée en production. La migration régénérée est déjà
marquée appliquée en base locale : demander au développeur avant de l'aligner, ses données de test
peuvent être perdues.

---

## Les fonctions d'un `RunPython` vivent dans le fichier de migration, sans test

**Preuve** : remarque du senior transmise le 2026-10-28 (ticket #1512) — « quand une migration
exécute un RunPython, il vaut mieux définir les fonctions utilisées directement dans le fichier
de migration dès lors qu'elles ne servent qu'à cette migration. Cela évite qu'une évolution
future du code applicatif casse la migration. Pas besoin non plus de les couvrir par des tests. »

**À faire** : une fonction de données appelée par `migrations.RunPython` (et sa réciproque) est
définie dans le fichier de migration lui-même. Elle n'importe ni service, ni modèle, ni constante
de l'app : les modèles passent par `apps.get_model("<app>", "<Model>")`, et les valeurs de
`choices` utiles sont recopiées en littéraux. Seule exception : une fonction déjà utilisée par
le code applicatif pour autre chose que la migration. Ne pas écrire de test pour ces fonctions
(pas de `MigrationExecutor` ni de test qui rejoue la migration) ; la vérification se fait en
appliquant puis en défaisant la migration sur la base locale, avec l'accord du développeur.

---

---

## Nommer d'après le périmètre réel, sans collision avec un concept existant de l'app

**Preuve** : MR #1412, retour 2 — `ProjectDocumentChecklist` / `related_name="document_checklist"`
refusés : « la checklist est globale au projet, et `ProjectDocument` / `ProjectDocumentGroup`
existent déjà dans cette app, la confusion est garantie ». Renommé `ProjectChecklist`,
`related_name="checklist"`, `verbose_name="Tâches"`, et « même remarque pour tout le reste du
code » (schémas, services, routes, `url_name`, état Alpine, factory, fichier de test).

**À faire** : avant de nommer un modèle, grepper les modèles de l'app (`class .*\(` dans
`models.py`). Si un mot du nom désigne déjà un autre concept (Document, Group, Step…), ne pas le
réutiliser pour autre chose. Nommer d'après ce que l'objet couvre réellement, pas d'après le
premier usage du brief. Le libellé visible (`verbose_name`, titres d'interface) suit le
vocabulaire métier donné par le senior. Un renommage s'applique à toute la chaîne, pas au seul
modèle.

Revue d'ensemble de la même MR : chaque identifiant porte le préfixe du concept parent, à tous les
niveaux (`PROJECT_CHECKLIST_…`, `get_project_checklist_…`, contexte `project_checklist_…`, état
Alpine `projectChecklist` et `toggle/load/saveProjectChecklist`, fichier
`tests/project/test_project_checklist.py`). Un nom nu (`checklist`, `CHECKLIST_ITEMS`) est refusé.
Une dataclass de catalogue ne reprend pas le nom du modèle (`ProjectChecklistEntry` et non
`ChecklistItem` à côté de `ProjectChecklistItem`).

---

## Liste de cases métier : une ligne par case et un catalogue en code, pas N colonnes booléennes

**Preuve** : MR #1412, retours sur `constants.py` et `services.py`. 18 `BooleanField` sur un modèle
1-to-1 refusés : « la liste est recopiée 4 fois (modèle, schémas, constante, gabarit), corriger un
libellé coûte une migration `AlterField`, et la trace qui/quand n'existe pas ». Libellés lus via
`Model._meta.get_field(name).verbose_name` refusés aussi : API privée Django, appelée à chaque
rendu de page, et une faute de frappe lève `FieldDoesNotExist`, donc une 500 sur **toute** la page.
Une section au libellé vide (`"label": ""`) a également été refusée : elle produit un séparateur
sans titre qui ne distingue rien pour l'utilisateur.

**À faire** : pour une liste de cases ou de tâches métier, utiliser un modèle de ligne
`(<parent>, key, checked_at, checked_by)` avec `UniqueConstraint(<parent>, key)`. Le catalogue
(clé, libellé, onglet, section) va en `@dataclass(frozen=True)` dans `constants.py`. L'API reçoit
`{"key": str, "checked": bool}` et valide la clé contre le catalogue (`field_validator`, donc une
422). Pas de `choices=` sur `key`, sinon chaque changement de libellé redevient un `AlterField`.
Le gabarit regroupe le catalogue avec `{% regroup %}`, sans fonction de mise en forme côté
service. Toute section mise à part porte un titre ; sinon, elle est fusionnée avec la précédente.

---

## Enrichir la fonction de service existante plutôt que post-traiter son résultat chez l'appelant

**Preuve** : ticket #1502 (marque / modèle / référence en tête de description PDF). Le bloc était
ajouté dans `CartProductSchema.description_computed` après l'appel à `render_description`.
Commentaire du senior : « Pourquoi ne pas améliorer render_description directement ? ». Le bloc a
été déplacé dans `product.services.render_description`, qui le lit dans le contexte (`product`,
`setups`) ; `description_computed` est revenu à l'identique de develop.

**À faire** : quand une donnée doit s'ajouter au résultat d'une fonction de service, modifier
cette fonction (au besoin via le contexte qu'elle reçoit déjà) au lieu d'assembler autour de son
retour dans le schéma ou la vue. Même esprit que « Étendre la route existante ». Vérifier avant
que la fonction n'a pas d'autres appelants qui ne doivent pas recevoir l'ajout (`grep`).

---

## Une liste qui génère des champs d'un côté les génère partout : jamais de seconde copie à la main

**Preuve** : MR #1516 (Bilan v6, note de la maison), commentaire sur `bilan/steps/schemas/version_6.py`.
Le formulaire construisait ses 44 champs en bouclant sur `HOUSE_DEFECTS`, mais le schéma les
réécrivait un par un et `get_defects` les relisait par `getattr` sans repli. Commentaire du senior :
« Une entrée ajoutée à la liste sans ses deux champs casse la page de détail, pas le form. » Le
motif venait de la Bilan V4 (`schemas/version_4.py`), recopié sans voir le doublon. Corrigé en
générant le schéma par `pydantic.create_model` depuis la liste (notes et constats), sur le modèle
déjà présent dans `case/steps/schemas/patches.py`.

**À faire** : quand une constante (liste, catalogue) produit des champs dans un fichier — boucle
dans un formulaire, `__init__` dynamique —, tout autre endroit qui déclare ou relit ces mêmes
champs (schéma, gabarit, service) doit lui aussi partir de la constante. Avant de recopier un
motif existant, vérifier qu'il n'en contient pas déjà deux copies. Ajouter un test qui compare
les champs du formulaire et ceux du schéma. Frontière avec « Pas de nouvelle abstraction » :
générer depuis une constante existante avec un outil déjà utilisé dans le dépôt n'introduit pas
de couche nouvelle.
