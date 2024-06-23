# IGetHashCode Interface

## Definition

> Namespace: [vwr](https://github.com/veritaware/Veritaware.Toolkits.CWEL/wiki/vwr-namespace)  
> Header: [IGetHashCode.hpp](https://github.com/veritaware/Veritaware.Toolkits.CWEL/blob/develop/include/IGetHashCode.hpp)

Provides function for generating hash codes.

The GetHashCode method provides a hash code for algorithms that need quick checks of object equality. A hash code is a numeric value that is used to insert and identify an object in a hash-based collection. Two objects that are equal return hash codes that are equal. However, the reverse is not true: equal hash codes do not imply object equality, because different (unequal) objects can have identical hash codes.