Sets bits as per mask. [:newspaper:] [:blue_book:]
> Alternatives: [set], [setAs].<br>
> Similar: [get], [set], [toggle].

```elm
setAs(x, m, [f]);
-- x: an Int
-- m: bit mask
-- f: bit value (1)
```

```elm
import Bit exposing (..)

setAs(8, 2, 1);
-- 10 (0x8 set 0x2 => 0xA)

setAs(15, 3, 0);
-- 12 (0xF clear 0x3 => 0xC)

setAs(0x1234, 0x430, 1);
-- 5684 (0x1234 set 0x430 => 0x1634)
```

<br>
<br>


## References

- [Not method: Bit Twiddling Hacks](http://graphics.stanford.edu/~seander/bithacks.html#ConditionalSetOrClearBitsWithoutBranching)
- [bitwise: @FlorianWendelborn](https://www.npmjs.com/package/bitwise)

[:newspaper:]: https://package.elm-lang.org/packages/elmw/extra-bit/latest/Bit#set-as
[:blue_book:]: https://github.com/elmw/extra-bit/wiki/set-as
[:moon:]: https://www.npmjs.com/package/@extra-bit/set-as.min
[:ledger:]: https://unpkg.com/@extra-bit/set-as/
[set]: https://github.com/elmw/extra-bit/wiki/set
[setAs]: https://github.com/elmw/extra-bit/wiki/setAs
[get]: https://github.com/elmw/extra-bit/wiki/get
[toggle]: https://github.com/elmw/extra-bit/wiki/toggle
