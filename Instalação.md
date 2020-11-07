# Instalação
**Iremos utilizar o JitPack para conseguir importar o projeto. Você pode receber mais informações e as versões que podem ser utilizadas [clicando aqui](https://jitpack.io/#HenryFabio/inventory-api)!**
## Repositório
### Maven
```html
<repositories>
	<repository>
	    <id>jitpack.io</id>
	    <url>https://jitpack.io</url>
	</repository>
</repositories>
```
### Gradle
```gradle
repositories {
    maven { url 'https://jitpack.io/' }
}
```
## Dependência
### Maven
```html
<dependency>
    <groupId>com.github.HenryFabio</groupId>
    <artifactId>inventory-api</artifactId>
    <version>${inventory-api.version}</version>
</dependency>
```
### Gradle
```gradle
dependencies {
    implementation 'com.github.HenryFabio:inventory-api:${inventory-api.version}'
}
```
