# Devis n° [n°]

> **Pourquoi ce doc :** ton offre chiffrée qui, signée « bon pour accord », **devient le contrat**. Le point de départ du cycle.
> Proposition commerciale (devis descriptif) : la page 1 donne la décision (prix, total, acompte), les pages suivantes le détail (périmètre, livrables, planning), la dernière page l'engagement (rappel des montants et signature).
> **Une fois signée "bon pour accord", elle a valeur contractuelle : c'est LE contrat.** Soigne le périmètre exclu et les critères d'acceptation, c'est ce qui évite les litiges.
> ⚠️ Pas un conseil juridique. Les mentions dépendent de ton statut (micro-entreprise, TVA) et du type de client (B2B/B2C) : vérifie l'à-jour sur service-public.fr / URSSAF (voir `SOURCES.md`).
> **Travaille sur une copie, jamais sur ce fichier.** `cp devis.md ~/Documents/clients/x/devis-2026-001.md`, puis remplis la copie.
> Remplace les `[crochets]`. Garde les rubriques utiles, supprime le reste. Laisse les lignes `>` : elles ne partent pas au PDF. Les lignes `<!-- saut de page -->` non plus : `md2pdf.sh` en fait des sauts de page.
> **Deux PDF, signés dans le même envoi de signature électronique**, une signature obligatoire sur chacun :
> 1. ce devis : `scripts/utils/md2pdf.sh devis-N.md` ;
> 2. les conditions contractuelles : CGV figées de la version en vigueur (copie remplie, par ex. `cgv-v1.0.md`, jamais le modèle vierge), accord de traitement des données rempli, page de signature (`acceptation.md`), séparés par des sauts de page : `{ cat cgv-v1.0.md; printf '\n<!-- saut de page -->\n\n'; cat dpa-N.md; printf '\n<!-- saut de page -->\n\n'; cat acceptation-N.md; } > conditions-N.md`, puis `scripts/utils/md2pdf.sh conditions-N.md`.
> `md2pdf.sh` avertit s'il reste des crochets visibles par le client.

| Prestataire | Client |
| --- | --- |
| [nom], [statut juridique], SIRET [n°] | [raison sociale], SIREN [n°] |
| [adresse] | [adresse] |
| [email] | Représenté par [nom, fonction] |

> SIREN du client : supprime-le s'il n'en a pas (association non déclarée, particulier). Jamais de téléphone : contact par e-mail seulement.

- **Date :** [JJ/MM/AAAA] · **Valable jusqu'au :** [JJ/MM/AAAA] ([30] jours)
- **Offre :** [infra / refonte de site / mise en place d'un environnement d'IA] (chapitre [A, B ou C] de la partie 2 des CGV)
- **Objet :** [la mission en une ou deux lignes]

## Récapitulatif

> Une ligne par élément facturé, libellé court : le détail (contenu, déclenchement, contrepartie d'un tarif) va au périmètre (§2). Une option retenue est une ligne `Option : …` ; un élément offert ou inclus garde sa ligne, avec « inclus » ou « offert » en prix.
> Mission infra facturée au jour : remplace le tableau par `| Prestation | Quantité | Prix unitaire HT | Total HT |`.

| Prestation | Prix HT |
| --- | --- |
| [prestation] | [€] |
| **Total** | **[€]** |

[mention de TVA]

**Échéancier**

| Échéance | Montant |
| --- | --- |
| Acompte de [40] % à la signature | [€] |
| Solde, [à la réception / avant la mise en ligne / avant l'appel d'installation] | [€] |

Paiement par virement, à 15 jours de la date de facture.

> L'échéancier reprend celui du chapitre de l'offre dans les CGV (partie 2). Écris toujours « acompte », jamais « arrhes » ni rien : une somme versée d'avance sans qualification compte comme des arrhes (service-public F10978), que le client peut abandonner pour se dégager.

### Options possibles, non incluses dans le total

> À remplir ou à supprimer : ce que le client peut ajouter plus tard, chiffré dès maintenant. Une option lue au moment de la décision se vend mieux qu'une relance trois mois après.

| Option | Ce qu'elle ajoute | Prix HT |
| --- | --- | --- |
| [option] | [contenu] | [€] |

## 1. Contexte et objectifs

> À remplir : le problème du client et ce que la mission doit résoudre.

## 2. Périmètre inclus

> À remplir : ce qui est couvert, découpé en lots assez fins pour ne laisser aucune ambiguïté. Chaque ligne du récapitulatif y a son détail.

- [Lot / fonctionnalité 1]
- [Lot / fonctionnalité 2]

## 3. Périmètre exclu

> À remplir : ce qui n'est pas inclus. C'est la liste qui prévient le plus de litiges. Tout ajout passe par un avenant.

- [Hors périmètre 1]
- [Hors périmètre 2]

## 4. Frais de services tiers

Les coûts de services tiers nécessaires à la mission, notamment hébergement, noms de domaine, licences et abonnements, **restent à la charge du Client et sont souscrits à son nom**. Le Prestataire ne les avance pas.

Tout déplacement sur site, s'il est demandé, fait l'objet d'une ligne séparée au récapitulatif.

## 5. Livrables

> À remplir : par livrable, ce que c'est, son format, qui le valide et sous quel délai.

| Livrable | Format | Validé par | Délai d'approbation |
| --- | --- | --- | --- |
| [livrable] | [ex. repo Git + doc] | [client] | [ex. 8 jours ouvrés] |

## 6. Critères d'acceptation

> À remplir : définition mesurable de « terminé » pour chaque livrable. C'est ce qui sera vérifié à la réception.

- [Critère 1, vérifiable]
- [Critère 2, vérifiable]

## 7. Prérequis et limites

> À remplir : ce que la mission suppose côté client, accès, environnements, données, interlocuteur. Si ça change, l'estimation change.

- [Prérequis / dépendance côté client]

## 8. Planning

> À remplir : jalons, dates ou délai, et les dépendances bloquantes.

| Jalon | Date / délai | Dépendance |
| --- | --- | --- |
| [jalon] | [date] | [dépend de …] |

## 9. Conditions

- **Modification :** tout changement de périmètre fait l'objet d'un avenant signé (article 1193 du code civil).
- **Conditions contractuelles :** les conditions générales de vente, **version [1.0] du [JJ/MM/AAAA]** (partie 1 et chapitre de l'offre indiquée en tête), et l'accord de traitement des données (article 28 du RGPD) font partie du contrat. Ils sont joints dans le document « Conditions contractuelles du devis n° [n°] », signé en même temps que le présent devis. Les CGV portent notamment la réception, la garantie, la **cession de propriété intellectuelle à paiement intégral**, le plafond de responsabilité, les pénalités de retard et les données sensibles (§16 bis).
- **Intelligence artificielle :** le Prestataire utilise un service d'intelligence artificielle sur le code, la configuration, les contenus publics du Client et les informations fournies pour cadrer la mission. Il n'y transmet ni les journaux, ni les bases de données, ni les exports, ni les messageries du Client, sauf autorisation donnée sur la page de signature des conditions contractuelles.

> **Citer la version des CGV est indispensable** : c'est ce qui prouve laquelle a été acceptée.

<!-- saut de page -->

## Bon pour accord

- **Montant total :** [€] HT ([mention de TVA])
- **Acompte de [40] % dû à la signature :** [€]
- **Solde :** [€], [échéance]

Le Client accepte le présent devis, ainsi que les conditions générales de vente (version [1.0] du [JJ/MM/AAAA]) et l'accord de traitement des données (article 28 du RGPD) joints dans les conditions contractuelles du devis n° [n°].

**Client :** [raison sociale], représenté par [nom, fonction]

**Date :**

**Signature**, précédée de la mention « Bon pour accord » :

> Les trois montants reprennent ceux du récapitulatif, sans autre calcul : un seul calcul, deux affichages.
> Toi, tu ne signes pas : ton devis envoyé est l'offre, la signature du client l'acceptation (article 1113 du code civil). Garde l'e-mail d'envoi comme preuve.
> **Signer à distance** (mail ou signature électronique), jamais chez le client : un devis signé sur place avec un professionnel de 5 salariés ou moins, pour un service hors de son activité principale, lui ouvre 14 jours de rétractation (art. L.221-3 du code de la consommation).

<details>
<summary><b>Mentions obligatoires FR, checklist</b> <i>(vérifie selon B2C / B2B et ton statut)</i></summary>

Source service-public F31144 (voir `SOURCES.md`). **Requis** pour un client particulier / service à la personne ; **fortement recommandé** en B2B.

- [ ] Date du devis
- [ ] Prestataire : nom, statut juridique, adresse, SIREN/SIRET
- [ ] Client : nom, adresse
- [ ] Description détaillée de chaque prestation
- [ ] Décompte : quantité/heures, prix horaire ou forfaitaire par ligne
- [ ] Taux de TVA + **total HT et TTC** (ou mention de franchise, voir ci-dessous)
- [ ] Ventilation des frais annexes (HT/TTC)
- [ ] Durée de validité de l'offre
- [ ] Date / délai d'exécution ou de livraison
- [ ] Somme versée d'avance qualifiée d'**acompte**, avec son montant
- [ ] **Micro-entreprise en franchise de TVA :** prix en HT + mention **"TVA non applicable, article 293 B du CGI"**.
- [ ] Conserver une copie **≥ 1 an**.

_Note : la mention manuscrite "devis reçu avant l'exécution des travaux" est une règle **BTP/travaux**, pas requise pour une prestation intellectuelle/logicielle. Un "bon pour accord" signé suffit._

</details>

<details>
<summary><b>Exemple (générique, à supprimer)</b></summary>

**Mission :** mise en place d'un pipeline CI/CD + monitoring pour l'app [X].

- **Récapitulatif :** pipeline CI/CD 3 500 €, infra as code staging + prod 1 500 €, dashboards et alertes 1 000 €, total 6 000 € HT.
- **Échéancier :** acompte de 40 % à la signature (2 400 €), solde à la réception sans réserve (3 600 €), paiement à 15 jours.
- **Périmètre inclus :** pipeline GitHub Actions (lint/test/build/deploy), infra as code Terraform (staging + prod), dashboards + alertes.
- **Périmètre exclu :** développement applicatif, migration de données, astreinte 24/7 (→ voir contrat de maintenance séparé).
- **Critère d'acceptation :** un push sur `main` déploie en staging en < 10 min, rollback documenté testé une fois, alerte qui se déclenche sur un test de charge.
- **Micro-entreprise :** "TVA non applicable, article 293 B du CGI".

</details>
