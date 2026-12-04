# TourismeGeo

**Bases :** MongoDB + Redis. **Accent :** sharding, clé de partitionnement.

## **Contexte.** 
Un office de tourisme fictif recense chutes, lacs, gîtes, restaurants et sites culturels du Grand Nord, avec les avis des visiteurs.

## **Fonctionnalités.**
- **F1** Points d'intérêt avec index `2dsphere` ; recherche à proximité (`$near`) et dans un département (`$geoWithin`, polygones).
- **F2** Avis et notes ; note moyenne tenue à jour.
- **F3** Classement des sites les plus consultés dans Redis.
- **F4** Itinéraire de visite sur plusieurs jours.

## **Requêtes minimales.** 
- Q1 sites à moins de 10 km ;
- Q2 sites d'un département par catégorie ;
- Q3 avis récents d'un site ;
- Q4 sites les mieux notés ;
- Q5 sites tendance de la semaine.

## **Distribution et cohérence.** 
Cluster partitionné : serveurs de configuration, 2 partitions, routeur `mongos`. Comparer deux clés de partitionnement (département, hachage de l'identifiant) : répartition des données et requêtes ciblées ou diffusées.

## **Concurrence.** 
Avis simultanés sur un même site : tenir somme et nombre par `$inc` plutôt que recalculer la moyenne côté client.

## **Analytique.** 
Notes par catégorie, sites tendance, fréquentation par saison.

## **Volume.** 
- 5 000 sites,
- 100 000 avis,
- 20 000 utilisateurs.

**Pour aller plus loin.** Carte interactive (Leaflet).
