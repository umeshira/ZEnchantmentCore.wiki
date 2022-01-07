## Introduction
Creating an addon for ZEnchantmentCore is fairly simple, as long as you understand what everything does. Here is a rundown of how a plugin can be created that adds on to the core.
### Components
There are two main components of the addon: the base plugin, which would extend the Bukkit JavaPlugin class, and your enchantment classes. Your enchantment classes each represent one custom enchantment, and they extend the ZEnchantmentCore CustomEnch class.
## Creating the Enchantments
When we create the main plugin class, it should extend `JavaPlugin` and implement the `EnchantmentPlugin` interface (should look like `public class MyAddon extends JavaPlugin implements EnchantmentPlugin`). We must implement this interface in order for it to be recognized. We will come back to the required `getEnchants` method that this interface provides later.

Once we have created the plugin class, we can actually create the enchantments, which should be done, first, by creating new class for our enchantment, and extending the CustomEnch class: 
```java
public class TestEnch extends CustomEnch
```  
This class's constructor should pass the internal name of the enchantment to the superclass constructor, like this for example:
```java
public TestEnch(Plugin plugin) {
    super(plugin, "test_ench");
}
```
In the game, for this enchantment, the enchantment's internal key will be the key `test_ench` registered in the plugin's namespace.  

Next, all of the abstract methods should be implemented.  
## Methods to Implement
**`getDisplayName` will determine the name that shows up in the description of items.**
```java
@Override
public String getDisplayName() {
    return "Test";
}
```
**`getEnchantmentRarity` will determine the [Rarity](https://zivoric.github.io/ZEnchantmentCore/io/zivoric/enchantmentcore/utils/EnchEnums.Rarity.html) of the enchantment in enchantment algorithms. The rarity can be from `COMMON` to `VERY_RARE`, or can be set to `UNFINDABLE`.**
```java
@Override
public Rarity getEnchantmentRarity() {
    return Rarity.VERY_RARE;
}
```
**`getMaxLevel` will determine the maximum level of the enchantment. If the maximum level is set to 1, the level will not display in the item descriptions, similar to enchantments like Mending.**
```java
@Override
public int getMaxLevel() {
    return 4;
}
```
**`getItemTarget` will determine what types of items the enchantment can be applied to. See [EnchantmentTarget on Spigot](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/EnchantmentTarget.html) for options.**
```java
@Override
public EnchantmentTarget getItemTarget() {
    return EnchantmentTarget.BOW;
}
```
## Optional Methods
**`isCursed` will determine if the item is cursed. The only effect of this is that it will display as red in the item description. It defaults to `false`.**
```java
@Override
public boolean isCursed() {
    return true;
}
```
**`isTreasure` will determine if the item is a treasure enchantment. Treasure enchantments, by default, only appear in loot chests and do not show up in enchantment tables. It defaults to `false`.**
```java
@Override
public boolean isTreasure() {
    return true;
}
```
There are more methods that can be overridden, which can be seen [on the javadoc](https://zivoric.github.io/ZEnchantmentCore/io/zivoric/enchantmentcore/CustomEnch.html).
## Adding the Listeners
Adding event listeners for the enchantments requires implementing event handler interfaces provided by the API, a list of which can be found [here](https://zivoric.github.io/ZEnchantmentCore/io/zivoric/enchantmentcore/enchant/package-summary.html).  

Let's say, for example, that we wanted our enchantment to do something when someone shoots a bow using this enchantment. To do this, we would first implement the `ShootBowHandler`, like this:
```java
public class TestEnch extends CustomEnch implements ShootBowHandler
```
Now, we would implement the `onShootBow` method provided by the handler:
```java
@Override
public onShootBow​(LivingEntity entity, List<Integer> levels, List<ItemStack> items, EntityShootBowEvent event) {
    // do something
}
```
This process can be repeated for multiple different handler interfaces to add different functionalities to your enchantment.
## Finishing Up the Main Plugin
All that is left to do in the plugin itself is actually register the enchantments. We do this by returning instances of all enchantments in the `getEnchants` method of our `EnchantmentPlugin`. One way to do this is to first initialize a list of our enchantments in the plugin class:
```java
private List<CustomEnch> enchants = List.of(new TestEnch(this));
```
Then, we return this variable in the `getEnchants` method:
```java
@Override
public List<CustomEnch> getEnchants() {
    return enchants;
}
```
Now, your enchantment addon should be ready, as long as your plugin.yml is set up properly [(see extra notes)](#extra-notes).
## Extra Notes
*It may be necessary to add ZEnchantmentCore as a dependency of your addon in your plugin.yml, so the addon does not try to load before ZEnchantmentCore, or if ZEnchantmentCore is not present:
```yaml
depend: [ZEnchantmentCore]
```