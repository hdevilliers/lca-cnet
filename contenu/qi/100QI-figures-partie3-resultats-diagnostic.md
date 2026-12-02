# 100 QI figures et tableaux – partie 3 – lecture des résultats et diagnostic

**Pack :** Série 2 – 100 QI avec figures et tableaux

> Format : ✅ = bonne réponse. Figures et tableaux intégrés à l'énoncé. Chiffres vérifiés par script (figs.py, verif_tableaux.py).

## QI 51 (QRM)

Un essai randomisé compare une chimiothérapie périopératoire associée à la chirurgie à la chirurgie seule chez 503 patients ayant un adénocarcinome gastrique opérable. Le critère de jugement principal est la survie globale. La figure 1 présente les courbes de Kaplan-Meier.

![Figure 1](img/100QI-figures/q51_km_survie_globale.png)

Il est vrai que :

**A.** La médiane de survie globale est d'environ 45 mois avec la chimiothérapie périopératoire et d'environ 28 mois avec la chirurgie seule ✅
> Elle se lit au temps où chaque courbe croise 50 % (valeurs calculées : 45,1 et 27,9 mois).

**B.** La survie à 5 ans est d'environ 38 % avec la chimiothérapie périopératoire et 25 % avec la chirurgie seule ✅
> Lecture des courbes à 60 mois.

**C.** Le HR de 0,66 signifie que 34 % des patients traités par chimiothérapie périopératoire ont été guéris
> Le HR compare le risque instantané de décès entre les groupes : la chimiothérapie réduit ce risque de 34 % (1 − 0,66). Ce n'est ni une proportion de patients guéris ni une différence absolue.

**D.** La courbe de survie diminue au cours du temps du fait des perdus de vue
> La courbe de Kaplan-Meier ne descend qu'aux décès ; les perdus de vue et les patients dont le suivi s'arrête sont censurés et réduisent seulement l'effectif à risque.

**E.** L'estimation de la survie est moins précise en fin de courbe car le nombre de patients encore à risque est faible ✅
> À 72 mois, il ne reste que 25 et 11 patients à risque : chaque décès fait chuter la courbe et l'IC s'élargit.

**Commentaire :** Piège d'annale visé : lecture d'une courbe de Kaplan-Meier (médiane, survie à un temps donné, HR, effectifs à risque, « la courbe décroît à cause des perdus de vue » faux) (2018 test REDEEM, 2019 ECNi curage axillaire, 2021 ECNi SATURN).

**Notion :** Lecture des résultats (mesures d'association, IC, p, tableaux, figures)

## QI 52 (QRM)

Un essai randomisé compare l'œsophagectomie à une radiochimiothérapie exclusive chez 600 patients ayant un carcinome épidermoïde de l'œsophage localement avancé, répondeurs à une radiochimiothérapie initiale. Le critère de jugement principal est la survie globale. La figure 1 présente les courbes de Kaplan-Meier.

![Figure 1](img/100QI-figures/q52_km_courbes_croisees.png)

Il est vrai que :

**A.** La mortalité est plus élevée dans le groupe œsophagectomie au cours des premiers mois ✅
> À 3 mois, la survie est d'environ 90 % après chirurgie contre 98 % sous radiochimiothérapie : c'est la mortalité postopératoire.

**B.** Les courbes se croisent, ce qui montre que le rapport des risques instantanés n'est pas constant au cours du temps ✅
> Le risque est d'abord plus élevé après chirurgie, puis plus faible : les risques ne sont pas proportionnels.

**C.** Le HR global de 0,81 résume mal l'effet de la chirurgie, qui varie selon la période de suivi ✅
> Le HR global moyenne un effet défavorable précoce et un effet favorable tardif.

**D.** L'essai montre qu'il n'existe de différence de survie à aucun moment du suivi
> Un test global non significatif ne dit pas que les courbes sont superposées ; ici, elles diffèrent nettement au début et à la fin.

**E.** Le choix entre les deux stratégies peut dépendre de l'importance que le patient accorde au risque opératoire précoce par rapport au bénéfice à long terme ✅
> La décision partagée intègre la forme des courbes, pas seulement le HR global.

**Commentaire :** Piège d'annale visé : courbes de survie qui se croisent, risques non proportionnels, interaction avec le temps (2019 ECNi curage axillaire, 2026 EDN BEST-CLI).

**Notion :** Lecture des résultats (mesures d'association, IC, p, tableaux, figures)

## QI 53 (QRM)

Un essai randomisé en double aveugle compare un vaccin contre le virus respiratoire syncytial (VRS) à un placebo chez 24 780 adultes de 60 ans et plus. Les inclusions sont étalées sur 18 mois et l'essai s'arrête à une date commune. Le critère de jugement principal est l'infection respiratoire basse à VRS confirmée par PCR. La figure 1 présente l'incidence cumulée (1 − Kaplan-Meier). À 24 mois, l'incidence cumulée est de 1,0 % sous vaccin et de 3,5 % sous placebo : la réduction absolue du risque est de 2,5 points, soit un nombre de sujets à vacciner de 40 pour éviter une infection en 2 ans.

![Figure 1](img/100QI-figures/q53_incidence_cumulee_vrs.png)

Il est vrai que :

**A.** Le HR de 0,31 correspond à une réduction relative du risque instantané d'infection d'environ 69 % ✅
> 1 − 0,31 = 0,69 ; c'est ce qu'on appelle l'efficacité vaccinale.

**B.** Le vaccin réduit de 69 points de pourcentage le risque absolu d'infection
> La réduction absolue à 24 mois est de 2,5 points (3,5 % − 1,0 %) ; 69 % est une réduction relative.

**C.** Il faut vacciner environ 40 personnes pendant 2 ans pour éviter une infection à VRS ✅
> Nombre de sujets à traiter = 1 / réduction absolue du risque = 1 / 0,025.

**D.** La diminution des effectifs à risque au cours du temps est due principalement aux infections à VRS
> Il y a quelques centaines d'infections pour près de 25 000 participants : les effectifs diminuent surtout par censure (participants inclus récemment, dont le suivi n'atteint pas encore la durée considérée).

**E.** L'échelle de l'axe vertical, limitée à 4 %, peut donner une impression visuelle exagérée de l'effet ✅
> Une échelle courte agrandit les écarts : il faut toujours lire les valeurs et la réduction absolue.

**Commentaire :** Piège d'annale visé : courbes d'incidence cumulée, réduction relative et absolue, nombre de sujets à traiter, effectifs à risque et censures (2017 complémentaires Göteborg, 2021 test rivaroxaban, 2016 test LIFE).

**Notion :** Lecture des résultats (mesures d'association, IC, p, tableaux, figures)

## QI 54 (QRM)

Une étude prospective inclut 280 enfants hospitalisés pour une pneumonie aiguë communautaire, dont l'étiologie est établie par un bilan microbiologique complet réalisé chez tous (pneumonie bactérienne : n = 96 ; virale : n = 184). La figure 1 présente la distribution de la procalcitonine à l'admission, sur une échelle logarithmique. Au seuil de 0,5 ng/ml, la sensibilité est de 98 % et la spécificité de 73 % pour le diagnostic de pneumonie bactérienne.

![Figure 1](img/100QI-figures/q54_boxplot_procalcitonine.png)

Il est vrai que :

**A.** La médiane de la procalcitonine est d'environ 2 ng/ml dans les pneumonies bactériennes et d'environ 0,25 ng/ml dans les pneumonies virales ✅
> Lecture du trait épais de chaque boîte (valeurs calculées : 2,1 et 0,26 ng/ml).

**B.** Le chevauchement des distributions montre qu'aucun seuil ne permet de séparer parfaitement les deux étiologies ✅
> Certains enfants ayant une pneumonie virale ont une procalcitonine plus élevée que certains enfants ayant une pneumonie bactérienne.

**C.** Au seuil de 0,5 ng/ml, un peu plus d'un quart des enfants ayant une pneumonie virale ont un résultat positif ✅
> Le taux de faux positifs est 1 − spécificité = 27 %.

**D.** Une procalcitonine inférieure à 0,5 ng/ml rend une pneumonie bactérienne peu probable dans cette population ✅
> Avec une sensibilité de 98 %, très peu de pneumonies bactériennes sont sous le seuil : le test est adapté pour exclure (valeur prédictive négative élevée dans cette population).

**E.** La moyenne et l'écart-type seraient les paramètres les plus adaptés pour décrire ces distributions
> Les distributions sont très asymétriques (valeurs extrêmes, échelle logarithmique) : on les décrit par la médiane et l'intervalle interquartile.

**Commentaire :** Piège d'annale visé : lecture d'une boîte à moustaches, chevauchement des distributions et performance d'un marqueur, seuil d'exclusion et sensibilité (2018 ECNi endocan, 2024 EDN deep learning, 2023 test sevrage de dialyse).

**Notion :** Lecture des résultats (mesures d'association, IC, p, tableaux, figures) ; Études diagnostiques et pronostiques

## QI 55 (QRM)

Un essai randomisé compare un programme de réhabilitation améliorée après chirurgie à la prise en charge habituelle chez 318 patients opérés d'une colectomie. La figure 1 présente la distribution de la durée de séjour. La durée moyenne est de 6,3 jours dans le groupe réhabilitation améliorée et de 8,9 jours dans le groupe prise en charge habituelle.

![Figure 1](img/100QI-figures/q55_boxplot_duree_sejour.png)

Il est vrai que :

**A.** La distribution de la durée de séjour est asymétrique dans les deux groupes ✅
> Quelques séjours très longs (complications) tirent la moyenne au-dessus de la médiane.

**B.** La durée de séjour peut être décrite par « 5 jours (3 ; 7), médiane (1er ; 3e quartile) » dans le groupe réhabilitation améliorée ✅
> Lecture de la boîte : 1er quartile 3 jours, médiane 5 jours, 3e quartile 7 jours.

**C.** Dans le groupe réhabilitation améliorée, 75 % des patients sont sortis avant le 5e jour
> La médiane est de 5 jours : la moitié des patients sont sortis au plus tard au 5e jour ; 75 % le sont au plus tard au 7e jour (3e quartile).

**D.** Les valeurs extrêmes doivent être retirées de l'analyse car ce sont des erreurs de mesure
> Ce sont des patients réels (complications, réhospitalisations) ; les exclure fausserait le résultat et contredirait l'intention de traiter.

**E.** La médiane est moins influencée que la moyenne par les séjours très longs ✅
> C'est pourquoi on préfère la médiane pour une variable asymétrique.

**Commentaire :** Piège d'annale visé : variable asymétrique décrite par la médiane et l'intervalle interquartile, savoir lire « médiane (25e ; 75e percentile) » (2022 ECNi ventilation au masque, 2024 ECNi conseil tabac).

**Notion :** Lecture des résultats (mesures d'association, IC, p, tableaux, figures)

## QI 56 (QRM)

Un essai randomisé compare un nouveau traitement au traitement standard chez 8 000 patients hospitalisés pour une pneumonie communautaire grave. Résultats sur le décès à 30 jours :

| | Nouveau traitement (n = 4 000) | Traitement standard (n = 4 000) |
|---|---|---|
| Décès à 30 jours | 320 (8,0 %) | 400 (10,0 %) |
| Risque relatif [IC 95 %] | 0,80 [0,70 – 0,92] | |
| Différence de risque [IC 95 %] | −2,0 points [−3,3 ; −0,7] | |
| Nombre de sujets à traiter | 50 | |

Il est vrai que :

**A.** Le nouveau traitement réduit le risque relatif de décès de 20 % ✅
> Réduction relative = 1 − RR = 1 − 0,80.

**B.** Le nouveau traitement réduit le risque absolu de décès de 20 points
> La réduction absolue est de 2 points (10 % − 8 %) ; 20 % est une réduction relative.

**C.** Il faut traiter 50 patients par le nouveau traitement pour éviter un décès à 30 jours ✅
> Nombre de sujets à traiter = 1 / 0,02.

**D.** Le risque relatif et la différence de risque concluent tous deux à un effet significatif ✅
> L'IC du RR exclut 1 et l'IC de la différence exclut 0 : ratio et différence concluent toujours dans le même sens.

**E.** Le RR de 0,80 signifie que 80 % des patients du groupe nouveau traitement ont survécu
> Le RR est le rapport des risques de décès entre les groupes (8 % / 10 %) ; 92 % des patients du groupe nouveau traitement ont survécu.

**Commentaire :** Piège d'annale visé : risque relatif, réduction relative et absolue, nombre de sujets à traiter ; ratio et différence concluent de même (2016 test LIFE, 2021 test rivaroxaban, 2025 EDN albumine).

**Notion :** Lecture des résultats (mesures d'association, IC, p, tableaux, figures)

## QI 57 (QRM)

Dans un essai randomisé, les auteurs présentent les critères de jugement secondaires dans le tableau suivant :

| Critère secondaire | RR [IC 95 %] | p |
|---|---|---|
| Décès toutes causes | 0,91 [0,78 – 1,06] | 0,22 |
| Infarctus du myocarde | 0,74 [0,60 – 0,91] | 0,004 |
| Accident vasculaire cérébral | 0,82 [0,65 – 1,04] | 0,01 |
| Hospitalisation pour insuffisance cardiaque | 1,02 [0,85 – 1,22] | 0,83 |
| Revascularisation coronaire | 0,69 [0,57 – 0,84] | < 0,001 |

Il est vrai que :

**A.** La ligne « Accident vasculaire cérébral » comporte une incohérence entre l'intervalle de confiance et la valeur de p ✅
> L'IC contient 1, ce qui correspond à p > 0,05 ; une valeur de p de 0,01 est incompatible : erreur des auteurs à repérer.

**B.** Le RR de l'infarctus du myocarde est significatif car il est compris entre les bornes de son intervalle de confiance
> Un RR est toujours compris dans son IC ; il est significatif parce que l'IC exclut 1.

**C.** Un IC à 95 % d'un risque relatif qui contient 1 correspond à une valeur de p supérieure à 0,05 ✅
> C'est l'équivalence entre IC et test au seuil de 5 %.

**D.** La multiplication des critères secondaires augmente le risque qu'un résultat soit significatif par hasard ✅
> Cinq critères secondaires testés : le risque alpha global dépasse 5 %.

**E.** L'hospitalisation pour insuffisance cardiaque n'est pas modifiée par le traitement
> Un résultat non significatif n'est pas une preuve d'absence d'effet.

**Commentaire :** Piège d'annale visé : cohérence IC et p, « significatif car compris entre les bornes » faux, erreurs des auteurs à repérer, multiplicité (2024 EDN COVIT-TRIAL, 2023 test ASPIRE, 2018 test bariatrique).

**Notion :** Lecture des résultats (mesures d'association, IC, p, tableaux, figures) ; Multiplicité, sous-groupes, interaction

## QI 58 (QRU)

Un essai randomisé de 220 patients rapporte, pour la survie sans récidive, un HR de 0,70 [IC 95 % 0,45 – 1,09]. Quelle est la proposition exacte ?

**A.** L'intervalle de confiance est asymétrique autour de 0,70 car il est calculé sur l'échelle logarithmique ✅
> Les ratios (HR, RR, OR) ont un IC symétrique sur l'échelle logarithmique, donc asymétrique sur l'échelle naturelle (0,25 en dessous, 0,39 au-dessus).

**B.** L'asymétrie de l'intervalle de confiance traduit une erreur de calcul
> Elle est attendue pour un ratio.

**C.** Le résultat démontre une réduction de 30 % du risque de récidive
> L'IC contient 1 : la réduction n'est pas démontrée.

**D.** Un intervalle de confiance large traduit un biais de l'étude
> Il traduit l'imprécision de l'estimation, liée au petit effectif et au faible nombre d'événements.

**E.** Avec deux fois plus de patients, le HR aurait forcément été significatif
> Un effectif plus grand réduit la largeur de l'IC, mais le HR estimé pourrait se rapprocher de 1.

**Commentaire :** Piège d'annale visé : IC asymétrique sur l'échelle des ratios, IC large et petit effectif (2024 EDN COVIT-TRIAL, 2018 test REDEEM).

**Notion :** Lecture des résultats (mesures d'association, IC, p, tableaux, figures)

## QI 59 (QRM)

Un essai randomisé de 20 000 patients hypertendus compare un nouvel antihypertenseur à un traitement de référence. Le critère de jugement principal est la pression artérielle systolique à 6 mois. La différence observée est de −1,5 mmHg [IC 95 % −2,1 ; −0,9], p < 0,001. Les auteurs avaient fixé a priori la différence cliniquement pertinente à 5 mmHg. Il est vrai que :

**A.** La différence est statistiquement significative ✅
> L'IC exclut 0.

**B.** La différence n'est pas cliniquement pertinente au regard du seuil fixé a priori ✅
> Tout l'IC est très en deçà de 5 mmHg.

**C.** Une valeur de p très petite traduit un effet de grande ampleur
> La valeur de p dépend aussi de l'effectif : avec 20 000 patients, un effet minime devient très significatif.

**D.** Ce résultat illustre qu'un très grand effectif peut rendre significative une différence minime ✅
> La puissance très élevée détecte des différences sans intérêt clinique.

**E.** L'essai démontre la supériorité clinique du nouveau traitement
> La supériorité est statistique, pas clinique ; d'autres critères (tolérance, coût) devront peser dans la décision.

**Commentaire :** Piège d'annale visé : différence statistiquement significative et pertinence clinique (2023 ECNi FAIT, 2017 complémentaires calcanéum, 2024 ECNi marche active).

**Notion :** Lecture des résultats (mesures d'association, IC, p, tableaux, figures)

## QI 60 (QRU)

Le tableau 1 d'une étude sur 180 patientes hospitalisées pour une anorexie mentale présente :

| Caractéristique | n = 180 |
|---|---|
| Âge, moyenne (écart-type), ans | 19,4 (3,1) |
| Indice de masse corporelle, moyenne (écart-type), kg/m² | 15,2 (1,4) |
| Durée d'évolution de la maladie, médiane (1er ; 3e quartile), années | 3 (1 ; 7) |
| Nombre d'hospitalisations antérieures, médiane (1er ; 3e quartile) | 1 (0 ; 2) |

Quelle est la proposition exacte ?

**A.** Un quart des patientes ont une durée d'évolution de la maladie supérieure à 7 ans ✅
> 7 ans est le 3e quartile : 75 % des patientes ont une durée inférieure ou égale, 25 % une durée supérieure.

**B.** La durée moyenne d'évolution de la maladie est de 3 ans
> 3 ans est la médiane ; la moyenne est probablement plus élevée, la distribution étant asymétrique (quelques évolutions très longues).

**C.** La moitié des patientes ont déjà été hospitalisées au moins 2 fois
> La médiane est de 1 : la moitié des patientes ont eu 0 ou 1 hospitalisation antérieure.

**D.** L'écart-type de 1,4 kg/m² indique que l'indice de masse corporelle est mesuré avec imprécision
> L'écart-type décrit la dispersion des valeurs entre les patientes, pas la précision de la mesure.

**E.** Les auteurs auraient dû décrire toutes les variables par une moyenne et un écart-type
> Les variables asymétriques (durées, nombres d'événements) se décrivent mieux par la médiane et les quartiles.

**Commentaire :** Piège d'annale visé : savoir lire « médiane (25e ; 75e percentile) », choix entre moyenne et médiane (2022 ECNi ventilation au masque, 2023 test sevrage de dialyse).

**Notion :** Lecture des résultats (mesures d'association, IC, p, tableaux, figures)

## QI 61 (QRM)

Une étude compare, chez 120 enfants consultant aux urgences, la température mesurée par un thermomètre tympanique à la température rectale (méthode de référence). La figure 1 présente les mesures ; la droite pointillée correspond à l'égalité des deux mesures. La température tympanique est en moyenne inférieure de 0,5 °C à la température rectale. Parmi les 68 enfants ayant une température rectale ≥ 38 °C, 24 ont une température tympanique < 38 °C.

![Figure 1](img/100QI-figures/q61_nuage_temperature.png)

Il est vrai que :

**A.** La corrélation entre les deux mesures est forte ✅
> r = 0,93 : quand la température rectale augmente, la température tympanique augmente aussi.

**B.** Une corrélation élevée montre que les deux thermomètres donnent des valeurs concordantes
> Une corrélation forte n'est pas une concordance : les points sont alignés, mais en dessous de la droite d'égalité.

**C.** La plupart des points sont situés sous la droite d'égalité, ce qui traduit une sous-estimation systématique par le thermomètre tympanique ✅
> La température tympanique est en moyenne inférieure de 0,5 °C.

**D.** Avec le seuil habituel de 38 °C, le thermomètre tympanique méconnaît la fièvre de 24 des 68 enfants fébriles ✅
> Ce sont des faux négatifs ; c'est la conséquence clinique du défaut de concordance.

**E.** La valeur de p < 0,001 montre que les deux thermomètres sont interchangeables
> La valeur de p teste l'absence de corrélation, pas l'accord entre les mesures.

**Commentaire :** Piège d'annale visé : « une corrélation significative objective une concordance élevée » faux (2019 ECNi épaule, 2021 test coroscanner).

**Notion :** Lecture des résultats (mesures d'association, IC, p, tableaux, figures) ; Études diagnostiques et pronostiques

## QI 62 (QRM)

Un essai randomisé compare un programme d'éducation thérapeutique au suivi habituel chez 478 patients ayant un diabète de type 2 déséquilibré. Le critère de jugement principal, fixé a priori, est l'HbA1c à 18 mois. La figure 1 présente l'évolution de l'HbA1c moyenne dans les deux groupes. À 18 mois, la différence entre les groupes est de −0,1 % [IC 95 % −0,3 ; +0,1].

![Figure 1](img/100QI-figures/q62_evolution_hba1c.png)

Il est vrai que :

**A.** La différence d'HbA1c entre les groupes est la plus importante à 6 mois ✅
> Environ 0,6 % d'écart à 6 mois, contre 0,1 % à 18 mois.

**B.** L'effet du programme semble s'atténuer avec le temps ✅
> L'HbA1c du groupe éducation remonte après 6 mois.

**C.** L'essai est négatif sur le critère de jugement principal ✅
> À 18 mois, l'IC de la différence contient 0.

**D.** Le chevauchement des intervalles de confiance des deux groupes à 18 mois prouve l'absence de différence
> Le chevauchement des IC de chaque groupe ne teste pas la différence ; seul l'IC de la différence permet de conclure, et une absence de différence significative n'est pas une preuve d'absence d'effet.

**E.** Les auteurs peuvent conclure à l'efficacité du programme en retenant comme critère principal l'HbA1c à 6 mois, où la différence est maximale
> Changer de critère (ou de temps d'évaluation) après avoir vu les résultats n'est pas valide : le critère de jugement principal est fixé a priori.

**Commentaire :** Piège d'annale visé : chevauchement des IC et absence de différence, critère de jugement principal fixé a priori, effet qui s'estompe (2024 ECNi marche active, 2024 EDN COVIT-TRIAL).

**Notion :** Lecture des résultats (mesures d'association, IC, p, tableaux, figures) ; Critères de jugement

## QI 63 (QRM)

Une cohorte prospective de 1 400 patients hospitalisés pour une hémorragie intracérébrale spontanée étudie les facteurs associés au décès à 30 jours. Les résultats d'un modèle de Cox multivarié sont présentés :

| Variable | HR ajusté [IC 95 %] |
|---|---|
| Âge (par tranche de 10 ans) | 1,45 [1,30 – 1,62] |
| Volume de l'hématome > 30 ml | 3,10 [2,40 – 4,00] |
| Inondation ventriculaire | 1,90 [1,50 – 2,41] |
| Traitement anticoagulant à l'admission | 1,60 [1,22 – 2,10] |
| Sexe masculin | 1,05 [0,85 – 1,30] |

Il est vrai que :

**A.** Le volume de l'hématome est associé au décès indépendamment des autres variables du modèle ✅
> C'est le sens d'un HR ajusté significatif dans un modèle multivarié : un facteur pronostique indépendant.

**B.** Le sexe n'est pas associé de façon significative au décès dans ce modèle ✅
> L'IC du HR contient 1.

**C.** Le HR de l'âge correspond à l'augmentation du risque instantané de décès pour chaque année supplémentaire
> Il est exprimé par tranche de 10 ans ; il faut lire l'unité de chaque variable.

**D.** Ces résultats démontrent que le traitement anticoagulant est une cause de décès
> Une étude pronostique identifie des facteurs associés ; un patient anticoagulé peut aussi être plus âgé ou plus fragile (confusion résiduelle).

**E.** L'analyse multivariée sert à identifier les facteurs pronostiques indépendants ✅
> Elle prend en compte simultanément les variables pour estimer la part propre de chacune.

**Commentaire :** Piège d'annale visé : analyse multivariée, prédicteurs indépendants, lecture d'un HR et de son unité, pronostic et causalité (2018 ECNi endocan, 2023 test sevrage de dialyse, 2024 EDN COVIT-TRIAL).

**Notion :** Lecture des résultats (mesures d'association, IC, p, tableaux, figures) ; Études diagnostiques et pronostiques

## QI 64 (QRU)

Un essai randomisé compare deux techniques de cholécystectomie (A et B) chez 1 000 patients. La figure 1 présente la proportion de patients ayant une complication à 30 jours dans chaque groupe, avec son intervalle de confiance à 95 %. La comparaison des deux groupes donne un RR de 1,56 [IC 95 % 1,09 – 2,21], p = 0,01.

![Figure 1](img/100QI-figures/q64_proportions_ic.png)

Quelle est la proposition exacte ?

**A.** Le chevauchement des intervalles de confiance des deux proportions montre que la différence n'est pas significative
> Deux IC peuvent se chevaucher alors que la différence est significative : seul l'IC de la différence (ou du RR) permet de conclure.

**B.** La technique A est associée à un risque de complication plus élevé que la technique B ✅
> L'IC du RR exclut 1 (p = 0,01).

**C.** L'intervalle de confiance du RR et celui des proportions apportent la même information
> L'IC de chaque proportion décrit la précision de l'estimation dans un groupe ; l'IC du RR décrit la précision de la comparaison.

**D.** La technique A multiplie par 14 le risque de complication
> 14 % est la proportion de complications avec la technique A ; le risque est multiplié par 1,56.

**E.** La différence est due au hasard car l'effectif est trop faible
> La différence est significative : le hasard est peu probable au seuil de 5 %.

**Commentaire :** Piège d'annale visé : « le chevauchement des IC prouve l'absence de différence » faux (2024 ECNi marche active, 2019 ECNi curage axillaire).

**Notion :** Lecture des résultats (mesures d'association, IC, p, tableaux, figures)

## QI 65 (QRM)

Une cohorte suit 80 patients ayant une maladie rare (amylose cardiaque à transthyrétine) depuis le diagnostic. La figure 1 présente la courbe de survie de Kaplan-Meier ; chaque petit trait vertical représente un patient censuré. La survie à 5 ans est de 60 % [IC 95 % 47 – 71].

![Figure 1](img/100QI-figures/q65_km_petite_cohorte.png)

Il est vrai que :

**A.** Les petits traits verticaux correspondent à des patients dont le suivi s'arrête sans qu'ils soient décédés ✅
> Ce sont les censures : perdus de vue ou fin de l'étude avant leur décès.

**B.** L'intervalle de confiance de la survie à 5 ans est large du fait du petit effectif ✅
> Avec 80 patients et 21 encore à risque à 5 ans, l'estimation est imprécise.

**C.** La médiane de survie est estimée de façon précise
> La courbe passe sous 50 % vers 6 ans, quand il ne reste que 14 patients à risque : la médiane est très imprécise.

**D.** La partie droite de la courbe doit être interprétée avec prudence car très peu de patients sont encore à risque ✅
> Avec 5 patients à risque à 7 ans, un seul décès fait chuter la courbe de près de 10 points.

**E.** La courbe reste horizontale entre 3 et 4 ans car aucun patient n'a été suivi pendant cette période
> La courbe est horizontale parce qu'aucun décès n'est survenu ; 43 à 37 patients étaient encore suivis.

**Commentaire :** Piège d'annale visé : censures, effectifs à risque et précision de la survie, médiane mal estimée en fin de courbe (2023 test sevrage de dialyse, 2019 ECNi curage axillaire).

**Notion :** Lecture des résultats (mesures d'association, IC, p, tableaux, figures)

## QI 66 (QRM)

Une étude prospective inclut 420 enfants adressés pour des douleurs abdominales chroniques avec suspicion de maladie inflammatoire chronique de l'intestin (MICI). Tous ont un dosage de la calprotectine fécale et de la protéine C réactive, puis une coloscopie avec biopsies (diagnostic de référence), interprétée sans connaître les dosages. La figure 1 présente les courbes ROC. Les seuils indiqués ont été choisis par les auteurs sur ces mêmes données.

![Figure 1](img/100QI-figures/q66_roc_calprotectine_crp.png)

Il est vrai que :

**A.** La calprotectine fécale discrimine mieux les enfants ayant une MICI que la protéine C réactive ✅
> Aire sous la courbe de 0,97 contre 0,76.

**B.** Au seuil de 100 µg/g, la calprotectine est adaptée pour éviter une coloscopie aux enfants qui ont un résultat négatif ✅
> Avec une sensibilité de 99 %, un résultat négatif rend une MICI très peu probable dans cette population.

**C.** L'aire sous la courbe de 0,97 signifie que 97 % des enfants sont correctement classés par la calprotectine
> L'aire sous la courbe est la probabilité qu'un enfant malade tiré au sort ait une valeur plus élevée qu'un enfant non malade tiré au sort ; la proportion de bien classés dépend du seuil.

**D.** Des seuils choisis sur les mêmes données que celles qui servent à estimer les performances donnent une estimation optimiste ✅
> Les performances devront être confirmées sur une autre population (validation externe).

**E.** La diagonale du graphique représente les performances de la coloscopie
> La diagonale représente un test non informatif (sensibilité = taux de faux positifs à tout seuil).

**Commentaire :** Piège d'annale visé : comparaison de courbes ROC, aire sous la courbe et proportion de bien classés, seuil d'exclusion, optimisme d'un seuil choisi sur les données (2018 ECNi endocan, 2019 ECNi épaule, 2024 EDN deep learning).

**Notion :** Études diagnostiques et pronostiques

## QI 67 (QRU)

Le score de Glasgow-Blatchford (de 0 à 23 points), calculé à l'arrivée aux urgences chez les patients ayant une hémorragie digestive haute, est évalué pour prédire la nécessité d'une intervention (transfusion, geste endoscopique, chirurgie) ou un décès, chez 1 600 patients. La figure 1 présente la courbe ROC et les performances de plusieurs seuils. Quelle est la proposition exacte ?

![Figure 1](img/100QI-figures/q67_roc_score_glasgow_blatchford.png)

**A.** Le seuil « score ≥ 1 » est le plus adapté pour repérer les patients qui peuvent rentrer à domicile sans endoscopie en urgence ✅
> Avec une sensibilité de 99 %, très peu de patients nécessitant une intervention ont un score de 0 : un score nul permet une prise en charge ambulatoire.

**B.** Le seuil « score ≥ 13 » est le plus adapté pour exclure la nécessité d'une intervention
> Avec une sensibilité de 24 %, un score inférieur à 13 laisse passer les trois quarts des patients qui nécessitent une intervention.

**C.** L'aire sous la courbe de 0,84 signifie que 84 % des patients sont correctement classés
> L'aire sous la courbe ne dépend pas d'un seuil ; la proportion de bien classés en dépend.

**D.** Le seuil « score ≥ 7 », qui maximise l'indice de Youden, est le meilleur seuil quelle que soit l'utilisation du score
> Le seuil se choisit selon l'objectif clinique : exclure (forte sensibilité) ou confirmer (forte spécificité).

**E.** La sensibilité de chaque seuil dépend de la proportion de patients nécessitant une intervention dans la population étudiée
> La sensibilité et la spécificité sont des caractéristiques du test ; ce sont les valeurs prédictives qui dépendent de la prévalence.

**Commentaire :** Piège d'annale visé : choix du seuil selon l'objectif (exclure ou confirmer), indice de Youden, aire sous la courbe (2018 ECNi endocan, 2023 test sevrage de dialyse, 2024 EDN deep learning).

**Notion :** Études diagnostiques et pronostiques

## QI 68 (QRM)

Une étude évalue un score échographique de risque des nodules thyroïdiens (positif si score ≥ 4) chez 1 000 patients consécutifs. Seuls les nodules positifs ont eu une cytoponction, puis une chirurgie en cas de cytologie suspecte. Les nodules négatifs ont été considérés comme bénins s'ils n'avaient pas augmenté de taille à 2 ans. Résultats :

| Score échographique | Cancer | Pas de cancer |
|---|---|---|
| Positif (≥ 4) | 60 | 340 |
| Négatif (< 4) | 3 | 597 |

Les auteurs rapportent une sensibilité de 95 % et une spécificité de 64 %. Il est vrai que :

**A.** Le diagnostic de référence n'est pas le même selon le résultat du score ✅
> Cytologie et histologie pour les positifs, simple surveillance échographique pour les négatifs.

**B.** Ce schéma expose à un biais de vérification ✅
> Les cancers à score négatif, non ponctionnés, peuvent passer inaperçus (cancers lents) : ils sont classés « pas de cancer ».

**C.** Ce biais tend à surestimer la sensibilité du score ✅
> Des faux négatifs non reconnus sont comptés comme vrais négatifs : la sensibilité réelle est inférieure à 95 %.

**D.** La spécificité est une caractéristique du test qui dépend de la proportion de cancers dans la population étudiée
> Sensibilité et spécificité ne dépendent pas de la prévalence ; ce sont les valeurs prédictives qui en dépendent.

**E.** Le recrutement de patients consécutifs limite le biais de sélection ✅
> Il évite de ne retenir que des cas typiques ; le spectre des patients est celui de la pratique.

**Commentaire :** Piège d'annale visé : diagnostic de référence appliqué à tous (biais de vérification), série consécutive (2021 test coroscanner, 2019 ECNi épaule, 2024 EDN deep learning).

**Notion :** Études diagnostiques et pronostiques

## QI 69 (QRM)

Un test de diagnostic rapide (TDR) du streptocoque du groupe A dans l'angine a une sensibilité de 90 % et une spécificité de 95 %. La proportion d'angines streptococciques est de 35 % chez l'enfant de 3 à 14 ans et de 10 % chez l'adulte. Les valeurs prédictives correspondantes sont :

| Population | Valeur prédictive positive | Valeur prédictive négative |
|---|---|---|
| Enfants de 3 à 14 ans (prévalence 35 %) | 91 % | 95 % |
| Adultes (prévalence 10 %) | 67 % | 99 % |

Il est vrai que :

**A.** La sensibilité et la spécificité du test sont les mêmes chez l'enfant et chez l'adulte ✅
> Ce sont des caractéristiques du test, indépendantes de la prévalence (si le spectre de la maladie est comparable).

**B.** La valeur prédictive positive est plus faible chez l'adulte car la prévalence de l'angine streptococcique y est plus faible ✅
> À spécificité égale, plus la prévalence baisse, plus la part des faux positifs parmi les tests positifs augmente.

**C.** Chez l'adulte, un tiers des tests positifs sont des faux négatifs
> Un tiers des tests positifs sont des faux positifs (1 − VPP = 33 %).

**D.** Chez l'adulte, un test négatif rend une angine streptococcique très peu probable ✅
> Valeur prédictive négative de 99 %.

**E.** Le test est moins sensible chez l'adulte que chez l'enfant
> La sensibilité est la même (90 %) ; seules les valeurs prédictives varient.

**Commentaire :** Piège d'annale visé : Se et Sp indépendantes de la prévalence, VPP et VPN qui en dépendent, faux positifs et faux négatifs (2018 ECNi endocan, 2021 test coroscanner, 2024 EDN deep learning).

**Notion :** Études diagnostiques et pronostiques

## QI 70 (QRU)

Un nouveau biomarqueur sanguin de la maladie d'Alzheimer est évalué chez 150 patients ayant une maladie d'Alzheimer à un stade avéré, suivis dans un centre mémoire, et 150 volontaires sains de 30 à 50 ans. La sensibilité est de 96 % et la spécificité de 97 %. Le test est destiné aux patients de plus de 65 ans consultant en médecine générale pour une plainte cognitive. Quelle est la proposition exacte ?

**A.** Ces performances sont probablement surestimées par rapport à celles attendues dans la population à laquelle le test est destiné ✅
> Comparer des malades sévères à des sujets jeunes et sains facilite la discrimination ; en pratique, le test devra distinguer des formes débutantes d'autres causes de plainte cognitive (spectre inadapté).

**B.** La spécificité de 97 % garantit peu de faux positifs chez les patients âgés ayant une plainte cognitive
> Les volontaires jeunes et sains ne représentent pas les non-malades auxquels le test sera appliqué (autres démences, dépression, troubles liés à l'âge).

**C.** Le test peut remplacer le diagnostic de référence
> Un test évalué dans de telles conditions ne peut pas remplacer la référence ; il faut d'abord l'évaluer chez les patients concernés.

**D.** La prévalence de la maladie dans l'étude (50 %) n'a aucune influence sur la sensibilité observée
> La prévalence n'influence pas la sensibilité ; mais le choix des malades (stade avéré) l'influence fortement, c'est le problème de cette étude.

**E.** Une étude cas-témoins est le schéma de référence pour évaluer un test diagnostique
> Le schéma recommandé est une série consécutive de patients suspects de la maladie, tous soumis au test et à la référence.

**Commentaire :** Piège d'annale visé : spectre des patients adapté à l'usage du test (suspicion clinique), série consécutive (2024 EDN deep learning, 2018 ECNi endocan, 2019 ECNi épaule).

**Notion :** Études diagnostiques et pronostiques

## QI 71 (QRM)

Un score prédictif de la mortalité hospitalière, développé dans des réanimations nord-américaines, est appliqué à 12 000 patients de 40 réanimations françaises. L'aire sous la courbe ROC est de 0,84 [IC 95 % 0,83 – 0,85]. La figure 1 compare la mortalité prédite par le score à la mortalité observée, par classe de risque.

![Figure 1](img/100QI-figures/q71_courbe_calibration.png)

Il est vrai que :

**A.** Le score surestime la mortalité des patients français ✅
> Les points sont sous la diagonale : la mortalité observée est inférieure à la mortalité prédite, d'autant plus que le risque est élevé.

**B.** Le score sépare correctement les patients qui décèdent de ceux qui survivent ✅
> Une aire sous la courbe de 0,84 traduit une bonne capacité de discrimination.

**C.** Une bonne aire sous la courbe garantit que les probabilités prédites sont exactes
> La discrimination (classer les patients) et la calibration (exactitude des probabilités) sont deux qualités distinctes : ici, la première est bonne, la seconde imparfaite.

**D.** Cette étude est une validation externe du score ✅
> Le score est testé sur une population différente de celle qui a servi à le construire.

**E.** Le score sous-estime la mortalité des patients les plus graves
> Pour la classe la plus grave, la mortalité prédite est de 62 % et la mortalité observée de 47 % : le score la surestime.

**Commentaire :** Piège d'annale visé : validation externe d'un score pronostique dans une autre population (2023 test sevrage de dialyse, 2018 ECNi endocan, 2024 EDN deep learning).

**Notion :** Études diagnostiques et pronostiques

## QI 72 (QRM)

Un algorithme d'intelligence artificielle de détection des fractures du poignet sur radiographie est développé sur 18 000 radiographies d'un centre hospitalier universitaire, puis évalué sur 2 000 autres radiographies du même hôpital, tirées au sort dans la même base. Le diagnostic de référence est le compte rendu d'un radiologue senior, complété d'un scanner en cas de doute. Sensibilité : 92 % ; spécificité : 91 %. Il est vrai que :

**A.** Un échantillon de validation tiré de la même base que l'échantillon de développement expose à une estimation optimiste des performances ✅
> Même matériel, mêmes patients, mêmes habitudes de lecture : seule une validation externe (autres centres, autres appareils) protège de cet optimisme.

**B.** Le diagnostic de référence est imparfait, ce qui limite l'estimation des performances de l'algorithme ✅
> Un radiologue peut méconnaître une fracture non déplacée ; le scanner n'est fait qu'en cas de doute.

**C.** L'algorithme peut détecter plus de fractures que le diagnostic de référence ne permet d'en reconnaître dans cette étude
> Une fracture vue par l'algorithme mais pas par la référence est comptée comme un faux positif : l'algorithme ne peut pas dépasser son diagnostic de référence.

**D.** Une évaluation dans d'autres hôpitaux, avec d'autres appareils de radiographie, est nécessaire avant son utilisation en pratique ✅
> C'est la validation externe, première étape après l'évaluation initiale.

**E.** L'amélioration du devenir des patients est démontrée par ces performances diagnostiques
> Il faudrait montrer que les décisions guidées par l'algorithme améliorent la prise en charge (essai comparant les stratégies).

**Commentaire :** Piège d'annale visé : validation interne et externe, référence imparfaite, « un algorithme d'IA peut dépasser son gold standard » faux, étapes d'évaluation d'un test (2024 EDN deep learning, 2018 ECNi endocan).

**Notion :** Études diagnostiques et pronostiques

## QI 73 (QRM)

Une cohorte prospective de 3 200 patients de plus de 65 ans opérés d'une chirurgie non cardiaque étudie l'intérêt du dosage préopératoire du NT-proBNP pour prédire une complication cardiaque à 30 jours (infarctus, insuffisance cardiaque, décès cardiovasculaire).

| Modèle | Aire sous la courbe ROC [IC 95 %] |
|---|---|
| Score clinique habituel | 0,68 [0,64 – 0,72] |
| Score clinique + NT-proBNP | 0,76 [0,72 – 0,80] |

Il est vrai que :

**A.** Il s'agit d'une étude pronostique ✅
> Le dosage préopératoire prédit un événement futur, il ne diagnostique pas une maladie présente.

**B.** L'étude évalue la valeur ajoutée du NT-proBNP par rapport à un score existant ✅
> On compare le score seul et le score complété du dosage.

**C.** Ces résultats démontrent qu'un dosage systématique du NT-proBNP avant chirurgie améliore le devenir des patients
> Il faudrait montrer qu'une prise en charge guidée par le dosage réduit les complications, idéalement par un essai randomisé.

**D.** Une validation dans une autre population est nécessaire avant de recommander ce dosage ✅
> Les performances doivent être confirmées ailleurs (validation externe).

**E.** Le NT-proBNP permet le diagnostic des complications cardiaques postopératoires
> Le dosage est préopératoire : il estime un risque, il ne fait pas le diagnostic d'une complication.

**Commentaire :** Piège d'annale visé : diagnostic et pronostic, étapes d'évaluation d'un biomarqueur (performance, validation externe, valeur ajoutée, bénéfice clinique) (2018 ECNi endocan, 2023 test sevrage de dialyse, 2022 test CRP).

**Notion :** Études diagnostiques et pronostiques

## QI 74 (QRM)

Une méta-analyse de 7 essais randomisés évalue la supplémentation en vitamine D pour prévenir les infections respiratoires aiguës. La figure 1 présente le forest plot (modèle à effets aléatoires) ; la taille des carrés est proportionnelle au poids de chaque essai. L'hétérogénéité entre les essais est faible : I² = 27 %, p = 0,22.

![Figure 1](img/100QI-figures/q74_meta_analyse_vitamine_d.png)

Il est vrai que :

**A.** Le poids de chaque essai dépend surtout de sa taille et de la précision de son estimation ✅
> L'essai 6 (8 590 participants) pèse 33 %, l'essai 7 (140 participants) 4 %.

**B.** Le résultat combiné est statistiquement significatif ✅
> RR 0,87 [0,76 – 0,99] : l'IC exclut 1, de justesse.

**C.** Les essais qui montrent les effets les plus importants sont les essais de petite taille ✅
> Les essais 2 et 7, les plus petits, ont les RR les plus éloignés de 1 ; les grands essais récents sont proches de 1. Un biais de publication des petits essais négatifs est possible.

**D.** L'essai 7 a le poids le plus important car c'est lui qui montre l'effet le plus fort
> Le poids ne dépend pas de l'ampleur de l'effet mais de la précision : c'est l'un des essais qui pèse le moins.

**E.** Cette méta-analyse dispense de réaliser de nouveaux essais
> Le résultat est à la limite de la significativité et repose en partie sur de petits essais : un grand essai bien conduit reste utile.

**Commentaire :** Piège d'annale visé : poids d'une étude dans une méta-analyse, hétérogénéité, « une méta-analyse dispense d'études supplémentaires » faux (2025 EDN albumine, 2023 ECNi FAIT, 2023 EDN COMIC).

**Notion :** Méta-analyses, littérature, recommandations ; Lecture des résultats (mesures d'association, IC, p, tableaux, figures)

## QI 75 (QRM)

La figure 1 présente les résultats d'études observationnelles et d'essais randomisés portant sur l'association entre la consommation ou la supplémentation en bêta-carotène et le cancer bronchique. Dans les essais, des fumeurs ou anciens fumeurs ont été randomisés entre une supplémentation en bêta-carotène et un placebo.

![Figure 1](img/100QI-figures/q75_meta_observationnelles_essais.png)

Il est vrai que :

**A.** Les études observationnelles suggèrent une association entre le bêta-carotène et un moindre risque de cancer bronchique ✅
> Sous-total RR 0,77 [0,70 – 0,86].

**B.** Les essais randomisés montrent une augmentation du risque de cancer bronchique avec la supplémentation ✅
> Sous-total RR 1,16 [1,05 – 1,28].

**C.** La discordance peut s'expliquer par des facteurs de confusion dans les études observationnelles, par exemple une alimentation plus saine et un tabagisme moindre chez les grands consommateurs de fruits et légumes ✅
> Les études observationnelles comparent des personnes qui diffèrent sur bien d'autres facteurs que le bêta-carotène.

**D.** Il faut combiner toutes les études en un seul résultat global pour conclure
> Combiner des études aussi hétérogènes (schéma, exposition alimentaire ou supplémentation) n'a pas de sens ; les essais randomisés, à plus haut niveau de preuve, priment.

**E.** Les essais randomisés sont moins fiables car ils incluent moins de participants que les études observationnelles
> Le niveau de preuve d'un essai randomisé tient à la randomisation, qui équilibre les facteurs de confusion connus et inconnus, pas à l'effectif.

**Commentaire :** Piège d'annale visé : discordance entre études observationnelles et essais randomisés (un essai randomisé bien mené peut infirmer une hypothèse issue d'études observationnelles), confusion (2023 EDN COMIC, 2026 EDN BEST-CLI et étude américaine, 2023 test ASPIRE).

**Notion :** Méta-analyses, littérature, recommandations
