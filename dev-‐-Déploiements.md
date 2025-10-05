# Déploiements 

## Déployer un module 
### Vérifications 
* Tester le module 
* Traduire le module 
* Exporter les traductions du module et les inclure dans le dossier de ce dernier 

### Créer une nouvelle version 

**Si vos changements comportent des modifications de hook ou de schéma de base de donnée**
* Créer un fichier `upgrades/upgrade-x.x.x.php` où `x.x.x` est votre version 
* Mettez y une fonction avec vos changements : 
```php
<?php

function upgrade_module_1_1_0($module)
{
    /*
     * Do everything you want right there,
     * You could add a column in one of your module's tables
     */

    return ($object->registerHook('sendMailAlterTemplateVars'));
}
```

* Modifier la ligne `$this->version = ` du module pour augmenter sa version 
* Dans le back office de Prestashop, rendez-vous dans la section Modules, mettre à jour le module
* Créer un commit avec les changements qui doivent inclure : 
    * Nouveau numéro de version dans `modulename.php` et `config.xml``
    * Le fichier `upgrade-x.x.x.php` s'il existe
* Créer ensuite un tag au format `vx.x.x`
* Pousser vers GitHub (*dans vscode Git Push Follow Tags*)

### Déployer 
* Depuis GitHub, le .zip du module. 
* Dans le back office Prestashop de la cible, importer le module. 


## Déployer le thème 
### Créer une nouvelle version 
* Dans le fichier `config/theme.yml` changer le numéro de version. 
* Créer un commit avec les changements
* Créer ensuite un tag au format `vx.x.x`
* Pousser vers GitHub (*dans vscode Git Push Follow Tags*)

### Déployer 
* Depuis GitHub, aller dans *actions*
* Choisir la pipeline "*Deploy to PreProd*"
* Remplir : 
    * Le tag de la version à déployer 
    * Dans le champ texte le nom du tag encore une fois
* Déployer 
* Vider le cache Prestashop depuis le back office 

> Cela a pour effet d'effacer les fichier du thème dans le FTP et de les remplacer par ceux de la nouvelle version 
