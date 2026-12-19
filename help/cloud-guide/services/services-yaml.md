---
title: Configuration des services
description: Découvrez comment configurer les services utilisés par Adobe Commerce sur les infrastructures cloud, telles que MySQL, Redis et Elasticsearch.
feature: Cloud, Configuration, Services
exl-id: ddf44b7c-e4ae-48f0-97a9-a219e6012492
last-update: 2026-09-01
TQID: 'https://experienceleague.adobe.com/qvCjqNc8E9QGme-zM42vMg-kb1WjwTlWUqjbm-NI2bg'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 5a951749-fac9-5bc7-9a98-ebe4ff066437
    internal-label: Cloud
  - id: da76473c-f99b-5ad0-9b14-896aed473f8a
    internal-label: Services
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 0cc9fc7a7e7c02d42104727aa3fb3dd4430f0888
workflow-type: tm+mt
source-wordcount: '1229'
ht-degree: 0%
---
# Configuration des services

Le fichier `services.yaml` définit les services pris en charge et utilisés par Adobe Commerce sur les infrastructures cloud, telles que MySQL, Redis ou Valkey, et Elasticsearch ou OpenSearch. Vous n’avez pas besoin de vous abonner à des fournisseurs de services externes.

>[!NOTE]
>
>Le fichier `.magento/services.yaml` est géré localement dans le répertoire `.magento` de votre projet. Lors du déploiement, Adobe Commerce sur l’infrastructure cloud utilise cette configuration pour fournir des services pris en charge pour l’environnement cible. Le répertoire `.magento` étant supprimé du serveur distant après le déploiement, `services.yaml` n&#39;existe pas dans l&#39;environnement déployé.

Le script de déploiement utilise les fichiers de configuration du répertoire `.magento` pour fournir à l’environnement les services configurés. Un service devient disponible pour votre application s&#39;il est inclus dans la propriété [`relationships`](../application/properties.md#relationships) du fichier `.magento.app.yaml`. Le fichier `services.yaml` contient les valeurs _type_ et _disk_. Le type de service définit le service _name_ et _version_.

La configuration de service dans `.magento/services.yaml` est distincte des dépendances de package PHP et Composer définies dans `composer.json` et verrouillées dans `composer.lock`.

## Lorsque des modifications de service s’appliquent

La modification d’une configuration de service entraîne la mise en service de l’environnement par un déploiement avec les services mis à jour, ce qui affecte les environnements suivants :

- Tous les environnements de démarrage, y compris la production `master`
- Environnements d’intégration Pro

{{$include /help/_includes/pro-services-support.md}}

## Services par défaut et pris en charge

Adobe Commerce sur l’infrastructure cloud prend en charge les services suivants, qui peuvent être configurés pour votre projet :

- [ActiveMQ](activemq.md)
- [MySQL](mysql.md)
- [Redis](redis.md) ou [Valkey](valkey.md)
- [RabbitMQ](rabbitmq.md)
- [Elasticsearch](elasticsearch.md)
- [OpenSearch](opensearch.md)

>[!NOTE]
>[Mettez à niveau RabbitMQ de manière séquentielle entre les versions disponibles](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/configure/service/rabbitmq#upgrading-the-rabbitmq-service). Par exemple, ne mettez pas directement à niveau la version 3.9 vers la version 4.1.
>
>Pour vous assurer que vos files d’attente de messages personnalisées sont recréées dans RabbitMQ après la mise à niveau vers une nouvelle version, déclenchez un déploiement complet.

## Affichage des services et des versions configurés

Vous pouvez afficher des exemples de définitions de service et de valeurs de disque dans le fichier [`services.yaml` de modèle actuel](https://github.com/magento/magento-cloud/blob/master/.magento/services.yaml). Les versions de service par défaut et prises en charge dépendent de votre version d’Adobe Commerce et du modèle cloud actuel.

L’exemple suivant illustre les définitions de service dans le fichier de configuration `services.yaml` :

```yaml
mysql:
    type: mysql:11.8
    disk: 5120

cache:
    type: valkey:9.0

opensearch:
    type: opensearch:3  # minor version not required; uses latest
    disk: 1024

rabbitmq:
    type: rabbitmq:4.3
    disk: 1024

activemq-artemis:
    type: activemq-artemis:2.42
    disk: 1024
```

## Valeurs de service

Indiquez l’ID de service et la configuration du type de service `type: <name>:<version>`. Si le service utilise le stockage persistant, vous devez fournir une valeur de disque.

Utilisez le format suivant :

```yaml
<service-id>:
    type: <name>:<version>
    disk: <value-MB>
```

### `service-id`

La valeur `service-id` identifie le service dans le projet. Vous pouvez uniquement utiliser des caractères alphanumériques minuscules : `a` à `z` et `0` à `9`, par exemple `valkey`.

Cette valeur _service-id_ est utilisée dans la propriété [`relationships`](../application/properties.md#relationships) du fichier de configuration `.magento.app.yaml` :

```yaml
relationships:
    valkey: "valkey:valkey"
```

Vous pouvez nommer plusieurs instances de chaque type de service. Par exemple, vous pouvez utiliser plusieurs instances Valkey, une pour la session et une pour le cache.

```yaml
valkey:
    type: valkey:<version>

valkey2:
    type: valkey:<version>
```

Renommer un service dans le fichier `services.yaml` :

- Le service existant avant de créer un service avec le nouveau nom que vous spécifiez.
- Toutes les données existantes pour le service sont supprimées. Adobe vous recommande de [sauvegarder votre environnement de démarrage](../storage/snapshots.md) avant de modifier le nom d’un service existant.

### `type`

La valeur `type` spécifie le nom et la version du service. Par exemple :

```yaml
mysql:
    type: mysql:10.4
```

### `disk`

La valeur `disk` spécifie la taille de l&#39;espace de stockage persistant sur le disque (en Mo) à allouer au service. Les services qui utilisent le stockage persistant, tels que MySQL, doivent fournir une valeur de disque. Les services qui utilisent la mémoire au lieu du stockage persistant, tels que Valkey, ne nécessitent pas de valeur de disque.

```yaml
mysql:
    type: mysql:10.4
    disk: 5120
```

La quantité de stockage par défaut actuelle par projet est de 5 Go, soit 5 120 Mo. Vous pouvez répartir ce montant entre votre application et chacun de ses services.

## Relations de service

Dans Adobe Commerce sur les projets d’infrastructure cloud, les [relations](../application/properties.md#relationships) de service configurées dans le fichier `.magento.app.yaml` déterminent les services disponibles pour votre application.

Vous pouvez récupérer les données de configuration pour toutes les relations de service à partir de la variable d&#39;environnement [`$MAGENTO_CLOUD_RELATIONSHIPS`](../environment/variables-cloud.md). Les données de configuration incluent le nom, le type et la version du service, ainsi que tous les détails de connexion requis tels que le numéro de port et les informations d’identification.

### Vérifier les relations à partir de votre environnement de développement local

1. Dans votre environnement de développement local, affichez les relations pour l’environnement actif.

   ```bash
   magento-cloud relationships
   ```

1. Confirmez les éléments `service` et `type` à partir de la réponse. La réponse fournit des informations de connexion, telles que l’adresse IP et le numéro de port.

   >Exemple de réponse abrégée

   ```yaml
   valkey:
       -
   ...
           type: 'valkey:8.0'
           port: 6379
   opensearch:
       -
   ...
           type: 'opensearch:3'
           port: 9200
   database:
       -
   ...
           type: 'mysql:11.8'
           port: 3306
   ```

### Vérifier les relations dans les environnements distants

1. Utilisez SSH pour vous connecter à l’environnement distant.

1. Répertorier les données de configuration des relations pour tous les services configurés dans l’environnement.

   ```bash
   echo $MAGENTO_CLOUD_RELATIONSHIPS | base64 -d | json_pp
   ```

   ou utilisez la commande `ece-tools` suivante pour afficher les relations :

   ```bash
   php ./vendor/bin/ece-tools env:config:show services
   ```

1. Confirmez les éléments `service` et `type` à partir de la réponse. La réponse fournit des informations de connexion, telles que l’adresse IP, le numéro de port, le nom d’utilisateur et le mot de passe requis.

## Versions des services

Les versions déployées et testées sur l’infrastructure cloud déterminent la prise en charge de la version du service et de la compatibilité pour Adobe Commerce sur l’infrastructure cloud, qui diffère parfois des versions prises en charge par les déploiements sur site d’Adobe Commerce. Consultez la section [Configuration requise](https://experienceleague.adobe.com/fr/docs/commerce-operations/installation-guide/system-requirements) du guide _Installation_ pour obtenir une liste des dépendances logicielles tierces qu’Adobe a testées avec des versions spécifiques d’Adobe Commerce et de Magento Open Source.

### Vérifications de fin de vie du logiciel

Pendant le processus de déploiement, le package `ece-tools` vérifie les versions de service installées par rapport aux dates de fin de vie (EOL) de chaque service.

- Si une version de service est en cours depuis moins de trois mois, une notification s’affiche dans le journal de déploiement.
- Si la date de fin de vie est passée, une notification d’avertissement s’affiche.

Pour maintenir la sécurité du magasin, mettez à jour les versions logicielles installées avant qu&#39;elles n&#39;atteignent leur fin de vie. Vous pouvez consulter les dates de fin de vie dans le fichier `eol.yaml` de [ece-tools&#39;](https://github.com/magento/ece-tools/blob/develop/config/eol.yaml).

### Migrer vers OpenSearch

{{elasticsearch-support}}

Pour Adobe Commerce version 2.4.4 et ultérieure, voir [Configuration du service OpenSearch](opensearch.md).

## Modifier la version du service

Vous pouvez mettre à niveau la version de service installée pour des raisons de compatibilité avec la version d’Adobe Commerce déployée dans votre environnement cloud.

Vous ne pouvez pas rétrograder directement la version du service pour un service installé. Cependant, vous pouvez créer un service avec la version requise. Voir [Version du service de rétrogradation](#downgrade-version).

### Mettre à niveau la version du service installé

Vous pouvez mettre à niveau la version du service installée en mettant à jour la configuration du service dans le fichier `services.yaml`.

>[!IMPORTANT]
>
>Sur Adobe Commerce sur les infrastructures cloud, vous ne pouvez pas mettre à niveau MariaDB directement de la version 10.4 vers la version 11.4. Mise à niveau de la version 10.4 vers la version 10.11, puis de la version 10.11 vers la version 11.4. Utilisez `type: mysql:10.11` pour la première mise à niveau et `type: mysql:11.4` pour la seconde. Attendez la fin de chaque déploiement, puis [vérifiez la version du service](#service-relationships) avant de passer à la mise à niveau suivante.

1. Modifiez la valeur [`type`](#type) pour le service dans le fichier `.magento/services.yaml` :

   > Définition du service d’origine

   ```yaml
   mysql:
       type: mysql:11.8
       disk: 2048
   ```

   > Définition du service mise à jour

   ```yaml
   mysql:
       type: mysql:12.3
       disk: 5120
   ```

1. Ajouter, valider et transmettre vos modifications de code.

   ```bash
   git add .magento/services.yaml
   ```

   ```bash
   git commit -m "Upgrade MySQL from MariaDB 11.8 to 12.3."
   ```

   ```bash
   git push origin <branch-name>
   ```

### Version de rétrogradation

Vous ne pouvez pas rétrograder directement un service installé. Vous disposez de deux options :

1. Renommez un service existant avec la nouvelle version, ce qui supprime le service et les données existants et en ajoute une nouvelle.

1. Créez un service et enregistrez les données du service existant.

Lorsque vous modifiez la version du service, vous devez mettre à jour la configuration du service dans le fichier `services.yaml` et mettre à jour les relations dans le fichier `.magento.app.yaml`.

#### Rétrograder une version de service en renommant un service existant

1. Renommez le service existant dans le fichier `.magento/services.yaml` et modifiez la version.

   >[!WARNING]
   >
   >Renommer un service existant le remplace et supprime toutes les données. Si vous devez conserver les données, créez un service au lieu de renommer le service existant.

   Par exemple, pour rétrograder la version MariaDB du service _mysql_ de la version 10.4 à la version 10.3, modifiez la configuration _service-id_ et _type_ existante.

   > Définition `services.yaml` originale

   ```yaml
   mysql:
       type: mysql:10.4
       disk: 5120
   ```

   > Nouvelle définition de `services.yaml`

   ```yaml
   mysql2:
        type: mysql:10.3
        disk: 5120
   ```

1. Mettez à jour les relations dans le fichier `.magento.app.yaml`.

   > Configuration d’origine `.magento.app.yaml`

   ```yaml
   relationships:
       database: "mysql:mysql"
   ```

   > Configuration `.magento.app.yaml` mise à jour

   ```yaml
   relationships:
       database: "mysql2:mysql"
   ```

1. Ajouter, valider et transmettre vos modifications de code.

#### Rétrograder un service en créant un service

1. Ajoutez une définition de service au fichier `services.yaml` pour votre projet avec la spécification de version rétrogradée. Voir _mysql2_ dans l’exemple suivant :

   > services.yaml

   ```yaml
   mysql:
       type: mysql:10.4
       disk: 5120
   mysql2:
       type: mysql:10.3
       disk: 5120
   ```

1. Pour utiliser le nouveau service, modifiez la configuration des relations dans le fichier `.magento.app.yaml`.

   > Configuration d’origine `.magento.app.yaml`

   ```yaml
   relationships:
       database: "mysql:mysql"
   ```

   > Nouvelle configuration `.magento.app.yaml`

   ```yaml
   relationships:
       database: "mysql2:mysql"
   ```

1. Ajouter, valider et transmettre vos modifications de code.

<!-- Last updated from includes: 2026-09-01 10:27:54 -->
