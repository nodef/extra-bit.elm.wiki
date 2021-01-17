Sets a  [:newspaper:] [:blue_book:]
> Alternatives: [set], [setAs].<br>
> Similar: [get], [set], [toggle].

<br>

```elm
set(x, i, [f]);
-- x: an Int
-- i: bit index
-- f: bit value (1)
```

```elm
import Bit exposing (..)

set(6, 0, 1);
-- 7 (110,0,1 => 111)

set(6, 2, 1);
-- 6 (110,2,1 => 110)

set(6, 2, 0);
-- 2 (110,2,0 => 010)
```

<br>
<br>


## References

- [Left-shift method: Bit Twiddling Hacks](https://graphics.stanford.edu/~seander/bithacks.html)
- [bitwise: @FlorianWendelborn](https://www.npmjs.com/package/bitwise)

[:newspaper:]: https://package.elm-lang.org/packages/elmw/extra-bit/latest/Bit#set
[:blue_book:]: https://github.com/elmw/extra-bit/wiki/set
[set]: https://github.com/elmw/extra-bit/wiki/set
[setAs]: https://github.com/elmw/extra-bit/wiki/setAs
[get]: https://github.com/elmw/extra-bit/wiki/get
[toggle]: https://github.com/elmw/extra-bit/wiki/toggle
