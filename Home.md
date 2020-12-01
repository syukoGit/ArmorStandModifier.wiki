Welcome to the ArmorStandModifier wiki!

1. Commands :
* **/asm help** : afficher l'aide
* **/asm gui** : afficher le menu pour choisir le mode/axe/ajustement
* **/asm list** : afficher nos armorstands
* **/asm list [pseudo]** : afficher les armorstands d'un autre joueur
* **/asm reload** : reload le plugin
* **/asm plugin** : afficher les informations du plugin

2. Permissions :
* **asm.command.asm** : accès à la commande /asm

* **asm.admin.reload** : pouvoir reload le plugin | /asm reload
* **asm.admin.adminTool** : utiliser l'outil des administrateurs
* **asm.command.gui** : permet d’ouvrir le menu pour choisir le mode/axe/ajustement | /asm gui
* **asm.command.help** : afficher l'aide | /asm help
* **asm.command.list.me** : afficher ses armorstands
* **asm.command.list.other** : afficher les armorstands d'un autre joueur

* **asm.axis.x** : travailler sur l'axe X
* **asm.axis.y** : travailler sur l'axe Y
* **asm.axis.z** : travailler sur l'axe Z

* **asm.adjustment.coarse** : accès à l'ajustement grossier
* **asm.adjustment.fine** : accès à l'ajustement fin

* **asm.mode.bodypart.head** : piloter la tête
* **asm.mode.bodypart.leftarm** : piloter le bras gauche
* **asm.mode.bodypart.rightarm** : piloter le bras droit
* **asm.mode.bodypart.leftleg** : piloter la jambe gauche
* **asm.mode.bodypart.rightleg** : piloter la jambe droite
* **asm.mode.bodypart.chest** : piloter le torse
* **asm.mode.rename** : pouvoir renommer l'armorstand
* **asm.mode.rename.colorize** : permet de colorer le nom de l'armorstand
* **asm.mode.gravity** : enlever la gravité pour l'armorstand
* **asm.mode.invulnerable** : rendre l'armorstand invincible
* **asm.mode.showarm** : afficher les bras
* **asm.mode.reset** : reset l'armorstand
* **asm.mode.equipment** : gérer l'equipement
* **asm.mode.invisibility** : rendre l'armorstand invisible
* **asm.mode.plate** : masquer la plaque de l'armorstand
* **asm.mode.size** : modifier la taille
* **asm.mode.movearmorstand** : changer la position de l'armorstand
* **asm.mode.rotation** : changer l'angle de l'armorstand
* **asm.mode.info** : afficher les informations des armorstands
* **asm.mode.showname** : afficher le nom de l'armorstand
* **asm.equipment.lock** : gérer le bloquage des slots de l'armorstand

3. config.yml :
* **tool** : item servant d'outil pour personnaliser un armorstand
* **adminTool** : item servant d'outil pour les administrateurs
* **nbMaxArmorstandPerPlayer** : nombre maximum d'armorstand custom par joueur
* **adjustment.fine** : angle de l'ajustement fin
* **adjustment.coarse** : angle de l'ajustement grossier
* **message.prefix** : préfixe afficher devant chaque message envoyé par le plugin au joueur
* **message.consoleprefix** : préfixe afficher devant chaque message envoyé par le plugin à la console
* **message.nopermissions** : message affiché lorsque le joueur n'a pas une permission
* **message.startMessage** : message affiché par le plugin lors du démarrage du plugin
* **message.endMessage** : message affiché par le plugin lors de l'arrêt du plugin
* **message.unknowCommand** : message affiché lorsqu'un joueur fait une commande inconnue
* **message.misuseCommand** : message affiché lorsqu'un joueur utilise mal une commande
* **message.noFoundPlayer** : message affiché quand un joueur est introuvable
* **message.noArmorStandToDisplay** : message affiché quand le joueur essaie d'afficher des armorstands alors qu'il n'en a pas
* **message.rename** : message affiché quand le plugin attend que le joueur rentre le nouveau nom de l'armorstand
* **message.renameComplete** : message affiché quand l'armorstand a été renommé
* **message.notOwn** : message affiché quand le joueur n'est pas propriétaire de l'armorstand
* **message.newArmorstand** : message affiché quand un nouvel armorstand est ajouté à un joueur
* **message.tooMuchArmorstand** : message affiché quand le joueur a trop d'armorstand
* **message.armorstandBroken** : message envoyé au propriétaire quand un de ses armorstand custom est cassé
* **message.reloadComplete** : message envoyé à la fin du reload