# Vector3
Represents a 3D vector. Defined in `luaengine.luamod/autorun/luaengine.Vector3.lua`

## Fields

### number Vector3.x
X component of the vector.

### number Vector3.y
Y component of the vector.

### number Vector3.z
Z component of the vector.

### static Vector3 Vector3.Up
Returns a Vector3 pointing up (0, 1, 0)

### static Vector3 Vector3.Down
Returns a Vector3 pointing down (0, -1, 0)

### static Vector3 Vector3.Right
Returns a Vector3 pointing right (1, 0, 0)

### static Vector3 Vector3.Left
Returns a Vector3 pointing left (-1, 0, 0)

### static Vector3 Vector3.Forward
Returns a Vector3 pointing forwards (0, 0, 1)

### static Vector3 Vector3.Backward
Returns a Vector3 pointing backwards (0, 0, -1)

## Methods

### static Vector3 Vector3.New( number x, number y, number z )
Constructs a new Vector3 with the given components.

### static Vector3 Vector3.Multiply( Vector3 vec, number scalar )
Multiplies a Vector3 by the given number and returns the result.

### static Vector3 Vector3.Multiply( Vector3 vec, number divisor )
Divides a Vector3 by the given number and returns the result.

### static Vector3 Vector3.Add( Vector3 v1, Vector3 v2 )
Adds two Vector3's together and returns the result.

### static Vector3 Vector3.Subtract( Vector3 v1, Vector3 v2 )
Subtracts v2 from v1 and returns the result.

### static Vector3 Vector3.Length( Vector3 vec )
Returns the magnitude for vec.

### static Vector3 Vector3.Normalize( Vector3 vec )
Returns vec normalized.

### static Vector3 Vector3.Distance( Vector3 v1, Vector3 v2 )
Returns the distance between two vectors.

### static Vector3 Vector3.Dot( Vector3 v1, Vector3 v2 )
Returns the dot product of two vectors.