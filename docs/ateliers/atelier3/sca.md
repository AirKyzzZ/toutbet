# Étape 2 : dépendances, licences et SBOM

Premier scan le 2026-11-25, refait le 2026-12-02 pour le rapport, avec `semgrep ci --supply-chain` sur `main`. Les résultats sont envoyés sur Semgrep Cloud, onglet Supply Chain (projet `local_scan/toutbet` de l'organisation). Sorties brutes : [`sca/semgrep-ci-supply-chain.txt`](sca/semgrep-ci-supply-chain.txt) (25/11) et [`sca/semgrep-ci-supply-chain-2026-12-02.txt`](sca/semgrep-ci-supply-chain-2026-12-02.txt).

## Vulnérabilités

| Date | Outil | Base | Dépendances | Règles | Résultat |
|---|---|---|---|---|---|
| 2026-11-25 | Semgrep Supply Chain 1.186.0 | Semgrep | 80 (`uv.lock`) | 19 138 | 0 vulnérabilité, 0 paquet malveillant |
| 2026-12-02 | Semgrep Supply Chain 1.186.0 | Semgrep | 80 (`uv.lock`) | 19 221 : 12 150 paquets malveillants, 4 855 basiques, 2 216 avec atteignabilité | 0 vulnérabilité, 0 paquet malveillant |
| 2026-12-02 | `pip-audit` 2.10.1, `--require-hashes` | OSV / PyPA Advisory DB | 77 (export de `uv.lock`, tous groupes, sans `toutbet`) | | 0 vulnérabilité ([`sca/pip-audit.json`](sca/pip-audit.json)) |

Deux bases différentes, même résultat. `pip-audit` sert de contre-vérification : il ne dépend pas du compte Semgrep et pourrait tourner en CI sans jeton.

### Comment on priorise

Dans cet ordre :

1. **Exploitée ou non.** Une CVE du catalogue KEV de la CISA, ou avec un exploit public, passe en tête quel que soit son score.
2. **EPSS.** Probabilité d'exploitation dans les 30 jours (FIRST). Au-dessus de 10 %, on corrige dans la journée. En dessous, l'atteignabilité départage d'abord, puis l'EPSS. Le cours le dit : « EPSS ≠ tout, tout de suite ».
3. **Atteignabilité.** Semgrep dit si notre code appelle la fonction vulnérable. Une CVE atteignable passe avant une CVE critique jamais appelée.
4. **Production ou outillage.** Les 46 paquets des groupes `dev`, `e2e` et `load` ne sont pas dans l'image Docker (`uv sync --no-dev`), donc ils passent après.

Dependabot ouvre la PR de correction, la CI la valide avant la fusion.

### La méthode appliquée à de vraies CVE

Aucune vulnérabilité ouverte, donc rien à classer aujourd'hui. Pour montrer que la méthode tient, on l'a appliquée aux CVE publiées sur nos dépendances de production et déjà corrigées dans les versions de `uv.lock`. EPSS du 2026-12-01, catalogue KEV du 2026-11-30, versions corrigées d'après OSV.

| Rang | CVE | Paquet (corrigé en) | Nous | EPSS (centile) | KEV | Atteignable chez nous ? | Décision si on était exposés |
|---|---|---|---|---|---|---|---|
| 1 | CVE-2026-48710, en-tête `Host` non validé, `request.url.path` différent du chemin routé | starlette (1.0.1) | 1.10.0 | 74 % (99,5e) | oui, depuis le 2026-09-02 | oui : `deposits.py`, `stakes.py` et `withdrawals.py` calculent l'empreinte d'idempotence avec `request.url.path`. Atténué par `TrustedHostMiddleware`, qui rejette un `Host` hors liste | corriger dans l'heure, même atténuée |
| 2 | CVE-2025-43859, corps chunked malformé accepté (request smuggling) | h11 (0.16.0) | 0.16.0 | 0,6 % (50e) | non | oui en théorie : uvicorn s'appuie sur h11 à chaque requête. Caddy devant réécrit les requêtes | dans la semaine |
| 3 | CVE-2024-53861, `iss` comparé par sous-chaîne | PyJWT (2.10.1) | 2.15.1 | 0,8 % (59e) | non | atteignable, peu exploitable : `security/tokens.py` passe `issuer` à `jwt.decode`, mais il faut déjà un jeton signé avec notre secret | dans la semaine |
| 4 | CVE-2024-12797, OpenSSL embarqué dans les wheels | cryptography (44.0.1) | 50.0.2 | 1,9 % (80e) | non | non : la faille touche l'authentification TLS par clé publique brute, on ne fait pas de TLS avec cryptography | version suivante, PR Dependabot normale |
| 5 | CVE-2026-48526, clé publique JWK acceptée comme secret HMAC | PyJWT (2.13.0) | 2.15.1 | 0,4 % (39e) | non | non : on signe en HS256 avec un secret, sans `PyJWK` ni `PyJWKClient` | PR Dependabot normale |
| 6 | CVE-2026-54283, limites de `request.form()` ignorées en `x-www-form-urlencoded` | starlette (1.3.1) | 1.10.0 | 0,4 % (38e) | non | non : l'API ne lit que du JSON, aucun `Form` | PR Dependabot normale |
| 7 | CVE-2026-69247, oracle de Bleichenbacher sur PKCS#7 EnvelopedData | cryptography (50.0.0) | 50.0.2 | 0,2 % (12e) | non | non : pas de PKCS#7 dans le code | PR Dependabot normale |

Le classement ne suit pas le score CVSS. La faille Starlette est au KEV avec un EPSS de 74 % : elle passe devant tout, même atténuée. Toutes les autres sont sous le seuil de 10 %, donc l'atteignabilité départage : h11 est appelé à chaque requête et passe devant cryptography, qui a l'EPSS le plus haut des six mais dont notre code n'appelle pas la partie touchée. À atteignabilité égale, l'EPSS ordonne.

### Dépendances en retard

`uv tree --outdated --all-groups` le 2026-12-02 : 7 paquets ont une version plus récente. Aucune ne corrige une faille connue de Semgrep ou d'OSV.

| Priorité | Paquet | Nous | Dernière | Publiée le | Groupe | Pourquoi ce rang |
|---|---|---|---|---|---|---|
| 1 | cryptography | 50.0.2 | 51.0.0 | 2026-12-02 | production | version majeure, signe les reçus Ed25519 : à lire avant de monter, et le changelog d'une majeure de cryptography contient souvent des retraits d'algorithmes |
| 2 | uvicorn | 0.54.0 | 0.55.0 | 2026-11-28 | production | serveur exposé (derrière Caddy) |
| 3 | httpx | 0.28.1 | 0.29.0 | 2026-11-26 | production | client du PSP, une 0.x peut casser l'API |
| 4 | opentelemetry-api | 1.45.2 | 1.45.3 | 2026-12-01 | production (transitive) | correctif |
| 5 | playwright | 1.65.2 | 1.65.3 | 2026-12-01 | `e2e` | outillage, change aussi la révision de Chromium |
| 6 | hypothesis | 6.170.17 | 6.170.27 | 2026-11-30 | `dev` | outillage |
| 7 | locust | 2.47.0 | 2.48.0 | 2026-12-02 | `load` | outillage |

Dependabot n'a ouvert aucune PR pour ces sept paquets, et c'est voulu : toutes ces versions ont moins de 7 jours, et `dependabot.yml` impose 7 jours d'attente (`cooldown`) pour laisser le temps à une version piégée d'être retirée de PyPI. Les PR arriveront au passage hebdomadaire qui suit la fin de l'attente.

Deux PR Dependabot sont ouvertes depuis le 2026-11-25, CI verte : #1 (`astral-sh/setup-uv` 10.3.3 → 10.4.0) et #2 (image `astral-sh/uv` 0.13.6 → 0.13.10). Elles attendent une relecture humaine, comme prévu : pas de fusion automatique.

## Licences

Liste complète des 78 paquets installés, tous groupes compris et `toutbet` lui-même : [`sca/licences.csv`](sca/licences.csv), produite avec `pip-licenses`.

| Licence | Paquets | Ce qu'elle impose |
|---|---|---|
| MIT, MIT-0 | 40 | garder la mention de copyright |
| BSD (2 et 3 clauses) | 17 | idem |
| Apache-2.0, et doubles licences Apache/BSD | 9 | mention et fichier NOTICE |
| PSF-2.0, ZPL-2.1 | 4 | permissives |
| MPL-2.0 | 4 (`certifi`, `bidict`, `hypothesis`, `pathspec`) | copyleft par fichier : seulement si on modifie leurs fichiers |
| **LGPL-3.0** | 2 (`psycopg`, `psycopg-binary`) | copyleft faible, voir plus bas |
| **GPL / Artistic** | 1 (`text-unidecode`) | double licence, voir plus bas |

**Aucune licence n'oblige à ouvrir le code de ToutBet'.**

- `psycopg` est en LGPL-3.0, et c'est une dépendance de production. On l'importe sans le modifier, donc la LGPL ne s'étend pas à notre code. Il faut garder sa licence dans l'image et laisser possible son remplacement par une autre version : c'est le cas, c'est un paquet Python séparé.
- `text-unidecode` est sous GPL ou Artistic License, au choix. Il arrive par `pytest-playwright`, puis `python-slugify`, dans le groupe `e2e` uniquement. Il n'est ni distribué ni dans l'image. Même s'il l'était, on pourrait choisir l'Artistic License.
- Le dépôt lui-même n'a pas de licence (`toutbet` apparaît en `UNKNOWN`). Sans fichier `LICENSE`, un dépôt public reste « tous droits réservés ». Ça nous va pour un projet de cours. On le note pour décider plus tard.

### Garde-fou en CI

Depuis le 2026-12-02, le job « Lint and types » se termine par :

```bash
uv run --locked --no-dev --exact --with pip-licenses==5.5.5 \
  pip-licenses --from=mixed --fail-on="GPL-2.0-only;...;GNU Affero General Public License v3 or later (AGPLv3+)"
```

Il installe exactement les 34 paquets de production et échoue si l'un d'eux déclare une licence GPL ou AGPL, sous forme SPDX ou classifieur PyPI. La LGPL de `psycopg` passe, car `--fail-on` compare des noms entiers. Vérifié en local : le contrôle passe sur la production. Il échoue sur `text-unidecode` quand on inclut les groupes de test, et sur `psycopg` si on ajoute `LGPL-3.0-only` à la liste. `--exact` compte : sans lui, `uv run` laisse en place les paquets déjà installés, et le contrôle voyait les dépendances de test.

Limite : une expression SPDX composée (`GPL-3.0-or-later OR MIT`) n'est pas un nom de la liste et passerait. Une politique de licences Semgrep, réglée dans l'interface, couvrirait ce cas.

## SBOM

Deux versions :

- [`sca/sbom-uv-cyclonedx.json`](sca/sbom-uv-cyclonedx.json) : CycloneDX 1.5 produit par `uv export --format cyclonedx1.5 --all-groups` à partir de `uv.lock`. 80 composants, chacun avec son `purl` et le SHA-256 de ses fichiers de distribution. Pas de licences (uv ne les met pas), elles sont dans `licences.csv`. Se régénère en une commande et peut être joint à chaque image en CI.
- Export Semgrep (Supply Chain, Dependencies, Export SBOM), à placer dans `sca/` sous le nom `sbom-semgrep-cyclonedx.json`. C'est celui demandé par le sujet, en annexe du rapport.
