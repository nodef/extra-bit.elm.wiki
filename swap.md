Swaps bit sequences. [:newspaper:] [:blue_book:]

<br>

```elm
swap(x, i, j, [n]);
-- x: an Int
-- i: first bit index
-- j: second bit index
-- n: bit width (1)
```

```elm
import Bit exposing (..)

swap(6, 1, 0);
-- 5 (110 => 101)

swap(0x1234, 8, 4, 4);
-- 4900 (0x1234 => 0x1324)

swap(0x4AAB, 8, 0, 8);
-- 43850 (0x4AAB => 0xAB4A)
```

<br>
<br>


## References

- [XOR method: Bit Twiddling Hacks](http://graphics.stanford.edu/~seander/bithacks.html#SwappingBitsXOR)

[:newspaper:]: https://package.elm-lang.org/packages/elmw/extra-bit/latest/Bit#swap
[:blue_book:]: https://github.com/elmw/extra-bit/wiki/swap
