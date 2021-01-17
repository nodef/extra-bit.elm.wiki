Gets a  [:newspaper:] [:blue_book:]
> Alternatives: [get], [getAs].<br>
> Similar: [get], [set], [toggle].

<br>

```elm
get(x, i);
-- x: an Int
-- i: bit index
```

```elm
import Bit exposing (..)

get(6, 0);
-- 0 (110,0 => 0)

get(6, 1);
-- 1 (110,1 => 1)

get(6, 2);
-- 1 (110,2 => 1)
```

<br>
<br>


## References

- [Right-shift method: Bit Twiddling Hacks](https://graphics.stanford.edu/~seander/bithacks.html)
- [bitwise: @FlorianWendelborn](https://www.npmjs.com/package/bitwise)

[:newspaper:]: https://package.elm-lang.org/packages/elmw/extra-bit/latest/Bit#get
[:blue_book:]: https://github.com/elmw/extra-bit/wiki/get
[get]: https://github.com/elmw/extra-bit/wiki/get
[getAs]: https://github.com/elmw/extra-bit/wiki/getAs
[set]: https://github.com/elmw/extra-bit/wiki/set
[toggle]: https://github.com/elmw/extra-bit/wiki/toggle
