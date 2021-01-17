Reverses all bits. [:newspaper:] [:blue_book:]
> Similar: [rotate], [reverse].

<br>

```elm
reverse(x);
-- x: an Int
```

```elm
import Bit exposing (..)

reverse(0xFFFF0000);
-- 65535 (0x0000FFFF)

reverse(0x00AABBCC);
-- 870143232 (0x33DD5500)

reverse(0x1234);
-- 742916096 (0x2C480000)
```

<br>
<br>


## References

- [Parallel method: Bit Twiddling Hacks](http://graphics.stanford.edu/~seander/bithacks.html#ReverseParallel)
- [bit-twiddle: @mikolalysenko](https://www.npmjs.com/package/bit-twiddle)

[:newspaper:]: https://package.elm-lang.org/packages/elmw/extra-bit/latest/Bit#reverse
[:blue_book:]: https://github.com/elmw/extra-bit/wiki/reverse
[rotate]: https://github.com/elmw/extra-bit/wiki/rotate
[reverse]: https://github.com/elmw/extra-bit/wiki/reverse
