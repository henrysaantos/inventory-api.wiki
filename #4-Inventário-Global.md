```java
public final class TestGlobalInventory extends GlobalInventory {

    public TestGlobalInventory() {
        super("test.globalinventory", "§8GlobalInventory", InventoryLine.FIVE);
        // Para mais detalhes, acesso o tutorial do Inventário Único
    }

    @Override
    protected void onCreate(InventoryEditor editor) {
        ItemStack itemStack = new ItemStack(Material.DIAMOND_BLOCK);
        ItemMeta itemMeta = itemStack.getItemMeta();
        itemMeta.setDisplayName("§eClique para ir ao inventário único");
        itemStack.setItemMeta(itemMeta);

        editor.setItem(22, new InventoryItem(itemStack)
                .addDefaultCallback(click -> {
                    CustomInventory inventory = inventoryController.getInventory("test.singleinventory");
                    inventory.openInventory(click.getPlayer());
                })
        );
    }

    @Override
    protected void onUpdate(InventoryEditor editor) {
        // Para mais detalhes, acesso o tutorial do Inventário Único
    }

}
```