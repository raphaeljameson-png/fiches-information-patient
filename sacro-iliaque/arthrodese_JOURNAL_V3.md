# Arthrodèse sacro-iliaque mini-invasive (iFuse) — V3 : journal des modifications

Date : 15 novembre 2026. Fichier : `V3/sacro-iliaque/arthrodese.html`.

Base retenue : **V1**, avec une correction ciblée de l'information sur les risques. La V1 ne contenait aucun risque opératoire (audit 07 : « la lacune la plus importante du lot »). Les consignes, les calendriers, le ton et la structure n'ont pas changé, sauf quand une phrase contredisait un risque ajouté.

Sources : V1, V2 (section « Risques et points à surveiller » utilisée comme liste de contrôle, sans en reprendre les formulations floues), audit 07, V3 TLIF validée (formulation du tabac). **Il n'existe pas de fiche ASSPRO équivalente** : la fiche ne donne aucune fréquence chiffrée, toutes les fréquences sont qualitatives.

## Risques ajoutés ou précisés (avant / après)

Un nouveau **chapitre 5, « Risques et complications de l'intervention »**, est inséré entre la rééducation (ch. 4) et la FAQ.

| Risque ou élément | V1 | V3 |
|---|---|---|
| Clause de non-exhaustivité | Absente | Texte exact demandé, en tête du ch. 5 (encadré) |
| Malposition d'implant | Absente | Implant mal placé, trop long ou sorti de l'os ; reprise possible pour le repositionner ou le retirer |
| Lésion nerveuse (racines L5, S1, nerfs sacrés) | Absente | Due à un implant mal positionné. Symptômes : douleur, fourmillements, perte de sensibilité ou de force ; plus rarement troubles urinaires, sexuels ou de la défécation. Récupération parfois incomplète, séquelles définitives possibles |
| Fuite de liquide céphalo-rachidien | Absente | « Exceptionnellement », dans la lésion nerveuse, plus une ligne d'alerte (maux de tête au lever) |
| Lésion vasculaire (vaisseaux pelviens et glutéaux) | Absente | « Exceptionnelle » : hémorragie grave, urgence, parfois transfusion ou autre intervention |
| Fracture du sacrum ou de l'os iliaque | Absente | « Rare », surtout sur os fragile ; appui protégé plus longtemps ou reprise |
| Persistance de la douleur, résultat insuffisant | Absente (la FAQ 1 promettait « d'excellents résultats ») | Nommée, y compris quand la douleur ne venait pas, ou pas seulement, de l'articulation (rachis lombaire, hanche). « Aucun résultat n'est garanti » |
| Absence de fusion, descellement | Absente (FAQ 15 : fusion « indestructible ») | Nommée : douleur persistante, reprise parfois nécessaire ; facteurs : tabac, os fragile, appui non protégé |
| Douleur ou troubles de sensibilité de la fesse | Absente | Douleur locale, gêne en position assise, engourdissement ; le plus souvent transitoires, parfois durables |
| Réintervention | Absente | Nommée, « parfois plusieurs » |
| Infection | Absente | « Rare » : superficielle ou profonde (os, implants) ; antibiotiques, nettoyage, voire retrait des implants |
| Hématome | Absent | Nommé, évacuation possible |
| Phlébite, embolie pulmonaire | Absentes | Nommées ; lien avec l'appui limité ; prévention (contention, anticoagulant selon le risque) |
| Risques anesthésiques | Absents | Renvoi à la consultation d'anesthésie obligatoire |
| Décès | Absent | « Exceptionnel », causes : anesthésie, hémorragie, embolie |
| Facteurs de risque | Absents | Diabète, surpoids, ostéoporose, médicaments |
| Tabac | Seulement dans le consentement (« obligation stricte ») | Encadré dans le ch. 5, formulation validée sur le TLIF (risque environ doublé, davantage chez les gros fumeurs ; arrêt fortement recommandé 6 semaines avant et 3 mois après ; aide au sevrage ; substituts à discuter avec le chirurgien). Ajout : « Le tabac augmente aussi le risque d'infection » |
| Signes d'alerte | Aucun | Tableau de 9 lignes, modèle de la V3 hernie : déficit moteur (15), périnée et troubles urinaires (15), douleur radiculaire nouvelle, fièvre > 38,5 °C, cicatrice, maux de tête au lever, mollet, essoufflement (15), douleur brutale de la fesse après une chute |

## Autres passages modifiés parce qu'ils contredisaient un risque ajouté

- Introduction : « la technique chirurgicale (système iFuse), **ses risques** et le protocole… ».
- 2.2 : « cela prouve que l'articulation est la coupable » devient « c'est un argument fort pour désigner l'articulation comme responsable, sans constituer une certitude absolue ».
- FAQ 1 et JSON-LD : « certain à 100 % » et « l'opération aura d'excellents résultats » sont remplacés par « test le plus fiable, argument fort, pas infaillible, ne garantit pas le résultat ».
- FAQ 9 et JSON-LD : nouvelle phrase indiquant qu'une douleur intense dans la jambe opérée, des fourmillements, une perte de force ou un mollet gonflé ne sont pas des douleurs de compensation et doivent être signalés.
- FAQ 14 : « Ils ne dépassent pas et sont totalement… insensibles » devient « en règle générale, ils ne se sentent pas ». Une douleur de la fesse ou de la jambe doit être signalée, car elle peut rarement venir de la position d'un implant.
- FAQ 15 : « indestructible » devient « solide et définitive ». Ajout : « Chez certains patients, la fusion reste incomplète ou ne se fait pas ».
- Consentement : le bloc signé est conservé. « Nécessité absolue » devient « nécessité ». « Obligation stricte d'arrêt du tabac » devient « importance de l'arrêt du tabac ». Les risques exposés sont listés. Ajout de « J'ai compris que cette liste de complications n'est pas exhaustive. »
- JSON-LD : les 3 réponses recopient désormais mot pour mot la FAQ visible (1, 4 et 9). Pour la question 2 (appui partiel), cela retire la mention « pendant 3 à 4 semaines », qui n'était que dans le JSON-LD. JSON valide.
- Seule correction sans lien avec les risques : la coquille « vos **arms** » de la FAQ 4 devient « vos **bras** ».
- Mise en forme V3 : balise `noindex`, bandeau « V3 — Proposition du 15 novembre 2026 » (`no-print`), chatbot passé en commentaire HTML.

## Vérifications effectuées

- Balises HTML équilibrées (html.parser, `python3 -I`) ; JSON-LD valide, 3 questions alignées sur le texte visible.
- Aucune phrase dupliquée. La clause exacte apparaît une seule fois.
- Toutes les classes CSS existent dans `V3/assets/style.css`.
- Les liens `../assets/style.css`, `../logo.png` et `../index.html` fonctionnent depuis `V3/sacro-iliaque/`.

## Signalé, non modifié (hors périmètre)

- Les images `sacro1.png` et `sacro2.png` n'existent ni dans le dossier V1 ni dans le dossier V3 : les liens étaient déjà cassés en V1.
- Le chapitre des risques est placé en ch. 5 pour éviter de renuméroter. On peut le remonter après le ch. 3 (technique), ce qui renumérote la rééducation en ch. 5.
- Points de l'audit non demandés : alternatives à la chirurgie, changement de technique en cours d'intervention, second avis, délai d'information.
- FAQ 12 (« ne modifie ni votre façon de marcher ni votre souplesse ») et 2.1 (« échoue… dans 30 à 40 % des cas ») : inchangées.

## À valider par le Dr Jameson

**Chiffres nouveaux** : aucune fréquence de complication n'a été ajoutée, faute de source pour cette intervention. Les seuls chiffres présents dans les ajouts sont des formulations déjà validées ailleurs : le tabac (« environ doublé », 6 semaines avant et 3 mois après), validé pour toutes les fiches de fusion, et la fièvre > 38,5 °C. Si vous disposez de fréquences propres à l'iFuse (malposition, reprise, infection, absence de fusion), elles peuvent remplacer les qualificatifs.

**Choix médicaux** :
1. Qualificatifs retenus : lésion vasculaire « exceptionnelle », décès « exceptionnel », infection « rare », fracture « rare », troubles sphinctériens « plus rarement ». Malposition, lésion nerveuse et absence de fusion restent sans qualificatif.
2. Fuite de LCR « exceptionnelle » par implant trop profond, avec la ligne d'alerte correspondante. Sa pertinence pour la sacro-iliaque est à confirmer ; sinon, retirer la phrase et la ligne.
3. Retrait possible des implants en cas d'infection.
4. Phlébite favorisée par l'appui limité avec béquilles.
5. « Le tabac augmente aussi le risque d'infection » : cette phrase s'ajoute à la formulation validée sur le TLIF.
6. Non-respect de la protection de l'appui cité comme facteur d'absence de fusion.
7. Autres origines possibles de la douleur citées : rachis lombaire, hanche.
8. Lignes d'alerte propres à la sacro-iliaque : douleur radiculaire nouvelle (implant) et douleur brutale de la fesse ou du bassin après une chute (fracture, mobilisation d'implant).
9. Test d'infiltration présenté comme « argument fort, pas une certitude » (ch. 2.2 et FAQ 1), pour rester cohérent avec le risque de résultat insuffisant.
10. Consentement : liste des risques exposés et suppression de « absolue » et « stricte ».
11. Place du chapitre des risques (ch. 5 ou après le ch. 3).

Avant publication : retirer le bandeau « V3 à valider » et la balise `noindex`.

## 15 novembre 2026 — ordres de grandeur validés par le Dr Jameson
Intégrés sans source dans le texte patient (sources PubMed conservées ici) :
- Chap. 5, introduction : complication globale « environ 10 % », surtout cicatrice / infection superficielle.
- 5.1 : nouvel item « Complications liées aux implants (environ 3 % des patients) », surtout irritation radiculaire.
- 5.2 : soulagement net « environ 80 % » à 2 ans ; fusion au scanner « souvent après plus d'un an » ; réintervention « environ 2 à 5 % » à 2 ans.
- FAQ 15 alignée : « souvent un an, parfois davantage » (au lieu de « 6 mois à 1 an »). FAQ 15 absente du JSON-LD : rien à aligner.
Sources : 10.1016/j.spinee.2022.01.005 ; 10.1177/03000605251315300 ; 10.1177/2192568218816981 ; 10.14444/3013 ; 10.14444/3028.
