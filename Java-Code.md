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

    // Remove this if you aren't gonna need UaU's creative tabs and you're making your own
    implementation fg.deobf("com.teamabnormals:blueprint:1.20.1-7.1.4")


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
`gradle.properties` template! Edit it to your liking :)
```
org.gradle.jvmargs=-Xmx3G
org.gradle.daemon=false

minecraft_version=1.20.1
minecraft_version_range=[1.20.1,1.21)

forge_version=47.1.3
forge_version_range=[47,)
loader_version_range=[47,)

mapping_channel=official
mapping_version=1.20.1

mod_id=example_uau_addon
mod_name=Example UaU addon
mod_license=MIT
mod_version=1.0
mod_group_id=com.yournamehere.exampleuauaddon.core.ExampleUaUAddon
mod_authors=YourNameHere
mod_description=Awesome UaU addon!
```
# Custom entity
TODO: How to make a custom executable

# Custom tape
WIP

# Custom Dimension