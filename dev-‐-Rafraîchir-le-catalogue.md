<html><head></head><body><h1>Rafraîchir le catalogue du dev</h1>
<p><strong>But</strong> : copier le catalogue de la prod (marques, catégories, produits, images, caractéristiques) sur le dev, sans aucune donnée client, pour tester sur des données réelles (ex. la recherche).</p>
<p><strong>Méthode</strong> : export CSV depuis le <strong>Gestionnaire SQL</strong> du BO prod → <strong>import CSV natif</strong> du BO dev (Paramètres avancés &gt; Importer).</p>
<p><strong>Durée</strong> : une demi-journée, surtout de l'attente (images, miniatures, index).</p>
<h2>Ce que la méthode ne copie pas</h2>
<ul>
<li><strong>Tags et déclinaisons</strong> : la méthode ne marche que si la prod n'en a pas (diagnostic, étape 2).</li>
<li><strong>Champs absents des écrans d'import 8.2</strong> : description courte des marques, description additionnelle des catégories, <code>low_stock_alert</code>, <code>delivery_in_stock</code>, <code>delivery_out_stock</code>.</li>
<li><strong>Accessoires et position des produits dans les catégories</strong> : ils dépendent des ID produits de la prod, qui ne sont pas repris.</li>
<li><strong>Réglages qui pointent vers des ID</strong> (produits phares, fidélité, « À la une », règles panier, facettes) : à refaire à la main (étape 7).</li>
</ul>
<p><strong>ID produits</strong> : les produits sont importés <strong>sans forcer leurs ID</strong> et prennent de nouveaux ID après les anciens. Sinon, les commandes de test du dev pointeraient vers d'autres produits. → <strong>Comparer prod et dev par nom de produit, jamais par ID.</strong> Les marques et catégories gardent leurs ID de prod.</p>
<h2>Règles</h2>
<ul>
<li>Prod en <strong>lecture seule</strong> : uniquement des <code>SELECT</code> dans le Gestionnaire SQL. Ne pas toucher à son réglage d'encodage. <strong>Jamais</strong> l'onglet « Sauvegarde BDD » de la prod (copie complète, avec les données clients).</li>
<li>Aucune donnée client : ni clients, ni commandes, ni paniers, ni messages.</li>
<li>Ne pas modifier les réglages de recherche du dev (<code>PS_SEARCH_*</code>, poids, liste noire, alias).</li>
<li>Ne jamais ouvrir ni réenregistrer les CSV dans Excel (accents et guillemets cassés).</li>
<li>Dans l'import BO, ne jamais choisir l'entité « Alias ».</li>
</ul>
<h2>Pièges</h2>

Piège | Parade
-- | --
Préfixes : préfixe propre en prod (noté PREFIX_, voir la doc interne), ps_ sur le dev | Adapter chaque requête
Langue FR : id_lang 1 en prod, 2 sur le dev (1 = anglais, inactif : une requête dev en 1 renvoie « Root », « Home ») | Vérifier avant toute requête : SELECT id_lang, iso_code, active FROM ps_lang;
« Supprimer tous les produits avant l'import » vide la table et remet le compteur d'ID à 1 : les nouveaux produits reprennent les ID des anciennes commandes | Ne jamais cocher. Supprimer les anciens produits ensuite, dans le BO (étape 5)
Gestionnaire SQL : refuse les commentaires, REPLACE et les requêtes sans résultat. Affichage HTML (espaces multiples fusionnés à l'écran) | Un refus « aucune ligne » = rien à signaler
Les requêtes enregistrées dans le Gestionnaire SQL sont écrites dans la base de prod | Les supprimer à la fin (étape 8)
Valeur de caractéristique contenant : ou \| : coupée à l'import (séparateurs du format) | La repérer au diagnostic, la corriger à la main après
Correspondance des colonnes non pré-remplie d'après les en-têtes | Vérifier colonne par colonne, puis enregistrer la configuration pour la fois suivante
La prod bouge pendant la copie : les empreintes divergent pour les produits modifiés après l'export | Lister les écarts avec date_upd (étape 6) et décider s'ils gênent


<p><strong>Produits</strong> :</p>
<ul>
<li>La colonne <code>id</code> est ignorée : chaque ligne crée un produit.</li>
<li>Vérifier la correspondance colonne par colonne, ex. <code>out_of_stock</code> → « Action en cas de rupture de stock », <code>ean13</code> → « EAN-13 ».</li>
<li>Mettre sur <strong>Ignorer</strong> : <code>accessories</code>, <code>low_stock_alert</code>, <code>delivery_in_stock</code>, <code>delivery_out_stock</code>.</li>
<li>L'import télécharge toutes les images depuis la prod : le lancer en heure creuse. Noter les erreurs affichées (en 2026 : une image non téléchargée, à ajouter à la main).</li>
</ul>
<h2>5. Supprimer les anciens produits</h2>
<p>Vérifier (client SQL du dev) que les produits importés commencent bien après l'ancien maximum, puis compter les anciens :</p>
<pre><code class="language-sql">SELECT COUNT(*) FROM ps_product WHERE id_product &lt;= &lt;ancien MAX(id_product)&gt;;
</code></pre>
<p>BO dev &gt; Catalogue &gt; Produits : filtre ID de 1 à l'ancien maximum. Le nombre de résultats doit égaler le comptage. Tout cocher &gt; « Supprimer la sélection ». Le comptage doit ensuite renvoyer 0.</p>
<p>Conséquence : les commandes de test pointent vers des produits supprimés. Pages commande et factures restent correctes (elles gardent une copie du produit), mais ces lignes disparaissent des exports producteurs de <code>lpdy_backofficecustomizations</code>.</p>
<h2>6. Contrôles</h2>
<p>Sur le dev, à partir du premier ID importé :</p>
<pre><code class="language-sql">SELECT SUM(active) AS actifs FROM ps_product WHERE id_product &gt;= &lt;premier ID importé&gt;;
SELECT COUNT(*) AS images, COUNT(DISTINCT id_product) AS produits_avec_image
FROM ps_image WHERE id_product &gt;= &lt;premier ID importé&gt;;
</code></pre>
<p><strong>Empreintes</strong> : lancer la même requête en prod (<code>PREFIX_</code>, <code>id_lang = 1</code>) et sur le dev (<code>ps_</code>, <code>id_lang = 2</code>).</p>
<p>Catégories : <code>n</code> et <code>fingerprint</code> identiques attendus.</p>
<pre><code class="language-sql">SELECT COUNT(*) AS n, SUM(CRC32(CONCAT(c.id_category, '-', c.id_parent, '-', c.active, '-', cl.name))) AS fingerprint
FROM ps_category c
LEFT JOIN ps_category_lang cl ON cl.id_category = c.id_category AND cl.id_lang = 2 AND cl.id_shop = 1
</code></pre>
<p>Produits (sans l'ID, qui diffère) : <code>n</code> et <code>fp_identity</code> identiques attendus. <code>fp_short_desc</code> peut différer si le BO a réécrit le HTML.</p>
<pre><code class="language-sql">SELECT COUNT(*) AS n,
  SUM(CRC32(CONCAT_WS('-', p.active, pl.name, p.id_category_default, p.id_manufacturer, p.visibility))) AS fp_identity,
  SUM(CRC32(CONCAT_WS('-', pl.name, pl.description_short))) AS fp_short_desc
FROM ps_product p
LEFT JOIN ps_product_lang pl ON pl.id_product = p.id_product AND pl.id_lang = 2 AND pl.id_shop = 1
</code></pre>
<p><strong>Si les empreintes diffèrent</strong>, la prod a sûrement bougé depuis l'export. Lister les changements (prod) :</p>
<pre><code class="language-sql">SELECT p.id_product, pl.name, p.active, p.date_add, p.date_upd
FROM PREFIX_product p
LEFT JOIN PREFIX_product_lang pl ON pl.id_product = p.id_product AND pl.id_lang = 1 AND pl.id_shop = 1
WHERE p.date_upd &gt;= '&lt;date de l''export&gt;'
ORDER BY p.date_upd
</code></pre>
<p>Même principe pour <code>PREFIX_category</code>. Quelques dizaines de produits d'écart ne gênent pas un test de recherche : il suffit de ne pas juger les résultats sur ces produits.</p>
<h2>7. Finitions (BO dev)</h2>
<ul>
<li>Corriger à la main les valeurs de caractéristiques coupées (repérées au diagnostic).</li>
<li>Régénérer les miniatures : Apparence &gt; Paramètres des images, un type à la fois (Marques, Catégories, puis Produits, le plus long).</li>
<li>Reconstruire l'index de recherche entier : Paramètres de la boutique &gt; Rechercher. Si le BO se bloque : le rouvrir en navigation privée, sans relancer. Si le compteur n'est pas complet : « Ajouter les produits manquants à l'index » jusqu'à X / X.</li>
<li>Reconstruire l'index de la recherche à facettes et régénérer son modèle de filtres.</li>
<li>Refaire à la main les réglages liés à des ID :
<ul>
<li>catégorie du module Produits phares (<code>HOME_FEATURED_CAT</code>) ;</li>
<li>catégories du module fidélité ;</li>
<li>lien produit de l'encart « À la une » ;</li>
<li>règles panier restreintes à des catégories ;</li>
<li>vérifier <code>BRANDORDERDAYS_CONFIG</code>.</li>
</ul>
</li>
<li>Vider le cache : Paramètres avancés &gt; Performances.</li>
<li>Comparer les réglages de recherche au relevé de l'étape 1.</li>
</ul>
<h2>8. Nettoyage</h2>
<ul>
<li>Supprimer les requêtes enregistrées dans le Gestionnaire SQL de la prod.</li>
<li>Supprimer les CSV exportés (ils contiennent le catalogue de la prod).</li>
</ul></body></html>