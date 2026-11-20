# Audit : <ce qui se passe> (<issue Nightwatch ou ticket>)

_<Source>, relevée le <YYYY-MM-DD>. Back lu sur la prod (`origin/main`, `<commit>`). Données prod : comptages et identifiants seulement._

## Reprise

- **État au <YYYY-MM-DD>** : <où on en est>.
- **Erreur** : <lien de l'issue ou du ticket>.
- **Branche** : `audit/esm-<sujet>`, créée depuis `origin/develop` (`<commit>`).
- **Résultats prod** : `queries/<requête>.<YYYY-MM-DD>.csv`, non versionnés, à copier dans `~/Work/Liberlo/Audit-results/<sujet>/queries/`.
- **Relancer** : <les requêtes, les vérifications>.

À faire :

1. <…>

Points ouverts :

1. <…>

## Erreur

<Ce qui est observé, la question posée, le périmètre.>

## Cause

<Où ça casse, où la donnée est écrite, pourquoi maintenant.>

## Constats prod

<Chiffres datés, tirés des requêtes.>

## Correctif

Pistes, rien n'est fait :

- <…>

## Requêtes

`SELECT` seulement, comptages et identifiants. Mêmes filtres que le code : <comptes de test exclus, soft delete ignoré>. Syntaxe validée sur la base locale le <YYYY-MM-DD>.

| Fichier                                  | Ce qu'elle dit |
|------------------------------------------|----------------|
| [01-<objet>.sql](queries/01-<objet>.sql) | <…>            |
