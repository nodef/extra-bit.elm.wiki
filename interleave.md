Interleaves bits of two int16s. [:newspaper:] [:blue_book:]
> Similar: [merge], [interleave].

<br>

```elm
interleave(x, y);
-- x: first int16
-- y: second int16
-- --> Int
```

```elm
import Bit exposing (..)

interleave(0x0000, 0xFFFF);
-- 1431655765 (0x55555555)

interleave(0x1234, 0x1234);
-- 51121968 (0x030C0F30)

interleave(0x1234, 0x4321);
-- 302845473 (0x120D0E21)
```

<br>
<br>


## References

- [Binary magic method: Bit Twiddling Hacks](http://graphics.stanford.edu/~seander/bithacks.html#InterleaveBMN)
- [bit-twiddle: @mikolalysenko](https://www.npmjs.com/package/bit-twiddle)

[:newspaper:]: https://package.elm-lang.org/packages/elmw/extra-bit/latest/Bit#interleave
[:blue_book:]: https://github.com/elmw/extra-bit/wiki/interleave
[merge]: https://github.com/elmw/extra-bit/wiki/merge
[interleave]: https://github.com/elmw/extra-bit/wiki/interleave
