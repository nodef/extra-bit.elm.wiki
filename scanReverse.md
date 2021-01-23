Get index of first set bit from MSB. [:newspaper:] [:blue_book:]
> Alternatives: [scan], [scanReverse].

<br>

```elm
scanReverse x
-- x: an Int
```

```elm
import Bit exposing (..)

scanReverse 13
-- 3 (1101 => 3)

scanReverse 5
-- 2 (101 => 2)

scanReverse 1
-- 0 (1 => 0)
```

<br>
<br>


## References

- [DeBruijn method, Bit Twiddling Hacks](https://graphics.stanford.edu/~seander/bithacks.html#IntegerLogDeBruijn)
- [Find first set](https://en.wikipedia.org/wiki/Find_first_set)

[:newspaper:]: https://package.elm-lang.org/packages/elmw/extra-bit/latest/Bit#scan-reverse
[:blue_book:]: https://github.com/elmw/extra-bit/wiki/scan-reverse

[scan]: https://github.com/elmw/extra-bit/wiki/scan
[scanReverse]: https://github.com/elmw/extra-bit/wiki/scanReverse
