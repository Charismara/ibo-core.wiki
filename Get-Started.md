# build.gradle
Add the following code above the "dependencies" section.  

    ...
    repositories {
        maven {
            name = "curseforge"
            url = "https://minecraft.curseforge.com/api/maven/"
        }
    }
    ...
    
Add the following line in the "dependencies" section.

    ...
    dependencies {
        minecraft 'net.minecraftforge:forge:1.16.1-32.0.75'
        compile 'ibo-core:IBO-Core-1.16.1:release:universal'
    }
    ...

# mods.toml
Add the following code to your mods.toml and replace the placeholders **#your_mod_id#** and **#version#** with your mod id and the ibo-core version you are using.

	[[dependencies.#your_mod_id#]]
	    modId="ibo-core"
	    mandatory=true
	    versionRange="[#version#,)"
	    ordering="NONE"
	    side="BOTH"