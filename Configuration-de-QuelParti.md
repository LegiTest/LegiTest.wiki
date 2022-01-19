Ce guide vous sera utile si vous souhaitez déployer une instance de QuelParti.

## Serveur

Le serveur de QuelParti a un usage assez limité : servir le résultat global, effectuer les publications automatiques sur Twitter et récupérer les participations individuelles. Si vous n’avez pas besoin de ces fonctionnalités, **ce module est entièrement facultatif** ; l’application cliente ne fonctionne qu’à l’aide de fichiers statiques et s’adaptera automatiquement si elle détecte que le serveur est indisponible.

### platforms.json

Ce fichier se situe dans `config/server/` et sert à ajuster des paramètres propres à chaque domaine utilisé pour récupérer les résultats individuels, afin de générer le résultat global. Il définit une « liste de plateformes », car une seule instance de QuelParti peut théoriquement fonctionner sur plusieurs domaines en même temps.

*Note : en pratique, il est nécessaire d’ajuster encore le fonctionnement interne du logiciel pour finaliser cette fonctionnalité.*

Une « plateforme » est une instance du logiciel et dispose d’un endpoint API pour enregistrer les résultats.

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