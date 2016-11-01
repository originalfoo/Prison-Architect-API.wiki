
Can get and set orientation of an object.

For example, o.Or.x == 0 and o.Or.y == 1 means object `o` is facing south.

Normally, x * x + y * y == 1. But actually, you can set any value.

If it is an entity or free object, x and y can be any combination. 

[Known Bug]

If the object is a fixture or fitting like Toilet, at certain positions, when you set Or.x = 0 and y = 1 or y = -1, it won't face south or north. Intead, it will remain facing west or east.

It is a bug about image display. If you spawn a new object of the same .Pos, .Or, etc, the new one will look correctly.

A workaround is to set y bigger than 1 or less than -1. Very tricky.

I [have reported the bug at forum](http://forums.introversion.co.uk/viewtopic.php?f=88&t=60305).

-- Contributor: GrandSong

