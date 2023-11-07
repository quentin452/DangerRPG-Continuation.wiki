# Notes for Developers

You must add the following line in the VM arguments in your IDE

    -Dfml.coreMods.load=mixac1.dangerrpg.hook.RPGHookLoader

If your builded jar crash your game , you need to overwrite your MANIFEST.MF from META-INF folder from the jar
with these lines or some features from the mod will not work but ATTENTION this can corrupt your jar

    Manifest-Version: 1.0
    FMLAT: dangerrpg_at.cfg
    FMLCorePlugin: mixac1.dangerrpg.hook.RPGHookLoader
    FMLCorePluginContainsFMLMod: true

# Common fixable issues

If you have issues like this , [#40](https://github.com/quentin452/DangerRPG-Continuation/issues/40) [#47](https://github.com/quentin452/DangerRPG-Continuation/issues/47) you could make a contribution