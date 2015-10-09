## Getting Started

Most objects that appear on the map can be scripted, but first you have to tell PA that you want them scripted. To do this, add the following to your object definition in [materials.txt](materials.txt):

```
    Properties           Scripted
```

When your object is placed on the map, PA will see that it's scripted and look for it's script in the `/data/scripts/` folder.