#### *This page contains outdated information. The following information does not pertain to the current version.*
## Introduction
Creating an addon for ZEnchantmentCore is fairly simple, as long as you understand what everything does. Here is a rundown of how a plugin can be created that adds on to the core.
### Components
There are two main components of the addon: the base plugin, which would extend the Bukkit JavaPlugin class, and the listener, which extends the ZEnchantmentCore CustomEnchListener class. These are the only necessary files/classes needed to create an addon, however, it is just a Bukkit plugin in essence, so more can be added on if found necessary.
## Creating the Enchantments
After you have created a plugin base file (that extends JavaPlugin - `public class MyAddon extends JavaPlugin`), you should first create an EnchantmentHolder in the class:  
```java
private final EnchantmentHolder holder = new EnchantmentHolder();
```
The EnchantmentHolder's purpose is to hold the enchantments you want to create until the plugin is enabled. This holder will be used to instantiate our enchantments.  
Now we can actually instantiate the enchantments, which should be done, first, by creating the CoreEnchWrapper objects for each enchantment you want to add. The constructor parameters for CoreEnchWrapper are as follows:  
```java
CoreEnchWrapper(EnchantmentHolder holder, RarityEnum rarity, EnchantmentSlotEnum enchSlot, ItemSlotEnum[] itemSlot, String name, String displayName, int maxLevel)
```  
We can break down each of the parameters:  
**EnchantmentHolder -** the holder object you have created.  
**RarityEnum -** enum that specifies the rarity of the enchantment, such as `RarityEnum.RARE`.  
**EnchantmentSlotEnum -** enum that specifies the enchantment slot type, such as `EnchantmentSlotEnum.WEAPON`.  
**ItemSlotEnum[] -** enum array that specifies the viable slots for the item type, such as `new ItemSlotEnum[]{ItemSlotEnum.MAINHAND}`.  
_Note: this is not to be confused with the NMS "EnumItemSlot", however it is derived from the same idea._  
_Also, the reason for this being an array is if we wanted to specify that it should be on armor pieces:_ `{ItemSlotEnum.HEAD, ItemSlotEnum.CHEST, ItemSlotEnum.LEGS, ItemSlotEnum.FEET}`. _Specifying one or some armor pieces is possible, a case in vanilla Minecraft is Frost Walker (only boots)._  
**name -** specifies the internal name that will be associated with the namespaced key, such as `"test_ench"`. This means the key for the enchantment will become `minecraft:test_ench`.  
**displayName -** specifies the display name that will show up in item descriptions and other visible areas, such as `"Test"`. If the enchantment were to be applied to an item, the description would read something like `Test I`.  
**maxLevel -** specifies the maximum level allowed by the enchantment (enchantment levels start at `1`, putting `1` makes it a single-level enchantment such as Mending).  

Instead of storing these wrappers in variables for reference, we should instead store them under the interface CoreEnchParent, since CoreEnchParent represents the actual enchantment with the data, while the wrapper just initializes the enchantments (to account for differences in minecraft API version). To get the CoreEnchParent format, we want to call CoreEnchWrapper.getCoreEnch method on each new object:  
```java
public final CoreEnchParent TEST_ENCH = new CoreEnchWrapper(holder, RarityEnum.VERY_RARE, EnchantmentSlotEnum.WEAPON, new ItemSlotEnum[]{ItemSlotEnum.MAINHAND}, "test_ench", "Test", 1).getCoreEnch();
```
You will also have to create a static getter for your plugin, and this can be done creating a static variable of your class:
We will come back to the main plugin later, but for now, we should talk about the listener.
## Creating the Listener
To save a lot of time and effort writing conditions for each event, the core comes with a custom abstract listener class, CustomEnchListener, that implements the Bukkit Listener interface. To create the CustomEnchListener for your plugin, just make a class that extends CustomEnchListener - `public class MyListener extends CustomEnchListener`  
Your IDE should automatically request that you fill in the default constructor and methods. We can ignore the constructor, since it should just call the superclass constructor, and we can focus on the method that must be implemented:  
```java
public void onCustomEvent(Event event, CoreEnchParent ench, List<Integer> levels, List<ItemStack> items, ListenerType ltype)
```
This method will automatically be called whenever an enchantment you are listening for (should be your own enchantments) is found actively on a player on an event. For example, if you are listening for a digging tool enchantment, and a player uses a pickaxe that has that enchantment to break a block, it will call the method. This passes the event on, as well as the enchantment, enchantment levels, the items with the enchantment (in this case, the pickaxe), and the listener type (in this case a block breaking event), which actually tells you what type of event has been called, since it passes the general `Event` class rather than a specific type. 
_Note: The level and item parameters are lists because, if the type is armor, multiple armor pieces will show up in the same event, with possibly different enchantment levels as well. If you are looking for someone's main hand item, getting the first entry in the list is usually fine._
 
The easiest way to check for the event is to have a switch on the ListenerType variable (ltype in the definition above). We can check for each case, such as ENTITY_BREAK_BLOCK, which refers to the block breaking event, and act for each enchantment based on that.  

Within each case, we should cast our event to the proper event type:  
```java
BlockBreakEvent bEvent = (BlockBreakEvent) event;
```
Although it might be a good idea to check the event instance to avoid errors, this may not be necessary, as the case should identify what type of event it is.  
From here, you can treat it like any normal event and program it however you like, however, to properly check for the enchantment, you want to see if the enchantment given is the enchantment you want:  
```java
if (ench.equals(MyAddon.getInstance().TEST_ENCH)) {
```
`getInstance()` represents a static getter for the plugin, to be able to access the enchantments from a non-static context. This can be implemented to your preferences.  
Also (and this goes without saying), make sure to return/break after every case to avoid errors.
## Finishing Up the Main Plugin
This is the final step in the process. First, we want to actually register the enchantments that we have stored on enable (in the `onEnable()` method), and we can do this by calling the following on the holder:  
```java
holder.registerPendingEnchants();
```
Then, to register the listener, it is pretty much exactly like registering any other Bukkit event. We need to go back to the main plugin, and on enable, you should create an instance of the listener:
```java
MyListener listener = new MyListener(this, newCoreEnchParent[]{TEST_ENCH});
```
The second parameter of the constructor specifies every enchantment that you want to listen for, so just remember to put every enchantment you create into this list for the listener to pick up on them.  
You can get the PluginManager using `getServer().getPluginManager()`, and then register the event using `pluginManager.registerEvents(listener, this)`.  
Now, your enchantment addon should be ready, as long as your plugin.yml is set up properly.[*](#extra-notes)
## Extra Notes
*It is a good idea to add ZEnchantmentCore as a dependency of your addon in your plugin.yml, so the addon does not try to load if ZEnchantmentCore is not present:
```yaml
depend: [ZEnchantmentCore]
```
This is also because ZEnchantmentCore must load before any addon plugins, and if the addon plugin tries to load before the core, it will just throw an error, and the addon will not be able to run.