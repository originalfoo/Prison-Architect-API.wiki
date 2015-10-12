##Overview

The object scripting environment currently provides two events:

* [`Create()`](Create\(\)) - called once when object first created on the map
* [`Update()`](Update\(\)) - called repeatedly (dozens of times per second)

If you need to detect when a save game is loaded, see [Save-Load Cycle Guide](Save-Load Cycle Guide).