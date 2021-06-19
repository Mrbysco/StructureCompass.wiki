##  Importing the package
To start staging Structures you have to import: <br />
```import mods.structurecompass.staging;```

## Staging Structures

The syntax for adding spoiling would is the following: <br />
``staging.setContainerStages(ResourceLocation structureLocation, String... stages);`` <br />
An example would be: <br />
``staging.setContainerStages(<resource:minecraft:igloo>, "igloo_stage");`` <br />
``staging.setContainerStages(<resource:minecraft:igloo>, ["igloo_stage", "another_stage"]);`` <br />