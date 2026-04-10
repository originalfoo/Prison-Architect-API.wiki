Found on [`Administrators`](Administrator) [`Entities`](Entities)

The value is a table with two properties: i (index) and u (unique index)

Indicates which office is the Admin's

Setting it will change what office the entity uses, and multiple entities can have the same office Id if they're all set to the same value.

Will return `nil` on non-[administrative](Administrator) [entities](Entities) (more testing is needed on [administrativers](Administrator) without offices)


##See Also

* [`data/`](data)[`materials.txt/`](materials.txt):
* [`Administrators`](Administrator):