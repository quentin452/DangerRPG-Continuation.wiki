IF THE WIKI ISN'T COMPLETE FOR YOU OR THERE IS SYNTHAX ERROR ,FEEL FREE TO MAKE AN ISSUE TO THE GITHUB (i am not english)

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

3 : make a Class that will add a hook in this folder [hook Folder](https://github.com/quentin452/DangerRPG-Continuation/tree/main/src/main/java/mixac1/dangerrpg/hook) , make sure that your hook is organized by mods etc..., the hook will be named has ExampleHook for the wiki

4 : if you want to fix an entity that extends Skeleton by example : go to [HookFixEntityAttributes.java](https://github.com/quentin452/DangerRPG-Continuation/blob/main/src/main/java/mixac1/dangerrpg/hook/core/HookFixEntityAttributes.java) copy and paste the whole methods + the comment(important) that have Hook for {@link EntitySkeleton} into your ExampleHook 

![image](https://github.com/quentin452/DangerRPG-Continuation/assets/42176772/30c4b7db-d5bd-40e3-97fe-674a7c146706)

5 : change the @Link + the that parameter of the method for the entity that need to be fixed (for my case EntityStray)

6 : here is what you should get now

![image](https://github.com/quentin452/DangerRPG-Continuation/assets/42176772/256fd23e-6220-4b39-a91d-538f8171cc40)

7 : you can personallized the hook if you want

8 : now go here [RPGHookLoader.java](https://github.com/quentin452/DangerRPG-Continuation/blob/main/src/main/java/mixac1/dangerrpg/hook/RPGHookLoader.java) and call your modded hook to the Modded hooks section like this

![image](https://github.com/quentin452/DangerRPG-Continuation/assets/42176772/c43af5af-1c8c-4b42-9b31-fee286dab341)

9 : now go here [RPGCapability.java](https://github.com/quentin452/DangerRPG-Continuation/blob/main/src/main/java/mixac1/dangerrpg/init/RPGCapability.java) and go to registerDefaultRPGEntities method section

10 : add your modded entities to the method for my case again EntityStray , ATTENTION add your modded entity in a isModLoaded section because if you don't add the isModLoaded section with the modid of the mod that add the modded entity you can get a crash on startup if you don't have the modid installed in your mod folder

![image](https://github.com/quentin452/DangerRPG-Continuation/assets/42176772/1d95e231-7dc4-4022-81a0-8dd172ab0c61)

code example : 

```
// Check if the etfuturum mod is loaded
if (Loader.isModLoaded("etfuturum")) {
    RPGRegister.registerRPGEntity(EntityStray.class, new RPGRangeEntityMob(2f));
}
```

11 : launch the game and see if the issue is fixed

