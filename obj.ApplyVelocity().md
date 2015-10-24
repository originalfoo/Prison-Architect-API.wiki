Object.ApplyVelocity
    Format:
    (1) Object.ApplyVelocity( ObjectTable, X, Y[, Rotate] )
    (2) Object.ApplyVelocity( ObjectName, X, Y[, Rotate] )
            - Use to get the "ObjectName" table
    (3) Object.ApplyVelocity( X, Y[, Rotate] )
            - Used to on the "me" table
    (4) objectTable.ApplyVelocity( X, Y[, Rotate] )
             
    Applies an animation velocity to the named WorldObject
    In format 4, objectTable can refer to a return object's table or the "this" table (for the object the script is running 
        on). For example, this.ApplyVelocity( 2.0, 5.0, false )
    
    ObjectTable/ObjectName:     Optional. The table/name of an Object. Defaults to the object the script is running on.
    X:                          Required. The x-velocity of the object.
    Y:                          Required. The y-velocity of the object.
    Rotate:                     Optional. Should the velocity cause some mild rotation? Defaults to true.