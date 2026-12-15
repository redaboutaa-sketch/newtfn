# Sources de `/llms.txt` — techformanord.fr

Vérification du **2026-12-15** sur le site en production (commit servi `2d36549`, `/version.txt`). Chaque URL retenue
répond 200 en HTTPS sans redirection, sans authentification ni cookie, avec `index, follow` et une canonique égale à
elle-même. L'exemple https://cables-solaires.com/llms.txt a répondu 403 depuis le serveur : format repris de
https://llmstxt.org/ uniquement.

## Affirmations

| Affirmation du fichier | Source publique |
|---|---|
| Organisme de formation professionnelle installé à Vendeville, au sud de Lille | `/about-us/` (présentation), `/informations-pratiques/` |
| Formations aux métiers de l'automobile : maintenance et diagnostic, carrosserie et peinture, commerce VN/VO, reconversion | `/about-us/`, `/formations/automobile/`, `/services/` |
| Orientation vers trois sites distincts (IA, esthétique, formations en ligne) | `/` (quatre cartes), `/mentions-legales/` § Sites liés |
| Formations automobile en présentiel à Vendeville ; tarif sur devis | `/formations/automobile/` § Modalités |
| Qualiopi délivrée au titre des actions de formation | `/qualite/`, `/about-us/` |
| Qualiopi ne certifie pas le contenu d'une formation et ne la rend pas finançable à elle seule | `/qualite/` § À ne pas confondre |
| Aucune prise en charge acquise avant l'accord écrit du financeur | `/financer-sa-formation/` |
| Référent handicap : étude des adaptations avant l'inscription | `/accessibilite-handicap/` |
| Modules maintenance : outil de diagnostic, climatisation, freinage, amortisseurs | `/services/`, `/service/maintenance/` |
| Parcours de reconversion mécanicien service rapide et aide carrossier | `/infinite-grid-col-2/` |
| Entreprises : ateliers, garages, concessions, carrosseries | `/entreprises/` |
| iatechformanord.fr : pôle intelligence artificielle de Tech Formation Nord | `/mentions-legales/` § Sites liés |
| maisonbeauxlieux.com : formations esthétiques et location d'espaces de Maison Beauxlieux | `/mentions-legales/` § Sites liés |
| trainingforme.fr : formations en ligne | `/`, `/mentions-legales/` § Sites liés |
| Chaque site lié a ses propres mentions et conditions | `/mentions-legales/` § Sites liés |

## Volontairement omis

- Adresse postale complète, téléphone, e-mail, horaires : lisibles sur `/contact-us/` et `/informations-pratiques/`.
  Le numéro de voie diffère entre ce site (« 21 rue de Faches ») et maisonbeauxlieux.com (« 21 Bis ») : écart connu,
  à ne pas harmoniser d'office (`AGENTS.md`).
- Numéros de certificat, de déclaration d'activité, SIREN, dates de validité : lisibles sur `/qualite/` et
  `/mentions-legales/`.
- Durées des parcours, nombre de modules, effectifs minimaux, délais : volatils, lisibles sur les pages liées.
- `/tech-formation-nord/` et `/acceuil/` : pages d'entrée redondantes avec l'accueil et la présentation du pôle
  (le devenir de `/tech-formation-nord/` reste à décider) ; `/plan-du-site/` : sans apport pour ce guide.
- La formulation « formations esthétiques dispensées sous la certification de Tech Formation Nord » de
  `/mentions-legales/` n'est pas reprise : le périmètre exact par formation est à confirmer côté Maison Beauxlieux.

## Liens externes

`https://iatechformanord.fr/`, `https://maisonbeauxlieux.com/` et `https://trainingforme.fr/` répondent 200 (2026-12-15).
Les pages de trainingforme.fr déclarent encore `academy.iatechformanord.fr` comme canonique : le lien suit le domaine
affiché par ce site, sans présumer de la migration.
