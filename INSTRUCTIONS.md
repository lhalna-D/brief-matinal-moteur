# Brief Matinal — procédure quotidienne (version Claude)

Objectif : chaque jour ouvré (lundi–vendredi, **y compris les jours fériés français**), produire un PDF
court (cible : **3 pages A4**, 4 maximum) lisible en 5–10 minutes avant de partir, et le déposer dans le
dossier Google Drive « Brief Matinal » sous le nom **`Brief Matinal - AAAA-MM-JJ.pdf`** (date du jour, heure de Paris).

Lecteur : étudiant / futur professionnel de la gestion de patrimoine et de la banque privée.
Ton : factuel, concis, **pédagogique** — expliquer en une phrase « pourquoi c'est important pour un client ».
Langue : français. Couverture : France, zone euro, États-Unis en priorité ; Royaume-Uni, Japon, Chine, Suisse en second plan.

## Étapes

Travailler à la racine de ce dépôt (cloné en lecture seule).

1. **Date du jour** : `TZ=Europe/Paris date +%F` → `JOUR`. Libellé du type « Lundi 9 novembre 2026 ».
2. **Données de marché** : `python3 fetch_data.py data.json` (Yahoo Finance, Trading Economics, BCE).
   Vérifier la sortie : toute ligne `ERREUR` ou `ATTENTION taux 10 ans manquants`, ou un champ `bonds` vide ou marqué
   « secours » (Boursorama, parfois en retard), doit être signalé dans `taux_commentaire`. Toute ligne `ERREUR` ou donnée manifestement aberrante doit être signalée dans le texte,
   jamais inventée. Le tableau marque automatiquement les cotations de plus de 5 jours (« au JJ/MM »).
3. **Recherches web** (WebSearch, privilégier `extended` pour l'actualité des dernières 24 h) — couvrir :
   - Explications des mouvements de marché de la veille (Europe, Wall Street) et de la nuit en Asie.
   - Banques centrales : Fed, BCE, BoE, BoJ, BNS, PBoC — taux actuel, dernière décision (date, vote), prochaine réunion, tendance.
     Contrôler le taux BCE avec `data.json` (champ `ecb`). Mettre à jour uniquement si une décision ou un discours a changé la donne.
   - Agenda du jour et des jours suivants (publications macro avec l'heure de Paris, résultats d'entreprises majeurs, réunions).
   - Faits marquants monde (3–4) et France (2–3) : politique, économie, géopolitique ayant un effet sur les marchés ou l'épargne.
   - Patrimoine (4–5 brèves) : fiscalité (PLF/PLFSS, IFI, flat tax, successions, assurance-vie, PER), épargne réglementée
     (Livret A, LEP, PEL), crédit immobilier (baromètres courtiers), placements (fonds euros, SCPI, collecte), retraites.
     Privilégier ce qui a **bougé** ; sinon rappeler brièvement les niveaux en vigueur.
   - **À lire dans le FT** : ft.com n'est accessible ni à la recherche web ni au réseau de la session (ne pas essayer de
     contourner). Choisir 3 à 5 **sujets du jour** qui méritent une lecture approfondie (marchés, banques centrales, Europe/France,
     patrimoine/wealth management) et, pour chacun, construire un lien de recherche FT :
     `https://www.ft.com/search?q=<mots-clés en anglais encodés URL>&sort=date` (ex. `Bank+of+England+rate+rise`).
     Si une source citée mentionne un article précis du FT (« according to the Financial Times »), le signaler dans « pourquoi ».
     L'utilisateur lit les articles avec son accès SKEMA ; ne jamais résumer de contenu payant.
   - Toujours dater les faits ; croiser au moins deux sources pour un chiffre important ; écarter les pages périmées.
4. **Rédiger `content.json`** (même structure que `exemple_content_2026-11-08.json`) :
   - `date` (= JOUR), `date_label`, `data_note` (ex. « Clôtures du vendredi 6 nov. · devises au 9 nov. 7h »).
   - `essentiel` : 4–5 puces, la dernière = « À surveiller aujourd'hui ».
   - `actions_commentaire`, `taux_commentaire`, `autres_commentaire` : 2–4 phrases chacun, en s'appuyant sur les chiffres de `data.json`.
   - `banques_centrales` (6 lignes), `agenda` (3–6 lignes), `monde`, `france`, `patrimoine` (objets `theme`/`titre`/`texte`).
   - `notion` : traiter **la notion donnée par `python3 notion_du_jour.py JOUR`** (une par jour ouvré, liste `notions.txt`),
     en la reliant si possible à l'actualité, en 150–220 mots : définition, chiffres clés, « pourquoi c'est important pour un client ».
   - `ft` : liste de 3–5 objets `{"titre", "url", "pourquoi"}` : `titre` = le sujet (en français), `url` = la recherche FT, `pourquoi` = une phrase.
   - `sources` : liens HTML `<a href='…'>Nom</a>` vers les articles utilisés.
   - HTML autorisé dans les textes : `<b>`, `<i>`, `<sup>`, `<p>`. Échapper les guillemets JSON.
5. **PDF** : `python3 render.py data.json content.json "out/Brief Matinal - JOUR.pdf"` (créer `out/`).
   Contrôle : `pdfinfo` → 3 pages idéalement, 4 maximum (sinon raccourcir les textes et relancer).
   Convertir **toutes les pages** en PNG (`pdftoppm -r 60 -png fichier.pdf out/p`) et les regarder une par une : pas de chevauchement,
   de colonne ou de texte coupé, de tableau scindé maladroitement, de page presque vide. Corriger (raccourcir) et regénérer si besoin.
6. **Dépôt Drive** : `python3 upload.py "out/Brief Matinal - JOUR.pdf"` avec les variables `BRIEF_UPLOAD_URL` et
   `BRIEF_UPLOAD_SECRET` fournies dans le message de la tâche planifiée. La réponse doit contenir `"ok":true`.
   En cas d'échec réseau, réessayer 2 fois (30 s d'intervalle). Un nouveau dépôt le même jour remplace l'ancien fichier.
7. **Notification (obligatoire, chaque jour)** : dès que `upload.py` répond `"ok":true`, envoyer une notification push
   (outil `PushNotification`) servant de rappel de lecture, même quand tout s'est bien passé. Exemple :
   « 📰 Ton Brief Matinal du lundi 7 déc. est dans Drive — à la une : <1re puce de l'essentiel>. <lien Drive> ».
   En cas d'échec définitif du dépôt, notifier aussi en expliquant l'erreur.
8. Terminer par un résumé de 3 lignes : nom du fichier, lien Drive, éventuelles données manquantes.

## Règles

- Ne jamais inventer un chiffre : si une donnée manque, l'écrire (« non disponible ce matin »).
- Les données de `data.json` font foi pour les cours ; les recherches servent à expliquer.
- Week-ends et jours sans séance : utiliser la dernière clôture et le dire dans `data_note`.
- Rester court : c'est un brief, pas un rapport.
- Sobriété : viser 8 à 10 recherches web au total (lancées en parallèle par lots), rendu basse résolution (60 dpi) pour le contrôle visuel,
  pas de relectures inutiles de fichiers. Le brief doit être prêt en 10–15 minutes.
