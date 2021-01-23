Get index of first set bit from LSB. [:newspaper:] [:blue_book:]
> Alternatives: [scan], [scanReverse].

<br>

```elm
scan x
-- x: an Int
```

```elm
import Bit exposing (..)

scan 7
-- 0 (111 => 0)

scan 12
-- 2 (1100 => 2)

scan 64
-- 6 (1000000 => 6)
```

<br>
<br>


## References

- [Mod37 method, Bit Twiddling Hacks](http://graphics.stanford.edu/~seander/bithacks.html#ZerosOnRightModLookup)
- [bit-twiddle: @mikolalysenko](https://www.npmjs.com/package/bit-twiddle)
- [count-trailing-zeros: @mikolalysenko](https://www.npmjs.com/package/count-trailing-zeros)
- [Find first set](https://en.wikipedia.org/wiki/Find_first_set)

[:newspaper:]: https://package.elm-lang.org/packages/elmw/extra-bit/latest/Bit#scan
[:blue_book:]: https://github.com/elmw/extra-bit/wiki/scan

[scan]: https://github.com/elmw/extra-bit/wiki/scan
[scanReverse]: https://github.com/elmw/extra-bit/wiki/scanReverse
