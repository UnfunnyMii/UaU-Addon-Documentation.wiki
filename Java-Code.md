Once you made your project, go into `build.gradle` and edit these:

```
repositories {

    // For Pehkui
    maven {
        url = "https://www.cursemaven.com"
    }
    
    // For UaU since cursemaven doesn't work :sob:, will be updated when UaU is on Modrinth
    flatDir {
        dirs "libs"
    }
}
```
```
dependencies {

    // Don't remove these
    minecraft "net.minecraftforge:forge:${minecraft_version}-${forge_version}"

    implementation fg.deobf('libs:ketchup:1.2')

    implementation fg.deobf("curse.maven:pehkui-319596:5393101")


    // These are optional but recommended!

    // Example mod dependency with JEI - using fg.deobf() ensures the dependency is remapped to your development mappings
    // The JEI API is declared for compile time use, while the full JEI artifact is used at runtime
    // compileOnly fg.deobf("mezz.jei:jei-${mc_version}-common-api:${jei_version}")
    // compileOnly fg.deobf("mezz.jei:jei-${mc_version}-forge-api:${jei_version}")
    // runtimeOnly fg.deobf("mezz.jei:jei-${mc_version}-forge:${jei_version}")

    // compile against the JEI API but do not include it at runtime
    compileOnly(fg.deobf("mezz.jei:jei-${minecraft_version}-common-api:${jei_version}"))
    compileOnly(fg.deobf("mezz.jei:jei-${minecraft_version}-forge-api:${jei_version}"))
    // at runtime, use the full JEI jar for Forge
    runtimeOnly(fg.deobf("mezz.jei:jei-${minecraft_version}-forge:${jei_version}"))

    }
}
```