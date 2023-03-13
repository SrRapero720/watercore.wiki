# WATERCoRE WiKI
Felcome Wellas. If you arrive here, congratulations, you have a question and search yourself the answers instead to open a issue and ask a previously answered question.

### To clarify
My main language is spanish, if you see a bad write in the kiwi. open a issue to mark bad word usage
If in the future it becomes problematic, I will start writing the Wiki in Spanish and I will ask anyone who is interested to use the translator built into their browsers.

Enough intro. Time to learn about WATERCoRE


## Add WATERCoRE in your Server/Modpack
Yes, you can add my mod in your modpack. thats why I publish WATERCoRE in Curseforge in first place.
Enter to: https://beta.curseforge.com/minecraft/mc-mods/watercore and download jar or use CF Install button (only if have CF client)

## Add WATERCoRE in your mod

**CURSEMAVEN**
Add cursemaven in your repositories list
```gradle
repositories {
    // maven { url "https://maven.tterrag.com/" }
    maven {
        url 'https://www.cursemaven.com'
        content {
            includeGroup "curse.maven"
        }
    }
}
```

After that, add implementation
```gradle
//Choose a WATERCoRE file in CurseForge page and copy-paste the ID (located in url)
implementation fg.deobf("curse.maven:watercore-782432:<versionID>")
```

Sync, and done, start using WATERCoRE as dependency


## Configuration
Enter to `miServerFolder/myworld/serverconfig` and find the "watercore-server.toml" file.
Here you can change everything. Config file is documented



