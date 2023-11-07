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

How to know which entities have problems? see these

linked to #40

if your entity doesn't have this logo and his an entity that can attack,thats probably mean that there is a problem 

![image](https://github.com/quentin452/DangerRPG-Continuation/assets/42176772/63070d96-81d5-4d01-9b08-9b38b35b362d)

normal golem : 

![image](https://github.com/quentin452/DangerRPG-Continuation/assets/42176772/ce684219-453a-4caf-877d-a96416eed515)

not normal golem : 

![image](https://github.com/quentin452/DangerRPG-Continuation/assets/42176772/7ebf4957-66a0-48fd-803f-e58b70c7b6b0)

linked to #47

if your skeleton doesn't have this logo , thats probably mean that there is a problem

![image](https://github.com/quentin452/DangerRPG-Continuation/assets/42176772/991f7b57-7e57-403d-bb42-95adcea7daa9)

normal skeleton : 

![image](https://github.com/quentin452/DangerRPG-Continuation/assets/42176772/78360386-9172-47aa-9e34-4ff4aa2fb746)

not normal skeleton : 

![image](https://github.com/quentin452/DangerRPG-Continuation/assets/42176772/2a99af3d-26b2-4ee6-8ea2-10e52fcb9678)


How to fix these issues ?

1 : go to your IDE 

2 : add your problematic mod to [dependencies.gradle](https://github.com/quentin452/DangerRPG-Continuation/blob/main/dependencies.gradle)

3 : make a Class that will add a hook in this folder https://github.com/quentin452/DangerRPG-Continuation/tree/main/src/main/java/mixac1/dangerrpg/hook , make sure that your hook is organized by mods etc...
