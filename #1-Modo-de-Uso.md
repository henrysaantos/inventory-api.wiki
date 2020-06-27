# Modo de Uso

## Habilitar a api
Para começar, é necessário habilitar a api utilizando algum plugin:
```java
@Override
public void onEnable() {
    //...
    InventoryManager.enable(this);
    //...
}
```

## Registrar um inventário
Para registrar um inventário é muito simples, basta chamar a instancia de seu construtor:
```java
@Override
public void onEnable() {
    //...
    TestSingleInventory singleInventory = new TestSingleInventory();
    //...
}
```

## Abrir um inventário
```java
@EventHandler
private void onPlayerJoin(PlayerJoinEvent event) {
    Player player = event.getPlayer();

    singleInventory.openInventory(player); // Método comum para abrir um inventário

    singleInventory.openInventory(player, viewer -> viewer.setProperty("key", "value")); // Método usado para consumir o visualizador antes de abrir o 
                                                                                         // inventário, possibilitando definir propriedades customizadas
}
```

## Inventário único
Este inventário é comum de se utilizar em casos que vários jogadores abrem o inventário, mas cada um tem seus itens diferentes e não compartilhados. Comum em um inventário de missões, que precisa exibir as informações das missões do jogador individualmente.

[Clique aqui para acessar o manual do inventário único](https://github.com/HenryFabio/inventory-api/wiki/%232-Invent%C3%A1rio-%C3%9Anico)

## Inventário paginado
Este inventário é comum de se utilizar em casos que o inventário tem que exibir vários itens e é necessário a paginação automática deles. O inventário segue a mesma lógica do Único, os itens são diferentes e não compartilhados entre os jogadores. Comum em um inventário de exibir os reportes enviados.

[Clique aqui para acessar o manual do inventário paginado](https://github.com/HenryFabio/inventory-api/wiki/%233-Invent%C3%A1rio-Paginado)

## Inventário global
Este inventário é comum de se utilizar em casos que o inventário não necessita exibir informações individuais de cada jogador. Comum em inventário para exibir os requisitos de youtuber do servidor.

[Clique aqui para acessar o manual do inventário global](https://github.com/HenryFabio/inventory-api/wiki/%234-Invent%C3%A1rio-Global)