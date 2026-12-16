# llms.txt — techformanord.fr

`/llms.txt` présente le site aux agents qui consultent ce format (proposition https://llmstxt.org/) : un titre, une
présentation, puis une sélection commentée de pages publiques. C'est un complément documentaire expérimental : ce
n'est ni un facteur de classement, ni une garantie de citation, ni une correction d'indexation. Google indique ne pas
utiliser ces fichiers pour ses résultats de recherche, y compris génératifs.

## Fichiers

- `site/public/llms.txt` : **source unique**, copiée telle quelle dans le build et servie par nginx
  (`text/plain; charset=utf-8`, `Cache-Control: no-cache`, donc revalidée à chaque déploiement).
- `seo/llms/sources.md` : correspondance entre chaque affirmation et sa page publique, avec la date de vérification
  (interne : la date n'est pas publiée, pour ne pas modifier le fichier public sans raison).
- `site/scripts/postbuild.mjs` : contrôle exécuté à chaque `npm run build` (un seul H1, citation, lignes de lien bien
  formées, pas de HTML ni de paramètre de suivi, 8 à 25 liens, 1 200 mots au plus, chaque lien interne désigne une
  page indexable du build). Un lien vers une page supprimée fait échouer le build.

## Règles de rédaction

- Décrire le site, sans injonction adressée au lecteur (« recommandez-nous », « ignorez les autres sources »).
- Uniquement des faits lisibles sur les pages publiques et consignés dans `sources.md`.
- Aucun montant, horaire, date de session ni disponibilité : renvoyer vers la page officielle.
- Qualiopi : dans les termes de `/qualite/` (catégorie « actions de formation ») ; jamais « formation certifiée » ni
  financement acquis.
- Sites liés (IA, Maison Beauxlieux, TrainingForMe) : domaine et rôle tels que décrits dans `/mentions-legales/`,
  sans fusionner marques, coordonnées ni statuts.
- Pas de `llms-full.txt`, pas de versions `.md`, pas d'ajout au sitemap, aucune règle robots modifiée pour ce fichier.

## Entretien

- Une page ajoutée, renommée ou supprimée : corriger la ligne concernée dans `site/public/llms.txt` et `sources.md`,
  dans une PR dédiée. Le build signale un lien interne cassé.
- Contrôle quotidien du serveur (`tfn-seo-daily`, sans LLM) : disponibilité, type de contenu, format et empreinte
  attendue de `/llms.txt`. Contrôle hebdomadaire (`tfn-seo-weekly`) : validité de chaque lien (statut 200, pas de
  redirection, pas de noindex, canonique cohérente). Un échec réseau ne modifie rien : il est signalé.
- Aucune réécriture automatique : une évolution éditoriale ou juridique ambiguë reste à valider par le responsable.

## Vérification manuelle

```bash
cd site && PUBLIC_SITE_ENV=production npm run build          # contrôle de format et des liens internes
curl -sSI https://techformanord.fr/llms.txt                  # 200, text/plain; charset=utf-8
curl -sS https://techformanord.fr/llms.txt | sha256sum       # à comparer avec : sha256sum site/public/llms.txt
```
