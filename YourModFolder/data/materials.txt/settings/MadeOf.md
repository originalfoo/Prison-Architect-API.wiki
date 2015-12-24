> This setting requires further investigation

##Overview

The `MadeOf` setting determines what an object is made of and thus how flammable it is.

##Syntax

This optional setting is used in `materials.txt` and must be within a [`BEGIN Object ...`](Objects) definition block. It can be used only once per definition block.

```
    MadeOf <substance>
```

Where `<substance>` can be one of the following:

* `None` - unknown effect
* `Wood` - highly flammable
* `Composite` - slightly flammable
* `HollowMetal`
* `SolidMetal` - detectable by metal detectors?

##Example

```
    MadeOf Composite
```

##Scripting

**[`data/`](data)[`scripts/`](scripts):**

* todo

##Notes

[`Fire` special effect](Fire \(Special Effect\)) is more likely to spread to objects that are `MadeOf` `Wood` or `Composite`.

Not really sure what effect `HollowMetal` and `SolidMetal` have, other than possibly setting off metal detectors.

##See Also

* [`data/`](data)[`materials.txt`](materials.txt):
  * [`Properties`](Properties) [`Metal`](Metal)
  * [`Properties`](Properties) [`Smelly`](Smelly)
  * [`Toughness`](Toughness)