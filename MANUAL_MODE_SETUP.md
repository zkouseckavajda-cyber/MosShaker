# Návod k nastavení manuálního režimu

## Požadavky

1. **Java Development Kit (JDK) 17**
   - Stáhněte a nainstalujte z [oficiálních stránek Oracle](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html)
   - Nebo použijte OpenJDK: `choco install openjdk17` (pomocí Chocolatey)

2. **Gradle**
   - Stáhněte z [oficiálních stránek](https://gradle.org/install/)
   - Nebo nainstalujte pomocí správce balíčků:
     - Windows (Chocolatey): `choco install gradle`
     - macOS (Homebrew): `brew install gradle`
     - Linux (apt): `sudo apt install gradle`

3. **Minecraft Forge 1.19.2**
   - Stáhněte instalační soubor z [oficiálních stránek Forge](https://files.minecraftforge.net/net/minecraftforge/forge/index_1.19.2.html)
   - Spusťte stažený .jar soubor a vyberte "Install client"
   - Po instalaci by měl být Forge dostupný v launcheru Minecraftu

## Nastavení vývojového prostředí

1. **Nastavení proměnných prostředí**
   - Přidejte do proměnné `PATH` cestu k JDK a Gradle
   - Případně upravte soubor `gradle.properties` v domovském adresáři:
     ```
     org.gradle.java.home=C:\\cesta\\k\\jdk-17
     ```

2. **Konfigurace projektu**
   - Projekt používá Maven pro správu závislostí
   - Po otevření projektu v IDE (doporučeno IntelliJ IDEA) by se měly závislosti automaticky stáhnout

## Spuštění aplikace

1. **Sestavení projektu**
   ```bash
   mvn clean install
   ```

2. **Spuštění**
   ```bash
   mvn javafx:run
   ```
   Nebo spusťte přímo třídu `com.modgenerator.ModShakerApp` z vašeho IDE

## Řešení problémů

1. **Chyby při sestavování**
   - Zkontrolujte, zda máte nainstalovanou správnou verzi JDK (17)
   - Odstraňte složku `.m2/repository` a znovu sestavte projekt

2. **Problémy s Forge**
   - Ujistěte se, že máte nainstalovaný Forge 1.19.2
   - Zkontrolujte, zda je Forge přidán do cesty (obvykle `%APPDATA%/.minecraft/versions/1.19.2-forge-43.2.0`)

3. **Problémy s Blockly**
   - Pro správnou funkci blokového editoru je potřeba připojení k internetu (načítá se z CDN)
   - Pokud blokový editor nefunguje, zkontrolujte konzoli prohlížeče (F12) kvůli chybám

## Další informace

- Dokumentace k Forge: https://mcforge.readthedocs.io/
- Dokumentace k Blockly: https://developers.google.com/blockly
- Nápověda k JavaFX: https://openjfx.io/
