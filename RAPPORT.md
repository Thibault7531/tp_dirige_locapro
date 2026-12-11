# Rapport · Projet TP dirigé LocaPro

**Étudiant :** <login>

Pour chaque étape : la mesure obtenue (reprise de `results/mesures.json`), la limite constatée, et pourquoi passer à la base suivante. Deux ou trois phrases suffisent ; c'est le raisonnement qui est évalué.

## Les sept étapes

| Étape | Base | Mesure obtenue | Limite constatée | Pourquoi passer à la suivante |
| --- | --- | --- | --- | --- |
| 1 | PostgreSQL | recherche à 3 critères, EAV (ms) : 5.316 <br/> table large : cases vides (%) : 82.1 | On observe que lorsqu'on souhaite faire un catalogue de produit en SQL, on doit choisir entre avoir des tables avec beaucoup de case vides et avoir un temps de réponse élevé pour rechercher les différents attributs d'un produit | MongoDB range les données sous forme de documents qui permet de regrouper toutes les données au même endroit. Cela permet d'éviter les jointures coûteuses sans pour autant utiliser inutilement de l'espace mémoire. |
| 2 | MongoDB | lecture d'une fiche, 32 clients, p95 (ms) : 2.655| On observe que lors d'une forte charge, le temps de réponse de la base MongoDB augmente fortement. Cela peut être dû au fait que chaque lecture lit le document en entier et refait le travail de recherche dans la base.| Redis stocke toutes les informations dans la RAM et permet de trouver les valeurs très rapidement grâce à un mécanisme clé-valeur. De plus, les données dans Redis sont éphémères et ne sont valables pendant une période prédéfinie. Cela permet d'y stocker des données éffémères comme des paniers. |
| 3 | Redis | durée d'affichage d'un tarif périmé (s), cache de 10 s : 10.0 <br/> un an d'historique en mémoire (Go) : 413 | On observe que même si Redis est très rapide pour l'accès aux données, on en paye le prix en espace mémoire qui peut facilement dépasser la quantité disponible sur le serveur. De plus, l'usage de Redis comme cache fait qu'une modification dans la base MongoDB n'apparait qu'une fois la clé dans Redis expirée. Si la machine Redis tombe, on se retrouve à utiliser MongoDB avec des temps de latence plus élevés. | Cassandra répartit les données automatiquement en fonction d'une clé de partition. De plus, si une machine Cassandra tombe, un log est gardé pour ne pas perdre les données et d'autres noeuds peuvent assurer le service. |
| 4 | Cassandra | requête hors clé avec ALLOW FILTERING (ms) : 17.648| On observe qu'on ne peut pas faire des requêtes qui nécessitent de filtrer les données avec Cassandra. La manière dont les données sont stockées font que le temps de latence pour obtenir des données filtrées est largement supérieur à l'obtention de données sans filtre. | Neo4j est une base de données graphe. On stocke des relations entre des noeuds. Cela permet de faciliter la requête "les clients qui ont loué cet équipement ont aussi loué" car on accéder à tout les client qui ont loué un objet puis les autres produits loués directement sans avoir à faire de jointures |
| 5 | Neo4j | équipements pour la terrasse introuvables par le nom : 337| On observe que même si Neo4j nous permet de trouver rapidement des recommandations suivant ce que d'autres utilisateurs ont loués, Neo4j ne permet pas de retrouver des produits en fonction de leur utilisation. Un mot de recherche doit figurer dans le nom du produit pour pouvoir être trouvé.| pgvector permet de faire des recherches sur la semantique des mots. Cela permet de trouver des produits sans connaitre leur nom.|
| 6 | pgvector | En recherche vectorielle pure, le MRR atteint 0,62 sur les mots-clés, 0,64 sur les intentions et 0,0 sur les références. En recherche par fusion, le MMR obtient 1,0 sur les mots-clés, 0,88 sur les intentions et 0,88 sur les références. | La recherche vectorielle n'est pas parfaite et ne permet pas de retrouver tout les produits qui correspondent à la recherche. | Aucune des bases de données ne répond à tout les besoins de la solution. Les différents types de données ainsi que les différentes requêtes faites sur ces données nécessitent d'utiliser plusieurs bases de données pour répondre au mieux au différents besoins.|
| 7 | Assemblage | location fiable : incohérences avant rattrapage : 41 <br/> location fiable : incohérences après rattrapage : 0 <br/> rattrapage des événements en attente (ms) : 60.3| Lorsqu'on utilise plusieurs bases de données dans une même application, il faut faire attention à ce qu'elles soient synchronisés. Il faut constemment faire attention à ce que les données soient cohérentes entre toutes les bases. Si une base de données tombe en panne, alors il est possible que les données des autres bases de données soient incohérente.| L'architecture finale avec la notion de boite d'envoi permet de garantir que les bases de données seront cohérentes à terme. Cela signifie que même si une base tombe en panne, alors les données redeviendront cohérentes une fois la base de données de nouveau opérationnelle.|

**Conditions de mesure** (machine, mémoire donnée à Docker, nombre de clients simultanés, autres programmes ouverts) :

## Questions de l'étape 4

- Avec N = 3, quels couples (R, W) garantissent de relire la dernière écriture ?
Avec R + W > 3, on obtient les couples: (2, 2), (1, 3), (3, 1), etc...

- Pourquoi `QUORUM` survit-il à la panne d'un nœud, et pas `ALL` ?
QUORUM survit à la panne d'un noeud car il ne nécessite que la majorité des noeuds (2 dans notre cas) alors que ALL nécessite les 3 noeuds?

## Questions de l'étape 7

- Pourquoi PostgreSQL passe-t-il en premier, et pourquoi l'événement est-il écrit dans la même transaction que la réservation ?

PostgreSQL est utilisé comme source de vérité. Elle garde toutes les données sensible et on garantit que toutes les données dans cette bases sont correctes. L'événement est écrit dans la même transaction que la réservation car il doit avoir lieu que si la réservation est possible. Si la réservation est possible, alors les informations sont propagées sur toutes les bases. Si la réservation n'est pas possible, alors rien n'est fait.

- Pendant la panne du graphe, que voit le client avec la location directe, et avec la location fiable ? Combien de désaccords restent dans chaque cas ?

Avec la location directe, le client voit une erreur et sa réservation n'est pas prise en compte. Il devra refaire sa réservation une fois le graphe opérationnel.
Avec la location fiable, la réservation est pris en compte et sera propagée à toutes les bases une fois que toutes les bases sont opérationnelles.

- Qu'est-ce qui rend chaque effet de `propager()` rejouable ? Que se passerait-il sans cela ?

Pour Redis, supprimer une clé est naturellement idempotent. Resupprimer une clé ne change rien. L'instruction zincrby n'étant pas idempotent, l'utilisation de sadd permet de savoir si une réservation était déjà prise en compte dans Redis.
Pour Cassandra, l'insertion d'une ligne avec la même clé primaire qu'auparavant ne fait que remplacer cette ligne. L'opération est donc idempotente. Pour Neo4j, l'utilisation de MERGE permet de vérifier l'existance d'une même relation pour éviter les doublons.
Sans tout cela, on risque que suivant le nombre d'essai pour mettre à jour les bases, les données changent et soient incorrectes.

- Que garantit la boîte d'envoi, et que ne garantit-elle pas ? Pourquoi ne pas faire une seule transaction sur les quatre bases ?

La boite d'envoi garantie que les bases de données seront cohérente au bon d'un certain temps (Quand toutes les bases sont accessibles). Elle ne garantit pas que les données sont cohérente en tout temps. Si, une des bases n'est pas accessible, les bases qui ont été mise à jour avant garderont les nouvelles données et celles mises à jour après n'auront pas les nouvelles données. Faire une seule transaction sur les quatre bases nécessite de pouvoir commit la transaction seulement si toutes les bases sont accessibles. Or, PostgreSQL, Redis, Cassandra et Neo4j ne possèdent pas de moyen unifié de faire une transaction. Il faudrait donc faire une transaction sur chaque base. Ce qui revient à faire un système de boite d'envoi.

## Architecture finale

Une ligne par donnée de LocaPro.

| Donnée | Base | Copies | Niveau de garantie | Mesure qui justifie ce choix |
| --- | --- | --- | --- | --- |
| Réservations et parc | PostgreSQL | 1 | Les transactions permettent de ne pas faire de surréservation et de garder des données cohérentes | locations confirmées (10 unités, 50 clients): 10 |
| Catalogue des équipements | MongoDB| 3| Cohérence forte et lecture rapide| Aucune colonne Null dans un document contre 82,1% de colonne Null dans une base SQL. Lecture du document en une seule fois (2.094 ms pour 16 clients en simultanés) |
| Panier | Redis| 1| Ephémère| Les opérations faites directement dans la RAM permettent des écritures fréquentes.|
| Cache des fiches, équipements les plus loués | Redis| 1| Cohérence à terme (expiration + invalidation)| 0.836 ms pour lire une fiche produit dans MongoDB contre 0.343 ms pour Redis. |
| Historique de navigation | Cassandra| 3| Cohérence réglable (ALL, QUORUM, ONE)| Cassandra est optimisé pour l'écriture rapide: 7311 événements par secondes. Permet de stocker une très grande quantité de données: 413 Go pour un an d'historique.|
| Recommandations | Noe4j| 1| Cohérence à terme (MERGE)| Pour faire des recommandations à 3 sauts: 23.763 ms pour Neo4j contre 1184.929 ms pour une base SQL.|
| Recherche (mots et sens) | PostgreSQL + pgvector | 1 | Transactions| La fusion RRF atteint un score de 1,0 (mots-clés), 0,88 (intentions) et 0,88 (références)|


**Ce qui casserait d'abord avec cent fois plus d'utilisateurs, et pourquoi :**

Avec cent fois plus d'utilisateurs, la base PostgreSQL pourrait être la première à casser. Cette base est utilisée comme seule source de vérité. Elle doit donc être utilisée dans beacoup d'actions sur l'application. L'utilisation de transactions qui verrouillent les données peut limiter la nombre d'accès possible surtout lors de charges importantes. De plus, si cette base ne fonctionne plus, alors aucune autre ne fonctionne et l'application est à l'arret. Pour résoudre ce problème, il pourrait être envisagé de déployer plusieurs copies dans des régions différentes pour traiter le traffic de régions majoritaires dans les requêtes.