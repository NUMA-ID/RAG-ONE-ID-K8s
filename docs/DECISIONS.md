# Décisions — RAG ONE ID Infra K8s

## 2026-09-10 — Cluster cible confirmé

Le cluster de production de RAG ONE ID est le **même que AO-ID** (cluster
ONE ID), namespace `numa`. Décidé ce jour. Conventions réutilisées telles
quelles : Gateway `gw01` (Envoy, IP `10.13.1.104`), registre
`apicall.one-id.fr/numa/...`, storageClass `ceph-rbd`, NetworkPolicies
additives, HTTPRoute Gateway API v1 dans le ns applicatif.

## 2026-09-10 — Qdrant dans le cluster (StatefulSet + PVC)

**Choix** : déployer un Qdrant dédié DANS le cluster (StatefulSet 1 replica,
volumeClaimTemplate ceph-rbd 2Gi, image `qdrant/qdrant:v1.12.4`).
**Raison** : isolation de la base vectorielle RAG, identité réseau stable
(`http://qdrant:6333`), stockage persistant propre au projet. Version v1.12.4
imposée par la compat testée avec `qdrant-client==1.12.2` côté appli.
**Écarté** : exposer/réutiliser le Qdrant de djinn-bot (couplage, pas de
contrôle sur sa version ni son cycle de vie).

## 2026-09-10 — 1 replica imposé (SQLite / PVC RWO)

**Choix** : `replicas: 1` pour le Deployment `rag-id`.
**Raison** : l'historique des conversations est un fichier SQLite sur un PVC
`ReadWriteOnce` (un seul pod monteur possible). Scaler horizontalement
corromprait/verrouillerait la base.
**Écarté** : plusieurs replicas (nécessiterait une base partagée type
Postgres et un stockage RWX — hors périmètre actuel).

## 2026-09-10 — Port conteneur 8080 (aligné AO-ID)

**Choix** : port conteneur 8080, Service `rag-id` port 80 → targetPort 8080.
**Raison** : cohérence avec AO-ID et le pattern gw01 (Envoy parle au pod en
HTTP sur 8080 après terminaison TLS). Le Dockerfile RAG (RAG-002) expose 8080.

## 2026-09-10 — Resources 2–4Gi pour bge-m3

**Choix** : requests `memory 2Gi / cpu 500m`, limits `memory 4Gi / cpu 2`.
**Raison** : bge-m3 (embeddings CPU) + torch sont chargés en RAM au démarrage.
Sous 2Gi de requests, risque d'OOM au chargement du modèle. Estimation à
ajuster après observation réelle de la consommation en prod.

## 2026-09-10 — Timeout Envoy 240s (BackendTrafficPolicy)

**Choix** : `requestTimeout: 240s` sur la route rag-id.
**Raison** : les requêtes RAG (retrieval + génération LLM) durent 10–40s+ ;
le client HTTP côté code a un timeout de 240s. On aligne large côté Envoy
(défaut 15s insuffisant, même piège que documenté pour AO-ID).

## 2026-09-11 — Bascule v1.0 → v1.1 (rendu Markdown + suivi conversationnel)

Nouveau tag d'image `apicall.one-id.fr/numa/rag-id:1.1` correspondant au
commit `1172bc9` du dépôt PREPROD (`main`) : rendu Markdown des réponses
assistant (marked+DOMPurify servis localement, aucun CDN runtime, XSS
neutralisé) et suivi conversationnel (`RAGPipeline.ask()` transmet
l'historique borné aux 6 derniers messages via `/api/query`).

Bascule effectuée le 11/09/2026, ~11h05 :
- Build sur poste Windows relais (djinn-bot `/var` insuffisant, ~5,2 Go).
- `DOCKER_BUILDKIT=0` + `--config` sans credsStore (contournement wincred).
- `kubectl set image deploy/rag-id rag-id=…:1.1` → rollout OK.
- Vérifs : `https://ragid.one-id.fr/` → HTTP 200 ; `/api/health` → ok ;
  4 assets Markdown (`static/md-render.{js,css}`, `static/vendor/*`) → 200 ;
  digest pod = digest poussé (`sha256:e68ab4bae90a…`) ;
  `md-render.js` prod = local (7735 o) ;
  aucun secret ni manifest modifié (seul le tag d'image bouge).

Rollback : `kubectl set image deploy/rag-id rag-id=…:1.0` (image 1.0
toujours présente sur le nœud, imagePullPolicy IfNotPresent).

## 01/10/2026 — Bascule PROD v1.3.0

Image `apicall.one-id.fr/numa/rag-id:1.3.0` (digest
`sha256:b7c766a5938b41571a2eb129b9d991c512981892ee182d623d0a29bde774cc82`),
commit PREPROD `b1806e4`. Déroulé : build Windows 25/09 (vérifié :
prompt Lyra présent dans `generation/fiche_technique.py`,
`SCOPES=["Notes.Read.All","Sites.Read.All"]`, vendor assets) ; push
25/09 ; rollout interrompu le soir même (pas de route réseau domicile →
cluster, cf BLOCAGES #9) ; rollout terminé le 01/10.

Contenu livré : prompt Lyra pour la génération de fiches techniques
(RAG-001), URLs OneNote cliquables dans les sources des fiches
(RAG-002/003, backfill Qdrant fait), fix scopes auth synchro OneNote
(403 SharePoint résolu), bump 1.3.0.

Vérifications 01/10 : rollout OK ; pod imageID = digest poussé ; `/` →
200 ; `/api/health` → ok ; `/api/version` → 1.3.0-beta ; 4 assets
Markdown → 200 ; clé LLM présente en DB PVC (llm_settings non vide,
model gptoss20b) ; test bout en bout `POST /api/query` authentifié via
cookie fabriqué → HTTP 200, réponse + 5 sources citées (le fond "info
non trouvée pour 60F" est une réponse RAG correcte, pas une erreur).

Manifest 04 relevé de 1.1 → 1.3.0 dans le même commit (l'écart
manifest/cluster documenté dans la bascule v1.2.1 est résorbé).

Point sans impact relevé : `/api/version` affiche nb_pages=0 car
`data/onenote_registry.json` n'existe pas sur le PVC prod (le registre
vit sur djinn-bot) — badge informatif seulement.

Rollback : `kubectl -n numa set image deploy/rag-id
rag-id=apicall.one-id.fr/numa/rag-id:1.2.2` (présent sur le nœud).

## 2026-11-23 — Bascule 1.4.8 : historique support CRM 5 ans en PROD

**Décidé** : déployer l'image `1.4.8` (commit applicatif `cb086d3`, mergé sur
`main` et poussé sur GitLab **et** GitHub) et transférer la collection CRM par
snapshot plutôt que par réindexation.

- Image : `apicall.one-id.fr/numa/rag-id:1.4.8`, digest
  `sha256:c2e94505aa194d9909216cfdd9fdc2bd50dd4578fbe8f741754c39f9d0a3ce63`
  — digest du pod vérifié identique à celui du push.
- Données : snapshot de `crm_support_full` (220 Mo, 29 929 points, 25 574
  documents : 21 972 tickets, 2 852 clients, 755 contrats), restauré dans le
  Qdrant du cluster via `POST /collections/crm_support_full/snapshots/upload`.
  Aucune réindexation en PROD : les vecteurs bge-m3 sont identiques, le coût
  d'un backfill (6 h 55 en PREPROD) est évité.
- Manifest : `04-deployment-rag-id.yaml` porte le tag `1.4.8` **et** la
  variable `CRM_SOLUTIONS_COLLECTION=crm_support_full` — sans elle, l'agent
  interroge `crm_support` (l'échantillon de 300 tickets) qui n'existe pas en
  PROD et répond « aucun ticket ».

**Recette réelle dans le pod** (cookie de session signé, pas de login O365) :
21 972 tickets / 52 537 interventions ; « problèmes VINOLEM » → 8 tickets,
125 tickets au compteur, 4 sources citées ; « TT032950 » → référence exacte,
client LES SENIORIALES, interventions datées.

**Défaut connu, non bloquant** : sur une question qui ne nomme aucun client
mais contient un nom de produit (« erreur de sauvegarde VEEAM »), le modèle
ajoute de lui-même un filtre `client` inventé et le compteur tombe à zéro.
Le tool est correct (vérifié : 3 résultats sans filtre) ; c'est la sélection
d'outil/paramètre qui doit être corrigée (règle de prompt + repli du tool
« aucun ticket pour ce client, réessayez sans filtre »).

Rollback : `kubectl -n numa set image deploy/rag-id
rag-id=apicall.one-id.fr/numa/rag-id:1.4.7` (image du nœud) puis
`kubectl apply` du manifest précédent pour retirer la variable.

## 2026-11-23 — Bascule 1.4.9 : correctif client_non_resolu et modèle Qwen3.8-Flash-Next

**Décidé** : déployer `1.4.9` (commit applicatif `fa8362b`) et basculer le
modèle du RAG sur `unsloth-oneid/Qwen3.8-Flash-Next` (demande utilisateur).

- Image `apicall.one-id.fr/numa/rag-id:1.4.9`, digest
  `sha256:07ac9cfb7ca4033e56f7be7b5fec32c1c1694fd3d130bfaf8a917a0fd158b79a`,
  identique à celui du pod.
- Correctif `PRJ-RAG-016-J` : un `client` fourni mais non résolu rend
  `client_non_resolu` + 3 suggestions au lieu d'un vide muet (le défaut de
  recette du 23/11 : « VEEAM » passé comme client → « aucun ticket »). Règle
  ajoutée au prompt (4 228 car.).
- Modèle : `LLM_MODEL` en base (`llm_settings`, PVC) et `RAG_AGENT_MODEL`
  en variable de déploiement. C'est un modèle **raisonneur** : son
  `reasoning_content` consomme `max_tokens` avant `content`. Mesures dans le
  pod : prompt système réel (3 993 car.) → JSON valide en 4,2 s à 700 tokens ;
  contexte de 5 200 car. → réponse complète en 7-8 s à 1 500/4 000. D'où
  `RAG_AGENT_MAX_TOKENS=1500` (défaut code 700 jugé trop juste avec résultats
  d'outils).
- Coût mesuré, assumé : une question d'agent prend **32-38 s** (raisonnement
  inclus) contre ~10-20 s avec le modèle de code précédent ; le chat passe à
  ~31 s. La qualité y gagne (réponses classées par type, références citées).

Rollback : `set image … :1.4.8` et remettre `gptoss20b/gpt-oss-20b-1node` dans
`llm_settings` (le correctif client_non_resolu n'existe qu'en 1.4.9).

## 2026-11-23 — Bascule 1.5.0 : cache d'appels d'outil dans l'agent

Image `1.5.0`, digest `sha256:39a16764b2995f23793392bd81fd7e5505f2128b8da0a31ae8c964618d3b34bf`
(identique au pod). Commit applicatif `b058017` (code `602c306`).

**Contexte** : la règle « ne rappelle pas un outil dont le résultat est déjà
dans le fil » existait dans le prompt mais n'était pas suivie de façon fiable.
Mesuré : une question traitée en 1 appel (32-38 s) prenait 3 appels et 63,6 s
avec un autre modèle d'agent.

**Décision** : cache local à `run()`, clé `(action, paramètres normalisés)`.
Un appel identique n'est plus ré-exécuté ; le modèle reçoit
`{"deja_appele": true, "note": ..., "resultat": ...}` et la trace porte
« déjà appelé (cache) ». Un tour servi par le cache consomme quand même une
étape du plafond de six, sinon un modèle qui boucle ne s'arrête jamais.

**Mesure après déploiement** (deux questions réelles) : 36,4 s / 1 appel /
16 sources, et 22,5 s / 2 appels / 11 sources. Aucun cache sollicité sur ces
deux tours — le cache est un filet pour les cas pathologiques, pas un gain sur
le régime nominal.

**Piste réfutée le même jour** : basculer l'agent sur un modèle de code pour
gagner du temps. Mesure : 3 appels et 63,6 s contre 1 appel et 32-38 s avec
Qwen3.8-Flash-Next, parce que le modèle de code ne respecte pas la règle
« un produit n'est pas un client ». Revenu au raisonneur, commentaire laissé
dans le manifest.
## 2026-11-24 — Bascule 1.6.1 : outils RAG « suivi produits » (PRJ-RAG-021)

Image `1.6.1`, digest `sha256:bc4ef82bc09e8d543e89fa65013aec55a088b28f39cc40cff53f0c429b7ff8e3` (identique au pod). Commits applicatifs `94064ff` (code/tests/docs) + `35c3bc4` (bump version). GO PROD écrit reçu le 24/11/2026.

**Contenu** : deux outils RAG `compter_produits` / `chercher_produits`
(agent/tools.py, exposés sans condition `CRM_URL`, lecture de
`crm_support_full`) : 943 tests verts, prompt système 4 539 → 4 593
caractères (marge 7 sous le plafond 4 600) avec deux nouvelles règles de
sélection — « combien de X chez le client (produit déployé) » et « nom de
personne sans contexte → UNE question (client ou technicien ONE ID ?) ».
Réorientation de l'exposition 020 : le suivi produits ne dépend plus du CRM
live (injoignable du cluster) ; la route/tunnel CRM reste reportée.

**Vérification en conditions réelles (pod, trois questions)** :
- « combien de postes sont en service chez le compte ONEID MTP - BESOINS
  INTERNES ? » → **375 In Service**, répartition 417 (375/26/12/4) — chiffres
  exacts de `crm_support_full`.
- « chez ONE ID ? » → `client_non_resolu` → question de clarification avec 3
  comptes (ONEID TLS / ONEID MTP / ONE DIRECT) — ambiguïté gérée.
- « combien de tickets sont ouverts chez Yvan Prunier ? » → question
  « client ou technicien ? » (`clarification: true`) — la nouvelle règle
  oriente la recherche au lieu de deviner.

Rollback : `set image … :1.6.0` (image encore sur le nœud,
`imagePullPolicy: IfNotPresent`). `llm_settings` (PVC) non impactée : pas de
reconfiguration de clé LLM.


## 2026-12-07 — Bascule 1.7.0 puis 1.7.1 (bouton de synchro, agent commercial)

**1.7.0** (commit `abab598`) : file de jobs + bouton de mise à jour,
`/api/agent-commercial`, mode Graph app-only, correctif `client_non_resolu`.
Digest `sha256:8aa825a9…`. Déployée, puis **remplacée dans l'heure**.

**Défaut trouvé en recette** : `/api/agent-commercial` rendait `answer` vide.
Cause mesurée dans le pod : la boucle ne lisait le texte que dans
`parametres["texte"]`, alors que le modèle nommait le champ `message` puis
`contenu` selon l'appel — trois variantes, trois réponses justes jetées.

**1.7.1** (commit `a35848d`) : helper `_texte_de_reponse()` aux deux endroits
concernés, 7 tests. Digest `sha256:51ed9c3f…`, identique au pod. Recette :
agent commercial **711 caractères** en 7 s, agent documentaire 4 s.

**Suite opérationnelle** : le payload PROD n'avait pas le SIRET ni les contacts
(le backfill du lot 024 avait tourné sur le Qdrant de préprod). Rattrapage lancé
depuis djinn-bot via `--backfill-payload` sur le Qdrant du cluster
(`port-forward 16333`) : 2 852 comptes, 4 520 contacts ; progression mesurée
648 comptes enrichis en ~6 min, `set_payload` sans ré-embedding.

**Rollback** : `kubectl -n numa set image deploy/rag-id rag-id=…/rag-id:1.6.1`.

## 2026-12-08 — Bascule 1.7.2 (garde-fou de cible du worker de synchro)

**Choix** : le worker de djinn-bot écrit vers son propre `QDRANT_URL`, pas
vers le Qdrant du pod, et les deux ne partagent aucune route réseau. Le pod
expose donc `GET /api/worker/preuve-qdrant` (même jeton que `claim`/`result`)
qui renvoie les compteurs **qu'il lit lui-même** de ses collections ; le
worker les compare aux siens avant toute exécution et refuse en
`echec`/`cible_incoherente` si divergence, lecture impossible ou endpoint
injoignable.

**Raison** : un lancement manuel du 08/12 a écrit dans le Qdrant de préprod
(unité sans `QDRANT_URL`, défaut `127.0.0.1:6333`) tout en affichant
`prospect ok`. Le rapport de synchro ne peut plus indiquer `ok` sur le mauvais
Qdrant : c'est la seule preuve possible entre les deux hôtes, qui ne se voient
pas.

**Écarté** : exposer le Qdrant du pod à djinn-bot (ouverture réseau), ou un
compteur calculé par un seul côté (le worker aurait pu comparer sa vue contre
la sienne). Le tunnel `rag-qdrant-tunnel.service` (16333 → `svc/qdrant:6333`,
`/usr/local/bin/kubectl`) reste la voie d'écriture ; le contrôle est
indépendant de cette voie.

**Vérification** : 1 021 tests verts (9 nouveaux : refus de cible divergente,
cible attestée, 503/401/attestation neutre), ruff propre, commit `3d5a581`.

**Rollback** : `kubectl -n numa set image deploy/rag-id rag-id=…/rag-id:1.7.1`
(image encore sur le nœud, `imagePullPolicy: IfNotPresent`). `llm_settings`
(PVC) non impactée : pas de reconfiguration de clé LLM.

## 2026-12-18 — Bascule 1.8.0 : console B, retours utilisateurs, modèle Qwen4

**Décidé** : déployer l'image `apicall.one-id.fr/numa/rag-id:1.8.0`
(commit applicatif `2b8d540`, fusion `prj-rag-029-console-carbon` sur `main`),
digest **`sha256:f1c55ffd226768bd198377864fc4681a544abe3ae1a33b2bb9a8fe47b8601458`**
— digest du pod vérifié **identique** à celui du push.

Contenu de la bascule : refonte visuelle « console Carbon » (variante B :
mât 48 px, rail d'icônes 64 px, tiroir de 280 px pour l'historique, grille
60/40, panneau de droite masquable), collecte des retours utilisateurs et
panneau administrateur « Retours utilisateurs », et bascule du modèle LLM sur
**Qwen4-35B-A3B** servi par le GB10.

**Configuration changée** (`04-deployment-rag-id.yaml`) : image `1.7.2` →
`1.8.0` ; `RAG_AGENT_MODEL` → `unsloth-oneid/unsloth/Qwen4-35B-A3B-GGUF`
(identifiant qualifié exact de `GET /v1/models`, le nom sans préfixe provider
ne route pas) ; ajout de `LLM_MODEL` à la même valeur pour lisibilité — la
table `llm_settings` du PVC **prime** sur cette variable.

**Données** : mise à jour de `llm_settings` dans le pod (une seule colonne
`model`, `unsloth-oneid/Qwen3.8-Flash-Next` → `unsloth-oneid/unsloth/Qwen4-35B-A3B-GGUF`,
clé chiffrée conservée : 140 octets avant et après). Résolution effective
vérifiée : `source: db`, modèle Qwen4, clé présente.

**Vérifications post-rollout** : pod `Running`, image du pod = celle du push ;
`/api/version` → `1.8.0` ; `/api/health` public → 200 ; `/` public → 200,
87 618 octets (même taille que dans le pod) avec les marqueurs de la refonte ;
les huit fichiers statiques sont servis à des tailles identiques à leur disque
dont `vendor/marked.min.js` (35 479 o) et `vendor/purify.min.js` (21 496 o) ;
bout en bout dans le pod : `POST /api/query` → 200 en 14,4 s (5 sources citées),
`POST /api/agent` → 200 en 1,9 s (réponse de comptage directe, chemin court
attendu). Tests applicatifs : **1 039 passed** sur `main` avant build.

**Relevé, sans impact** : `/healthz` public renvoie 404 — cette application
n'expose que `/api/health` (`api/main.py`), la référence `/healthz` venant
d'une autre app. `/api/version` affiche `nb_pages=0` : `data/onenote_registry.json`
n'existe pas sur le PVC prod, état déjà documenté.

**Rollback** : `kubectl -n numa set image deploy/rag-id rag-id=apicall.one-id.fr/numa/rag-id:1.7.2`
(image encore sur le nœud) **et** remise de la colonne `model` de
`llm_settings` à `unsloth-oneid/Qwen3.8-Flash-Next`, sans quoi le pod
1.7.2 redemanderait un modèle que son code ne nomme pas.
