# Semaine du 14 décembre 2026 — RH Facility (brouillons à valider par Céline)

Calendrier du 07/12 : RH Facility le mercredi et le vendredi à 11 h. 1 post image (carrousel) + 1 post vidéo.
Blog : rh-facility.fr inaccessible depuis la session du 14/12 (HTTP 403 du proxy) → aucun article partagé ; liens vers l'audit.

## 1. Mercredi 16/12/2026 11:00 · carrousel 7 diapositives · type « calendrier »

Visuels : `linkedin/2026-12-16-seuils-effectif-1.png` à `-7.png` (page `1-mercredi-seuils-effectif.html`)
Titre du document : « Seuils d'effectif : ce qui compte en 2027 »

Texte :

Votre effectif 2026 sera bientôt connu. Franchissez-vous un seuil en 2027 ?

Au sens du Code de la sécurité sociale, l'effectif annuel est la moyenne du nombre de salariés de chaque mois de l'année civile précédente. En 2027, c'est donc toute l'année 2026 qui compte.

La règle qui change tout : un seuil franchi à la hausse n'est pris en compte que s'il a été atteint ou dépassé pendant 5 années civiles consécutives. Une année en dessous, et le décompte repart.

Elle s'applique par exemple à l'obligation d'emploi des travailleurs handicapés, dès 20 salariés.

Mais tous les seuils ne se comptent pas pareil :
• CSE (comité social et économique) : obligatoire quand l'effectif d'au moins 11 salariés est atteint pendant 12 mois consécutifs ;
• règlement intérieur : obligatoire 12 mois après avoir atteint 50 salariés.

Le point commun : un registre du personnel à jour (entrées, sorties, contrats). Dans RH Facility, il est inclus dans toutes les offres, y compris l'offre Free à 0 €.

Le détail en 7 diapositives 👇

Faites le point sur vos obligations RH en 3 minutes : https://www.rh-facility.fr/audit

#RH #PME #SeuilsEffectif #DroitDuTravail #Dirigeant

Sources (Légifrance via NeoTech IA, vérifiées le 14/12/2026) :
- Art. L. 130-1 CSS (version du 01/01/2025) : https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000051287151
- Art. L. 5212-1 C. trav. : https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000044982351
- Art. L. 2311-2 C. trav. : https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000035609353
- Art. L. 1311-2 C. trav. : https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000038610176
- Offre Free avec module « registre » : rh-facility/lib/offres.js (dépôt rh-facility-v5-complet, commit 8a8d995)

## 2. Vendredi 18/12/2026 11:00 · vidéo 24 s sans son · type « risque + solution »

Visuel : `linkedin/2026-12-18-fin-cdd.mp4` (page `2-vendredi-fin-cdd-video.html`)

Texte :

Un CDD de renfort se termine le 31 décembre. Le 2 janvier, le salarié est toujours à son poste, sans avenant. Son contrat est devenu un CDI.

C'est la règle : quand la relation de travail se poursuit après l'échéance du terme, le CDD devient un CDI (article L. 1243-11 du Code du travail). Le salarié garde l'ancienneté acquise.

Pour prolonger un CDD, le renouvellement doit être prévu dans le contrat ou faire l'objet d'un avenant soumis au salarié avant le terme initialement prévu.

Cas fictif : une PME de 20 salariés a recruté deux CDD pour le pic de fin d'année. Pendant les fêtes, personne ne regarde les dates de fin.

L'erreur fréquente : décider après le terme, quand il est trop tard pour l'avenant.

Avec RH Facility (offres Start et suivantes), une alerte part 7 jours avant la fin de chaque CDD : renouveler ou laisser le contrat arriver à son terme, vous décidez à temps.

Et chez vous, qui surveille les dates de fin de CDD pendant les fêtes ? 👇

Faites le point sur vos obligations RH en 3 minutes : https://www.rh-facility.fr/audit

#RH #PME #CDD #DroitDuTravail #Dirigeant

Sources (Légifrance via NeoTech IA, vérifiées le 14/12/2026) :
- Art. L. 1243-11 C. trav. : https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000006901222
- Art. L. 1243-13 C. trav. : https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000035643980
- Alerte fin de CDD à J-7 (module « alertes », offres Start et suivantes) : rh-facility/app/api/cron/alerte-fin-cdd/route.js et lib/offres.js

## Veille (14/12/2026)
- Opco Direct, « Ce qui change au 1er janvier 2027 » (29/11/2026) ; Juritravail, nouveautés de novembre 2026 (30/11/2026).
- Formats : étude Metricool (carrousels très engageants sur LinkedIn), article d'avril 2026 (plus ancien que 15 jours).
- Pages LinkedIn de référence : non consultées (LinkedIn inaccessible depuis la session).
