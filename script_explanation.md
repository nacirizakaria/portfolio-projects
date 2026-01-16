Titre: Explication ligne par ligne du fichier `script.js`

But: Ce document explique le contenu et le rôle de chaque portion du fichier `script.js`. Les sections suivent l'ordre du fichier original et décrivent les lignes / blocs de code.

---

1) Variables & éléments DOM (initialisation de l'état)

// VARIABLES & DOM ELEMENTS
- const films = JSON.parse(localStorage.getItem('films')) || [];
  -> Récupère la clé 'films' depuis localStorage, la parse en objet JS. Si absent, crée un tableau vide.

- const directors = JSON.parse(localStorage.getItem('directors')) || [];
  -> Même logique pour la liste des réalisateurs.

- let filteredFilms = [];
  -> Tableau temporaire pour stocker les résultats filtrés (recherche / filtre genre).

- let genreChart = null;
  -> Référence pour le graphique des genres (Chart.js).

- let yearChart = null;
  -> Référence pour le graphique des années (Chart.js).

- let editingFilmId = null;
  -> Stocke l'id du film en cours d'édition (si on modifie au lieu d'ajouter).

// Sidebar & Header
- const sidebar = document.getElementById('sidebar');
  -> Récupère l'élément DOM du panneau latéral.

- const menuBtn = document.getElementById('menuBtn');
  -> Récupère le bouton ouvrant/fermant le sidebar.

- let overlay;
  -> Variable pour l'overlay qui sera créé dynamiquement (fond obscurci quand sidebar ouvert).

// Films Section
- const searchInput = document.getElementById('searchInput');
  -> Champ de recherche global.

- const genreFilter = document.getElementById('genreFilter');
  -> Select pour filtrer par genre.

- const filmsList = document.getElementById('filmsList');
  -> Conteneur DOM où les cartes de films seront rendues.

- const resetBtn = document.getElementById('resetBtn');
  -> Bouton pour réinitialiser les filtres.

// Add Film Section
- const filmForm = document.getElementById('filmForm');
  -> Formulaire d'ajout/modification de film.

// Directors Section
- const directorsList = document.getElementById('directorsList');
  -> Conteneur affichant la liste des réalisateurs.

- const filmDirectorSelect = document.getElementById('filmDirector');
  -> `<select>` du formulaire film pour choisir un réalisateur.

- const modal = document.getElementById('modal');
  -> Élément modal utilisé pour ajouter un réalisateur rapidement.

- const modalDirName = document.getElementById('modalDirName');
  -> Input de la modal (nom du réalisateur).

// Dashboard Section
- const totalFilmsEl = document.getElementById('totalFilms');
  -> Élément affichant le nombre total de films.

- const totalDirectorsEl = document.getElementById('totalDirectors');
  -> Élément affichant le nombre total de réalisateurs.

- const avgRatingEl = document.getElementById('avgRating');
  -> Élément affichant la note moyenne.

- const topGenreEl = document.getElementById('topGenre');
  -> Élément affichant le genre le plus fréquent.

- const topFilmsEl = document.getElementById('topFilms');
  -> Conteneur pour la liste des films les mieux notés.

- const recommendationsEl = document.getElementById('recommendations');
  -> Conteneur pour les films recommandés (note >= 8.5).

// API Section
- const apiBtn = document.getElementById('apiBtn');
  -> Bouton de recherche OMDB.

- const apiInput = document.getElementById('apiInput');
  -> Input pour la requête OMDB.

- const apiResult = document.getElementById('apiResult');
  -> Zone d'affichage des résultats OMDB.

- const apiLoading = document.getElementById('apiLoading');
  -> Indicateur de chargement pendant l'appel OMDB.


2) Écouteurs d'événements (initialisation et interactions)

- menuBtn.addEventListener('click', toggleSidebar);
  -> au clic, bascule l'affichage du sidebar via la fonction `toggleSidebar`.

- filmForm.addEventListener('submit', addFilm);
  -> intercepte l'envoi du formulaire et appelle `addFilm` (prévention du rechargement automatique).

- resetBtn.addEventListener('click', resetFilters);
  -> réinitialise les filtres lorsque l'utilisateur clique.

- apiBtn.addEventListener('click', searchOmdb);
  -> lance la recherche OMDB.

- genreFilter.addEventListener('change', filterByGenre);
  -> applique le filtre quand le `select` change.

- searchInput.addEventListener('input', searchFilms);
  -> écoute la saisie pour effectuer une recherche instantanée.

- document.querySelectorAll('#sidebar nav a').forEach(link => { ... });
  -> pour chaque lien du menu latéral, on récupère l'identifiant de section dans l'attribut `onclick` et on associe la navigation via `switchSection`.

- window.addEventListener('click', (e) => { if (e.target.id === 'modal') closeModal(); });
  -> ferme la modal si l'utilisateur clique en dehors (sur le fond qui a `id='modal'`).

- document.addEventListener('DOMContentLoaded', () => { ... });
  -> exécution du bloc une fois que le DOM est chargé :
    * création de l'overlay pour le sidebar,
    * ajout d'un écouteur pour masquer/afficher le sidebar,
    * masque initial de la barre de recherche (`.header-search`),
    * rendu initial des réalisateurs, mise à jour du select, rendu des films, filtre des genres et mise à jour du dashboard.


3) Fonctions globales / navigation

- function toggleSidebar() { sidebar.classList.toggle('open'); overlay.classList.toggle('show'); }
  -> ajoute/retire la classe `open` au sidebar et `show` à l'overlay pour l'affichage.

- function switchSection(sectionId) { ... }
  -> bascule la section active :
     * retire la classe `active` de toutes les sections,
     * ajoute `active` à la section demandée,
     * ferme le sidebar et l'overlay,
     * affiche la barre de recherche uniquement si la section `films` est active.


4) Persistance des données

- function saveData() { localStorage.setItem('films', JSON.stringify(films)); localStorage.setItem('directors', JSON.stringify(directors)); }
  -> sérialise et sauvegarde `films` et `directors` dans `localStorage`.
  -> Remarque : la même fonction est définie deux fois dans le fichier original (duplication) — il est préférable de la garder une seule fois.


5) Page Films — ajout / modification

- function addFilm(e) { ... }
  -> gère l'ajout et la modification :
     * `e.preventDefault()` empêche l'envoi classique du formulaire,
     * lecture des valeurs des champs (`title`, `genre`, `year`, `duration`, `directorId`, `rating`, `poster`),
     * validation basique : champs obligatoires,
     * obtention du `directorName` via la recherche dans `directors` (fallback 'Inconnu'),
     * si `editingFilmId` n'est pas null : mise à jour de l'objet film existant (recherche par index et remplacement), affichage d'une alerte de confirmation, réinitialisation de l'état d'édition et changement du texte du bouton de soumission,
     * sinon : création d'un nouvel objet film (id = Date.now()), ajout au tableau `films` et alerte de succès,
     * sauvegarde via `saveData()`, reset du formulaire, rerendu des films et mise à jour du dashboard.

- function deleteFilm(id) { ... }
  -> confirmation via `confirm()`, recherche et suppression par `splice`, sauvegarde et mise à jour de l'affichage et du dashboard.

- function modifierFilm(id) { ... }
  -> pré-remplit le formulaire avec les valeurs du film trouvé, place `editingFilmId = id`, change le texte du bouton de soumission et bascule la vue vers la section `add`.


6) Rendu de la liste des films

- function renderFilms() { ... }
  -> efface le conteneur (`filmsList.innerHTML = ''`), choisit `filteredFilms` si non vide sinon `films`,
  -> si aucun film à afficher, injecte un message.
  -> pour chaque film :
     * crée une `div` `.film-card`, construit le HTML interne (image, infos, boutons `Modifier` et `Supprimer` avec `onclick` inline) et l'ajoute au DOM.
  -> Remarques : l'utilisation de `onclick` inline fonctionne mais est moins propre que `addEventListener`; il y a aussi interpolation directe des valeurs (attention à l'échappement si contenu externe).


7) Filtrage et recherche

- function filterByGenre() { ... }
  -> lit la valeur du `select` `genreFilter` ; si vide remet `filteredFilms = []` sinon filtre `films` par égalité de genre puis appelle `renderFilms()`.

- function searchFilms() { ... }
  -> lit `searchInput.value`, normalise en minuscule, et filtre `films` par inclusion dans `title`, `genre` ou `directorName`. Met à jour `filteredFilms` et `renderFilms()`.

- function resetFilters() { ... }
  -> remet select et input à vide, vide `filteredFilms` et re-rend la liste.

- function updateGenreFilter() { ... }
  -> calcule la liste unique des genres via `new Set(...)`, remplit le `select` avec une option "Tous les genres" + options issues des genres présents.


8) Page Réalisateurs (gestion)

- function createOrGetDirector(directorName) { ... }
  -> cherche un réalisateur par nom (insensible à la casse). Si trouvé retourne son `id`, sinon crée un nouvel objet `director` (id = Date.now()), l'ajoute à `directors`, sauvegarde, et met à jour l'affichage (renderDirectors + updateDirectorSelect). Retourne l'id du réalisateur.

- function addDirector(e) { ... }
  -> gère l'ajout via un formulaire dédié : validation (non vide, unicité), création d'un objet `director`, ajout, sauvegarde, reset du champ, rerendus, et mise à jour du dashboard.

- function deleteDirector(id) { ... }
  -> compte d'abord le nombre de films associés au réalisateur ; empêche la suppression si > 0 (alert). Sinon confirmation et suppression (splice), sauvegarde, rerendu et mise à jour des sélecteurs/dashboard.

- function renderDirectors() { ... }
  -> affiche 'Aucun réalisateur' si la liste est vide, sinon pour chaque réalisateur calcule le nombre de films associés, crée une carte affichant son nom et le compte, ajoute un bouton de suppression.

- function updateDirectorSelect() { ... }
  -> remplit le `<select>` des réalisateurs dans le formulaire d'ajout de film à partir du tableau `directors`.


9) Modal pour ajouter un réalisateur rapidement

- function openModal() { modal.classList.add('show'); }
  -> ouvre la modal.

- function closeModal() { modal.classList.remove('show'); modalDirName.value = ''; }
  -> ferme la modal et réinitialise le champ.

- function addDirFromModal() { ... }
  -> lit le nom, validation, récupère/crée l'id via `createOrGetDirector`, assigne la valeur au `filmDirectorSelect` et ferme la modal.


10) Dashboard et KPI

- function updateDashboard() { updateKPI(); updateLists(); updateCharts(); }
  -> point d'entrée pour mettre à jour les indicateurs.

- function updateKPI() { ... }
  -> calcule :
     * `totalFilmsEl` : longueur du tableau `films`,
     * `totalDirectorsEl` : longueur de `directors`,
     * `avgRatingEl` : moyenne des `rating` (ou '0.0' si aucun film),
     * `topGenreEl` : calcule la fréquence par genre et trouve le genre le plus fréquent (ou '-' si aucun).

- function updateLists() { ... }
  -> génère `topFilms` trié par note (desc) et slice(0,5), remplit `topFilmsEl`,
     * calcule `recommended` (rating >= 8.5), remplit `recommendationsEl`,
     * appelle `updateGenreFilter()` pour garder le `select` à jour.


11) Graphiques (Chart.js)

- function updateCharts() { updateGenreChart(); updateYearChart(); }
  -> met à jour les deux graphiques.

- function updateGenreChart() { ... }
  -> agrège par genre (`genreData`), récupère le contexte du canvas `genreChart` si présent, détruit l'ancien graphique si existant (`genreChart.destroy()`), crée un nouveau `Chart` de type `pie` avec labels (genres) et données (counts), et options d'affichage (responsive et legend color). Garde la référence en `genreChart`.

- function updateYearChart() { ... }
  -> agrège par année (`yearData`), trie les années, récupère le contexte du canvas `yearChart`, détruit l'ancien si nécessaire, et crée un `Chart` de type `bar` avec options (axes stylés, couleurs, responsive). Garde la référence en `yearChart`.


12) API OMDB — recherche et import

- async function searchOmdb() { ... }
  -> lit la requête, validation (non vide), affiche l'indicateur de chargement (`apiLoading`), efface `apiResult`, effectue un `fetch` vers OMDB (endpoint `?s=` pour recherche), parse la réponse JSON, cache le loader, puis si `data.Search` est présent : affiche jusqu'à 5 résultats sous forme d'éléments cliquables (appelant `getMovieDetails(imdbID)`), sinon affiche 'Aucun film trouvé'. En cas d'erreur réseau / exception, cache loader et affiche 'Erreur API'.

- async function getMovieDetails(imdbId) { ... }
  -> effectue un fetch OMDB par `i=` (id IMDB), parse JSON, si `movie.Response === 'True'` :
     * extrait le nom du réalisateur (premier nom dans `movie.Director`),
     * récupère/crée le `directorId` via `createOrGetDirector`,
     * pré-remplit le formulaire (`filmTitle`, `filmYear`, `filmDuration`, `filmDirector`, `filmGenre`, `filmPoster`, `filmRating`) avec les données OMDB,
     * bascule vers la section `add` (`switchSection('add')`).
  -> en cas d'erreur affiche une `alert`.


13) Remarques générales & améliorations recommandées (liées au code)

- Duplication : `saveData()` est déclaré deux fois à la fin du fichier — garder une seule déclaration.
- Sécurité / robustesse : attention à l'injection lorsque l'on insère du HTML via `innerHTML` avec des données externes (OMDB, `localStorage`). Échapper ou créer des nœuds DOM plutôt que `innerHTML` si contenu non fiable.
- Événements inline : préférer `addEventListener` à `onclick` inline pour séparation des préoccupations et testabilité.
- Tri destructif : `films.sort(...)` modifie le tableau original ; si vous avez besoin de l'ordre original, cloner avant de trier (`[...films].sort(...)`).
- Gestion des IDs : `Date.now()` est simple et fonctionne localement mais peut causer des collisions minimes ; pour une solution plus robuste on peut utiliser un UUID.
- UX : remplacer `alert()` / `confirm()` par toasts/modals personnalisés améliore l'expérience.
- Tests : extraire fonctions pures pour faciliter les tests unitaires (ex : extraction des calculs des KPI dans des fonctions séparées).

---

Fin du document d'explication.
