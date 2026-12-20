# Accord de traitement des données (article 28 du RGPD)

> **Pourquoi ce doc :** dès que tu accèdes à des données personnelles pour le compte d'un client (sa messagerie pour un setup IA, une base de production pendant une migration, les messages d'un formulaire de contact), tu es son **sous-traitant** au sens du RGPD. L'article 28 impose alors un contrat écrit avec des mentions obligatoires. Les CGV (§16) renvoient à ce document : sans lui, tu n'accèdes à aucune donnée personnelle.
> **Toujours joint :** pour les 3 offres, cet accord part avec les CGV figées et la page de signature dans le document « Conditions contractuelles », le second PDF du devis, signé dans le même envoi que le devis. La signature du devis vaut déjà acceptation de l'accord ; celle des conditions la confirme et porte la case IA (l'article 28.9 exige un écrit, électronique admis). Assemblage et export : voir l'en-tête de `devis.md`.
> **Base :** les **clauses contractuelles types** de la Commission européenne (décision d'exécution (UE) 2021/915 du 4 juin 2021, article 28, paragraphe 7, du RGPD). Texte officiel repris mot pour mot, options choisies. Les utiliser couvre toutes les mentions de l'article 28 ; la CNIL les recommande sans les imposer.
> **Interdit de modifier les clauses** (clause 2). Seules les **annexes** se remplissent, et on peut ajouter des dispositions qui ne les contredisent pas (« Dispositions complémentaires » en fin de document).
> **Options retenues :** clause 1 option 1 (RGPD) ; clause 5 (adhésion d'autres parties) non retenue ; clause 7.7 option 1 (aucun sous-traitant ultérieur sans autorisation écrite spécifique) ; clauses 8 et 9 option 1 (RGPD). Seule modification typographique : les tirets cadratins du texte officiel sont remplacés par des parenthèses ou une virgule, sans changement de sens.
> **Annexe II :** garde la variante de l'offre du devis (A infra, B refonte, C setup IA), supprime les deux autres, précise les crochets. Seule la variante de l'offre au devis s'applique, même si tu oublies d'en supprimer une.
> **IA sur les données du client (annexes III et IV) :** par défaut, ton IA ne voit que le code, la configuration, le contenu public et ce que le client te donne pour cadrer la mission. Pour plus (journaux, bases, exports, messagerie) : **non par défaut**. Si le projet en a besoin, tu le proposes au brief, le client confirme par e-mail, et la case « autorise » est cochée sur la page de signature des conditions contractuelles. ⚠️ Cette autorisation n'est valable que si le service d'IA est lui-même ton sous-traitant sous contrat article 28 : c'est le cas de l'API Anthropic (Commercial Terms, DPA intégré), **pas** d'un abonnement Pro ou Max (Consumer Terms, Anthropic n'y est pas sous-traitant). Autorisation cochée = session sur clé API, et Anthropic inscrit à l'annexe IV. Sources : [legal and compliance](https://code.claude.com/docs/en/legal-and-compliance), [DPA Anthropic](https://www.anthropic.com/legal/data-processing-addendum).
> **Annexe III :** ce sont des engagements réels. Ne signe pas tant qu'une mesure n'est pas vraie chez toi (voir la checklist en fin de document).
> ⚠️ Pas un conseil juridique. À faire relire avec les CGV (content-ops#21).
> Sources : [EUR-Lex, décision 2021/915](https://eur-lex.europa.eu/eli/dec_impl/2021/915/oj), [CNIL, clauses contractuelles types responsable de traitement et sous-traitant](https://www.cnil.fr/fr/clauses-contractuelles-types-entre-responsable-de-traitement-et-sous-traitant).
> Remplace les `[crochets]`. Supprime ce bloc avant envoi.

**Annexé au devis n° [n°] du [JJ/MM/AAAA]**, dont la signature vaut acceptation du présent accord, et aux conditions générales de vente du Prestataire, **version [1.0] du [JJ/MM/AAAA]**.

Les parties désignées à l'annexe I conviennent des clauses contractuelles types ci-dessous, adoptées par la Commission européenne (décision d'exécution (UE) 2021/915 du 4 juin 2021). Le Client y est le « responsable du traitement », le Prestataire le « sous-traitant ».

---

## Clauses contractuelles types

### SECTION I

#### Clause 1 : Objet et champ d'application

a) Les présentes clauses contractuelles types (ci-après les « clauses ») ont pour objet de garantir la conformité avec l'article 28, paragraphes 3 et 4, du règlement (UE) 2016/679 du Parlement européen et du Conseil du 27 avril 2016 relatif à la protection des personnes physiques à l'égard du traitement des données à caractère personnel et à la libre circulation de ces données, et abrogeant la directive 95/46/CE (règlement général sur la protection des données).

b) Les responsables du traitement et les sous-traitants énumérés à l'annexe I ont accepté ces clauses afin de garantir le respect des dispositions de l'article 28, paragraphes 3 et 4, du règlement (UE) 2016/679 et/ou des dispositions de l'article 29, paragraphes 3 et 4, du règlement (UE) 2018/1725.

c) Les présentes clauses s'appliquent au traitement des données à caractère personnel tel que décrit à l'annexe II.

d) Les annexes I à IV font partie intégrante des clauses.

e) Les présentes clauses sont sans préjudice des obligations auxquelles le responsable du traitement est soumis en vertu du règlement (UE) 2016/679 et/ou du règlement (UE) 2018/1725.

f) Les clauses ne suffisent pas à elles seules pour assurer le respect des obligations relatives aux transferts internationaux conformément au chapitre V du règlement (UE) 2016/679 et/ou du règlement (UE) 2018/1725.

#### Clause 2 : Invariabilité des clauses

a) Les parties s'engagent à ne pas modifier les clauses, sauf en ce qui concerne l'ajout d'informations aux annexes ou la mise à jour des informations qui y figurent.

b) Les parties ne sont pour autant pas empêchées d'inclure les clauses contractuelles types définies dans les présentes clauses dans un contrat plus large, ni d'ajouter d'autres clauses ou des garanties supplémentaires, à condition que celles-ci ne contredisent pas, directement ou indirectement, les clauses ou qu'elles ne portent pas atteinte aux libertés et droits fondamentaux des personnes concernées.

#### Clause 3 : Interprétation

a) Lorsque des termes définis respectivement dans le règlement (UE) 2016/679 ou dans le règlement (UE) 2018/1725 figurent dans les clauses, ils s'entendent comme dans le règlement en question.

b) Les présentes clauses doivent être lues et interprétées à la lumière des dispositions du règlement (UE) 2016/679 et du règlement (UE) 2018/1725 respectivement.

c) Les présentes clauses ne doivent pas être interprétées d'une manière contraire aux droits et obligations prévus par le règlement (UE) 2016/679 / le règlement (UE) 2018/1725 ou d'une manière qui porte atteinte aux libertés ou droits fondamentaux des personnes concernées.

#### Clause 4 : Hiérarchie

En cas de contradiction entre les présentes clauses et les dispositions des accords connexes qui existent entre les parties au moment où les présentes clauses sont convenues ou qui sont conclus ultérieurement, les présentes clauses prévaudront.

#### Clause 5 (facultative) : Clause d'amarrage

Non retenue.

### SECTION II : OBLIGATIONS DES PARTIES

#### Clause 6 : Description du ou des traitements

Les détails des opérations de traitement, et notamment les catégories de données à caractère personnel et les finalités du traitement pour lesquelles les données à caractère personnel sont traitées pour le compte du responsable du traitement, sont précisés à l'annexe II.

#### Clause 7 : Obligations des parties

**7.1. Instructions**

a) Le sous-traitant ne traite les données à caractère personnel que sur instruction documentée du responsable du traitement, à moins qu'il ne soit tenu d'y procéder en vertu du droit de l'Union ou du droit de l'État membre auquel il est soumis. Dans ce cas, le sous-traitant informe le responsable du traitement de cette obligation juridique avant le traitement, sauf si la loi le lui interdit pour des motifs importants d'intérêt public. Des instructions peuvent également être données ultérieurement par le responsable du traitement pendant toute la durée du traitement des données à caractère personnel. Ces instructions doivent toujours être documentées.

b) Le sous-traitant informe immédiatement le responsable du traitement si, selon lui, une instruction donnée par le responsable du traitement constitue une violation du règlement (UE) 2016/679 / du règlement (UE) 2018/1725 ou d'autres dispositions du droit de l'Union ou du droit des États membres relatives à la protection des données.

**7.2. Limitation de la finalité**

Le sous-traitant traite les données à caractère personnel uniquement pour la ou les finalités spécifiques du traitement, telles que définies à l'annexe II, sauf instruction complémentaire du responsable du traitement.

**7.3. Durée du traitement des données à caractère personnel**

Le traitement par le sous-traitant n'a lieu que pendant la durée précisée à l'annexe II.

**7.4. Sécurité du traitement**

a) Le sous-traitant met au moins en œuvre les mesures techniques et organisationnelles précisées à l'annexe III pour assurer la sécurité des données à caractère personnel. Figure parmi ces mesures la protection des données contre toute violation de la sécurité entraînant, de manière accidentelle ou illicite, la destruction, la perte, l'altération, la divulgation non autorisée de données à caractère personnel ou l'accès non autorisé à de telles données (violation de données à caractère personnel). Lors de l'évaluation du niveau de sécurité approprié, les parties tiennent dûment compte de l'état des connaissances, des coûts de mise en œuvre et de la nature, de la portée, du contexte et des finalités du traitement, ainsi que des risques pour les personnes concernées.

b) Le sous-traitant n'accorde aux membres de son personnel l'accès aux données à caractère personnel faisant l'objet du traitement que dans la mesure strictement nécessaire à l'exécution, à la gestion et au suivi du contrat. Le sous-traitant veille à ce que les personnes autorisées à traiter les données à caractère personnel s'engagent à respecter la confidentialité ou soient soumises à une obligation légale appropriée de confidentialité.

**7.5. Données sensibles**

Si le traitement porte sur des données à caractère personnel révélant l'origine raciale ou ethnique, les opinions politiques, les convictions religieuses ou philosophiques ou l'appartenance syndicale, ainsi que des données génétiques ou des données biométriques aux fins d'identifier une personne physique de manière unique, des données concernant la santé ou des données concernant la vie sexuelle ou l'orientation sexuelle d'une personne physique, ou des données relatives aux condamnations pénales et aux infractions (« données sensibles »), le sous-traitant applique des limitations spécifiques et/ou des garanties supplémentaires.

**7.6. Documentation et conformité**

a) Les parties doivent pouvoir démontrer la conformité avec les présentes clauses.

b) Le sous-traitant traite de manière rapide et adéquate les demandes du responsable du traitement concernant le traitement des données conformément aux présentes clauses.

c) Le sous-traitant met à la disposition du responsable du traitement toutes les informations nécessaires pour démontrer le respect des obligations énoncées dans les présentes clauses et découlant directement du règlement (UE) 2016/679 et/ou du règlement (UE) 2018/1725. À la demande du responsable du traitement, le sous-traitant permet également la réalisation d'audits des activités de traitement couvertes par les présentes clauses et y contribue, à intervalles raisonnables ou en présence d'indices de non-conformité. Lorsqu'il décide d'un examen ou d'un audit, le responsable du traitement peut tenir compte des certifications pertinentes en possession du sous-traitant.

d) Le responsable du traitement peut décider de procéder lui-même à l'audit ou de mandater un auditeur indépendant. Les audits peuvent également comprendre des inspections dans les locaux ou les installations physiques du sous-traitant et sont, le cas échéant, effectués moyennant un préavis raisonnable.

e) Les parties mettent à la disposition de l'autorité de contrôle compétente/des autorités de contrôle compétentes, dès que celles-ci en font la demande, les informations énoncées dans la présente clause, y compris les résultats de tout audit.

**7.7. Recours à des sous-traitants ultérieurs**

a) AUTORISATION SPÉCIFIQUE PRÉALABLE : le sous-traitant n'est pas autorisé à sous-traiter à un sous-traitant ultérieur les opérations de traitement qu'il effectue pour le compte du responsable du traitement en vertu des présentes clauses sans l'autorisation écrite spécifique préalable du responsable du traitement. Le sous-traitant soumet la demande d'autorisation spécifique au moins [15 jours] avant le recrutement du sous-traitant ultérieur en question, ainsi que les informations nécessaires pour permettre au responsable du traitement de prendre une décision au sujet de l'autorisation. La liste des sous-traitants ultérieurs autorisés par le responsable du traitement figure à l'annexe IV, que les parties tiennent à jour.

b) Lorsque le sous-traitant recrute un sous-traitant ultérieur pour mener des activités de traitement spécifiques (pour le compte du responsable du traitement), il le fait au moyen d'un contrat qui impose au sous-traitant ultérieur, en substance, les mêmes obligations en matière de protection des données que celles imposées au sous-traitant en vertu des présentes clauses. Le sous-traitant veille à ce que le sous-traitant ultérieur respecte les obligations auxquelles il est lui-même soumis en vertu des présentes clauses et du règlement (UE) 2016/679 et/ou du règlement (UE) 2018/1725.

c) À la demande du responsable du traitement, le sous-traitant lui fournit une copie de ce contrat conclu avec le sous-traitant ultérieur et de toute modification qui y est apportée ultérieurement. Dans la mesure nécessaire à la protection des secrets d'affaires ou d'autres informations confidentielles, y compris les données à caractère personnel, le sous-traitant peut expurger le texte du contrat avant d'en diffuser une copie.

d) Le sous-traitant demeure pleinement responsable, à l'égard du responsable du traitement, de l'exécution des obligations du sous-traitant ultérieur conformément au contrat conclu avec le sous-traitant ultérieur. Le sous-traitant informe le responsable du traitement de tout manquement du sous-traitant ultérieur à ses obligations contractuelles.

e) Le sous-traitant convient avec le sous-traitant ultérieur d'une clause du tiers bénéficiaire selon laquelle (dans le cas où le sous-traitant a matériellement disparu, a cessé d'exister en droit ou est devenu insolvable) le responsable du traitement a le droit de résilier le contrat conclu avec le sous-traitant ultérieur et de donner instruction au sous-traitant ultérieur d'effacer ou de renvoyer les données à caractère personnel.

**7.8. Transferts internationaux**

a) Tout transfert de données vers un pays tiers ou une organisation internationale par le sous-traitant n'est effectué que sur la base d'instructions documentées du responsable du traitement ou afin de satisfaire à une exigence spécifique du droit de l'Union ou du droit de l'État membre à laquelle le sous-traitant est soumis et s'effectue conformément au chapitre V du règlement (UE) 2016/679 ou du règlement (UE) 2018/1725.

b) Le responsable du traitement convient que lorsque le sous-traitant recrute un sous-traitant ultérieur conformément à la clause 7.7 pour mener des activités de traitement spécifiques (pour le compte du responsable du traitement) et que ces activités de traitement impliquent un transfert de données à caractère personnel au sens du chapitre V du règlement (UE) 2016/679, le sous-traitant et le sous-traitant ultérieur peuvent garantir le respect du chapitre V du règlement (UE) 2016/679 en utilisant les clauses contractuelles types adoptées par la Commission sur la base de l'article 46, paragraphe 2, du règlement (UE) 2016/679, pour autant que les conditions d'utilisation de ces clauses contractuelles types soient remplies.

#### Clause 8 : Assistance au responsable du traitement

a) Le sous-traitant informe sans délai le responsable du traitement de toute demande qu'il a reçue de la part de la personne concernée. Il ne donne pas lui-même suite à cette demande, à moins que le responsable du traitement des données ne l'y ait autorisé.

b) Le sous-traitant prête assistance au responsable du traitement pour ce qui est de remplir l'obligation qui lui incombe de répondre aux demandes des personnes concernées d'exercer leurs droits, en tenant compte de la nature du traitement. Dans l'exécution de ses obligations conformément aux points a) et b), le sous-traitant se conforme aux instructions du responsable du traitement.

c) Outre l'obligation incombant au sous-traitant d'assister le responsable du traitement en vertu de la clause 8, point b), le sous-traitant aide en outre le responsable du traitement à garantir le respect des obligations suivantes, compte tenu de la nature du traitement et des informations dont dispose le sous-traitant :

1) l'obligation de procéder à une évaluation de l'incidence des opérations de traitement envisagées sur la protection des données à caractère personnel (« analyse d'impact relative à la protection des données ») lorsqu'un type de traitement est susceptible de présenter un risque élevé pour les droits et libertés des personnes physiques ;

2) l'obligation de consulter l'autorité de contrôle compétente/les autorités de contrôle compétentes préalablement au traitement lorsqu'une analyse d'impact relative à la protection des données indique que le traitement présenterait un risque élevé si le responsable du traitement ne prenait pas de mesures pour atténuer le risque ;

3) l'obligation de veiller à ce que les données à caractère personnel soient exactes et à jour, en informant sans délai le responsable du traitement si le sous-traitant apprend que les données à caractère personnel qu'il traite sont inexactes ou sont devenues obsolètes ;

4) les obligations prévues à l'article 32 du règlement (UE) 2016/679.

d) Les parties définissent à l'annexe III les mesures techniques et organisationnelles appropriées par lesquelles le sous-traitant est tenu de prêter assistance au responsable du traitement dans l'application de la présente clause, ainsi que la portée et l'étendue de l'assistance requise.

#### Clause 9 : Notification de violations de données à caractère personnel

En cas de violation de données à caractère personnel, le sous-traitant coopère avec le responsable du traitement et lui prête assistance aux fins de la mise en conformité avec les obligations qui lui incombent en vertu des articles 33 et 34 du règlement (UE) 2016/679 ou des articles 34 et 35 du règlement (UE) 2018/1725, selon celui qui est applicable, en tenant compte de la nature du traitement et des informations dont dispose le sous-traitant.

**9.1. Violation de données en rapport avec des données traitées par le responsable du traitement**

En cas de violation de données à caractère personnel en rapport avec des données traitées par le responsable du traitement, le sous-traitant prête assistance au responsable du traitement :

a) aux fins de la notification de la violation de données à caractère personnel à l'autorité de contrôle compétente/aux autorités de contrôle compétentes, dans les meilleurs délais après que le responsable du traitement en a eu connaissance, le cas échéant (sauf si la violation de données à caractère personnel est peu susceptible d'engendrer un risque pour les droits et libertés des personnes physiques) ;

b) aux fins de l'obtention des informations suivantes qui, conformément à l'article 33, paragraphe 3, du règlement (UE) 2016/679, doivent figurer dans la notification du responsable du traitement, et inclure, au moins :

1) la nature des données à caractère personnel, y compris, si possible, les catégories et le nombre approximatif de personnes concernées par la violation et les catégories et le nombre approximatif d'enregistrements de données à caractère personnel concernés ;

2) les conséquences probables de la violation de données à caractère personnel ;

3) les mesures prises ou les mesures que le responsable du traitement propose de prendre pour remédier à la violation de données à caractère personnel, y compris, le cas échéant, les mesures pour en atténuer les éventuelles conséquences négatives.

Lorsque, et dans la mesure où, il n'est pas possible de fournir toutes les informations en même temps, la notification initiale contient les informations disponibles à ce moment-là et, à mesure qu'elles deviennent disponibles, des informations supplémentaires sont communiquées par la suite dans les meilleurs délais ;

c) aux fins de la satisfaction, conformément à l'article 34 du règlement (UE) 2016/679, de l'obligation de communiquer dans les meilleurs délais la violation de données à caractère personnel à la personne concernée, lorsque la violation de données à caractère personnel est susceptible d'engendrer un risque élevé pour les droits et libertés des personnes physiques.

**9.2. Violation de données en rapport avec des données traitées par le sous-traitant**

En cas de violation de données à caractère personnel en rapport avec des données traitées par le sous-traitant, celui-ci en informe le responsable du traitement dans les meilleurs délais après en avoir pris connaissance. Cette notification contient au moins :

a) une description de la nature de la violation constatée (y compris, si possible, les catégories et le nombre approximatif de personnes concernées par la violation et d'enregistrements de données à caractère personnel concernés) ;

b) les coordonnées d'un point de contact auprès duquel des informations supplémentaires peuvent être obtenues au sujet de la violation de données à caractère personnel ;

c) ses conséquences probables et les mesures prises ou les mesures qu'il est proposé de prendre pour remédier à la violation, y compris pour en atténuer les éventuelles conséquences négatives.

Lorsque, et dans la mesure où, il n'est pas possible de fournir toutes les informations en même temps, la notification initiale contient les informations disponibles à ce moment-là et, à mesure qu'elles deviennent disponibles, des informations supplémentaires sont communiquées par la suite dans les meilleurs délais.

Les parties définissent à l'annexe III tous les autres éléments que le sous-traitant doit communiquer lorsqu'il prête assistance au responsable du traitement aux fins de la satisfaction des obligations incombant à ce dernier en vertu des articles 33 et 34 du règlement (UE) 2016/679.

### SECTION III : DISPOSITIONS FINALES

#### Clause 10 : Non-respect des clauses et résiliation

a) Sans préjudice des dispositions du règlement (UE) 2016/679 et/ou du règlement (UE) 2018/1725, en cas de manquement du sous-traitant aux obligations qui lui incombent en vertu des présentes clauses, le responsable du traitement peut donner instruction au sous-traitant de suspendre le traitement des données à caractère personnel jusqu'à ce que ce dernier se soit conformé aux présentes clauses ou jusqu'à ce que le contrat soit résilié. Le sous-traitant informe rapidement le responsable du traitement s'il n'est pas en mesure de se conformer aux présentes clauses, pour quelque raison que ce soit.

b) Le responsable du traitement est en droit de résilier le contrat dans la mesure où il concerne le traitement de données à caractère personnel conformément aux présentes clauses si :

1) le traitement de données à caractère personnel par le sous-traitant a été suspendu par le responsable du traitement conformément au point a) et le respect des présentes clauses n'est pas rétabli dans un délai raisonnable et, en tout état de cause, dans un délai d'un mois à compter de la suspension ;

2) le sous-traitant est en violation grave ou persistante des présentes clauses ou des obligations qui lui incombent en vertu du règlement (UE) 2016/679 et/ou du règlement (UE) 2018/1725 ;

3) le sous-traitant ne se conforme pas à une décision contraignante d'une juridiction compétente ou de l'autorité de contrôle compétente/des autorités de contrôle compétentes concernant les obligations qui lui incombent en vertu des présentes clauses ou du règlement (UE) 2016/679 et/ou du règlement (UE) 2018/1725.

c) Le sous-traitant est en droit de résilier le contrat dans la mesure où il concerne le traitement de données à caractère personnel en vertu des présentes clauses lorsque, après avoir informé le responsable du traitement que ses instructions enfreignent les exigences juridiques applicables conformément à la clause 7.1, point b), le responsable du traitement insiste pour que ses instructions soient suivies.

d) À la suite de la résiliation du contrat, le sous-traitant supprime, selon le choix du responsable du traitement, toutes les données à caractère personnel traitées pour le compte du responsable du traitement et certifie auprès de celui-ci qu'il a procédé à cette suppression, ou renvoie toutes les données à caractère personnel au responsable du traitement et détruit les copies existantes, à moins que le droit de l'Union ou le droit national n'impose de les conserver plus longtemps. Le sous-traitant continue de veiller à la conformité aux présentes clauses jusqu'à la suppression ou à la restitution des données.

---

## ANNEXE I : Liste des parties

**Responsable du traitement**

1. Nom : [raison sociale du Client]
   Adresse : [adresse]
   Nom, fonction et coordonnées de la personne de contact : [nom, fonction, e-mail]
   Délégué à la protection des données, le cas échéant : [nom, e-mail, ou « aucun »]
   Signature et date d'adhésion : signature du devis n° [n°] et de ses conditions contractuelles, le [JJ/MM/AAAA]

**Sous-traitant**

1. Nom : [nom], entrepreneur individuel (EI), SIRET [n°]
   Adresse : [adresse]
   Nom, fonction et coordonnées de la personne de contact : [nom], prestataire, [e-mail]
   Délégué à la protection des données : aucun (non requis)
   Signature et date d'adhésion : émission du devis n° [n°], le [JJ/MM/AAAA]

## ANNEXE II : Description du traitement

> Garde la variante de l'offre du devis, supprime les autres.

Seule s'applique la variante correspondant à l'offre indiquée au devis. Les autres variantes, si elles figurent au document, sont sans effet.

### Variante A : mission d'infrastructure

- **Catégories de personnes concernées** : [utilisateurs et clients du service du Client ; salariés du Client titulaires d'un compte ; autres, à préciser].
- **Catégories de données à caractère personnel traitées** : les données présentes dans les systèmes sur lesquels le sous-traitant intervient, notamment [identité, coordonnées, données de compte, journaux techniques contenant des adresses IP ; à préciser].
- **Données sensibles traitées** : aucune. Le Client a déclaré, conformément au §16 bis des CGV, que la mission ne porte sur aucune donnée sensible. [Sinon : décrire les données et les garanties appliquées.]
- **Nature du traitement** : accès technique aux systèmes du Client (lecture, sauvegarde, migration, configuration) dans le seul cadre des opérations décrites au devis, sans extraction de données hors des systèmes du Client.
- **Finalité** : exécution de la mission décrite au devis n° [n°].
- **Durée du traitement** : de la formation du contrat à la réception, augmentée de la période de garantie de [30] jours pour les seules corrections. Accès révoqués à la fin de cette durée.

### Variante B : refonte de site internet

- **Catégories de personnes concernées** : visiteurs du site qui utilisent le formulaire de contact ; personnes dont le nom ou l'image figure dans les contenus du site repris [à préciser].
- **Catégories de données à caractère personnel traitées** : données envoyées par le formulaire de contact (nom, adresse e-mail, message) pendant les tests et la mise en ligne ; noms et images présents dans les contenus fournis par le Client.
- **Données sensibles traitées** : aucune. Le formulaire ne demande aucune donnée sensible.
- **Nature du traitement** : reprise des contenus du site, paramétrage du formulaire de contact sur les comptes du Client, tests d'envoi.
- **Finalité** : exécution de la refonte décrite au devis n° [n°].
- **Durée du traitement** : de la formation du contrat à la mise en ligne, augmentée de la période de garantie de [30] jours. Aucune donnée du formulaire n'est conservée par le sous-traitant.

### Variante C : mise en place d'un environnement d'intelligence artificielle

- **Catégories de personnes concernées** : le Client et ses salariés ; les correspondants du Client dont les messages, rendez-vous ou notes figurent dans les outils connectés (clients, prospects, fournisseurs, partenaires).
- **Catégories de données à caractère personnel traitées** : identité, coordonnées et contenu des échanges présents dans [la messagerie, l'agenda, l'outil de notes] du Client.
- **Données sensibles traitées** : aucune. Aucune donnée de santé ni aucune information couverte par un secret professionnel n'est traitée, conformément au §16 bis des CGV. [Si le Client reçoit de tels messages : décrire le paramétrage qui les exclut.]
- **Nature du traitement** : configuration de l'assistant d'intelligence artificielle du Client dans son propre compte et test des tâches sur ses outils réels, pendant la visio d'installation et le point d'ajustement, en présence du Client ou avec son accord écrit. Les tâches sont construites et testées au préalable sur des données fictives. Aucune donnée réelle n'est copiée hors des outils du Client.
- **Finalité** : mise en place des tâches décrites au devis n° [n°].
- **Durée du traitement** : de la visio d'installation à la fin du point d'ajustement, au plus [30] jours après l'installation. Accès révoqués à la fin de cette durée.

## ANNEXE III : Mesures techniques et organisationnelles

**Mesures de sécurité du sous-traitant**

- **Accès** : accès nominatifs créés par le Client, limités aux droits nécessaires à la mission ; le sous-traitant ne détient jamais les identifiants d'administration principaux ; accès révoqués par le Client à la fin de la durée du traitement, avec confirmation écrite.
- **Authentification** : authentification à deux facteurs sur tous les comptes du sous-traitant utilisés pour la mission.
- **Secrets** : stockés dans un gestionnaire de mots de passe chiffré ; jamais transmis par messagerie ni stockés dans un dépôt de code.
- **Poste de travail** : disque chiffré, mises à jour de sécurité appliquées sous 30 jours, compte d'administration séparé du compte d'usage courant, verrouillage automatique de session.
- **Minimisation** : aucune copie ni export de données à caractère personnel hors des systèmes du Client ; tests sur données fictives chaque fois que possible.
- **Intelligence artificielle du sous-traitant** : le service d'intelligence artificielle que le sous-traitant utilise pour son propre travail ne reçoit que le code, la configuration, les contenus déjà publics du Client et les informations que celui-ci fournit pour cadrer la mission. Les journaux, bases de données, exports et messageries du Client ne lui sont transmis que si le Client l'a autorisé par écrit, au devis ou ultérieurement, et à condition que ce service figure à l'annexe IV.
- **Intégrité et disponibilité** : aucune modification d'un système du Client sans sauvegarde vérifiée et restauration testée ; intervention sur environnement de test lorsqu'il existe, sinon sur une fenêtre convenue par écrit avec plan de retour arrière.
- **Traçabilité** : journal d'intervention tenu pendant la mission et remis au Client.
- **Conservation** : aucune donnée du Client conservée au-delà de la durée du traitement, hors journaux d'intervention expurgés.

**Assistance au responsable du traitement**

- **Demandes des personnes concernées** : transmises au Client dans un délai de [2] jours ouvrés, sans y répondre directement.
- **Violation de données** : notification au Client dans un délai de [24] heures après en avoir pris connaissance, par e-mail au contact de l'annexe I, avec les éléments de la clause 9.2 disponibles à ce moment.
- **Analyse d'impact et article 32** : informations techniques sur les opérations réalisées, fournies sur demande pendant la durée du traitement.

## ANNEXE IV : Liste de sous-traitants ultérieurs

Le responsable du traitement a autorisé le recours aux sous-traitants ultérieurs suivants : **aucun**.

> Si le client a coché l'autorisation d'IA sur la page de signature des conditions, remplace « aucun » par : « Anthropic PBC, [adresse indiquée sur anthropic.com/legal], États-Unis ; service : API Claude, analyse des données autorisées sur la page de signature des conditions contractuelles ; transferts hors de l'Union encadrés par l'accord de traitement des données d'Anthropic. »

Les services que le Client souscrit lui-même, à son nom (fournisseur d'intelligence artificielle, messagerie, agenda, outil de notes, hébergeur, service de formulaire), relèvent de ses propres contrats avec leurs éditeurs (§16 ter des CGV). Ils ne sont pas des sous-traitants ultérieurs du sous-traitant.

---

## Dispositions complémentaires

Ajoutées conformément à la clause 2, point b), elles ne contredisent pas les clauses.

1. Le présent accord est rattaché au devis et aux conditions générales de vente cités en tête. Les conditions générales s'appliquent à tout ce que les clauses ne règlent pas ; en cas de contradiction, les clauses prévalent (clause 4).
2. Le présent accord prend effet à la signature du devis auquel il est annexé et, en tout état de cause, avant tout accès du sous-traitant à des données à caractère personnel du responsable du traitement.

---

<details>
<summary><b>Avant de signer</b> <i>(checklist, à supprimer avant envoi)</i></summary>

- [ ] Annexe II : une seule variante gardée, crochets remplis, durée cohérente avec le planning du devis
- [ ] Annexe III vraie chez toi aujourd'hui : disque chiffré, compte admin séparé, mises à jour sous 30 jours, verrouillage de session (durcissement du poste : content-ops#36), double authentification partout (content-ops#33), gestionnaire de mots de passe
- [ ] Aucun assistant d'IA à toi sur des données personnelles du client (Claude Code compris) : si tu en as besoin, il devient un sous-traitant ultérieur à inscrire en annexe IV avec l'accord écrit du client, et c'est un transfert hors UE à encadrer (clause 7.8)
- [ ] Données sensibles : déclaration du client reçue (§16 bis des CGV)
- [ ] Devis et conditions contractuelles signés avant tout accès, accord dans le PDF des conditions
- [ ] Une copie signée gardée pendant toute la mission et au moins [5] ans après (preuve en cas de contrôle) [à vérifier]

</details>
