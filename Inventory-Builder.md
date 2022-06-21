The inventory builder is meant as a lightweight, fast, and easy-to-use alternative to the default methods from spigot

### Create a new inventory
To create a new inventory it is easy as creating a new DuckInventory object! Like this:
```Java
DuckInventory inv = new DuckInventory(Plugin, Integer, String);
```

### Adding Buttons and Items
Once you have the inventory created you can add buttons (items that do something when clicked) and items! Some methods do this are:
```Java
// Items
DuckInventory#setItem(Integer, ItemStack);
DuckInventroy#addItem(ItemStack);
DuckInventroy#fillRow(Integer, ItemStack);
DuckInventroy#fillColumn(Integer, ItemStack);
DuckInventroy#fillBorder(ItemStack);
// Buttons
DuckInventroy#setButton(Integer, ItemStack, Consumer<ItemStack>);
DuckInventroy#addButton(ItemStack, Consumer<ItemStack>);
DuckInventroy#fillRowWithButtons(Integer, ItemStack, Consumer<ItemStack>);
DuckInventroy#fillColumnWithButtons(Integer, ItemStack, Consumer<ItemStack>);
DuckInventroy#fillBorderWithButtons(ItemStack, Consumer<ItemStack>);
```
### Opening the inventory
Opening the inventory is simple with this method:
```Java
DuckInventory#open(Player);
```
Once this method is fired, the inventory builder will open, and a listener will start to check if a player has clicked a button or not, and if they have clicked a button, that button's consumer will fire!

### Example
With Duck Commons:
```Java
DuckInventory inv = new DuckInventory(PLUGIN, 54, ChatColor.translateAlternateColorCodes('&', "&cTitle"));
inv.fillBorder(new ItemStack(Material.GRAY_STAINED_GLASS_PANE));
inv.addButton(new ItemStack(Material.NAME_TAG), (item) -> {
    p.sendMessage("Clicked Item: " + item.getType().toString());
});
inv.open(p);
```
Without Duck Commons (There's dozens of ways to do this, this is just the most similar to DuckCommons' methods):
```Java
Inventory inv = Bukkit.createInventory(null, 54, ChatColor.translateAlternateColorCodes('&', "&cTitle"));
// Create the border
ItemStack pane = new ItemStack(Material.GRAY_STAINED_GLASS_PANE);
for (int i = 0; i < 9; i++) inv.setItem(i, pane);
for (int i = 45; i < 54; i++) inv.setItem(i, pane);
for (int i = 0; i <= 45; i += 9) inv.setItem(i, pane);
for (int i = 8; i <= 54; i += 9) inv.setItem(i, pane);
// Create the item with a way to identify the item as a button
NamespacedKey key = new NamespacedKey(PLUGIN, "button");
ItemStack item = new ItemStack(Material.NAME_TAG);
ItemMeta meta = item.getItemMeta();
UUID itemID = UUID.randomUUID();
meta.getPersistentDataContainer().set(key, PersistentDataType.STRING, itemID.toString());
item.setItemMeta(meta);
inv.addItem(new ItemStack(Material.NAME_TAG));
// Start a listener (or use an already registered one) to detect whether the item is a button or not, if so send the player a message
Listener listener = new Listener() {
    public void unregister() {HandlerList.unregisterAll(this);}
    @EventHandler
    public void onClick(InventoryClickEvent e) {
        if (e.getWhoClicked().getUniqueId() != p.getUniqueId()) return;
        e.setCancelled(true);
	if (e.getCurrentItem().hasItemMeta() && e.getCurrentItem().getItemMeta().getPersistentDataContainer().has(key, PersistentDataType.STRING)) {
	    UUID uuid = UUID.fromString(e.getCurrentItem().getItemMeta().getPersistentDataContainer().get(key, PersistentDataType.STRING));
	    if (itemID == uuid) {
		p.sendMessage("Clicked Item: " + item.getType().toString());
		p.closeInventory();
	    }
	}
    }
    @EventHandler
    public void onClose(InventoryCloseEvent e) {
        if (e.getPlayer().getUniqueId() == p.getUniqueId()) unregister();
    }
};
PLUGIN.getServer().getPluginManager().registerEvents(listener, PLUGIN);
```
Both sets of code will produce this inventory:

![Screenshot_3](https://user-images.githubusercontent.com/30637585/174714731-878c1183-6fc9-45c8-abd4-d379980dbd5f.png)

### Speed
![image](https://user-images.githubusercontent.com/30637585/174716162-bd29bf63-7a71-4d8b-b207-687268f005b4.png)
