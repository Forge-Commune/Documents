# Notes de révision des statuts

*15 octobre 2026 — analyse de la première version (`historique/statuts-v1.md`)
et justification des changements apportés dans [`statuts.md`](statuts.md).
Ce n'est pas un conseil juridique : les points marqués ⚠️ méritent une
validation par un juriste, une fédération d'associations ou le service des
impôts (rescrit).*

## 1. Diagnostic de la première version

La v1 était solide sur la forme (structure classique loi 1901, clauses de
conflit d'intérêts, protection des communs à la dissolution). Mais elle avait
été écrite **pour Rouages**, pas pour l'association que tu décris :

| Problème | Conséquence | Correction |
|---|---|---|
| L'objet décrivait surtout Rouages (lisibilité des institutions) | L'association n'aurait pas pu porter d'autres projets sans modifier ses statuts | Objet général : logiciels libres, contenus éducatifs, données ouvertes. **Aucun projet n'est cité** ni dans les statuts ni dans le règlement intérieur (v5) : c'est un portefeuille évolutif, publié sur le site |
| La mission se limitait à produire des communs | Ne couvrait pas le rôle d'intermédiaire financier | **v3** : partenariats, recherche et gestion de subventions, financement de communs portés par l'association **ou par des tiers** (art. 2 et 4), encadré par l'article 17 |
| L'accompagnement des porteurs de projets n'apparaissait pas | Pas de base pour conseiller ou incuber | **v4** : « accompagne, conseille et fait émerger » des projets (art. 2, point 4 ; art. 4) |
| La priorité entre communs et partenaires n'était pas écrite | Un partenaire commercial aurait pu peser sur les développements | **v5** : les communs priment, même au détriment d'un partenaire (art. 3, point 5) ; l'association reste seule maîtresse des développements (art. 16) |
| L'autonomie de décision était implicite | Un financeur aurait pu prétendre orienter l'association | **v4** : l'association décide seule de ses orientations, des projets soutenus et de l'emploi de ses ressources (art. 3, point 4) |
| Aucune mention du **financement des contributeurs**, pourtant raison d'être de l'association | Rémunérer des développeurs aurait été hors objet, et risqué fiscalement | Nouvel **article 17 — Rétribution des contributions** |
| Aucune mention de l'**éducation** | Perte d'un argument fort pour la reconnaissance d'intérêt général (caractère éducatif) | Objet élargi (art. 2, points 3 et 4) |
| Règles éditoriales propres à Rouages (« pas d'opinion », nommer des personnes physiques…) gravées dans les statuts | Inadaptées aux autres projets ; mélangeaient l'association et un projet | Supprimées. Les projets accompagnés sont **indépendants** et gardent leurs propres règles (art. 3) ; elles n'apparaissent ni dans les statuts ni dans le règlement intérieur |
| Nom « Forge des communs » | Incohérent avec le domaine `forgecommune.fr` et l'organisation GitHub | Nom aligné : **Forge Commune** |
| Directeur de publication « ou une autre personne désignée » | Pour une personne morale, la loi désigne le représentant légal (art. 93-2 de la loi du 29 juillet 1982) | Le président est directeur de publication ; possibilité de codirecteur / responsable de rédaction par projet |
| « Gestion désintéressée » sans nuance | Bloquait toute rémunération d'un administrateur, y compris pour du travail de développement | Article 18 réécrit (voir § 3) |
| Pas d'exercice comptable, pas de transparence financière | Attendu par les financeurs publics et les mécènes | Article 12 |
| Pas de clause sur les droits d'auteur du travail rémunéré | Un prestataire ou un auteur reste titulaire de ses droits sans écrit | Article 19, 2e alinéa |
| Quorum, vacance au CA, appel de la radiation, membres d'honneur absents | Statuts incomplets | Ajoutés |

## 2. Le cœur du projet : payer les contributeurs

Rémunérer des personnes est tout à fait possible pour une association loi
1901. Ce qui compte :

1. **Un travail effectif payé à sa valeur**, jamais une redistribution des
   excédents (sinon l'association devient lucrative).
2. **Des règles publiques et ouvertes à tous**, membres ou non. Une
   association qui ne financerait qu'un petit groupe fermé de développeurs
   serait considérée comme agissant « au profit d'un cercle restreint de
   personnes » et perdrait l'intérêt général (donc les reçus fiscaux).
3. **La bonne forme juridique** selon la personne :

| Forme | Pour qui | Points d'attention |
|---|---|---|
| Contrat de travail (CDD, CDI, temps partiel) | Contributeur régulier, encadré | Charges sociales (~45 %), mais simple et protecteur. Les droits sur les **logiciels** créés par un salarié reviennent à l'employeur (art. L113-9 CPI) ; pas pour les autres œuvres → clause de cession |
| Prestation facturée | Freelance, micro-entrepreneur | ⚠️ Risque de requalification en salariat s'il y a lien de subordination (horaires, ordres, contrôle). Cession de droits écrite obligatoire |
| Droits d'auteur | Auteurs de contenus éducatifs, illustrateurs | Régime des artistes-auteurs (URSSAF) ; contrat de cession conforme à l'art. L131-3 CPI |
| Bourses, primes à la contribution (« bounties ») | Contributeurs ponctuels | ⚠️ Traitement social et fiscal à vérifier : un paiement régulier sans cadre ressemble vite à du salariat déguisé |

**Recommandation** : commencer par la prestation (pour les contributeurs déjà
indépendants) et le contrat de travail à temps partiel, avec un barème public
par type de tâche, décidé par un comité de rétribution dont le bénéficiaire
est exclu.

### Financer des projets portés par des tiers

Depuis la v3, l'association peut financer des communs qu'elle ne porte pas
elle-même. C'est utile, mais deux règles protègent sa capacité à délivrer des
reçus fiscaux :

- ⚠️ **Pas de « boîte aux lettres »** : une association qui se contente de
  reverser des dons à un tiers choisi par le donateur ne peut pas émettre de
  reçu. Elle doit décider elle-même, selon ses critères, quels projets elle
  soutient, et contrôler l'emploi des fonds. D'où l'article 17 : critères
  publiés, convention avec chaque projet, justificatifs, contrôle.
- Les fonds sont versés **aux personnes qui font le travail** (contrat,
  facture, droits d'auteur), ou à une structure d'intérêt général qui porte
  le projet ; jamais à une entreprise sans contrepartie de travail.
- Pour les subventions, l'association est **responsable de leur emploi**
  devant le financeur (compte rendu financier, art. 10 de la loi du 12 avril
  2000) même quand le travail est fait par d'autres.

## 3. ⚠️ Si tu es à la fois fondateur, administrateur et développeur payé

C'est le point le plus délicat. La gestion désintéressée (condition pour
délivrer des reçus fiscaux et échapper aux impôts commerciaux) suppose que
**les dirigeants** — membres du conseil d'administration et du bureau — ne
soient pas rémunérés, quelle que soit la forme du paiement. Trois voies :

1. **Tolérance fiscale** : un dirigeant peut être rémunéré jusqu'aux **3/4
   du SMIC** brut mensuel sans remettre en cause le caractère désintéressé. Le
   plafond compte **tout** ce que l'association lui verse, y compris pour du
   développement sans rapport avec son mandat.
2. **Article 261-7-1°-d du CGI** : rémunération au-delà, possible seulement
   si les **ressources propres** (hors subventions publiques), en moyenne sur
   trois exercices, dépassent 200 000 € (un dirigeant), 500 000 € (deux) ou
   1 000 000 € (trois). Il faut aussi une clause statutaire, un vote aux deux
   tiers hors sa présence et un commissaire aux comptes. Impossible avant la
   **quatrième année** d'existence. L'article 18 contient cette clause en **option**.
3. **Ne pas siéger au conseil** : rester membre fondateur, être salarié ou
   prestataire, et laisser le conseil à d'autres personnes de confiance. Un
   salarié peut assister au conseil avec voix consultative. L'administration
   admet même, en principe, que des salariés y siègent s'ils ne dépassent pas
   le quart des membres, n'ont pas un rôle prépondérant et ne sont pas au
   bureau. ⚠️ Attention à la
   « direction de fait » : si tu décides de tout sans mandat, l'administration
   peut te considérer comme dirigeant quand même.

Source : [BOI-IS-CHAMP-10-50-10-20](https://bofip.impots.gouv.fr/bofip/2358-PGP.html/identifiant=BOI-IS-CHAMP-10-50-10-20-20170607),
§ 100 à 450, consulté le 27 décembre 2026. L'article 261 du CGI est en cours
de transfert vers un autre code (ordonnance du 17 décembre 2025) : vérifier la
référence avant de signer les statuts.

**Projets ayant une exploitation commerciale.** Un commun soutenu peut être
exploité commercialement par un tiers, sous licence non exclusive.
L'association ne finance que ce qui est publié sous licence libre, et décide
seule des développements, même s'ils desservent l'exploitant (art. 3,
point 5, et art. 16). Si tu as un intérêt dans un exploitant, tu te retires
des décisions qui le concernent : un argument de plus pour la voie 3.

`[À DÉCIDER]` : la voie 3 est la plus sûre au démarrage ; la voie 1 est
possible si la rémunération reste modeste.

## 4. Reçus fiscaux et mécénat

Pour que les donateurs bénéficient de la réduction d'impôt (66 % pour les
particuliers, art. 200 CGI ; 60 % pour les entreprises, art. 238 bis CGI),
l'association doit être d'**intérêt général** : activité non lucrative,
gestion désintéressée, pas de cercle restreint, et un caractère notamment
**éducatif, scientifique ou culturel**. Le logiciel libre seul n'entre pas
clairement dans ces catégories ; la dimension éducative et la diffusion des
connaissances ajoutées à l'objet renforcent le dossier.

⚠️ **Demander un rescrit fiscal** (art. L80 C du livre des procédures
fiscales) avant d'émettre le premier reçu : l'administration a six mois pour
répondre. Délivrer sciemment des reçus irréguliers expose à une amende dont le
taux est celui de la réduction d'impôt en cause (soit 66 % ou 60 % dans les
cas ci-dessus), appliqué aux sommes indûment mentionnées (art. 1740 A CGI). Les associations qui émettent des reçus doivent
aussi déclarer chaque année le montant des dons reçus.

Les prestations et conventions avec des entreprises (art. 16) sont des
activités potentiellement lucratives : si elles deviennent importantes, il
faudra les sectoriser ou vérifier la franchise des impôts commerciaux.

## 5. Prochaines étapes

- [ ] Trancher les `[À DÉCIDER]` des statuts (nom, siège, taille du CA, durée
      des mandats, quorum, adhésion libre ou agrément, voie du § 3)
- [ ] Faire relire les statuts (juriste, fédération ou maison des
      associations)
- [ ] Compléter le [règlement intérieur](../reglement-interieur/reglement-interieur.md),
      notamment le barème de rétribution et les licences par défaut
- [ ] Tenir l'assemblée constitutive (au moins deux personnes) et rédiger
      son procès-verbal
- [ ] Déclarer l'association en ligne (service-public.fr, « e-Création ») ;
      publication au JOAFE
- [ ] Demander un numéro SIREN à l'INSEE (nécessaire pour les subventions et
      l'embauche)
- [ ] Ouvrir un compte bancaire, souscrire une assurance responsabilité civile
- [ ] Déposer une demande de rescrit fiscal (§ 4)
- [ ] Publier le site [forgecommune.fr](https://forgecommune.fr)
