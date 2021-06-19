##  Importing the package
To start staging Structures you have to import: <br />
```import mods.structurecompass.staging;```

## Staging Structures

The syntax for adding spoiling would is the following: <br />
``staging.setStructureStages(ResourceLocation structureLocation, String... stages);`` <br />
An example would be: <br />
``staging.setStructureStages(<resource:minecraft:igloo>, "igloo_stage");`` <br />
``staging.setStructureStages(<resource:minecraft:igloo>, ["igloo_stage", "another_stage"]);`` <br />