# Compte rendu — LLM Lab : reconstruire l'assistant, puis déployer ses modèles par le pipeline

- **Étudiant** : Mohamed Chedli Layouni
- **Dépôt** : https://github.com/chedlilayouni/llm-lab
- **Compte AWS (Learner Lab)** : 767438547431 · région `us-east-1`
- **Pile** : `llm-lab` (CloudFormation), instance `i-0a4f3d59f2ab093ea` (`t3.large`)
- **Registre de modèles** : `s3://llm-lab-modeles-767438547431`
- **Voie choisie pour la v2** : voie B (modèle Colab de l'enseignant, `mon-assistant:v2`) · **Bonus** : A

---

## Partie obligatoire

### Étape 1 — Repartir de zéro

Sortie des trois commandes de vérification : numéro de compte, pile inexistante, aucun dépôt ECR.

![Étape 1](captures/etape1-verification.png)

### Étape 2 — Lab 4 : la pile CloudFormation

Sortie de `describe-stacks` : `InstanceId` et `Url`.

![describe-stacks](captures/etape2-describe-stacks.png)

L'interface répond à une question. Le modèle généraliste `llama3.2:3b` ne connaît pas l'école ; cette capture sert aussi à la tâche 1 de l'étape 4.

![Interface qui répond](captures/etape2-etape4-modele-origine.jpg)

**Questions de synthèse**

1. **Pourquoi aucun rôle IAM ?** Dans le Learner Lab, le compte `voclabs` n'a pas le droit de créer des rôles ni des profils d'instance. Le modèle réutilise donc le profil existant `LabInstanceProfile` (rôle `LabRole`), qui donne déjà à l'instance l'accès à S3, ECR et SSM.
2. **`NoEcho`** cache la valeur du paramètre `AccessCode` dans la console et l'API CloudFormation : onglet *Parameters* et `describe-stacks` affichent `****`. Il ne la chiffre pas pour autant : la valeur est transmise en clair dans le `UserData` et écrite dans `/opt/llm/.env` sur l'instance. Quiconque a un accès root à l'instance, ou peut lire son `UserData`, la retrouve.
3. **Avantages d'une pile** : elle est **reproductible**, puisqu'un seul fichier recrée exactement la même infrastructure en quelques minutes, sans oubli de réglage. Elle est **versionnée et modifiable de façon contrôlée** : un changement de paramètre comme `InstanceType` est appliqué par CloudFormation, qui gère aussi la suppression propre de toutes les ressources d'un coup.

La ligne `until docker compose exec -T ollama ollama list; do sleep 2; done` attend qu'Ollama réponde avant de lancer `ollama pull`. Juste après `docker compose up`, le serveur n'est pas encore prêt, et la commande échouerait.

### Étape 3 — Lab 5 : le pipeline CI/CD

L'exécuteur auto-hébergé est installé comme service sur l'instance (`Active: active (running)`). Historique Actions :

- **#3** : prénom ajouté au titre. Une nouvelle version a été déployée et l'onglet affiche « LLM Lab 5DS Chedli ».
- **#4** : limite portée à 400000. Le job `test` échoue et `deploy` est ignoré, donc la version en service ne change pas.
- **#5** : retour à 4000. Le pipeline repasse au vert et déploie.
- **Retour arrière** : la relance de #2 a remis le titre sans prénom (version `c709bcb`). La relance de #5 a ramené la dernière version (`63b6b69`).

![Historique Actions](captures/etape3-actions-historique.jpg)

![Test en échec](captures/etape3-test-en-echec.jpg)

**Questions de synthèse**

1. Le job `test` (pytest sur une machine GitHub) relève de l'**intégration continue**. Le job `deploy` (image construite, poussée dans ECR, déployée puis vérifiée sur l'instance) relève du **déploiement continu**.
2. Les identifiants du Learner Lab sont **temporaires** : ils expirent à chaque session de 4 h et devraient être recopiés sans cesse. Ce sont aussi des **secrets puissants** qui sortiraient d'AWS. L'exécuteur auto-hébergé hérite du rôle de l'instance : aucune clé n'est stockée dans GitHub.
3. Sans le contrôle de `/api/health`, le pipeline serait **vert même si le conteneur ne démarrait pas**. On croirait la version déployée alors que le service est en panne. Avec ce contrôle, le job échoue et l'erreur est visible tout de suite.

### Étape 4 — Lab 6 : le modèle affiné

Le modèle de l'enseignant (`eps-assistant`, 1,9 Go, en-tête `GGUF`) a été téléchargé, puis créé dans Ollama avec `creer_modele.sh`. L'application a ensuite été basculée dessus. L'en-tête affiche « eps-assistant · modèle prêt », et l'adresse de l'école est juste : *Route Ceinture Sahloul, Entrée Kalaa Sghira, 4021 Sousse, Tunisie*. Le modèle d'origine, lui, ne la connaissait pas.

![eps-assistant](captures/etape4-eps-assistant.jpg)

**Mesure du gain** (`evaluer.py`, 5 questions de test) :

![Rappels](captures/etape4-rappels.png)

| Modèle | Rappel moyen | Réponses > 80 % |
| --- | --- | --- |
| `llama3.2:3b` | **41,8 %** | 0/5 |
| `eps-assistant` | **100,0 %** | 5/5 |

**Limite constatée** : à la question « Combien coûte le cycle ingénieur pour un étudiant tunisien ? », le modèle affiné seul a répondu qu'il n'avait pas d'information sur l'établissement, au lieu de donner 7 849 DT (voir la capture ci-dessus). Le modèle affiné n'est donc pas fiable à 100 %.

Les exécutions suivantes du pipeline, comme celle du commit sur `connaissances.md`, ont gardé `eps-assistant` : le pipeline ne remplace que `APP_IMAGE` dans `.env`.

**Questions de synthèse**

1. On évalue sur des formulations différentes pour vérifier que le modèle a **appris l'information** et pas seulement **mémorisé les phrases** de l'entraînement. C'est le même principe que séparer les données d'entraînement et de test.
2. LoRA n'ajoute que de petites matrices (0,75 % des paramètres), et elles sont **fusionnées** dans les poids d'origine avant la conversion en GGUF Q4_K_M. Le modèle obtenu a la même architecture, la même taille et la même quantification que `llama3.2:3b`. Il pèse donc 2 Go et répond à la même vitesse.
3. Le **modèle** est sur le **disque de l'instance**, dans le volume Ollama. Le **choix du modèle** est dans `/opt/llm/.env`, sur l'instance aussi. L'image ECR ne contient que l'API, et le dépôt GitHub que le code. Si la pile est recréée, l'instance repart de zéro : le modèle affiné et le réglage `MODEL` sont perdus, et l'assistant revient à `llama3.2:3b`. C'est ce que corrige le registre S3 et `deploy/modele.env` dans l'évaluation.
4. Il faudrait **refaire les données, réentraîner, reconvertir et redéployer**. Une recherche documentaire (**RAG**) éviterait ce travail : elle fournit au modèle le texte à jour au moment de la question.

### Étape 5 — Lab 7 : la recherche documentaire (RAG)

`bge-m3` est installé et `RAG=1`. L'index contient 53 passages (calculés en 43,7 s), et l'en-tête affiche « RAG prêt ». La réponse sur les frais affiche ses sources [24], [23] et [26] :

![Réponse avec sources](captures/etape5-rag-sources.jpg)

**Les quatre rappels** (5 questions, `evaluer.py --api`) :

![Rappels llama](captures/etape5-rappels-llama.png)
![Rappels eps](captures/etape5-rappels-eps.png)

| | Sans RAG | Avec RAG |
| --- | --- | --- |
| `llama3.2:3b` (modèle d'origine) | 41,8 % | **75,3 %** |
| `eps-assistant` (modèle affiné) | 100,0 % | 100,0 % |

**Mise à jour sans réentraîner** : j'ai ajouté le bloc `## Événements` (session TEF du 14 novembre 2026) à `app/connaissances.md`, puis fait un commit. Le pipeline a redéployé l'application, qui compte désormais 54 passages. Avant le commit, l'assistant répondait ne pas connaître la date. Après, il donne « le 14 novembre 2026, de 8 h à 16 h », avec la source **[54] Événements (0,72)**.

![TEF](captures/etape5-tef.jpg)

**Lecture du code**

- La proximité se mesure par la **similarité cosinus**. Les embeddings sont normalisés à la longueur 1, donc c'est un simple **produit scalaire** : `sum(a * b for a, b in zip(q, v))`.
- Les passages sont ajoutés **au message système**. Dans `/api/chat`, `systeme += consigne(sources)`, puis ce message système est placé en tête des messages envoyés à Ollama.
- Si aucun passage ne dépasse le seuil, **rien n'est ajouté**. Le modèle répond avec ses connaissances générales, et la ligne « Sources » n'est pas affichée.

**Questions de synthèse**

1. Quand les frais changent, le **fine-tuning** demande de refaire les données, de réentraîner et de redéployer le modèle (2 Go). Avec le **RAG**, il suffit de modifier un paragraphe de `connaissances.md` et de faire un commit. Seul le RAG permet de **citer ses sources**.
2. Le seuil de 0,45 écarte les passages sans rapport avec la question. Avec un **seuil de 0**, on donnerait toujours 3 passages, même hors sujet (« le cloud »), ce qui allonge le prompt et pousse le modèle à les utiliser à tort. Avec un **seuil de 0,9**, presque aucun passage ne serait retenu (les bons scores tournent autour de 0,6 à 0,8), et le RAG ne servirait quasiment plus.
3. « Et pour un étudiant étranger ? » ne contient ni « frais » ni « cycle ingénieur ». La recherche, faite sur cette seule question, trouve peu de passages ou de mauvais passages, et la réponse se trompe. Pour l'améliorer, on peut chercher à partir des **dernières questions concaténées**, ou faire **reformuler la question** par le modèle en une question autonome avant la recherche.
4. La consigne n'est qu'une **instruction textuelle**, et un petit modèle de 3B ne la respecte pas toujours. Ses connaissances apprises (le fine-tuning a vu des phrases sur la vie étudiante) et sa tendance à « compléter » l'emportent parfois. Rien dans le code ne **force** le refus quand aucun passage n'est trouvé.

---

## Évaluation

### Partie 1 — Registre S3 versionné

![Versionnage](captures/partie1-registre-versioning.png)

### Partie 2 (et 6) — Modèles publiés dans le registre

`eps-assistant/v1/model.gguf` (empreinte `08cf3dd1…6d36`) et `mon-assistant/v2/model.gguf` (empreinte `1c66c4ac…bc02`, voie B), tous deux de 1,9 GiB :

![aws s3 ls](captures/partie2-6-registre-s3.png)

### Parties 3 et 4 — `deploy/modele.env` et `deploy/deployer_modele.sh`

Les fichiers sont dans le dépôt : [`deploy/modele.env`](deploy/modele.env) et [`deploy/deployer_modele.sh`](deploy/deployer_modele.sh).

**Questions sur le script**

- **Pourquoi rien n'est téléchargé quand le modèle est déjà dans Ollama ?** Le script teste `ollama list | grep "^$NOM "`. Si `NOM:VERSION` existe déjà, inutile de retélécharger 2 Go et de recréer le modèle : il ne reste qu'à modifier `.env` et redémarrer. Un **retour arrière** devient donc presque instantané (36 s pipeline compris, 1,4 s en bascule directe).
- **Si `MODEL_SHA256` ne correspond pas**, `sha256sum -c` échoue. Le fichier est supprimé, le message « Empreinte différente… Déploiement annulé. » s'affiche et le script sort avec le code 1 **avant** l'étape de bascule. Le `.env` **n'est pas modifié** : l'ancien modèle reste en service, et le job `deploy` est rouge.
- **Pourquoi `eps-assistant:v1` et pas `eps-assistant` ?** Chaque version a un nom distinct dans Ollama, donc **plusieurs versions coexistent** sans s'écraser. On peut revenir à n'importe laquelle sans téléchargement. `/api/health` dit aussi précisément quelle version est en service, ce que vérifie la dernière étape du pipeline.

### Partie 5 — v1 déployée par le pipeline

Étape « Déployer le modèle » : téléchargement depuis S3, `OK` sur l'empreinte, création de `eps-assistant:v1` dans Ollama, puis bascule. La dernière étape affiche « Version 04efd2c, modèle eps-assistant:v1 en service ».

![Déployer le modèle v1 (début)](captures/partie5-deployer-modele-v1-a.png)
![Déployer le modèle v1 (fin)](captures/partie5-deployer-modele-v1-b.jpg)

L'en-tête de l'interface affiche « eps-assistant:v1 · modèle prêt · RAG prêt » :

![Interface v1](captures/partie5-interface-v1.jpg)

### Partie 7 — v2 par un commit, puis retour arrière

**Premier déploiement de v2** (commit `db98e33`) : téléchargement, vérification `OK`, création de `mon-assistant:v2`, puis « modèle mon-assistant:v2 en service ».

![Déploiement v2 (début)](captures/partie7-deployer-v2-a.png)
![Déploiement v2 (fin)](captures/partie7-deployer-v2-b.jpg)

L'interface est servie par `mon-assistant:v2` :

![Interface v2](captures/partie7-interface-v2.jpg)

**Retour à v1** : relance de l'exécution de la partie 5. Le journal affiche « Déjà présent dans Ollama : rien à télécharger », et le service est revenu à v1 en 36 secondes. J'ai ensuite relancé l'exécution la plus récente pour revenir à v2.

![Retour à v1](captures/partie7-retour-v1.jpg)

### Partie 8 — Interface personnalisée

Modifications :
- couleur principale `#0f766e` (vert canard), et `#14b8a6` en mode sombre ;
- bandeau coloré avec le sous-titre « l'assistant de l'école » ;
- bulles arrondies et ombrées ;
- message d'accueil ;
- titre de l'onglet « Assistant de Chedli » ;
- **modification personnelle (8.6)** : un pied de page « Réalisé par Mohamed Chedli Layouni · Assistant de l'École Polytechnique de Sousse » et une couleur dédiée au mode sombre.

**Avant :**

![Avant](captures/partie7-interface-v2.jpg)

**Après :**

![Après](captures/partie8-apres.jpg)

**Test en échec (8.5)** : `test_page_accueil` cherchait « LLM Lab » dans la page, et `deploy` a été ignoré. J'ai corrigé le test pour qu'il vérifie « Assistant de » : le pipeline est repassé au vert.

![Test en échec 8.5](captures/partie8-test-en-echec.jpg)

### Partie 9 — Questions de synthèse

1. **Pourquoi le modèle n'est pas dans Git ?** Un fichier de 2 Go est trop gros pour Git : GitHub refuse les fichiers de plus de 100 Mo, et chaque version alourdirait l'historique pour toujours. Le dépôt contient à la place la **description** du modèle (`deploy/modele.env`) : nom, version, chemin S3, empreinte SHA-256 et prompt système. Le fichier lui-même est dans le registre S3.
2. **L'empreinte SHA-256** garantit que le fichier déployé est **exactement** celui qui a été validé : pas de téléchargement corrompu, pas de fichier remplacé. Si quelqu'un remplaçait le fichier dans S3 sans changer `deploy/modele.env`, l'empreinte calculée ne correspondrait plus. Le script refuserait alors le déploiement (code 1) et l'ancien modèle resterait en service.
3. **URL d'envoi plutôt qu'identifiants dans Colab** : une URL pré-signée ne permet **qu'une seule action** (écrire un objet précis) et **expire** rapidement. Coller des identifiants AWS dans Colab exposerait des droits complets sur le compte dans un notebook stocké chez Google, qu'on pourrait partager ou laisser fuiter. En plus, les identifiants du Learner Lab changent à chaque session.
4. **Le versionnage du bucket** protège contre l'**écrasement** ou la **suppression accidentelle** d'un objet. Si l'on réécrit `eps-assistant/v1/model.gguf` par erreur, l'ancienne version reste récupérable. Le chemin `v1/v2` est une convention de nommage ; le versionnage S3 est une garantie technique en plus.
5. **Pourquoi le retour à v1 a été si rapide ?** `eps-assistant:v1` était **encore présent dans Ollama** : pas de téléchargement ni de création, seulement la modification de `.env` et le redémarrage du conteneur de l'API. Avec 20 versions successives, il faudrait prévoir le **nettoyage** des anciens modèles (`ollama rm`), car chacun occupe 2 Go sur un disque de 30 Go. On pourrait par exemple ne garder que les 2 ou 3 dernières versions dans Ollama, et laisser les autres dans S3, avec une règle de cycle de vie pour les plus anciennes.

---

## Bonus A — Bascule directe entre v1 et v2

J'ai ajouté l'en-tête `X-Modele` dans `app/main.py`, et l'interface affiche le nom du modèle sous chaque réponse. J'ai aussi créé les profils `deploy/v1.env` et `deploy/v2.env`, et le script accepte maintenant un profil en argument.

La bascule directe prend 1,4 s vers v1 et 1,6 s vers v2, sans aucun téléchargement :

![Bascule v1](captures/bonusA-bascule-v1.png)
![Bascule v2](captures/bonusA-bascule-v2.png)

Même question, une réponse signée `eps-assistant:v1`, puis une signée `mon-assistant:v2` :

![Réponses v1 et v2](captures/bonusA-reponses-v1-v2.jpg)

**10.5 — Bascule directe ou bascule par commit ?** Juste avant de pousser ce compte rendu, j'ai basculé l'instance en direct sur **v1**. Ce commit ne touche pas `deploy/modele.env`. Après le pipeline, le modèle en service est pourtant **`mon-assistant:v2`** : le job `deploy` relance `deployer_modele.sh` avec `deploy/modele.env`, qui décrit v2. La bascule directe n'était inscrite nulle part dans le dépôt, et le pipeline l'a écrasée.

En production, on préfère la **bascule par commit** pour trois raisons :
- le dépôt reste la **source de vérité** sur ce qui est en service ;
- chaque changement est **tracé**, **relu** et **testé** par le pipeline ;
- on peut **revenir en arrière** de façon reproductible.

Une bascule directe sur la machine est invisible, non tracée, et le prochain déploiement l'annule.
