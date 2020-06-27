```java
public final class TestPagedInventory extends PagedInventory {

    public TestPagedInventory() {
        super("test.pagedinventory", "§8PagedInventory", InventoryLine.SIX);
        // Para mais detalhes, acesso o tutorial do Inventário Único

        setDefaultEmptyItem(false); // Método utilizado para definir um item padrão quando nenhum item é retornado no método 'getPagesItems'
                                    // Por padrão ele é HABILITADO, apenas desabilite caso não queira aquele item
    }

    @Override
    protected void onCreate(PagedViewer viewer) {
        // Para mais detalhes, acesso o tutorial do Inventário Único
        
        /*
        * TODOS AS OPÇÕES A SEGUIR JÁ POSSUEM VALORES PADRÕES, APENAS ALTERE CASO NÃO FOR UTILIZAR OS VALORES JÁ DEFINIDOS
         */
        
        viewer.setItemsPerPage(21); // Método que define a quantidade de itens suportados por uma página
        viewer.setCurrentPage(1); // Método que define a página na qual o jogador irá abrir
        viewer.setBorderSize(1); // Método que define o tamanho da borda que os itens serão definidos
        viewer.setPreviousPageItemSlot(0); // Método que define a localização do item para voltar de página
        viewer.setNextPageItemSlot(1); // Método que define a localização do item para avançar de página
    }

    @Override
    protected void onOpen(PagedViewer viewer, InventoryEditor editor) {
        // Para mais detalhes, acesso o tutorial do Inventário Único        
    }

    @Override
    protected void onUpdate(PagedViewer viewer, InventoryEditor editor) {
        // Este método é chamado ao inventário atualizar, juntamente com o método 'getPagesItems', definindo os itens das páginas

        // Para mais detalhes, acesso o tutorial do Inventário Único
    }

    @Override
    public List<InventoryItem> getPagesItems(PagedViewer viewer) {
        // Método chamado para resgatar os itens das páginas
        
        // Caso o método não retorne nenhum item e a opção de DefaultEmptyItem estiver ativada, um item será inserido
        // no meio do inventário informando que não há itens
        
        List<InventoryItem> items = new LinkedList<>();
        
        for (int i = 1; i <= 100; i++) {
            items.add(new InventoryItem(new ItemStack(Material.DIAMOND_BLOCK)));
        }

        return items;
    }

}
```