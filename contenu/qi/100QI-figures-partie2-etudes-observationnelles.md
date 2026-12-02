# 100 QI figures et tableaux – partie 2 – études observationnelles

**Pack :** Série 2 – 100 QI avec figures et tableaux

> Format : ✅ = bonne réponse. Figures et tableaux intégrés à l'énoncé. Chiffres vérifiés par script (figs.py, verif_tableaux.py).

## QI 26 (QRM)

Une étude cas-témoins hospitalière étudie l'association entre la consommation de café (au moins 3 tasses par jour) et l'infarctus du myocarde chez des hommes de 40 à 65 ans. Le tableau présente les effectifs, au total puis selon le tabagisme, avec l'odds ratio (OR) brut de chaque tableau.

| Ensemble | Cas | Témoins |
|---|---|---|
| Café ≥ 3 tasses/jour | 290 | 310 |
| Café < 3 tasses/jour | 210 | 490 |
| OR [IC 95 %] | 2,18 [1,74 – 2,74] | |

Chez les fumeurs :

| Fumeurs | Cas | Témoins |
|---|---|---|
| Café ≥ 3 tasses/jour | 240 | 160 |
| Café < 3 tasses/jour | 60 | 40 |
| OR [IC 95 %] | 1,00 [0,64 – 1,56] | |

Chez les non-fumeurs :

| Non-fumeurs | Cas | Témoins |
|---|---|---|
| Café ≥ 3 tasses/jour | 50 | 150 |
| Café < 3 tasses/jour | 150 | 450 |
| OR [IC 95 %] | 1,00 [0,69 – 1,45] | |

Il est vrai que :

**A.** Le tabagisme est un facteur de confusion de l'association entre le café et l'infarctus ✅
> Le tabac est lié à la consommation de café (80 % des témoins fumeurs boivent du café contre 25 % des non-fumeurs) et c'est un facteur de risque d'infarctus, indépendamment du café.

**B.** L'association brute entre le café et l'infarctus disparaît dans chaque strate de tabagisme ✅
> OR de 1,00 chez les fumeurs comme chez les non-fumeurs : l'association brute était entièrement expliquée par le tabac.

**C.** Il existe une interaction entre le café et le tabac
> Il y aurait interaction si l'OR du café différait selon les strates de tabac ; ici, il est identique (1,00) dans les deux strates.

**D.** Un OR ajusté sur le tabac (méthode de Mantel-Haenszel) serait proche de 1 ✅
> L'OR ajusté combine les OR des strates, tous deux égaux à 1.

**E.** L'appariement des témoins aux cas sur l'âge aurait suffi à contrôler cette confusion
> L'appariement ne neutralise que les facteurs sur lesquels on apparie ; ici, il faut prendre en compte le tabac (stratification, ajustement, restriction ou appariement sur le tabac).

**Commentaire :** Piège d'annale visé : confusion mise en évidence par stratification, distinction avec l'interaction (2016 ECNi café et tabac, 2017 ECNi alopécie, 2022 test CRP).

**Notion :** Confusion, ajustement, appariement, score de propension

## QI 27 (QRU)

Une étude cas-témoins étudie l'association entre la contraception œstroprogestative et l'accident vasculaire cérébral (AVC) ischémique chez des femmes de 18 à 45 ans, selon l'existence d'une migraine avec aura :

| Strate | Cas exposées / non exposées | Témoins exposées / non exposées | OR [IC 95 %] |
|---|---|---|---|
| Migraine avec aura | 40 / 20 | 30 / 90 | 6,0 [3,1 – 11,8] |
| Pas de migraine avec aura | 120 / 300 | 400 / 1 400 | 1,4 [1,1 – 1,8] |

Le test d'interaction est significatif (p < 0,001). Quelle est la proposition exacte ?

**A.** La migraine avec aura est un facteur de confusion qu'il faut corriger par un ajustement
> L'association varie selon la migraine avec aura : c'est une interaction (modification d'effet), qu'il faut décrire et non « corriger ».

**B.** Il faut présenter un OR unique ajusté sur la migraine avec aura
> Un OR unique masquerait la différence d'effet entre les deux groupes de femmes : on présente les OR par strate.

**C.** Le risque d'AVC ischémique associé à la contraception œstroprogestative est plus élevé chez les femmes ayant une migraine avec aura ✅
> C'est la conclusion d'une interaction : l'effet de l'exposition diffère selon la strate ; c'est la base de la contre-indication en pratique.

**D.** L'interaction s'explique par le hasard car l'effectif des migraineuses est faible
> Le test d'interaction est significatif (p < 0,001) ; un petit effectif élargit l'IC mais ne crée pas une interaction significative.

**E.** L'existence d'une interaction montre que l'étude est biaisée
> Une interaction est une réalité biologique à décrire, pas un biais.

**Commentaire :** Piège d'annale visé : la confusion est un biais à corriger, l'interaction une réalité à décrire (2018 test chirurgie bariatrique, 2016 ECNi café, 2020 ECNi pancréas).

**Notion :** Confusion, ajustement, appariement, score de propension ; Multiplicité, sous-groupes, interaction

## QI 28 (QRM)

Une cohorte construite à partir d'une base médico-administrative compare la mortalité à 10 ans de 2 100 patients ayant une obésité sévère opérés d'une chirurgie bariatrique et de 6 400 patients ayant une obésité sévère non opérés. Les auteurs estiment un score de propension (probabilité d'être opéré selon l'âge, le sexe, l'indice de masse corporelle, les comorbidités et le niveau socio-économique), puis apparient 1:1 chaque patient opéré à un patient non opéré de score proche. La figure 1 présente la distribution du score dans les deux groupes. Après appariement, 1 052 paires sont analysées.

![Figure 1](img/100QI-figures/q28_distribution_score_propension.png)

Il est vrai que :

**A.** Le score de propension est la probabilité d'être opéré compte tenu des caractéristiques mesurées ✅
> C'est sa définition ; il résume en un nombre les facteurs de confusion mesurés.

**B.** Les patients opérés dont le score est supérieur à 0,8 n'ont presque pas d'équivalent parmi les non opérés ✅
> Les distributions se chevauchent peu dans cette zone : ces patients ne peuvent pas être appariés.

**C.** Le résultat apparié s'applique à l'ensemble des patients opérés de la cohorte
> Près de la moitié des opérés (1 048) n'est pas appariée, en particulier ceux qui ont la plus forte probabilité d'être opérés : le résultat porte sur les patients pour lesquels les deux choix étaient possibles.

**D.** L'appariement sur le score de propension prend en compte les facteurs de confusion non mesurés
> Il ne prend en compte que les facteurs entrés dans le score ; une confusion résiduelle (activité physique, observance, motivation) persiste.

**E.** L'équilibre des groupes après appariement se vérifie par les différences moyennes standardisées ✅
> On vérifie que les différences moyennes standardisées des variables du score sont faibles (souvent < 0,1) après appariement.

**Commentaire :** Piège d'annale visé : score de propension (définition, appariement au prix de l'exclusion des non appariés, confusion résiduelle, vérification par les différences moyennes standardisées) (2022 ECNi consultation pluridisciplinaire, 2023 ECNi adrénaline, 2025 EDN iSGLT2).

**Notion :** Confusion, ajustement, appariement, score de propension

## QI 29 (QRM)

Une cohorte multicentrique compare la mortalité à 30 jours après une fracture de l'extrémité supérieure du fémur chez des patients de plus de 75 ans opérés sous anesthésie générale (n = 5 800) ou sous rachianesthésie (n = 3 200). Les facteurs de confusion sont pris en compte par pondération par la probabilité inverse de traitement (pondération sur le score de propension). La figure 1 présente la différence moyenne standardisée de chaque caractéristique entre les deux groupes, avant et après pondération.

![Figure 1](img/100QI-figures/q29_differences_moyennes_standardisees.png)

Il est vrai que :

**A.** Avant pondération, les patients des deux groupes différaient surtout par l'âge, la démence et le traitement anticoagulant ✅
> Ce sont les plus grandes différences moyennes standardisées avant pondération (0,41, 0,36 et 0,31).

**B.** Après pondération, les caractéristiques mesurées sont équilibrées entre les deux groupes ✅
> Toutes les différences moyennes standardisées sont inférieures à 0,1, seuil habituel d'un bon équilibre.

**C.** Une différence moyenne standardisée inférieure à 0,1 signifie que la différence n'est pas statistiquement significative
> La différence moyenne standardisée mesure l'ampleur d'un déséquilibre, indépendamment de l'effectif ; elle ne s'interprète pas comme une valeur de p.

**D.** La pondération place l'étude dans les conditions d'un essai randomisé
> Elle n'équilibre que les variables mesurées ; la fragilité, l'état cognitif fin ou les préférences de l'anesthésiste ne sont pas pris en compte.

**E.** Le sexe était déjà bien équilibré entre les groupes avant pondération ✅
> Sa différence moyenne standardisée était de 0,08 avant pondération.

**Commentaire :** Piège d'annale visé : lecture des différences moyennes standardisées avant et après pondération, ne pas les lire comme un p, confusion résiduelle (2025 EDN iSGLT2, 2023 ECNi adrénaline).

**Notion :** Confusion, ajustement, appariement, score de propension ; Lecture des résultats (mesures d'association, IC, p, tableaux, figures)

## QI 30 (QRM)

Une cohorte de 120 000 personnes de 65 ans et plus étudie l'association entre la vaccination antigrippale et la mortalité toutes causes. Les résultats sont ajustés sur l'âge, le sexe et les comorbidités :

| Période | HR ajusté de décès (vaccinés / non vaccinés) [IC 95 %] |
|---|---|
| Avant l'épidémie de grippe | 0,65 [0,60 – 0,71] |
| Pendant l'épidémie de grippe | 0,61 [0,56 – 0,66] |
| Après l'épidémie de grippe | 0,70 [0,64 – 0,76] |

Il est vrai que :

**A.** L'association entre vaccination et moindre mortalité avant l'épidémie de grippe ne peut pas être due à un effet du vaccin sur la grippe ✅
> Il n'y a pas de grippe en circulation : le vaccin ne peut pas avoir d'effet sur la mortalité liée à la grippe.

**B.** Ces résultats évoquent une confusion résiduelle liée à un meilleur état de santé des personnes vaccinées ✅
> Les personnes qui se font vacciner sont en meilleure santé et plus attentives à leur santé (effet « utilisateur en bonne santé ») ; les personnes très fragiles ou en fin de vie sont moins vaccinées.

**C.** L'ajustement sur les comorbidités a pris en compte tous les facteurs de confusion
> Il reste des facteurs non mesurés (fragilité, autonomie, état cognitif, recours aux soins) : la confusion résiduelle persiste toujours dans une étude observationnelle.

**D.** La réduction de 39 % de la mortalité pendant l'épidémie mesure l'effet du vaccin
> L'association est presque identique en dehors de l'épidémie : l'essentiel de l'association n'est pas lié au vaccin.

**E.** La période hors épidémie joue le rôle d'un contrôle négatif, où aucun effet n'est attendu ✅
> Une association observée là où aucun effet n'est possible signe un biais de l'étude.

**Commentaire :** Piège d'annale visé : confusion résiduelle après ajustement, effet trop précoce ou en dehors de la période d'action plausible (2023 EDN COMIC, 2024 ECNi conseil tabac, 2023 ECNi adrénaline).

**Notion :** Confusion, ajustement, appariement, score de propension ; Causalité, causalité inverse, temps immortel, dose-effet

## QI 31 (QRM)

Une cohorte de naissances suit 8 000 enfants jusqu'à l'âge de 6 ans pour étudier l'association entre l'allaitement maternel (au moins 4 mois) et l'obésité de l'enfant. Résultats :

| Modèle | OR d'obésité à 6 ans (allaités / non allaités) [IC 95 %] |
|---|---|
| Brut | 0,62 [0,52 – 0,74] |
| Ajusté sur l'âge et le niveau d'études de la mère | 0,78 [0,65 – 0,94] |
| Ajusté en plus sur l'indice de masse corporelle de la mère et le tabagisme pendant la grossesse | 0,91 [0,75 – 1,10] |

Il est vrai que :

**A.** L'association brute est en partie due à des facteurs de confusion ✅
> L'OR se rapproche de 1 à mesure que l'on prend en compte les caractéristiques maternelles liées à la fois à l'allaitement et à l'obésité de l'enfant.

**B.** Après ajustement complet, l'association n'est plus statistiquement significative ✅
> L'IC de l'OR ajusté (0,75 – 1,10) contient 1.

**C.** Le dernier modèle démontre que l'allaitement n'a aucun effet sur l'obésité de l'enfant
> Un résultat non significatif n'est pas la preuve d'une absence d'effet ; l'IC reste compatible avec une réduction de 25 %.

**D.** L'indice de masse corporelle de la mère est lié à la fois à l'allaitement et au risque d'obésité de l'enfant ✅
> C'est la définition d'un facteur de confusion, qu'il faut justifier a priori par la littérature (les mères obèses allaitent moins et transmettent un risque d'obésité).

**E.** L'ajustement a pour but d'augmenter la puissance de l'étude
> L'ajustement vise à prendre en compte la confusion ; il ne change pas l'effectif.

**Commentaire :** Piège d'annale visé : brut et ajusté, facteur de confusion, absence de preuve n'est pas preuve d'absence, « l'ajustement augmente la puissance » faux (2016 tests fluorose, 2024 EDN COVIT-TRIAL, 2022 test CRP).

**Notion :** Confusion, ajustement, appariement, score de propension

## QI 32 (QRU)

Une étude cas-témoins sur une base de médecine générale étudie l'association entre l'exposition aux antibiotiques dans l'enfance et la maladie de Crohn. Chaque cas est apparié à 4 témoins sur l'année de naissance, le sexe et le médecin généraliste. Quelle est la proposition exacte ?

**A.** L'appariement permet d'étudier l'association entre le sexe et la maladie de Crohn
> L'appariement rend les cas et les témoins identiques sur le sexe : on ne peut plus étudier son effet.

**B.** L'appariement sur le médecin généraliste peut rapprocher l'exposition des cas et des témoins, car les habitudes de prescription d'antibiotiques varient d'un médecin à l'autre ✅
> Apparier sur un facteur lié à l'exposition (sur-appariement) rend les témoins trop semblables aux cas pour l'exposition et tire l'OR vers 1.

**C.** L'appariement contrôle les biais d'information sur l'exposition
> L'appariement agit sur la confusion par les facteurs appariés ; il n'a pas d'effet sur la qualité de la mesure de l'exposition.

**D.** Les témoins doivent avoir été exposés aux antibiotiques
> Les témoins sont définis par l'absence de maladie, jamais par l'exposition.

**E.** Apparier 4 témoins par cas permet de calculer un risque relatif
> Le cas-témoins ne permet pas d'estimer une incidence ni un risque relatif ; plusieurs témoins par cas augmentent la puissance et la précision de l'OR.

**Commentaire :** Piège d'annale visé : effets de l'appariement (on ne peut plus étudier le facteur apparié, sur-appariement, pas d'effet sur le biais d'information) (2016 tests fluorose, 2020 ECNi pancréas, 2026 EDN IPP).

**Notion :** Confusion, ajustement, appariement, score de propension ; Cas-témoins et cohortes

## QI 33 (QRM)

Une étude cas-témoins étudie l'association entre une activité sportive intense au cours de la vie et la sclérose latérale amyotrophique (SLA). Les cas sont recrutés dans 5 centres experts. Deux choix de témoins sont discutés : des témoins tirés au sort sur les listes électorales de la région des cas, ou des patients hospitalisés en chirurgie orthopédique dans les mêmes hôpitaux. Il est vrai que :

**A.** Les témoins doivent être issus de la même population source que les cas ✅
> Ils doivent représenter l'exposition de la population d'où viennent les cas.

**B.** Des témoins hospitalisés en chirurgie orthopédique risquent d'être plus souvent sportifs que la population générale ✅
> Les traumatismes sportifs conduisent en orthopédie : l'exposition des témoins serait surestimée, ce qui biaiserait l'OR vers 1 (biais de sélection).

**C.** Les témoins doivent être choisis parmi les sujets non exposés à une activité sportive intense
> Les témoins sont définis par l'absence de la maladie, indépendamment de leur exposition.

**D.** L'activité sportive recueillie par questionnaire auprès des cas et des témoins expose à un biais de mémorisation ✅
> Les patients atteints de SLA, qui cherchent une cause à leur maladie, peuvent se souvenir différemment de leurs activités passées.

**E.** Les cas recrutés dans des centres experts peuvent ne pas être représentatifs de tous les cas de SLA ✅
> Les centres experts recrutent des formes particulières (patients plus jeunes, plus mobiles) : c'est une limite de représentativité des cas.

**Commentaire :** Piège d'annale visé : choix des témoins (même population source, témoins hospitaliers à l'exposition différente), biais de mémorisation (2020 ECNi pancréas, 2016 ECNi café, 2021 ECNi pesticides).

**Notion :** Cas-témoins et cohortes ; Biais de sélection, d'information, de classement

## QI 34 (QRM)

Une étude cas-témoins nichée dans une base de données de médecine générale (8 millions de patients) étudie l'association entre la prise d'inhibiteurs sélectifs de la recapture de la sérotonine (ISRS) et l'hémorragie digestive haute. Dans la partie méthodes, on peut lire : "For each case, up to four controls were randomly selected among patients who were alive and free of upper gastrointestinal bleeding at the date of diagnosis of the case (index date), matched on age, sex and calendar time." L'exposition est définie par une prescription d'ISRS dans les 90 jours précédant la date index. Il est vrai que :

**A.** Les témoins sont tirés au sort parmi les sujets à risque à la date du diagnostic du cas ✅
> C'est l'échantillonnage sur la densité d'incidence, propre à l'étude cas-témoins nichée.

**B.** L'exposition étant recueillie à partir des prescriptions enregistrées avant la date index, il n'y a pas de biais de mémorisation ✅
> L'exposition est enregistrée de façon prospective, avant la maladie, de la même façon chez les cas et les témoins.

**C.** Une prescription d'ISRS ne garantit pas que le patient a pris le traitement ✅
> Prescrit (ou délivré) n'est pas pris : erreur de classement de l'exposition, en principe non différentielle.

**D.** La prise d'aspirine ou d'anti-inflammatoires non stéroïdiens achetés sans ordonnance est un facteur de confusion possible non mesuré ✅
> Ces médicaments sont associés au risque d'hémorragie digestive et peuvent être liés à la prise d'ISRS ; achetés sans ordonnance, ils n'apparaissent pas dans la base.

**E.** Ce schéma permet de calculer directement l'incidence des hémorragies digestives chez les patients exposés
> Une étude cas-témoins, même nichée, estime un OR ; elle ne donne pas directement l'incidence.

**Commentaire :** Piège d'annale visé : cas-témoins nichée (témoins à risque au moment du diagnostic, exposition enregistrée avant la maladie), prescription ≠ prise, médicaments sans ordonnance (2020 test benzodiazépines, 2022 test CRP, 2026 EDN IPP).

**Notion :** Cas-témoins et cohortes

## QI 35 (QRU)

Une cohorte suit des femmes après une première grossesse pour étudier l'association entre un diabète gestationnel et la survenue d'un diabète de type 2. Les durées de suivi varient d'une femme à l'autre (de 1 à 15 ans).

| | Femmes | Personnes-années de suivi | Diabète de type 2 | Taux d'incidence pour 1 000 personnes-années |
|---|---|---|---|---|
| Diabète gestationnel | 4 200 | 30 400 | 612 | 20,1 |
| Pas de diabète gestationnel | 41 000 | 330 000 | 726 | 2,2 |

Le rapport des taux d'incidence ajusté sur l'âge et l'indice de masse corporelle est de 8,6 [IC 95 % 7,7 – 9,6]. Quelle est la proposition exacte ?

**A.** Exprimer le suivi en personnes-années permet de tenir compte des durées de suivi différentes des femmes ✅
> Chaque femme contribue au dénominateur pour la durée pendant laquelle elle est suivie et à risque.

**B.** Environ 15 % des femmes ayant eu un diabète gestationnel ont développé un diabète de type 2 au bout d'un an
> Le taux d'incidence est de 20,1 pour 1 000 personnes-années, soit environ 2 % par an ; le chiffre de 15 % (612 sur 4 200) correspond à la proportion observée sur l'ensemble du suivi, de durée variable.

**C.** Cette étude est une étude cas-témoins
> Les femmes sont classées selon leur exposition (diabète gestationnel) et suivies jusqu'à l'événement : c'est une cohorte.

**D.** Le rapport des taux d'incidence est un odds ratio
> C'est un rapport de taux d'incidence (proche d'un risque relatif) ; une cohorte permet d'estimer directement l'incidence.

**E.** L'ajustement sur l'indice de masse corporelle supprime toute confusion
> Il prend en compte ce facteur mesuré ; d'autres facteurs (alimentation, activité physique, antécédents familiaux) peuvent subsister.

**Commentaire :** Piège d'annale visé : cohorte et personnes-années, taux d'incidence, distinction avec le cas-témoins (2019 test antipsychotiques, 2016 test LIFE, 2025 EDN iSGLT2).

**Notion :** Cas-témoins et cohortes ; Lecture des résultats (mesures d'association, IC, p, tableaux, figures)

## QI 36 (QRM)

Une cohorte prospective étudie l'association entre une césarienne en urgence et la dépression du post-partum à 3 mois, chez 3 000 femmes. Une dépression du post-partum survient chez 26 % des femmes ayant eu une césarienne en urgence (260 sur 1 000) et chez 18 % des autres femmes (360 sur 2 000). Les auteurs rapportent un OR de 1,60 [IC 95 % 1,33 – 1,92] ; le risque relatif est de 1,44 [IC 95 % 1,26 – 1,66]. Il est vrai que :

**A.** Le risque relatif est estimable dans cette étude ✅
> Dans une cohorte, on observe directement l'incidence chez les exposées et les non-exposées.

**B.** L'OR surestime ici le risque relatif car l'événement est fréquent ✅
> L'OR ne se rapproche du RR que si l'événement est rare (moins de 10 % environ) ; avec 18 à 26 % d'événements, il s'en écarte.

**C.** L'OR et le risque relatif concluent tous deux à une association statistiquement significative ✅
> Les deux IC excluent 1.

**D.** L'OR signifie que les femmes ayant eu une césarienne en urgence ont 60 % de risque en plus de dépression
> C'est une lecture abusive de l'OR ; l'augmentation relative du risque est de 44 % (RR 1,44).

**E.** L'OR n'est pas utilisable dans une cohorte
> Il est utilisable (régression logistique, ajustement) ; il faut seulement l'interpréter avec prudence quand l'événement est fréquent.

**Commentaire :** Piège d'annale visé : l'OR surestime le RR quand l'événement est fréquent (2018 test chirurgie bariatrique, 2016 ECNi café).

**Notion :** Cas-témoins et cohortes ; Lecture des résultats (mesures d'association, IC, p, tableaux, figures)

## QI 37 (QRU)

Après une campagne de vaccination, un signal de pharmacovigilance suggère une association entre un vaccin et la narcolepsie, maladie rare (incidence d'environ 1 pour 100 000 par an). On souhaite étudier rapidement cette association. Quelle est la proposition exacte ?

**A.** Une étude cas-témoins est adaptée car la maladie est rare ✅
> Partir des cas permet de réunir rapidement un nombre suffisant de malades, ce qu'une cohorte ne permettrait qu'avec un effectif considérable.

**B.** Une étude cas-témoins permettrait de calculer l'incidence de la narcolepsie chez les vaccinés
> Le cas-témoins ne donne pas d'incidence : il estime un OR.

**C.** Une étude cas-témoins est moins exposée aux biais qu'une cohorte
> Elle est au contraire plus exposée aux biais de sélection des témoins et de mémorisation.

**D.** Un essai randomisé serait le schéma le plus adapté pour étudier ce risque
> Pour un effet indésirable rare, un essai randomisé n'est ni faisable (effectif) ni éthique (exposer volontairement à un risque suspecté).

**E.** Les témoins doivent être choisis parmi les personnes non vaccinées
> Les témoins sont définis par l'absence de narcolepsie, quel que soit leur statut vaccinal.

**Commentaire :** Piège d'annale visé : indications du cas-témoins (maladie rare), essai randomisé non adapté à un effet indésirable rare (2016 ECNi café, 2019 test antipsychotiques, 2026 EDN IPP).

**Notion :** Cas-témoins et cohortes

## QI 38 (QRM)

Une cohorte construite à partir du Système national des données de santé (SNDS) étudie le risque de chute grave chez les personnes de 65 ans et plus qui débutent un gabapentinoïde (prégabaline ou gabapentine) pour une douleur neuropathique, comparées à celles qui débutent un antidépresseur tricyclique à faible dose pour la même indication. Seules les personnes sans aucune prescription de ces médicaments dans l'année précédente sont incluses. Il est vrai que :

**A.** Inclure seulement des nouveaux utilisateurs évite de comparer des patients qui ont bien toléré le traitement depuis longtemps ✅
> Les utilisateurs anciens sont des « survivants » du traitement (ceux qui ont chuté ou mal toléré l'ont arrêté) : leur inclusion sous-estimerait le risque.

**B.** Comparer à des patients débutant un autre traitement de la même indication (comparateur actif) limite la confusion par l'indication ✅
> Les deux groupes ont la même maladie justifiant un traitement ; comparer à des non-utilisateurs mélangerait l'effet du médicament et celui de la douleur neuropathique.

**C.** Le choix d'un comparateur actif supprime toute confusion
> Il la limite ; le choix entre les deux médicaments peut encore dépendre de caractéristiques du patient (fragilité, troubles cognitifs) : on ajuste en plus.

**D.** Les chutes sans hospitalisation ni passage aux urgences risquent de ne pas être enregistrées dans le SNDS ✅
> La base ne contient que les soins remboursés et les diagnostics hospitaliers : seules les chutes graves sont repérées (critère sous-estimé).

**E.** Il s'agit d'une étude expérimentale
> Le traitement n'est pas attribué par l'investigateur : l'étude est observationnelle.

**Commentaire :** Piège d'annale visé : nouveaux utilisateurs et comparateur actif, limites des bases médico-administratives (2025 EDN iSGLT2, 2019 test antipsychotiques, 2024 ECNi conseil tabac).

**Notion :** Cas-témoins et cohortes ; Biais de sélection, d'information, de classement

## QI 39 (QRM)

Une étude transversale interroge les parents de 6 334 enfants de 8 à 12 ans sur le temps quotidien passé devant un écran et mesure la réfraction des enfants. La figure 1 présente l'OR brut de myopie selon le temps d'écran, la référence étant moins d'une heure par jour (10,6 % de myopes).

![Figure 1](img/100QI-figures/q39_relation_dose_effet.png)

Il est vrai que :

**A.** L'augmentation de l'OR avec le temps d'écran est une relation dose-effet, argument en faveur de la nature causale de l'association ✅
> C'est un des arguments classiques (gradient biologique), d'autant que le test de tendance est significatif.

**B.** La relation dose-effet démontre que les écrans causent la myopie
> C'est un argument parmi d'autres ; dans une étude observationnelle, une relation dose-effet peut aussi résulter d'un facteur de confusion lui-même gradué.

**C.** Le temps passé à l'extérieur, plus faible chez les enfants qui passent beaucoup de temps devant les écrans, peut être un facteur de confusion ✅
> Le temps passé à l'extérieur protège de la myopie et diminue quand le temps d'écran augmente ; les OR sont bruts.

**D.** Le schéma transversal ne permet pas de s'assurer que l'exposition a précédé la myopie ✅
> Exposition et maladie sont mesurées en même temps ; un enfant myope peut aussi modifier ses activités.

**E.** La myopie étant rare, l'OR est ici une bonne estimation du rapport des prévalences
> La myopie concerne 10 à 20 % des enfants selon la catégorie : l'événement n'est pas rare et l'OR s'écarte du rapport des prévalences.

**Commentaire :** Piège d'annale visé : relation dose-effet et arguments en faveur de la nature causale de l'association, confusion, séquence temporelle dans une étude transversale (2016 ECNi café, 2020 test benzodiazépines, 2021 ECNi pesticides).

**Notion :** Causalité, causalité inverse, temps immortel, dose-effet

## QI 40 (QRM)

Une étude cas-témoins nichée dans une base de médecine générale étudie l'association entre la prescription de laxatifs et le cancer colorectal (3 600 cas, 15 000 témoins). La figure 1 présente l'OR brut selon le délai entre la première prescription de laxatif et la date du diagnostic du cas (date index).

![Figure 1](img/100QI-figures/q40_or_selon_delai.png)

Il est vrai que :

**A.** La forte association pour les prescriptions récentes peut s'expliquer par la prescription de laxatifs pour des troubles du transit, premiers symptômes d'un cancer non encore diagnostiqué ✅
> C'est un biais de causalité inverse : la maladie (encore méconnue) entraîne l'exposition.

**B.** La décroissance de l'OR avec l'ancienneté de la prescription est un argument en faveur d'un biais de causalité inverse ✅
> Un marqueur des premiers symptômes est fortement associé près du diagnostic, et beaucoup moins à distance.

**C.** Ne pas retenir les prescriptions débutées moins de 2 ans avant la date index limiterait ce biais ✅
> C'est le principe d'une fenêtre de latence : on écarte les expositions qui peuvent être une conséquence de la maladie.

**D.** Un ajustement multivarié aurait corrigé ce biais
> L'ajustement prend en compte la confusion, pas la causalité inverse.

**E.** La variation de l'OR selon le délai est une relation dose-effet en faveur de la nature causale de l'association
> Un gradient selon le délai avant le diagnostic n'est pas une relation dose-effet (qui porte sur la quantité ou la durée d'exposition) ; ici, il oriente vers la causalité inverse.

**Commentaire :** Piège d'annale visé : biais de causalité inverse, association plus forte près du diagnostic, fenêtre de latence (2026 EDN IPP, 2020 test benzodiazépines, 2022 test CRP).

**Notion :** Causalité, causalité inverse, temps immortel, dose-effet

## QI 41 (QRM)

Une cohorte sur base médico-administrative inclut les patients à leur sortie d'hospitalisation pour infarctus du myocarde et les suit 24 mois. Les patients ayant participé à un programme de réadaptation cardiaque au cours des 6 mois suivant la sortie sont classés « exposés » dès leur inclusion ; les autres sont classés « non exposés ». La mortalité est plus faible chez les exposés (HR 0,58 [IC 95 % 0,51 – 0,66]). La figure 1 présente le suivi de 4 patients.

![Figure 1](img/100QI-figures/q41_schema_suivi.png)

Il est vrai que :

**A.** Le patient 2, décédé avant d'avoir pu débuter une réadaptation, est classé non exposé ✅
> Il n'a pas eu le temps d'être exposé : les décès précoces s'accumulent dans le groupe non exposé.

**B.** Les 2,5 premiers mois du patient 1 sont comptés comme du temps exposé alors qu'il ne pouvait pas décéder et être classé exposé pendant cette période ✅
> Pour être classé exposé, un patient doit avoir survécu jusqu'au début de la réadaptation : ce temps « immortel » est attribué à tort au groupe exposé.

**C.** Ce biais de temps immortel favorise artificiellement le groupe exposé ✅
> Il surestime le bénéfice apparent de la réadaptation.

**D.** Un ajustement sur l'âge et les comorbidités corrigerait ce biais
> Le temps immortel est un biais de définition de l'exposition ; l'ajustement ne le corrige pas.

**E.** Une analyse qui considère chaque patient non exposé jusqu'au début de la réadaptation, puis exposé, limite ce biais ✅
> C'est une exposition dépendante du temps : la période avant la réadaptation est comptée comme non exposée.

**Commentaire :** Piège d'annale visé : biais de temps immortel (définition de l'exposition après l'inclusion, exposition dépendante du temps, non corrigé par l'ajustement) (2023 EDN COMIC, 2022 ECNi consultation pluridisciplinaire, 2023 ECNi adrénaline).

**Notion :** Causalité, causalité inverse, temps immortel, dose-effet

## QI 42 (QRM)

Une cohorte de 10 millions de jeunes militaires, avec des sérums congelés prélevés tous les 2 ans, étudie l'association entre l'infection par le virus d'Epstein-Barr (EBV) et la sclérose en plaques. Parmi 801 cas de sclérose en plaques, tous sauf un étaient infectés par l'EBV au moment du diagnostic. Chez les sujets séronégatifs à l'inclusion, la séroconversion EBV précède l'apparition de la maladie, avec un HR de 32 [IC 95 % 4,3 – 245]. Aucune association n'est trouvée avec un autre virus de la même famille, le cytomégalovirus. Il est vrai que :

**A.** La séroconversion avant la maladie respecte la séquence temporelle ✅
> L'exposition est mesurée sur des sérums prélevés avant le diagnostic.

**B.** La force de l'association est un argument en faveur de la nature causale de l'association ✅
> Un HR de 32 est difficile à expliquer par une confusion non mesurée.

**C.** L'absence d'association avec le cytomégalovirus rend peu probable qu'un biais lié au recueil des sérums explique l'association avec l'EBV ✅
> Un biais du recueil ou une susceptibilité générale aux infections toucherait les deux virus de la même façon.

**D.** L'étude étant observationnelle, elle ne permet pas à elle seule d'affirmer la causalité ✅
> Les arguments s'additionnent, mais seul un faisceau d'études (et, idéalement, une preuve expérimentale) permet de conclure.

**E.** L'intervalle de confiance très large traduit un biais de l'étude
> Il traduit l'imprécision liée au très petit nombre de sujets non infectés qui développent la maladie (fluctuations d'échantillonnage).

**Commentaire :** Piège d'annale visé : arguments en faveur de la nature causale de l'association (séquence temporelle, force), un schéma observationnel ne permet pas d'affirmer la causalité, IC large et effectif (2016 ECNi café, 2018 test bariatrique, 2021 ECNi pesticides).

**Notion :** Causalité, causalité inverse, temps immortel, dose-effet

## QI 43 (QRU)

Une cohorte de 40 000 adultes suivis 15 ans étudie l'association entre l'activité physique déclarée à l'inclusion et la maladie de Parkinson. Les sujets les plus actifs ont un risque plus faible (HR ajusté 0,60 [IC 95 % 0,48 – 0,75]). Quand on exclut les diagnostics posés pendant les 5 premières années de suivi, le HR devient 0,95 [IC 95 % 0,74 – 1,22]. Quelle est la proposition exacte ?

**A.** L'activité physique protège de la maladie de Parkinson
> L'association disparaît quand on écarte les premières années : elle est probablement due aux symptômes débutants de la maladie.

**B.** Ces résultats évoquent un biais de causalité inverse : la phase présymptomatique de la maladie réduit l'activité physique ✅
> Des années avant le diagnostic, la maladie de Parkinson donne fatigue, raideur, troubles de l'humeur, qui diminuent l'activité.

**C.** L'exclusion des 5 premières années crée un biais de temps immortel
> Exclure les premières années de suivi pour tous les sujets ne classe pas l'exposition après l'inclusion : ce n'est pas un temps immortel, c'est une fenêtre de latence.

**D.** Le résultat de la seconde analyse s'explique par une perte de puissance
> Le HR lui-même change (0,60 → 0,95) : ce n'est pas seulement l'IC qui s'élargit.

**E.** La relation entre activité physique et maladie de Parkinson est confondue par l'âge
> L'âge est pris en compte dans le HR ajusté ; la modification observée tient à la causalité inverse.

**Commentaire :** Piège d'annale visé : causalité inverse dans une cohorte, fenêtre de latence (2020 test benzodiazépines, 2026 EDN IPP, 2022 test CRP).

**Notion :** Causalité, causalité inverse, temps immortel, dose-effet

## QI 44 (QRM)

Une étude cas-témoins étudie l'association entre la prise de médicaments au premier trimestre de la grossesse et les malformations cardiaques congénitales. Les cas sont des mères d'enfants porteurs d'une malformation cardiaque, les témoins des mères d'enfants sans malformation. L'exposition est recueillie par un questionnaire rempli par la mère 6 à 18 mois après la naissance. Il est vrai que :

**A.** Ce recueil expose à un biais de mémorisation ✅
> Le recueil est rétrospectif, déclaratif et éloigné de l'exposition.

**B.** Ce biais est probablement différentiel, les mères d'enfants malformés recherchant davantage une cause ✅
> Les cas se souviennent mieux (ou surdéclarent) leurs prises médicamenteuses.

**C.** Un biais de mémorisation plus important chez les cas tend à surestimer l'OR ✅
> L'exposition est mieux retrouvée chez les cas que chez les témoins : l'association est artificiellement renforcée.

**D.** Choisir comme témoins des mères d'enfants porteurs d'une autre malformation, non cardiaque, limiterait ce biais ✅
> Ces mères ont la même motivation à se souvenir : la qualité du recueil devient comparable.

**E.** L'appariement des témoins aux cas sur l'âge de la mère corrigerait ce biais
> L'appariement agit sur la confusion par l'âge ; il ne corrige pas un biais d'information.

**Commentaire :** Piège d'annale visé : biais de mémorisation différentiel et sens du biais, choix des témoins, l'appariement ne contrôle pas le biais d'information (2016 ECNi café, 2016 tests fluorose, 2020 ECNi pancréas).

**Notion :** Biais de sélection, d'information, de classement

## QI 45 (QRU)

Une cohorte étudie l'association entre l'exposition au bruit des avions et l'hypertension artérielle chez 20 000 riverains d'aéroports. L'exposition est estimée à partir d'une carte du bruit à l'adresse du domicile, de la même façon pour tous les participants, sans tenir compte du temps passé au domicile ni de l'isolation des logements. L'hypertension est mesurée de façon standardisée. Quelle est la proposition exacte ?

**A.** L'erreur de mesure de l'exposition tend à surestimer l'association
> Une erreur qui touche de la même façon les futurs hypertendus et les autres est non différentielle : elle atténue l'association.

**B.** L'erreur de mesure de l'exposition tend à rapprocher le risque relatif de 1 ✅
> C'est l'effet habituel d'une erreur de classement non différentielle : l'association réelle est probablement plus forte que celle observée.

**C.** Cette erreur de mesure n'a pas d'effet sur l'association, car elle concerne tous les participants
> Une erreur non différentielle n'est pas sans effet : elle atténue l'association.

**D.** Il s'agit d'un biais de sélection
> C'est un biais d'information (de classement) portant sur l'exposition.

**E.** L'erreur de mesure de l'exposition dépend de la survenue de l'hypertension
> L'exposition est estimée à partir de l'adresse, avant et indépendamment de la mesure de la tension.

**Commentaire :** Piège d'annale visé : erreur de classement non différentielle de l'exposition (exposition géolocalisée), sens du biais vers 1 (2021 ECNi pesticides, 2024 ECNi conseil tabac).

**Notion :** Biais de sélection, d'information, de classement

## QI 46 (QRM)

Une étude cas-témoins étudie l'association entre l'utilisation du téléphone portable et les tumeurs cérébrales. La participation est de 85 % chez les cas et de 53 % chez les témoins tirés au sort dans la population. Un court questionnaire a pu être obtenu chez une partie des témoins qui ont refusé de participer :

| Témoins | Utilisateurs réguliers du téléphone portable |
|---|---|
| Participants | 70 % |
| Non-participants (questionnaire court) | 58 % |

L'OR observé est de 0,92 [IC 95 % 0,80 – 1,06]. Il est vrai que :

**A.** La participation différente entre cas et témoins expose à un biais de sélection ✅
> Les témoins participants ne représentent pas l'exposition de toute la population source.

**B.** Les témoins participants étant plus souvent utilisateurs que l'ensemble des témoins, l'OR est probablement sous-estimé ✅
> Une exposition surestimée chez les témoins tire l'OR vers le bas.

**C.** Doubler le nombre de témoins par cas corrigerait ce biais
> Plus de témoins améliore la précision, mais si la participation reste sélective, le biais persiste.

**D.** Un ajustement sur l'âge et le sexe corrigerait ce biais
> L'ajustement prend en compte la confusion par des facteurs mesurés, pas un biais de sélection lié à la participation.

**E.** Ce résultat démontre que le téléphone portable ne favorise pas les tumeurs cérébrales
> L'IC est compatible avec un léger effet, et le biais de sélection rend l'estimation peu fiable.

**Commentaire :** Piège d'annale visé : biais de sélection lié à la participation des témoins, sens du biais (2016 ECNi café, participation 88 % / 76 % ; 2020 ECNi pancréas).

**Notion :** Biais de sélection, d'information, de classement

## QI 47 (QRM)

Une cohorte d'hommes de 50 à 75 ans, issue d'une base médico-administrative, observe une incidence de cancer de la prostate plus élevée chez les hommes traités par testostérone que chez les non-traités. Les hommes traités par testostérone ont un dosage de l'antigène spécifique de la prostate (PSA) deux fois plus souvent, conformément aux recommandations de surveillance. Il est vrai que :

**A.** Les hommes traités ont plus de chances qu'un cancer existant soit détecté ✅
> Une surveillance plus intense fait découvrir des cancers qui seraient restés méconnus chez les non-traités.

**B.** Il s'agit d'un biais de détection, qui tend à surestimer l'association ✅
> C'est un biais de classement différentiel du critère de jugement : la maladie est mieux recherchée chez les exposés.

**C.** Comparer les cancers de stade avancé, moins sensibles à l'intensité du dépistage, limiterait ce biais ✅
> Les cancers avancés se révèlent cliniquement, quel que soit le rythme des dosages.

**D.** Il s'agit d'un biais de mémorisation
> L'exposition et le critère sont enregistrés dans la base : pas de recueil déclaratif.

**E.** Ce biais disparaît si l'on ajuste sur l'âge
> L'ajustement ne corrige pas un biais de détection ; il faut agir sur la définition du critère ou ajuster sur la fréquence des dosages de PSA.

**Commentaire :** Piège d'annale visé : biais d'information sur le critère, recherche différentielle de la maladie (2022 test CRP, 2025 EDN iSGLT2, 2019 test antipsychotiques).

**Notion :** Biais de sélection, d'information, de classement

## QI 48 (QRM)

Une cohorte en population étudie le développement neurologique à 5 ans des enfants nés grands prématurés dans 3 régions françaises. La figure 1 présente le diagramme de flux.

![Figure 1](img/100QI-figures/q48_flux_cohorte.png)

Il est vrai que :

**A.** La population source est constituée de l'ensemble des enfants nés avant 32 semaines d'aménorrhée dans les maternités des 3 régions pendant la période d'étude ✅
> C'est la population d'où sont tirés les sujets.

**B.** Les résultats ne s'appliquent qu'aux enfants sortis vivants de néonatologie ✅
> Les 298 enfants décédés en période néonatale n'ont pas pu être évalués : les conclusions portent sur les survivants.

**C.** Les 417 enfants sans évaluation à 5 ans peuvent biaiser l'estimation de la fréquence des troubles du développement ✅
> Les perdus de vue ont souvent un milieu social plus défavorisé et plus de troubles : leur absence peut sous-estimer la fréquence des troubles (biais d'attrition).

**D.** Une étude en population favorise la généralisation des résultats à l'ensemble des grands prématurés de ces régions ✅
> Le recrutement exhaustif dans toutes les maternités évite la sélection de centres particuliers.

**E.** Le refus des parents n'a pas de conséquence sur la validité de l'étude puisqu'il intervient avant l'inclusion
> Si les parents qui refusent diffèrent de ceux qui acceptent (milieu social, gravité de l'enfant), l'échantillon n'est plus représentatif : biais de sélection.

**Commentaire :** Piège d'annale visé : population source, échantillon, population cible ; perdus de vue et sélection (2016 ECNi café, 2023 test sevrage de dialyse, 2024 ECNi conseil tabac).

**Notion :** Population, sélection, éligibilité ; Biais de sélection, d'information, de classement

## QI 49 (QRU)

Un essai randomisé compare un anticoagulant oral direct à un antivitamine K chez des patients de plus de 80 ans ayant une fibrillation atriale. Sont exclus les patients ayant une clairance de la créatinine inférieure à 30 ml/min, une hémorragie majeure dans les 6 mois, ou un traitement interagissant avec l'anticoagulant. Quelle est la proposition exacte ?

**A.** Ces critères de non-inclusion ont pour but principal d'éviter un biais de sélection
> Ils visent d'abord la sécurité des patients (risque hémorragique, accumulation du médicament, interaction).

**B.** Ces critères de non-inclusion protègent les patients mais limitent l'extrapolation des résultats aux patients âgés les plus fragiles ✅
> Les patients exclus sont fréquents en pratique chez les plus de 80 ans ; les résultats ne s'appliquent pas à eux.

**C.** Ces critères garantissent la comparabilité des deux groupes
> La comparabilité est assurée par la randomisation, pas par les critères d'éligibilité.

**D.** Les critères d'éligibilité sont vérifiés après la randomisation
> Ils sont vérifiés avant l'inclusion et la randomisation ; un patient non éligible randomisé par erreur reste analysé en intention de traiter.

**E.** Ces exclusions améliorent la validité externe de l'essai
> Elles réduisent la validité externe (représentativité) ; elles n'améliorent pas la validité interne non plus.

**Commentaire :** Piège d'annale visé : critères de non-inclusion justifiés par la sécurité, effet sur l'extrapolabilité (2021 test rivaroxaban, 2023 EDN APPAC, 2025 EDN albumine).

**Notion :** Population, sélection, éligibilité

## QI 50 (QRM)

Un essai randomisé en double aveugle compare l'aspirine à faible dose à un placebo pour prévenir la prééclampsie. Seules les femmes enceintes à haut risque de prééclampsie (dépistage combiné au premier trimestre) sont incluses : la fréquence attendue de la prééclampsie sous placebo est de 8 %, contre environ 2 % dans la population générale des femmes enceintes. Il est vrai que :

**A.** Inclure des femmes à haut risque augmente la fréquence du critère de jugement et donc la puissance de l'essai ✅
> Plus d'événements attendus : il faut moins de sujets pour mettre en évidence un même effet relatif.

**B.** Restreindre l'inclusion aux femmes à haut risque cible la population à qui le traitement est destiné ✅
> C'est la population chez qui le bénéfice absolu attendu est le plus grand.

**C.** Les résultats ne peuvent pas être extrapolés directement aux femmes à faible risque ✅
> Le bénéfice absolu et la balance bénéfice-risque peuvent être très différents chez elles.

**D.** La restriction à une population à haut risque a pour but d'éviter un biais de sélection
> Elle ne vise pas à éviter un biais : elle augmente la puissance et cible la population d'intérêt.

**E.** La restriction à une population à haut risque garantit la comparabilité des groupes
> C'est le rôle de la randomisation.

**Commentaire :** Piège d'annale visé : restriction de la population (homogénéité, puissance, population cible, extrapolation) ; « la restriction évite un biais de sélection / facilite la comparabilité » faux (2018 test chirurgie bariatrique, 2016 test LIFE, 2023 test ASPIRE).

**Notion :** Population, sélection, éligibilité
