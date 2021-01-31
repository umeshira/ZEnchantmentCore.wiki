#### `onTakeDamage(EntityDamageByEntityEvent event, List<Integer> levels, List<ItemStack> items)`
*Triggered when the player takes damage (`event.getEntity()` is the player).*
#### `onDealDamage(EntityDamageByEntityEvent event, List<Integer> levels, List<ItemStack> items)`
*Triggered when the player deals damage (`event.getDamager()` is the player).*
#### `onGainExp(PlayerExpChangeEvent event, List<Integer> levels, List<ItemStack> items)`
*Triggered when the player's XP changes.*
#### `onFish(PlayerFishEvent event, List<Integer> levels, List<ItemStack> items)`
*Triggered when the player is fishing.*
#### `onAir(EntityAirChangeEvent event, List<Integer> levels, List<ItemStack> items)`
*Triggered when the amount of air an enemy has changes.*  `
***This event is currently disabled.***
#### `onTargeted(EntityTargetEvent event, List<Integer> levels, List<ItemStack> items)`
*Triggered when the player is targeted.*
#### `onBreakBlock(BlockBreakEvent event, List<Integer> levels, List<ItemStack> items)`
*Triggered when the player breaks a block.*
#### `onPlaceBlock(BlockPlaceEvent event, List<Integer> levels, List<ItemStack> items)`
*Triggered when the player places a block.*
#### `onDeath(EntityDeathEvent event, List<Integer> levels, List<ItemStack> items)`
*Triggered when the player dies.*
#### `onDropItem(EntityDropItemEvent event, List<Integer> levels, List<ItemStack> items)`
*Triggered when the player drops an item.*
#### `onHit(ProjectileHitEvent event, List<Integer> levels, List<ItemStack> items)`
*Triggered when the player is hit with a projectile.*
#### `onInteract(EntityInteractEvent event, List<Integer> levels, List<ItemStack> items)`
*Triggered when the player interacts with an inventory.*
#### `onPotionReceived(EntityPotionEffectEvent event, List<Integer> levels, List<ItemStack> items)`
*Triggered when the player receives a potion effect.*
#### `onRegainHealth(EntityRegainHealthEvent event, List<Integer> levels, List<ItemStack> items)`
*Triggered when the player regains health from various in-game causes such as eating.*
#### `onShootBow(EntityShootBowEvent event, List<Integer> levels, List<ItemStack> items)`
*Triggered when the player shoots a bow.*