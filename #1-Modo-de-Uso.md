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

## Inventário único
Este inventário é comum de se utilizar em casos que vários jogadores abrem o inventário, mas cada um tem seus itens diferentes e não compartilhados, como um inventário de missões, que precisa exibir as informações das missões do jogador individualmente.

[Clique aqui para acessar o manual do inventário único](https://github.com)