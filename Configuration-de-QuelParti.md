Ce guide vous sera utile si vous souhaitez déployer une instance de QuelParti.

## Serveur

Le serveur de QuelParti a un usage assez limité : servir le résultat global, effectuer les publications automatiques sur Twitter et récupérer les participations individuelles. Si vous n’avez pas besoin de ces fonctionnalités, **ce module est entièrement facultatif** ; l’application cliente ne fonctionne qu’à l’aide de fichiers statiques et s’adaptera automatiquement si elle détecte que le serveur est indisponible.

### platforms.json

Ce fichier se situe dans `config/server/` et sert à ajuster des paramètres propres à chaque domaine utilisé pour récupérer les résultats individuels, afin de générer le résultat global. Il définit une « liste de plateformes », car une seule instance de QuelParti peut théoriquement fonctionner sur plusieurs domaines en même temps.

*Note : en pratique, il est nécessaire d’ajuster encore le fonctionnement interne du logiciel pour finaliser cette fonctionnalité.*

Une « plateforme » est une instance du logiciel et dispose d’un endpoint API pour enregistrer les résultats. Cela dit, une instance peut être déployée sur plusieurs plateformes.

```json
[
    {
        "id": 1,
        "host": "localhost",
        "name": "Your domain",
        "begin_at": "2021-10-01",
        "end_at": "2022-10-01",
        "minimum_participations": 1000,
        "groups": [ 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 ]
    }
]
```

1. Renommez `platforms.json.example` en `platforms.json`.
2. Entrez vos paramètres selon les informations suivantes :
- `id` est un identifiant arbitraire utilisé en interne (`platform_id` dans la base de données). Incrémentez-le à chaque fois que vous ajoutez une plateforme.
- `host` est le nom de domaine utilisé par votre plateforme. Peut être un sous-domaine.
- `name` est pour le moment une variable non utilisée qui peut vous servir d’indication.
- `begin_at` est la date de début de la collecte des résultats.
- `end_at` est la date de fin de cette collecte. Pour especter un délai de rétention des données adapté à la finalité recherchée, en accord avec le RGPD, cette date ne devrait pas être supérieure à un an après `begin_at`.
- `minimum_participations` : le nombre minimum de participations individuelles à collecter avant que QuelParti puisse calculer les résultats. 500 est considéré comme un strict minimum afin que les résultats soient un minimum représentatifs.
- `groups`: Un tableau contenant l’index de chaque groupe politique compris dans le test. QuelParti refusera les données si elles ne ciblent pas l’ensemble de ces groupes politiques.


### config.toml

Ce fichier se situe dans `config/server/` et définit les paramètres généraux du serveur de QuelParti.

```toml
# Which address and port the webserver must listen on
bind_address = "localhost"

bind_port = 8000

# Show statistics on whitelisted/blacklisted IPs at startup
show_stats = false

# Debug mode: displays more information on received requests
debug_mode = true

# Database path
database_path = "postgres://user:passwordCHANGEMEPLEASE@localhost:port/database"

# Random key for CSRF token
# openssl rand -base64 32
csrf_key = "CHANGE ME"

# Give as less information as possible to attackers
# Display success even when a submission fails
hide_errors = true

# Do not post on social networks when this option is true
do_not_publish = true

# AbuseIPdb API key.
abuseipdb_api_key = ""

# Twitter API client id.
twitter_api_client_id = ""

# Twitter API client secret.
twitter_api_client_secret = ""

# Twitter API oauth token.
twitter_api_oauth_token = ""

# Twitter API oauth secret.
twitter_api_oauth_secret = ""
```

1. Renommez `config.toml.example` en `config.toml`.
2. Entrez vos paramètres selon les commentaires dans le fichier, qui ne devraient pas nécessiter d’explications supplémentaires.
- `hide_errors` permet d’éviter que des personnes malintentionnées utilisent les réponses de QuelParti pour deviner si leur participation a été enregistrée ou non et d’agir en conséquence. Il s’agit d’une forme de sécurité par l’obscurité.
- Pour Twitter, il vous faudra demander un compte développeur, cela peut prendre une semaine. Si vous ne souhaitez pas utiliser Twitter, définissez `do_not_publish` à `true` et laissez les champs vides.
- Pour AbuseIPdb, la récupération du token se fait depuis votre espace membre. L’utilisation de AbuseIPdb ne devrait pas être obligatoire et il devrait être possible d’ajouter une option pour le désactiver.

## Client

### organes.json

Ce fichier se situe dans `config/client/` et définit la liste des organes politiques utilisés pour le test (les groupes parlementaires).  
Contrairement à ce que pourrait indiquer son emplacement, ce fichier est également utilisé par le serveur de QuelParti (si disponible).

Il est censé représenter la liste des organes politiques utilisés à l’AN.

Ce fichier est utilisé par le script `compile-results.py` pour générer `data/acteurs.json`, utilisé par le client QuelParti.

```json
[
    {
        "id": 1,
        "name": "Agir ensemble",
        "abrev": "AGIR-E",
        "display": true,
        "color": "#C7C034",
        "aliases": [
            "PO771923"
        ]
    },
    ...
]
```

1. Renommez `organes.json.example` en `organes.json`.
2. Entrez vos paramètres selon les informations suivantes :
-  `id` est un identifiant arbitraire utilisé en interne (`group_id` dans la base de données). Incrémentez-le à chaque fois que vous ajoutez un groupe.
- `name` est le nom complet du groupe (à raccourcir éventuellement, s’il est beaucoup trop long pour l’affichage dans l’application).
- `abrev` est l’abréviation du nom du groupe.
- `display` définit si le groupe est affiché dans la liste des organes politiques ou non. Cette variable est généralement à `true` pour tous les groupes sauf NI, qui n’est pas un groupe parlementaire.
- `color` : la couleur officielle du groupe.
- `aliases` : les organes parlementaires que l’on considère comme apparentés au groupe. Les votes des parlementaires de ce groupe apparenté seront comptés dans les votes du groupe parent.
    - Exemple : les voix des membres du groupe Nouvelle Gauche (NG) seront comptabilisés pour le groupe Socialistes et apparentés (SOC).
    - Plus d’informations sur [la méthodologie](https://github.com/QuelParti/QuelParti/blob/main/METHODOLOGY.md).

Répétez l’opération pour chaque groupe parlementaire.

### picks.json

Ce fichier se situe dans `config/client/` et définit la liste des questions du test.
Contrairement à ce que pourrait indiquer son emplacement, ce fichier est également utilisé par le serveur de QuelParti (si disponible).

```json
    {
        "id": "VTANR5L15V1713",
        "question_id": 1,
        "name": "Interdire le glyphosate",
        "description": "Le glyphosate est l'herbicide le plus utilisé au monde. Son usage a été multiplié par 100 en 40 ans.",
        "arguments": [
            {
                "type": "pour",
                "comment": "Ce pesticide est dangereux pour la nature. Il est reconnu comme « probablement cancérigène » par l'OMS. Il est utilisé en masse dans l'agriculture industrielle. Écotoxique, il contamine les sols, l'air et l'eau, affectant gravement la biodiversité."
            },
            {
                "type": "contre",
                "comment": "À l'heure actuelle, il n'existe pas d'alternative qui soit aussi simple, rapide et peu coûteuse. Pour s'en passer, il serait nécessaire de changer nos pratiques culturales. Cela mettrait nos agriculteurs en difficulté."
            }
        ],
        "question": "Proposition de loi : Interdire le glyphosate après deux ans de transition.",
        "abbr": "l'interdiction du glyphosate",
        "sources": [
            {
                "name": "Dossier législatif : Interdiction du glyphosate",
                "link": "https://www.assemblee-nationale.fr/dyn/15/dossiers/glyphosate_interdiction"
            },
            {
                "name": "Compte-rendu : Séance du jeudi 21 février 2019",
                "link": "https://www.assemblee-nationale.fr/dyn/15/comptes-rendus/seance/session-ordinaire-de-2018-2019/deuxieme-seance-du-jeudi-21-fevrier-2019"
            },
            {
                "name": "Scrutin public sur la motion de renvoi en commission, déposée par M. Gilles Le Gendre, de la proposition de loi demandant l'interdiction du glyphosate (première lecture).",
                "link": "https://www2.assemblee-nationale.fr/scrutins/detail/(legislature)/15/(num)/1713"
            }
        ],
        "invert_votes": true
    },
    ... 
```

1. Renommez `picks.json.example` en `picks.json`.
2. Entrez vos paramètres selon les informations suivantes :
- `id`: l’identifiant du scrutin public dans les données ouvertes de l’Assemblée nationale.
- `question_id` est un identifiant arbitraire utilisé en interne (`question_id` dans la base de données). Incrémentez-le à chaque fois que vous ajoutez une question.
- `name` : le nom de la question, en titre dans l’application.
- `description` : la description de la question, qui doit être la plus objective possible et ne pas rentrer dans les détails. Elle doit définir en quelques mots les termes techniques de la question qui pourraient ne pas être grand public.
- `arguments` : un tableau d’objets listant les arguments des députés.
    - `type`: doit être `pour`, `contre` ou `abstention`. L’argument `abstention doit être évité autant que possible dans la mesure où il ne définirait pas toutes les raisons des députés abstentionnistes en un seul argument.
    - `comment` : le texte de l’argument. Dans QuelParti, il s’agit essentiellement de citations des députés.
- `question` : la question finale posée à l’utilisateur, qui doit cliquer sur Pour, Contre ou Abstention. Doit être courte et reformuler le titre de la question sous la forme interrogative.
- `abbr` : le titre de la question en version abrégée pour un usage dans le tableau détaillé après l’écran des résultats.
- `sources` : les liens vers les pages officielles ayant servi à définir les arguments et la question. Habituellement : le dossier législatif, le scrutin public et le compte-rendu de séance. Si disponible, également l’amendement.
    - `name` : Le nom du lien.
    - `link` : l’URL de la page.
- `invert_votes` : valeur booléenne qui inverse les résultats du vote (pour -> contre et contre -> pour). Utile lorsque le scrutin original contient une double négation et que l’on souhaite simplifier la formulation pour la rendre plus accessible.
    - Exemple : Motion de **rejet** préalable pour la proposition de loi visant à **interdire** le glyphosate -> **interdiction** du glyphosate.

Répétez l’opération pour chaque question.

## Filtres

Cette section concerne les **filtres anti-spam du serveur de QuelParti**. Si vous n’utilisez pas le module serveur, vous pouvez passer cette étape.

L’arborescence des dossiers de configuration des filtres est définie comme suit :
```
/config/
├─ filters/
│  ├─ generated/
│  │  ├─ asn-list.csv
│  │  ├─ asn-blacklist.csv
│  │  ├─ ip-whitelist.csv
│  │  ├─ ip-blacklist.csv
│  ├─ custom/
│  │  ├─ asn-list.csv
│  │  ├─ asn-blacklist.csv
│  │  ├─ ip-whitelist.csv
│  │  ├─ ip-blacklist.csv
```

- Les fichiers dans le dossier `generated/` ont été générés par le script `scripts/filters/generate.sh`.
- Les fichiers dans le dossier `custom/` sont des ajouts manuels à cette liste, qui sont simplement ajoutés aux fichiers `config/custom/generated/` par le script mentionné ci-dessus, lors de la récupération des listes de filtres.

Les IPv4 dans ces fichiers sont représentés sous la forme de nombres entiers (i32) afin d’accélérer le traitement dans le logiciel.

Leur syntaxe est définie comme suit :
- `asn-list.csv` définit la liste des numéros d’AS du monde entier et leurs plages d’IPv4. Cette liste de 15 Mo est utilisée pour éviter que le programme recoure à des bibliothèques tierces pour fonctionner (notamment `whois`).
    - Première colonne : Première IP de la plage d’IPv4.
    - Deuxième colonne : Dernière IP de la plage d’IPv4.
    - Troisième colonne : Le numéro d’AS.
    - Exemple : `0,16777215,41887`.
- `asn-blacklist.csv` est la liste des numéros d’AS bloqués par QuelParti. Une IP appartenant à ces AS ne sera pas comptabilisée dans les résultats et recevra un `abuse_code` spécifique pour l’identifier dans la base de données.
    - Première colonne : le numéro d’AS.
    - Seconde colonne : le `abuse_code` associé.
    - Exemple : `612,1100`.
- `ip-whitelist.csv` est la liste des plages IPv4 autorisées par QuelParti. Une IP ne faisant pas partie de ces plages d’IP ne sera pas comptabilisée dans les résultats et recevra l’`abuse_code` 1000. Par défaut, QuelParti whitelist les IPv4 françaises (et outre-mer) uniquement.
    - Première colonne : Première IP de la plage d’IPv4.
    - Seconde colonne : Dernière IP de la plage d’IPv4.
    - Exemple : `28536832,28540927`.
- `ip-blacklist.csv` est la liste des IPv4 uniques et des plages IPv4 bloquées par QuelParti. Une IP présente dans cette liste ne sera pas comptabilisée dans les résultats et recevra un `abuse_code` spécifique.
    - Première colonne : Première IP de la plage d’IPv4. S’il ne s’agit que d’une seule IP, cette colomne correspond alors à l’IP en question.
    - Deuxième colonne : Dernière IP de la plage d’IPv4. S’il ne s’agit que d’une seule IP, ce champ est vide.
    - Troisième colonne : l’`abuse_code` associé à l’IP ou la plage.
    - Exemple : `2953470920,,1001`.