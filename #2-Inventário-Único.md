```java
public final class TestSingleInventory extends SingleInventory /* extenda a classe SingleInventory */ {

    public TestSingleInventory() {
        super(
                "test.singleinventory", // Id do seu inventário (eles não podem se repetir de forma alguma)
                "§8SingleInventory", // Título do seu inventário
                InventoryLine.SIX // Número de linhas que seu inventário irá ter
        );

        setCached(true); // Essa função irá definir se visualizador irá ser salvo no cache. Caso a função esteja habilitada, depois do jogador abrir o 
                         // inventário pela primeira vez, nenhum método será executado ao abrir novamente, apenas caso o método 'updateInventory' for 
                         // chamado. (por padrão esta função vem *DESABILITADA*)

        setUpdateTime(60); // Essa função irá definir o tempo padrão de atualização do inventário em segundos. Neste exemplo, este inventário será 
                           // atualizado toda vez a cada 60 segundos (o método 'onUpdate' é chamado). Por padrão, o tempo sempre é 0, assim o inventário 
                           // nunca é atualizado automaticamente.
    }

    @Override
    protected void onCreate(IViewer viewer) {
        // Método chamado antes da criação do inventário para definir alguns valores
        
        /*
         * ESTE MÉTODO NÃO É OBRIGATÓRIO, APENAS SOBREESCREVA ELE CASO QUEIRA ALTERAR PROPRIEDADES PADRÕES
         */

        viewer.setInventoryTitle("§8Inventário de " + viewer.getName()); // Utilize para definir um nome para o inventário exlusivamente para este jogador
        
        viewer.setInventoryLine(InventoryLine.FIVE); // Utilize para definir o tamanho do inventário exlusivamente para este jogador
        
        viewer.setBackInventory("test.pagedinventory"); // Utilize para definir um inventário de volta para o jogador.
                                                        // Apenas use este método quando definir o item DefaultItem.BACK ao inventário
    }

    @Override
    protected void onOpen(SingleViewer viewer, InventoryEditor editor) {
        // Este método é chamado toda vez que o jogador abre o inventário (caso o modo de cacheamento estiver desabilitado)
 
        // Método para setar um item em um slot do inventário:
        Material material = viewer.getProperty("material"); // Método para receber uma propriedade customizada, utilizado para transitar informações e não 
                                                            // ter que solicita-las novamente
        editor.setItem(
                0, // Slot do inventário onde será definido o item
                new InventoryItem(new ItemStack(material)) // Cria a instância do InventoryItem
                        .addDefaultCallback( // Este método irá definir uma ação padrão para quando o item for clicado
                                event -> {
                                    event.getPlayer().sendMessage("§eVocê clicou no item do slot 0.");
                                }
                        )
                        .addCallback( // Este método irá definir uma ação para quando o jogador clicar com algum botão específico no item
                                ClickType.LEFT, // Tipo do clique utilizado
                                event -> {
                                    event.getPlayer().sendMessage("§eVocê clicou no item do slot 0 com o botão esquerdo.");
                                }
                        )
        );

        if (viewer.hasBackInventory()) { // Verifica se há um inventário para voltar
            editor.setItem(49, DefaultItem.BACK.getInventoryItem()); // Define o item para quando o jogador clicar, ser redirecionado para o inventário de 
                                                                     // volta
        } else {
            editor.setItem(49, DefaultItem.CLOSE.getInventoryItem()); // Define o item para fechar o inventário, pois não há um inventário de volta
        }
    }

    @Override
    protected void onUpdate(SingleViewer viewer, InventoryEditor editor) {
        // Este método é chamado para atualizar o inventário, utilizando tanto o método 'updateInventory' ou a atualização automática utilizando o tempo 
        // definido pelo método 'setUpdateTime'

        // Atualizando um item sem defini-lo ao inventário várias vezes:
        ItemStack itemStack = editor.getItem(0); // Pego o item do index 0 do inventário
        ItemMeta itemMeta = itemStack.getItemMeta();
        itemMeta.setDisplayName("§e" + new Random().nextInt(100000)); // Defino um nome para o item
        itemStack.setItemMeta(itemMeta); // Defino o ItemMeta para o item do inventário
    }

}
```