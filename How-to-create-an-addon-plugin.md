## Introduction
Creating an addon for ZEnchantmentCore is fairly simple, as long as you understand what everything does. Here is a rundown of how a plugin can be created that adds on to the core.
### Components
There are two main components of the addon: the base plugin, which would extend the Bukkit JavaPlugin class, and your enchantment classes. Your enchantment classes each represent one custom enchantment, and they extend the ZEnchantmentCore CustomEnch class.
## Creating the Enchantments
After you have created a plugin base file (that extends JavaPlugin - `public class MyAddon extends JavaPlugin`), you should first create an EnchantmentHolder in the class:  
```java
private final EnchantmentHolder holder = new EnchantmentHolder();
```
The EnchantmentHolder's purpose is to hold the enchantments you want to create until the plugin is enabled. This holder will be used to register our enchantments.  
Now we can actually create the enchantments, which should be done, first, by creating new class for our enchantment, and extending the CustomEnch class: 
```java
public class TestEnch extends CustomEnch
```  
This class's constructor should just call the superconstructor, as nothing else is needed.  
Next, all of the abstract methods should be implemented, which are:
```java
String getDisplayName(), String getName(), int getMaxLevel(), RarityEnum getRarity(), EnchantmentSlotEnum getEnchantmentSlot()
```
We can break down each of these methods:  
**EnchantmentHolder -** the holder object you have created.  
**RarityEnum -** enum that specifies the rarity of the enchantment, such as `RarityEnum.RARE`.  
**EnchantmentSlotEnum -** enum that specifies the enchantment slot type, such as `EnchantmentSlotEnum.WEAPON`.  
**name -** specifies the internal name that will be associated with the namespaced key, such as `"test_ench"`. This means the key for the enchantment will become `minecraft:test_ench`.  
**displayName -** specifies the display name that will show up in item descriptions and other visible areas, such as `"Test"`. If the enchantment were to be applied to an item, the description would read something like `Test I`.  
**maxLevel -** specifies the maximum level allowed by the enchantment (enchantment levels start at `1`, putting `1` makes it a single-level enchantment such as Mending).  
Additionally, if we wanted to specify exactly what types of item slots we wanted to allow, we could override the method:
```java
ItemSlotEnum[] getItemSlot()
```
ItemSlotEnum[] is an array that specifies the viable slots for the item type, such as `new ItemSlotEnum[]{ItemSlotEnum.MAINHAND}`.  The reason for this being an array is if we wanted to specify that it should be on armor pieces: `{ItemSlotEnum.HEAD, ItemSlotEnum.CHEST, ItemSlotEnum.LEGS, ItemSlotEnum.FEET}`. Specifying one or some armor pieces is possible, a case in vanilla Minecraft is Frost Walker (only boots). We would just return an array for the appropriate item slots for this method to override it.
_Note: this is not to be confused with the NMS "EnumItemSlot", however it is derived from the same idea._  
  
In our main plugin, we want to instantiate the enchantment by assigning it to a CustomEnch variable:
```java
public final CustomEnch TEST_ENCH = new TestEnch(holder); // holder is the EnchantmentHolder we created earlier
```
## Adding the Listeners
To save a lot of time and effort writing conditions for each event, the CustomEnch class provides methods that can be overridden to add functions to the enchantment. The list of listeners can be found [here](https://github.com/zivoric/ZEnchantmentCore/wiki/List-of-listener-methods). 
   
These listeners will only be called for your enchantment if the entity pertaining to the event is a player and has the enchantment in the appropriate slot. This means that you can safely cast the event's entity to a player, if it isn't already a player, as long as you are getting the right entity. You can program whatever function you want your enchantment to have within these event methods, and they will automatically run.
   
A discrepancy around which entity is the player can happen with events such as EntityDamageByEntityEvent, where there are multiple entities involved. In this case, the take damage event would use `event.getEntity()` while the deal damage event would use `event.getDamager()` for the player. 
## Finishing Up the Main Plugin
This is the final step in the process. All we have to do is actually register the enchantments on enable (in the `onEnable()` method) that we have stored in the holder, and we can do this by calling the following on the holder:  
```java
holder.registerPendingEnchants();
```  
Now, your enchantment addon should be ready, as long as your plugin.yml is set up properly.[*](#extra-notes)
## Extra Notes
*It is a good idea to add ZEnchantmentCore as a dependency of your addon in your plugin.yml, so the addon does not try to load if ZEnchantmentCore is not present:
```yaml
depend: [ZEnchantmentCore]
```
This is also because ZEnchantmentCore must load before any addon plugins, and if the addon plugin tries to load before the core, it will just throw an error, and the addon will not be able to run.