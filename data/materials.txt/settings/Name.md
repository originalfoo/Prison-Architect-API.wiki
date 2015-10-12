##Overview

The `Name` setting is **mandatory** and must be specified for all definitions. It sets the id by which the object is referred to by other definitions (where applicable) and scripts.

##Syntax

The setting is used in `materials.txt` and must be within a definition block. It can appear only once per definition block.

```
    Name <id>
```

Where `<id>` is the id of the object, eg. `Prisoner` for a prisoner entity.

##Example

```
    Name ArmedGuard
```

##Notes

Due to the huge importance of the `Name` setting, it is always the first setting in a definition block.

If there is already a definition using the same name, **the existing definition will be completely overwritten by the new definition**. This is the primary way that mods alter standard game objects, by overwriting them. It also means that only one mod can overwrite a definition (if multiple mods overwrite it, the last one to try wins as it overwrites the previous one and so on).

When the `<id>` value is displayed in the user interface, for example in a menu or tooltip, it will first be localised via [`base-language.txt`](base-language.txt). The locale key will be different based on the type of object being defined.

##Scripting

The `<id>` value of the `Name` setting is referred to in scripts as the object or material "type".

It is most commonly used in relation to functions such as [.GetNearbyObjects()](obj.GetNearbyObjects\(\))), [Object.GetMaterial()](Object.GetMaterial\(\))) and [Object.Spawn()](Object.Spawn\(\))).

It is also exposed by the [`.Type`](obj.Type) property and in some (very rare? like never?) cases also the [`.Name`](obj.Name) property. This helps make things as confusing as fuck.

##See Also

* Localisation