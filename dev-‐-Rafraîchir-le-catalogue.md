# Rafraîchir le catalogue du dev

Copier le catalogue actuel de la prod (marques, catégories, produits, images, caractéristiques) sur le dev, sans aucune donnée client, pour tester sur des données réelles (ex. la recherche).

Méthode : export CSV depuis le **Gestionnaire SQL** du BO prod, puis **import CSV natif** du BO dev (Paramètres avancés > Importer).

Durée : une demi-journée, dont une bonne partie d'attente (téléchargement des images, miniatures, index).

> Première réalisation : novembre 2026.

## Limites de la méthode

L'import CSV ne copie pas :
- les **tags** et les **déclinaisons** : la méthode ne convient que s'il n'y en a pas en prod (voir le diagnostic) ;
- la description courte des marques, la description additionnelle des catégories, `low_stock_alert`, `delivery_in_stock`, `delivery_out_stock` : ces champs n'existent pas dans les écrans d'import 8.2 ;
- les accessoires, ni la position des produits dans les catégories : ils utilisent les ID produits de la prod, qui ne sont pas repris ;
- les réglages qui pointent vers des ID (produits phares, fidélité, encart « À la une », règles panier, filtres à facettes) : ils sont à refaire à la main.

Les **produits sont importés sans forcer leurs ID** : ils prennent de nouveaux ID à la suite des anciens. Raison : les commandes de test du dev pointent vers les anciens ID produits, et forcer les ID de la prod les ferait pointer vers d'autres produits. Conséquence : **comparer prod et dev par nom de produit, jamais par ID**. Les marques et les catégories gardent, elles, leurs ID de prod.

## Règles

- Prod : **lecture seule**, uniquement des `SELECT` dans le Gestionnaire SQL. Ne pas toucher à son réglage d'encodage. Ne **jamais** utiliser l'onglet « Sauvegarde BDD » de la prod (copie complète, avec les données clients).
- Aucune donnée client : ni clients, ni commandes, ni paniers, ni messages.
- Les réglages de recherche du dev (options `PS_SEARCH_*`, poids, liste noire, alias) ne doivent pas bouger.
- Ne jamais ouvrir ni réenregistrer les CSV dans Excel (accents et guillemets cassés).
- Dans l'import BO, ne jamais choisir l'entité « Alias ».

## Pièges connus

| Piège | Conséquence | Parade |
|---|---|---|
| Préfixes différents | Préfixe propre en prod (noté `PREFIX_` dans les requêtes, voir la doc interne), `ps_` sur le dev | Adapter chaque requête |
| **Langue française : `id_lang` 1 en prod, `id_lang` 2 sur le dev** (1 = anglais, inactif) | Une requête dev en `id_lang = 1` lit la version anglaise (« Root », « Home ») | Vérifier avec `SELECT id_lang, iso_code, active FROM ps_lang;` avant toute requête |
| « Supprimer tous les produits avant l'import » | Vide la table **et remet le compteur d'ID à 1** : les nouveaux produits reprennent les ID des anciennes commandes | Ne jamais cocher. Supprimer les anciens produits ensuite, dans le BO |
| Gestionnaire SQL | Refuse les commentaires, `REPLACE`, et toute requête qui ne renvoie aucune ligne. Il affiche en HTML (espaces multiples fusionnés à l'écran) | Un refus « aucune ligne » veut dire « rien à signaler » |
| Requêtes enregistrées dans le Gestionnaire SQL | Elles sont écrites dans la base de prod | Les supprimer à la fin |
| Valeur de caractéristique contenant `:` ou `\|` | Coupée à l'import (séparateurs du format) | La repérer au diagnostic, la corriger à la main après |
| Correspondance des colonnes | Le BO ne la pré-remplit pas d'après les en-têtes | Vérifier les colonnes une par une, puis enregistrer la configuration de correspondance pour la fois suivante |
| La prod bouge pendant la copie | Les empreintes prod / dev divergent pour les produits modifiés après l'export | Lister les écarts avec `date_upd` (voir « Contrôles ») et décider s'ils gênent |

## 1. Préparer le dev

Dans le client SQL du dev, relever les réglages de recherche pour comparer à la fin :

```sql
SELECT name, value FROM ps_configuration WHERE name LIKE 'PS_SEARCH%' ORDER BY name;
SELECT * FROM ps_alias ORDER BY alias;
SELECT cl.id_lang, cl.value FROM ps_configuration c
JOIN ps_configuration_lang cl ON cl.id_configuration = c.id_configuration
WHERE c.name = 'PS_SEARCH_BLACKLIST';
```

Relever le plus grand ID produit : les produits importés prendront les ID suivants.

```sql
SELECT MAX(id_product) FROM ps_product;
```

Puis **BO dev** > Paramètres avancés > Base de données > Sauvegarde BDD : créer une sauvegarde complète.

## 2. Diagnostic de la prod (Gestionnaire SQL)

La méthode ne convient que si la prod n'a **ni tags ni déclinaisons** :

```sql
SELECT
  (SELECT COUNT(*) FROM PREFIX_product) AS produits,
  (SELECT SUM(active) FROM PREFIX_product) AS actifs,
  (SELECT COUNT(*) FROM PREFIX_product_attribute) AS declinaisons,
  (SELECT COUNT(*) FROM PREFIX_product_tag) AS tags,
  (SELECT COUNT(*) FROM PREFIX_image) AS images,
  (SELECT COUNT(DISTINCT id_product) FROM PREFIX_image) AS produits_avec_image,
  (SELECT COUNT(*) FROM PREFIX_manufacturer) AS marques,
  (SELECT COUNT(*) FROM PREFIX_category) AS categories
```

Valeurs de caractéristiques à corriger à la main après l'import :

```sql
SELECT fvl.id_feature_value, fvl.value, fp.id_product
FROM PREFIX_feature_value_lang fvl
LEFT JOIN PREFIX_feature_product fp ON fp.id_feature_value = fvl.id_feature_value
WHERE fvl.value LIKE '%|%' OR fvl.value LIKE '%:%'
```

## 3. Exports de la prod (Gestionnaire SQL, puis « Exporter en CSV »)

Exporter les 3 fichiers à la suite, pour qu'ils décrivent le même état de la prod. Noter l'heure de l'export produits : elle sert aux contrôles.

### Marques

```sql
SELECT m.id_manufacturer AS id, m.active, m.name, ml.description,
  ml.meta_title, ml.meta_keywords, ml.meta_description,
  CONCAT('https://lespaniersdeyann.fr/img/m/', m.id_manufacturer, '.jpg') AS image
FROM PREFIX_manufacturer m
LEFT JOIN PREFIX_manufacturer_lang ml ON ml.id_manufacturer = m.id_manufacturer AND ml.id_lang = 1
ORDER BY m.id_manufacturer
```

### Catégories

Racine (1) et Accueil (2) sont exclues : elles existent déjà sur le dev. Le tri par parent puis position garde l'ordre de la prod.

```sql
SELECT c.id_category AS id, c.active, cl.name, c.id_parent AS parent, cl.description,
  cl.meta_title, cl.meta_keywords, cl.meta_description, cl.link_rewrite,
  CONCAT('https://lespaniersdeyann.fr/img/c/', c.id_category, '.jpg') AS image
FROM PREFIX_category c
LEFT JOIN PREFIX_category_lang cl ON cl.id_category = c.id_category AND cl.id_lang = 1 AND cl.id_shop = 1
LEFT JOIN PREFIX_category_shop cs ON cs.id_category = c.id_category AND cs.id_shop = 1
WHERE c.id_category NOT IN (1, 2)
ORDER BY c.level_depth, c.id_parent, cs.position
```

### Produits (47 colonnes)

L'image de couverture est placée en premier dans la colonne `image`. Les URL suivent le rangement de PrestaShop (`img/p/1/2/3/123.jpg`).

```sql
SELECT p.id_product AS id, p.active, pl.name,
  CONCAT(p.id_category_default, '|', IFNULL(GROUP_CONCAT(DISTINCT cp.id_category SEPARATOR '|'), '')) AS categories,
  p.price AS price_tex, p.id_tax_rules_group, p.wholesale_price, p.on_sale,
  p.reference, p.supplier_reference, p.id_manufacturer AS manufacturer, p.ean13, p.upc, p.mpn,
  p.width, p.height, p.depth, p.weight, sa.quantity, p.minimal_quantity, p.low_stock_threshold, p.low_stock_alert,
  p.visibility, p.additional_shipping_cost, p.unity, p.unit_price,
  pl.description_short, pl.description, pl.meta_title, pl.meta_keywords, pl.meta_description, pl.link_rewrite,
  pl.available_now, pl.available_later, pl.delivery_in_stock, pl.delivery_out_stock,
  p.available_for_order, p.available_date, p.date_add, p.show_price,
  CONCAT_WS('|',
    CONCAT('https://lespaniersdeyann.fr/img/p/', SUBSTRING(ic.id_image, 1, 1), '/',
      IF(LENGTH(ic.id_image) > 1, CONCAT(SUBSTRING(ic.id_image, 2, 1), '/'), ''),
      IF(LENGTH(ic.id_image) > 2, CONCAT(SUBSTRING(ic.id_image, 3, 1), '/'), ''),
      IF(LENGTH(ic.id_image) > 3, CONCAT(SUBSTRING(ic.id_image, 4, 1), '/'), ''),
      IF(LENGTH(ic.id_image) > 4, CONCAT(SUBSTRING(ic.id_image, 5, 1), '/'), ''),
      ic.id_image, '.jpg'),
    GROUP_CONCAT(DISTINCT CONCAT('https://lespaniersdeyann.fr/img/p/', SUBSTRING(io.id_image, 1, 1), '/',
      IF(LENGTH(io.id_image) > 1, CONCAT(SUBSTRING(io.id_image, 2, 1), '/'), ''),
      IF(LENGTH(io.id_image) > 2, CONCAT(SUBSTRING(io.id_image, 3, 1), '/'), ''),
      IF(LENGTH(io.id_image) > 3, CONCAT(SUBSTRING(io.id_image, 4, 1), '/'), ''),
      IF(LENGTH(io.id_image) > 4, CONCAT(SUBSTRING(io.id_image, 5, 1), '/'), ''),
      io.id_image, '.jpg') SEPARATOR '|')
  ) AS image,
  GROUP_CONCAT(DISTINCT CONCAT(fl.name, ':', fvl.value, ':', f.position, ':', fv.custom) SEPARATOR '|') AS features,
  p.online_only, p.is_virtual, p.condition, sa.out_of_stock,
  GROUP_CONCAT(DISTINCT a.id_product_2 SEPARATOR '|') AS accessories
FROM PREFIX_product p
LEFT JOIN PREFIX_product_lang pl ON pl.id_product = p.id_product AND pl.id_lang = 1 AND pl.id_shop = 1
LEFT JOIN PREFIX_stock_available sa ON sa.id_product = p.id_product AND sa.id_product_attribute = 0
LEFT JOIN PREFIX_category_product cp ON cp.id_product = p.id_product
LEFT JOIN PREFIX_feature_product fp ON fp.id_product = p.id_product
LEFT JOIN PREFIX_feature f ON f.id_feature = fp.id_feature
LEFT JOIN PREFIX_feature_lang fl ON fl.id_feature = fp.id_feature AND fl.id_lang = 1
LEFT JOIN PREFIX_feature_value fv ON fv.id_feature_value = fp.id_feature_value
LEFT JOIN PREFIX_feature_value_lang fvl ON fvl.id_feature_value = fp.id_feature_value AND fvl.id_lang = 1
LEFT JOIN PREFIX_image ic ON ic.id_product = p.id_product AND ic.cover = 1
LEFT JOIN PREFIX_image io ON io.id_product = p.id_product AND io.cover IS NULL
LEFT JOIN PREFIX_accessory a ON a.id_product_1 = p.id_product
GROUP BY p.id_product
ORDER BY p.id_product
```

## 4. Imports sur le dev (BO dev > Paramètres avancés > Importer)

Dans l'ordre : marques, catégories, puis produits. Les produits désignent leurs marques et leurs catégories par leur ID de prod.

**Réglages communs** :
- séparateur de champ `;` et séparateur de valeurs multiples `|` ;
- ISO-8859-1 non coché ;
- notification par email : Non ;
- « Ignorer la régénération des miniatures » : Oui. Elles sont régénérées à la fin, en une fois.

| Entité | Forcer les ID | Supprimer avant l'import | Remarques |
|---|---|---|---|
| Marques | **Oui** | Oui | |
| Catégories | **Oui** | Oui (garde Racine et Accueil) | |
| Produits | **Non** | **Non**, jamais (voir les pièges) | La colonne `id` est ignorée, chaque ligne crée un produit. Correspondance à vérifier colonne par colonne, ex. `out_of_stock` → « Action en cas de rupture de stock », `ean13` → « EAN-13 ». Mettre sur **Ignorer** : `accessories`, `low_stock_alert`, `delivery_in_stock`, `delivery_out_stock` |

L'import des produits télécharge toutes les images depuis le site de prod : le lancer en heure creuse. Noter les erreurs affichées (en 2026 : une image non téléchargée, à ajouter à la main).

## 5. Supprimer les anciens produits

Vérifier d'abord (client SQL du dev) que les produits importés commencent bien après l'ancien maximum, puis compter les anciens :

```sql
SELECT COUNT(*) FROM ps_product WHERE id_product <= <ancien MAX(id_product)>;
```

BO dev > Catalogue > Produits : filtre ID de 1 à l'ancien maximum. Le nombre de résultats doit être égal au comptage. Tout cocher, puis « Supprimer la sélection ». Le comptage doit ensuite renvoyer 0.

Les commandes de test pointent alors vers des produits supprimés. Les pages commande et les factures restent correctes, car elles gardent une copie du produit. Ces lignes disparaissent en revanche des exports producteurs de `lpdy_backofficecustomizations`.

## 6. Contrôles

Sur le dev, filtrer sur l'ID du premier produit importé :

```sql
SELECT SUM(active) AS actifs FROM ps_product WHERE id_product >= <premier ID importé>;
SELECT COUNT(*) AS images, COUNT(DISTINCT id_product) AS produits_avec_image
FROM ps_image WHERE id_product >= <premier ID importé>;
```

**Empreintes** : comparer la même requête en prod (`PREFIX_`, `id_lang = 1`) et sur le dev (`ps_`, `id_lang = 2`).

Catégories (`n` et `fingerprint` identiques attendus) :

```sql
SELECT COUNT(*) AS n, SUM(CRC32(CONCAT(c.id_category, '-', c.id_parent, '-', c.active, '-', cl.name))) AS fingerprint
FROM ps_category c
LEFT JOIN ps_category_lang cl ON cl.id_category = c.id_category AND cl.id_lang = 2 AND cl.id_shop = 1
```

Produits, sans l'ID produit qui diffère. On attend le même `n` et le même `fp_identity` ; `fp_short_desc` peut différer si le BO a réécrit le HTML :

```sql
SELECT COUNT(*) AS n,
  SUM(CRC32(CONCAT_WS('-', p.active, pl.name, p.id_category_default, p.id_manufacturer, p.visibility))) AS fp_identity,
  SUM(CRC32(CONCAT_WS('-', pl.name, pl.description_short))) AS fp_short_desc
FROM ps_product p
LEFT JOIN ps_product_lang pl ON pl.id_product = p.id_product AND pl.id_lang = 2 AND pl.id_shop = 1
```

**Si les empreintes diffèrent**, la prod a probablement bougé depuis l'export. Pour lister ce qui a changé (prod) :

```sql
SELECT p.id_product, pl.name, p.active, p.date_add, p.date_upd
FROM PREFIX_product p
LEFT JOIN PREFIX_product_lang pl ON pl.id_product = p.id_product AND pl.id_lang = 1 AND pl.id_shop = 1
WHERE p.date_upd >= '<date de l''export>'
ORDER BY p.date_upd
```

Même principe pour `PREFIX_category`. Quelques dizaines de produits d'écart ne gênent pas un test de recherche : il suffit de ne pas juger les résultats sur ces produits.

## 7. Finitions (BO dev)

- Corriger à la main les valeurs de caractéristiques coupées (repérées au diagnostic).
- Régénérer les miniatures : Apparence > Paramètres des images, un type à la fois (Marques, Catégories, puis Produits, le plus long).
- Reconstruire l'index de recherche entier : Paramètres de la boutique > Rechercher. Si le BO se bloque, ouvrir le BO en navigation privée et ne pas relancer. Si le compteur n'est pas complet à la fin, cliquer sur « Ajouter les produits manquants à l'index » jusqu'à X / X.
- Reconstruire l'index de la recherche à facettes et régénérer son modèle de filtres.
- Refaire à la main les réglages qui pointent vers des ID :
  - catégorie du module Produits phares (`HOME_FEATURED_CAT`) ;
  - catégories du module fidélité ;
  - lien produit de l'encart « À la une » ;
  - règles panier restreintes à des catégories ;
  - vérifier `BRANDORDERDAYS_CONFIG`.
- Vider le cache : Paramètres avancés > Performances.
- Comparer les réglages de recherche au relevé de l'étape 1.

## 8. Nettoyage

- Supprimer les requêtes enregistrées dans le Gestionnaire SQL de la prod.
- Supprimer les CSV exportés : ils contiennent le catalogue de la prod.
