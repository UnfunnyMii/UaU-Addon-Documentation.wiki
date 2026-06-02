```
repositories {
    maven {
            url = "https://maven.teamabnormals.com"
    }
    maven {
        url = "https://www.cursemaven.com"
    }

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
    annotationProcessor "org.spongepowered:mixin:0.8.5:processor"

    compileOnly(annotationProcessor("io.github.llamalad7:mixinextras-common:0.5.0"))
    implementation(jarJar("io.github.llamalad7:mixinextras-forge:0.5.0")) {
        jarJar.ranged(it, "[0.5.0,)")
    }
}
```