## Modes mentionnes : 
- [Litematica](https://www.curseforge.com/minecraft/mc-mods/litematica) (client)
- [Tweakeroo](https://www.curseforge.com/minecraft/mc-mods/tweakeroo) (client)
- [Tweakfork](https://github.com/Andrews54757/tweakfork) (client)
- [TweakerMore](https://modrinth.com/mod/tweakermore) (client)
- [MasaGadget](https://modrinth.com/mod/masa-gadget) (client)
- [Malilib](https://www.curseforge.com/minecraft/mc-mods/malilib) (client)
- [Litematica Server Paster](https://modrinth.com/mod/litematica-server-paster) (server&client)
- [Carpet](https://modrinth.com/mod/carpet) (server)
- [Carpet Extra](https://www.curseforge.com/minecraft/mc-mods/carpet-extra) (server)
- [Carpet TIS](https://modrinth.com/mod/carpet-tis-addition) (server)
- [Essential Addons](https://modrinth.com/mod/essentialaddons) (server)
- [JoaCarpet](https://modrinth.com/mod/joacarpet) (server)
- [WorldEdit](https://www.curseforge.com/minecraft/mc-mods/worldedit) (server)
- [PCA Protocol](https://github.com/Fallen-Breath/pca-protocol) (server)
## Contenue

[//]: # (Note: header sorting groups mod addons)
[//]: # (Carpet)
### Synchronisation de l'etat du bloc :
Utilisez `/carpet blockStateSyncing true` avec _Carpet Extra_ pour que les droppers et les hoppers mettent a jour leur etat sur le client immediatement, plutot que lorsque le joueur regarde a l'interieur. Ceci est plus visible avec un pack de ressources Redstone.

### Extrem Behaviour:
Augmente la probabilite que l'item distribue aille sur le cote. Basculer avec
- `/carpet extremeBehaviours true` avec _Carpet_ pour mc 1.18.2- ;
- `/carpet flattenTriangularDistribution true` avec _Carpet TIS_ pour mc 1.19+.
Vous pouvez egalement utiliser `insaneBehaviors` de *JoaCarpet* pour tester des cas extremes specifiques.

### Stackable shulkers:
Stacks les shulker box sur le sol, utilise
- `/carpet  stackableShulkerBoxes true` avec _Carpet_;
- En addition `/carpet stackableShulkersInPlayerInventories true` avec _Essential Addons_ et active `tweakEmptyShulkerBoxesStack` dans _Tweakeroo_ sur le client pour rendre les shulker stackable par le joueur;
- **Pas recommende** `emptyShulkerBoxStackAlways true` est de temps en temps utilise pour remplacer les methodes au dessus, mais beaucoup de systeme de stockage requiere 64 fois plus que cette methode.

### Entonnoirs infini :
Fait en sorte que l'entonnoir n'epuise pas ses items. Utilisez `/carpet hopperNoItemCost true` avec _Carpet TIS_.
Pour l'utiliser, placez un entonnoir avec de la laine dessus et ajoutez l'item. De plus, vous pouvez utiliser `/ scounter` pour suivre le nombre d'items pousses par ces entonnoirs.
Vous pouvez egalement utiliser `/carpet dispenserNoItemCost true` si vous avez besoin d'une entree de vitesse de compte-gouttes.

### Compteurs production d'entonnoirs
Comptez les items produits en utilisant `/carpet hopperCounters true` avec _Carpet_. Pour l'utiliser placez un entonnoir pointant dans un bloc de laine. Lire les comptes avec `/counter`.
Utilisez egalement `/carpet hopperCountersUnlimitedSpeed true` de _Carpet TIS_ pour supprimer le temps de recharge des compteurs.

[//]: # (Litematica & WorldEdit)
### Coller un schematic sans casser la redstone :
Devrait fonctionner sans probleme en mode solo, sur le serveur, definissez la regle _Carpet_ `/carpet fillUpdates false`.

### Coller le schematic avec le contenu de l'inventaire sur un serveur :
Installez _Litematica Server Paster_, et cela devrait fonctionner, mais il pourrait manquer certains inventaires si vous avez des blocs avec beaucoup de donnees NBT ou si vous utilisez un mod cross-version comme [Multiconnect](https://modrinth.com/mod/multiconnect) ou [Viafabric](https://modrinth.com/mod/viafabric).

### Enregistrement du schematic avec le contenu de l'inventaire sur un serveur :
Il existe plusieurs methodes
1. _Protocole PCA_ avec _Masa Gadget_ :
    - Installez _Protocole PCA_ sur le serveur ;
    - Installez _Masa Gadget_ sur le client et activez `saveInventoryToSchematicInServer` dans ses configurations. Notez que ce mod ne prend pas correctement en charge mc 1.19+.
2. _TweakerMore_ :
     - Activez `serverDataSyncer`. Pour que cela fonctionne, vous devez avoir des autorisations de niveau 2 (`/op` donne le niveau 4, donc ca marche).
3. _WorldEdit_ :
     - Prenez le schematic _WorldEdit_ et demandez a l'administrateur du serveur de vous l'envoyer.

### Previsualisez les containers sur un schematic:
Pour voir quels elements doivent se trouver dans un coffre a l'interieur d'un placement schematique, regardez-le et maintenez la touche `renderInfoOverlay` (par defaut `I`, modifie dans les configurations de raccourcis _Litematica_).
Pour le faire fonctionner sur un serveur, utilisez les deux premieres options de [Enregistrement du schematic avec le contenu de l'inventaire sur un serveur]

### Utiliser world edit avec la redstone :
Utilisez `//perf neighbors off` pour que _WorldEdit_ ne gache pas les observateurs, les rails et les autres composants lors du changement de blocs.
Notez qu'il a egalement besoin de `//perf validation off`, qui est desactive par defaut, mais certains serveurs peuvent le modifier.
[//]: # (Tweakeroo)
### Scanneur de contenants :
Activez `tweakContainerScan` dans _Tweakfork_ pour voir un resume des contenus des conteneurs autours de vous.

### Operations automatiques sur les conteneurs :
Videz ou remplissez les conteneurs en un clic en utilisant `autoCleanContainer` et `autoFillContainer` dans _TweakerMore_. Utile pour les stations de crafting.
