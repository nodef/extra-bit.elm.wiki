Rotates bits. [:newspaper:] [:blue_book:]
> Similar: [rotate], [reverse].

<br>

```elm
rotate(x, [n]);
-- x: an Int
-- n: rotate amount (+ve: left, -ve: right)
```

```elm
import Bit exposing (..)

rotate(0x11112222, 4);
-- 286401057 (0x11122221)

rotate(0x11112222, -4);
-- 554766882 (0x21111222)
```

<br>
<br>


## References

- [codezilla: @Asiatik](https://github.com/Asiatik/codezilla/blob/master/Bit%20Algorithms/Rotate%20Bits/C%2B%2B/rotate_bits.cpp)
- [Rotate bits of an integer: GeeksforGeeks](https://www.geeksforgeeks.org/rotate-bits-of-an-integer/)
- [Implementing circular shifts: Circular shift](https://en.wikipedia.org/wiki/Circular_shift#Implementing_circular_shifts)
- [Rotate: Bitwise operation](https://en.wikipedia.org/wiki/Bitwise_operation#Rotate)

[:newspaper:]: https://package.elm-lang.org/packages/elmw/extra-bit/latest/Bit#rotate
[:blue_book:]: https://github.com/elmw/extra-bit/wiki/rotate
[rotate]: https://github.com/elmw/extra-bit/wiki/rotate
[reverse]: https://github.com/elmw/extra-bit/wiki/reverse
