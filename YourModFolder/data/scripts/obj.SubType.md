Entities like guard, workman have SpriteVariants (defined in materials.txt). These variant has no real effect on gameplay.

.SubType is the ordinal number (starting from 1) of the variant used for the entity.

You can get and set the value of .SubType as long as the entity is not a prison and has SpriteVariants.

If an entity is created, its intial SubType value will be random.

SubType of Prisoners is about their bodies only. Their heads are generated seperatedly. 

And the intial value of a prisoner's body SubType is not random. Changing it will cause game crash.

* [`data/`](data)[`scripts/`](scripts):
  * [`.Type`](obj.Type)

-- Contributor: GrandSong

