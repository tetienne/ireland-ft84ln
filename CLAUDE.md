# Ireland Road Trip 2026 — Projet de voyage

## Contexte

Voyage en famille (2 adultes + 2 enfants de 5 et 8 ans) en Irlande, cote ouest / Wild Atlantic Way.

- **Dates** : 16-23 aout 2026 (7 nuits, 8 jours)
- **Vol aller** : Ryanair FR9777, Nimes (FNI) → Dublin (DUB), 11h10-12h40
- **Vol retour** : Ryanair FR9776, Dublin (DUB) → Nimes (FNI), 07h10-10h30
- **Voiture** : NewWay, Dublin Airport, 16/08 13h00 → 23/08 07h00

## Contraintes strictes

- **Max ~2h de conduite par jour** (tolerance ~2h15-2h30 si trajet coupe en segments < 1h15)
  - Contrainte non tenue depuis la reservation des sept secteurs de nuit : J2 a J7 sont entre 2h22 et 2h45 une fois mesurees d'hebergement a hebergement
  - Exception assumee J2 : 2h45 avec un segment de 1h40, le detour par Belvedere House valant les 20 min de rallonge sur un trajet 100 % autoroutier
- **Derniere nuit obligatoirement < 30 min de l'aeroport** (hotel type Crowne Plaza Dublin Airport)
- **Enregistrement J8 a 5h10**, deux heures avant le vol (reveil ~3h45, depart de Balbriggan 4h15, terminal 4h50 : 23 km de M1, ce n'est pas un hotel de terminal)
- Pas de fermes pedagogiques (on a les memes en France)
- Privilegier les experiences **typiquement irlandaises**

## Itineraire final v3 (temps OSRM verifies — Connemara d'abord, Lahinch, Birr Castle)

| Jour | Date      | Trajet                                                        | Conduite    | Nuit         |
| ---- | --------- | ------------------------------------------------------------- | ----------- | ------------ |
| J1   | Dim 16/08 | Airport → Clondalkin (sud Dublin)                             | **24 min**  | Clondalkin   |
| J2   | Lun 17/08 | Clondalkin → Belvedere House (dej) → Galway                   | **2h45**    | Furbo        |
| J3   | Mar 18/08 | Furbo → Roundstone → Dog's Bay → Clifden → Sky Road           | **2h34**    | Ballynahinch |
| J4   | Mer 19/08 | Ballynahinch → Kylemore → Connemara NP → Galway               | **2h24**    | Athenry      |
| J5   | Jeu 20/08 | Athenry → Caherconnell → Poulnabrone → Cliffs → Lahinch       | **1h57**    | Ennistymon   |
| J6   | Ven 21/08 | Ennistymon → Lahinch → Quin Abbey (dej) → Craggaunowen → Birr | **~2h41**   | Banagher     |
| J7   | Sam 22/08 | Banagher → Trim Castle → Hill of Tara → Balbriggan            | **2h40**    | Balbriggan   |
| J8   | Dim 23/08 | Balbriggan → Terminal (M1, 23 km)                             | **~20 min** | —            |

### Detail des troncons OSRM (minutes)

```
J1: Airport→Clondalkin(24)
J2: Clondalkin→Belvedere(60) + Belvedere→Galway(100) — M4 puis M6, dejeuner a Belvedere House
J3: Furbo→Roundstone(82) + Roundstone→Dog'sBay(9) + Dog'sBay→Clifden(23) + Clifden→ClifdenCastle(3) + →SkyRoad(14) + SkyRoad→Ballynahinch(23)
J4: Ballynahinch→Kylemore(32) + Kylemore→ConNP(7) + ConNP→Salthill(76) + Salthill→Atlantaquaria(1) + →Athenry(27)
J5: Athenry→Caherconnell(60) + Caherconnell→Poulnabrone(7) + Poulnabrone→Cliffs(32) + Cliffs→Lahinch(14) + Lahinch→Ennistymon(5)
J6: Ennistymon→Lahinch(5) + Lahinch→Quin(45) + Quin→Craggaunowen(13) + Craggaunowen→Birr(85) + Birr→Banagher(13)  [estimes]
J7: Banagher→Trim(94) + Trim→Tara(22) + Tara→Balbriggan(44)
```

Les temps J6 marques `[estimes]` n'ont pas pu etre valides par OSRM (API injoignable
depuis l'environnement de dev au moment de la modification) : ils sont derives des
troncons OSRM deja verifies (Lahinch→Ennis 31, Ennis→Birr 93) plus le detour
Ennis→Quin→Craggaunowen→Sixmilebridge. A revalider en local avec la commande OSRM
ci-dessous. Le trace `dayRoute` de J6 entre Ennis et la M18 est lui aussi approxime.

J3 a J7 sont mesures de secteur d'hebergement a secteur d'hebergement (Furbo,
Ballynahinch, Athenry, Ennistymon, Banagher, Balbriggan). Aucune de ces journees ne
tient sous les 2h de conduite. J1 et J2 restent mesures depuis Clondalkin, et le
dernier troncon de J2 s'arrete a Galway alors que la nuit est a Furbo : 17 min
manquants a ajouter.

### Nuits (7 au total)

Secteurs reellement reserves, alignes sur `static/data.json`. Sept logements distincts : aucune nuit ne se repete, il faut refaire les valises chaque matin.

1. Clondalkin, sud Dublin
2. Furbo, cote de Galway
3. Ballynahinch, Connemara
4. Athenry, est de Galway (croisement M6/M18)
5. Ennistymon, pres de Lahinch
6. Banagher, pres de Birr
7. Balbriggan, nord Dublin — ~20 min de l'aeroport (23 km de M1)

### Sites visites

**Incontournables** : Galway (Latin Quarter, Salthill, Atlantaquaria), Kylemore Abbey, Connemara NP / Diamond Hill, Connemara (Roundstone, Dog's Bay, Clifden, Sky Road), Cliffs of Moher, Burren (Caherconnell Stone Fort, Poulnabrone Dolmen), Lahinch Beach, Quin Abbey, Craggaunowen (crannog celte), Birr Castle Demesne, Trim Castle, Hill of Tara

**Sacrifies** : Newgrange (trop loin du trajet principal), Bunratty Castle (detour + double emploi avec Craggaunowen), Cong (detour), Clonmacnoise (detour), Brigit's Garden, Doolin (sans interet sans la musique trad), Ennis (on ne veut pas visiter de ville sur ce trajet)

**Recuperables si le timing le permet** :

- Newgrange : si J7 on fait Birr→Trim→Newgrange→Airport au lieu de Trim→Tara
- Iles d'Aran : ferry depuis Doolin ou Rossaveal si une journee se libere

**Alternatives J6 pour couper la route Lahinch → Birr sans passer par Ennis** :

- **Craggaunowen** (retenu) : crannog celte + ring fort + Brendan Boat, 13 min apres Quin, ~+19 min sur la journee
- **Dromineer, Lough Derg** : plage de lac, port, aire de jeux neuve, tables de pique-nique, gratuit. 10 min au nord de Nenagh, ~40 min avant Birr. Version gratuite et sans horaires, mais laisse un troncon Lahinch→Dromineer de ~1h40
- **Nenagh Castle** : donjon rond normand a monter (101 marches), stop de 30 min quasi sur la route, option la moins chere en temps (~2h19 sur la journee)
- **Bunratty Castle & Folk Park** : sur la M18, village-musee du XIXe avec personnages costumes. Trop gros (3h) pour tenir avec Birr Castle le meme jour, ce serait un echange, pas un ajout
- **Portumna Castle (OPW, Heritage Card) + Forest Park** : cerfs, aire de jeux, rive du Shannon, mais impose de remonter par Gort/Loughrea, ~+22 min
- **Lough Boora Discovery Park** : parc de tourbiere avec 24 sculptures monumentales, fairy trail, location de velos, gratuit. A 20 min au nord-est de Birr : plutot un plan B pour un creux J6 en fin de journee ou un depart J7

## Stack technique

SvelteKit 5 (Svelte 5 runes) + TypeScript strict + Vite, deploye en statique sur GitHub Pages.

### Structure du projet

```
ireland-trip/
├── CLAUDE.md                ← Ce fichier
├── tsconfig.json            ← TypeScript strict, extends .svelte-kit/tsconfig.json
├── svelte.config.js         ← adapter-static, prerender, base path
├── vite.config.js           ← SvelteKit + Vite
├── eslint.config.js         ← ESLint flat config + typescript-eslint + svelte
├── src/
│   ├── app.css              ← CSS global (design irlandais vert/or)
│   ├── service-worker.ts    ← PWA : cache local + CDN (Leaflet, Font Awesome)
│   ├── lib/
│   │   ├── types.ts         ← Interfaces partagees (Day, Stop, TripData, RawDay...)
│   │   ├── utils/           ← Fonctions utilitaires TypeScript
│   │   │   ├── stats.ts     ← computeStats, normalizeDay (liens, budget)
│   │   │   ├── weather.ts   ← Open-Meteo API (forecast ou archive)
│   │   │   ├── dates.ts     ← Parsing/formatage dates FR
│   │   │   ├── format.ts    ← Formatage durees/distances
│   │   │   ├── map.ts       ← Config tile layer CartoDB Voyager
│   │   │   ├── scroll.ts    ← Scroll smooth vers un jour
│   │   │   ├── coords.ts    ← Generateurs URL Waze/Google Maps
│   │   │   └── colors.ts    ← Palette couleurs par jour
│   │   └── components/      ← Composants Svelte 5 (lang="ts", $props/$state/$derived)
│   │       ├── Hero.svelte, MapSection.svelte, Dashboard.svelte
│   │       ├── Tips.svelte, Blogs.svelte, Navbar.svelte, Footer.svelte
│   │       └── roadbook/    ← RoadBook, DayCard, DayNav, StopItem, MiniMap
│   └── routes/
│       ├── +page.ts         ← prerender = true
│       ├── +page.svelte     ← Charge data.json, normalise, orchestre les composants
│       └── +layout.svelte   ← Navbar + slot
├── static/
│   ├── data.json            ← SOURCE DE VERITE : itineraire, stops, POIs, tips, blogs
│   ├── img/, kml/           ← Assets servis tels quels
│   └── manifest.json        ← PWA
└── .github/workflows/pages.yml ← CI : type-check + lint + build + deploy
```

### Normalisation des donnees (static/data.json -> types TS)

Le fichier est servi tel quel par adapter-static et charge en runtime via `fetch(\`${base}/data.json\`)`. `normalizeDay()`dans`stats.ts`transforme chaque`RawDay`en`Day` :

- **stops** : champs plats (`gmaps`, `web`, `tripadvisor`...) -> tableau `links: StopLink[]`
- **budget.total** : calcule depuis `budget.entries`

`distanceKm` et `driveMinutes` sont stockes en numerique dans le JSON, sans parsing runtime (une duree comme `2h45 (1h00 + 1h40)` n'est pas parsable de facon fiable).

### Commandes

- `pnpm dev` : serveur de dev local
- `pnpm check` : type-check (svelte-check + TypeScript strict)
- `pnpm lint` : ESLint (JS + TS + Svelte)
- `pnpm build` : build statique dans `build/`
- `pnpm preview` : preview du build

### Comment modifier l'itineraire

1. Editer `static/data.json` (champs `days`, `stops`, `dayRoute`, `pois`, `tips`, `blogs`)
2. Lancer `pnpm dev` pour visualiser

### Images dans static/data.json

**Ne jamais inventer ou deviner une URL d'image.** Toujours verifier que l'image existe avant de l'ajouter :

- Chercher sur Wikimedia Commons (`commons.wikimedia.org`) et copier l'URL reelle
- Ou utiliser WebFetch pour confirmer que l'URL renvoie bien une image

### Comment verifier un temps de trajet

Utiliser l'API OSRM (gratuite, pas de cle) :

```bash
curl -s "https://router.project-osrm.org/route/v1/driving/LNG1,LAT1;LNG2,LAT2?overview=false"
```

Le resultat contient `duration` (secondes) et `distance` (metres).

### Carte Leaflet

- Fond de carte : CartoDB Voyager (OpenStreetMap)
- Marqueurs numerotes J1-J8 pour chaque etape
- POIs secondaires : chateaux (orange), monasteres (mauve), plages (bleu), panoramas (vert)
- Polyline doree en pointilles pour l'itineraire

## Blogs de reference

- [Planete3w](https://www.planete3w.fr/road-trip-1-semaine-en-irlande-notre-itineraire/) — couple, 7 jours
- [Les Love Trotteurs](https://www.leslovetrotteurs.com/une-semaine-en-irlande/) — famille, 7 jours
- [e-Zabel](https://www.e-zabel.fr/irlande-en-famille/) — famille 2 enfants, 9 jours
- [Kid Friendly](https://www.kidfriendly.fr/archives/2018/04/22/36340955.html) — famille 3 enfants (3-9 ans)
- [Voyages et Enfants](https://www.voyagesetenfants.com/1-semaine-autour-de-galway-en-irlande-connemara-moher-et-buren/) — famille, enfants 3-4 ans
- [Causey Farm](https://www.causey.ie/) — experience "Be Irish for a Day" (alternative J7)

## Forum Routard — fils de reference

- [7 jours en Irlande, itineraire ok ?](https://www.routard.com/forums/t/7-jours-en-irlande-itineraire-ok-selon-vous/171118)
- [7 jours quel circuit ?](https://www.routard.com/forums/t/7-jours-en-irlande-quel-circuit/118977)
- [7 jours en aout](https://www.routard.com/forum_message/3392086/itineraire_de_7_jours_en_irlande_en_aout.htm)
- [7 jours depuis Dublin](https://www.routard.com/forums/t/7-jours-en-irlande-en-partant-de-dublin/243352)
- [Kerry et Connemara 7 jours](https://www.routard.com/forums/t/recommandation-ditineraires-pour-un-premier-sejour-de-7-jours-en-irlande-kerry-et-connemara/415143)
- [Doolin, Burren et Cliffs](https://www.routard.com/forums/t/doolin-burren-et-clif-of-moher/97406)
- [Alentours de Clifden](https://www.routard.com/forums/t/que-faire-dans-les-alentours-de-clifden/87046)
- [Galway et Connemara](https://www.routard.com/forums/t/galway-et-connemara/70000)
- [Region du Burren](https://www.routard.com/forum_message/3253442/que_faire_dans_la_region_du_burren.htm)
- [Sky Road sens de parcours](https://www.routard.com/forums/t/sens-pour-emprunter-la-sky-road/99789)
- [Dublin avec enfants 5 et 3 ans](https://www.routard.com/forum_message/4595128/dublin_avec_2_enfants_de_5_et_3_ans.htm)
- [12 jours famille cote ouest](https://www.routard.com/forums/t/12-jours-en-famille-en-irlande-votre-avis-sur-notre-parcours/82260)

## Conseils cles issus des forums et TripAdvisor

- **Cliffs of Moher** : parking officiel 8 EUR/pers (!). Parking fermier 800m avant (dir. Liscannor) = 2 EUR/vehicule. Arriver apres 16h. Coupe-vent obligatoire. Zone balisee avec enfants.
- **Caherconnell Fort** : famille ~28 EUR (fort + demo chiens de berger). 4.9/5 TripAdvisor. Les enfants caressent les border collies et agneaux.
- **Sky Road** : Upper Sky Road = meilleures vues. Ideal au coucher du soleil (17-18h). Route etroite.
- **Dog's Bay** : sable blanc corallien, eau turquoise. Tour de la presqu'ile 2h a pied.
- **Trim Castle** : famille ~10 EUR. Visite guidee donjon 45 min obligatoire. Brochure FR.
- **Hill of Tara** : gratuit (Heritage Card). Les enfants adorent devaler les collines. 30-45 min.
- **Atlantaquaria** : bassins a hauteur d'enfant, bassin tactile. ~1h de visite.
- **Connemara NP / Diamond Hill** : 3 sentiers (1,5 km facile → 3,8 km sommet). Gratuit.
- **Kylemore Abbey** : arriver tot (cars des 10h). Jardins victoriens + eglise gothique miniature. Famille ~45 EUR.
- **Lahinch Beach** : aire de jeux a cote, section baignade surveillee, cours surf des 8 ans.
- **Craggaunowen** : musee celtique en plein air (crannog sur pilotis, ring fort, souterrain, Brendan Boat de Tim Severin, cochons sauvages, tour-maison XVIe). Famille ~26 EUR. Ouvert avril → mi-septembre, 10h-17h, derniere entree 16h. Tout en exterieur : coupe-vent obligatoire. ~1h30 de visite.
- **Quin Abbey** : abbaye franciscaine XVe en ruines, gratuite, parking gratuit. Cloitre parmi les mieux conserves d'Irlande, escalier a vis jusqu'a la tour. 30 min. A 13 min de Craggaunowen.
- **Birr Castle Demesne** : Treehouse Playground (enorme), Grand Telescope, I Spy Science Trail. Famille ~30 EUR. Ferme 18h.
- **Galway** : 2-3h de visite suffisent. McDonagh's = fish & chips legendaire. Salthill Promenade + kicker la plaque.

## Tarifs verifies (2025-2026)

- Heritage Card : 40 EUR/adulte, enfants < 12 ans gratuit
- Cliffs of Moher : 8 EUR/pers parking officiel (ou 2 EUR/vehicule parking fermier)
- Caherconnell Fort + demo : famille ~28 EUR
- Kylemore Abbey : famille 45 EUR
- Newgrange : famille 48 EUR (Heritage Card acceptee)
- Trim Castle : famille ~10 EUR
- Connemara National Park : gratuit
- Hill of Tara : gratuit (Heritage Card)
- Atlantaquaria : ~15 EUR/adulte, reduction enfants
- Craggaunowen : famille ~26 EUR (adulte 9 EUR, enfant 6-16 ans 5 EUR, < 6 ans gratuit)
- Quin Abbey : gratuit
- Birr Castle Demesne : famille ~30 EUR
