# Setup with Gradle

![](https://img.shields.io/github/v/release/apjifengc/bingo)

```groovy
repositories {
    maven { url 'https://repository.hanbings.com/releases/' }
}

dependencies {
    compileOnly 'io.apjifengc.bingo:Bingo:{VERSION}'
}
```

# Setup with Maven

```xml
<repositories>
    <repository>
        <id>hanbings-repo</id>
        <url>https://repository.hanbings.com/releases/</url>
    </repository>
</repositories>
<dependencies>
    <dependency>
        <groupId>io.apjifengc.bingo</groupId>
        <artifactId>Bingo</artifactId>
        <version>{VERSION}</version>
        <scope>provided</scope>
    </dependency>
<dependencies>
```