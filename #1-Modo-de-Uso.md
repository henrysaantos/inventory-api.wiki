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
Este inventário é comum de se utilizar em casos que vários jogadores abrem o inventário, mas cada um tem seus itens diferentes e não compartilhados, como um inventário de missões, que precisa exibir as informações das missões do jogador individualmente.

[Clique aqui para acessar o manual do inventário único](https://github.com)