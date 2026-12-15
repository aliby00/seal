# Contribuer à SEAL

## Structure des branches

```
feat/*  ──PR──►  staging  ──PR──►  main
   │               │                 │
Preview         Pipeline          Pipeline
éphémère        STAGING           PRODUCTION
(URL par PR)   URL de prod du projet seal-staging    seal-six-rho.vercel.app
```

| Branche   | Rôle                                                              | Qui y écrit                                                   |
| --------- | ----------------------------------------------------------------- | ------------------------------------------------------------- |
| `main`    | Production. Ne reçoit que du release.                             | Personne directement — uniquement via une PR depuis `staging` |
| `staging` | Intégration. C'est là que les devs poussent leur travail terminé. | Via PR depuis `feat/*`                                        |
| `feat/*`  | Une feature, une branche. Part toujours de `staging`.             | Le dev qui la porte                                           |

`main` reste « uniquement le MVP tel que décrit dans le build plan ». Une feature de
Wave 1 ou 2 entre dans `staging` quand elle est prête à être **testée**, et dans `main`
quand elle est prête à être **releasée**.

## Le cycle de travail

### 1. Ouvrir une branche

```bash
git checkout staging
git pull
git checkout -b feat/ma-feature
```

Les huit branches de feature sont déjà nommées dans `seal-build-plan-condensed.pdf` :
`creator-history`, `contradiction-detector`, `holder-deep-scan`, `response-cache`,
`telegram-bot`, `watchlist`, `creator-reputation-trend`, `multi-token-compare`.

### 2. Pousser et ouvrir une PR vers `staging`

```bash
git push -u origin feat/ma-feature
gh pr create --base staging --fill
```

Le workflow `ci.yml` se déclenche : typecheck, lint, tests unitaires, tests de
garde-fous de l'agent, build. **La PR ne peut pas être mergée tant que tout n'est pas vert.**

### 3. Merge dans `staging` → déploiement automatique

Le workflow `deploy-staging.yml` rejoue le CI, construit, déploie, puis réaligne
déploie sur le projet Vercel `seal-staging`, dont l'URL de production est stable, puis lance les smoke tests
contre l'URL réelle.

Si les smoke tests échouent, l'alias **reste sur le déploiement précédent**.

### 4. Release : PR `staging` → `main`

```bash
gh pr create --base main --head staging --title "Release: <ce qui part>"
```

C'est une **PR de release** : elle liste ce qui part en production, et rien n'y est
ajouté. On ne commite pas dans `staging` pendant qu'une PR de release est ouverte.

Le merge déclenche `deploy-production.yml`, qui demande une **approbation humaine**
(environment `production`) avant de déployer. En cas d'échec des smoke tests,
rollback automatique sur le déploiement précédent.

## Règles non négociables

1. **Rien n'est codé sur une supposition non vérifiée.** Si un détail technique n'est pas
   confirmé, on le teste en vrai et on l'écrit dans la PR — ou on écrit
   explicitement qu'il n'est pas confirmable.
2. **Chaque appel à une API externe a une gestion d'erreur propre.** Timeout, rate limit,
   donnée incomplète : les trois cas sont traités, jamais supposés absents.
3. **L'agent ne produit jamais de score numérique** et jamais de formulation qui ressemble
   à un conseil d'achat. C'est testé automatiquement dans `ci.yml` — un test qui passe
   n'est pas optionnel.
4. **Le coût par requête est loggué**, depuis le MVP, pas ajouté après coup.
5. **Les tests unitaires ne font aucun appel réseau réel.** Fixtures figées uniquement.
   Les seuls appels réels sont dans les smoke tests post-déploiement.

## Environnements et secrets

Il y a **deux endroits distincts**, et les confondre est le piège classique :

| Où                      | À quoi ça sert              | Qui le lit                                            |
| ----------------------- | --------------------------- | ----------------------------------------------------- |
| **GitHub Environments** | faire tourner le pipeline   | les workflows : build, deploy, smoke tests            |
| **Variables Vercel**    | faire tourner l'application | le code en production : `/api/analyze`, `/api/health` |

Une clé posée seulement dans GitHub ne sera **pas** vue par l'application déployée.
`ANTHROPIC_API_KEY`, `RPC_URL` (ou `SOLANA_RPC_URL`) et `SEAL_ENV` doivent exister
des deux côtés — côté Vercel avec `vercel env add <NOM> production`.

Le nœud Solana : `SOLANA_RPC_URL`, s'il est posé, est lu en premier ; sinon SEAL tire la
clé de l'URL Alchemy de `RPC_URL` et lit Solana par `solana-mainnet.g.alchemy.com`. Le
réseau Solana doit être activé sur l'app Alchemy : sinon le nœud refuse, `/api/health`
répond 503 `degraded` (`solana.error` = `refused:403:network`) et le smoke test échoue.
Sans l'un ni l'autre, SEAL lit le nœud public, limité, qui ne sert pas
`getTokenLargestAccounts`.

Les secrets GitHub sont scopés **par Environment**, jamais au niveau du repo.

| Secret                                                 | `staging`                                  | `production`                                  |
| ------------------------------------------------------ | ------------------------------------------ | --------------------------------------------- |
| `ANTHROPIC_API_KEY`                                    | clé dédiée staging                         | clé dédiée production                         |
| `RPC_URL`                                              | URL Alchemy staging (réseau Solana activé) | URL Alchemy production (réseau Solana activé) |
| `SOLANA_RPC_URL`                                       | nœud Solana staging, facultatif            | nœud Solana production, facultatif            |
| `SEAL_ENV`                                             | `staging`                                  | `production`                                  |
| `VERCEL_TOKEN` / `VERCEL_ORG_ID` / `VERCEL_PROJECT_ID` | ✓                                          | ✓                                             |

Les clés sont doublées pour que la dépense de staging ne pollue ni le budget de
production ni la mesure de coût par requête.

**Ne jamais commiter de clé.** `.env.local` est dans `.gitignore` ; `.env.example`
liste les variables attendues, sans valeur.

## Convention de commit

Une phrase qui dit ce que le commit change et pourquoi, en français :

```
Détenteurs : le pool de la courbe n'est plus compté comme un détenteur
CI : alias staging après déploiement
```

## Tests

```bash
pnpm typecheck
pnpm lint
pnpm test           # unitaires, sans réseau
pnpm test:guards    # garde-fous de l'agent
```

## Activer les déploiements

Les deux workflows de déploiement sont pilotés par une variable de dépôt,
`DEPLOYMENTS_ENABLED`. Tant qu'elle vaut `false`, le CI tourne normalement sur
chaque PR mais le job de déploiement est ignoré — aucun échec rouge dû à un
`VERCEL_TOKEN` absent.

Pour activer, une fois le token posé dans les deux environnements :

```bash
gh secret set VERCEL_TOKEN --env staging    --repo aliby00/seal
gh secret set VERCEL_TOKEN --env production --repo aliby00/seal
gh variable set DEPLOYMENTS_ENABLED --body true --repo aliby00/seal
```
