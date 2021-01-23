Count bits set. [:newspaper:] [:blue_book:]
> Similar: [count], [parity].

<br>

```elm
count x
-- x: an Int
```

```elm
import Bit exposing (..)

count 7
-- 3 (111 => 3)

count 12
-- 2 (1100 => 2)

count 63
-- 6 (111111 => 6)
```

<br>
<br>


## References

- [Parallel method, Bit Twiddling Hacks](http://graphics.stanford.edu/~seander/bithacks.html#CountBitsSetParallel)
- [bit-twiddle: @mikolalysenko](https://www.npmjs.com/package/bit-twiddle)
- [count-bits: @DenQ](https://www.npmjs.com/package/count-bits)
- [popcnt32: @emilbayes](https://www.npmjs.com/package/popcnt32)

[:newspaper:]: https://package.elm-lang.org/packages/elmw/extra-bit/latest/Bit#count
[:blue_book:]: https://github.com/elmw/extra-bit/wiki/count

[count]: https://github.com/elmw/extra-bit/wiki/count
[parity]: https://github.com/elmw/extra-bit/wiki/parity
