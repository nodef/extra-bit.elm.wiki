Gets bits as per mask. [:newspaper:] [:blue_book:]
> Alternatives: [get], [getAs].<br>
> Similar: [get], [set], [toggle].

```elm
getAs(x, m);
-- x: an Int
-- m: bit mask
```

```elm
import Bit exposing (..)

getAs(6, 4);
-- 4 (110,100 => 100)

getAs(6, 7);
-- 6 (110,111 => 110)

getAs(6, 5);
-- 4 (110,101 => 100)
```

<br>
<br>


## References

- [Right-shift method: Bit Twiddling Hacks](https://graphics.stanford.edu/~seander/bithacks.html)
- [bitwise: @FlorianWendelborn](https://www.npmjs.com/package/bitwise)

[:newspaper:]: https://package.elm-lang.org/packages/elmw/extra-bit/latest/Bit#get-as
[:blue_book:]: https://github.com/elmw/extra-bit/wiki/get-as
[:moon:]: https://www.npmjs.com/package/@extra-bit/get-as.min
[:ledger:]: https://unpkg.com/@extra-bit/get-as/
[get]: https://github.com/elmw/extra-bit/wiki/get
[getAs]: https://github.com/elmw/extra-bit/wiki/getAs
[set]: https://github.com/elmw/extra-bit/wiki/set
[toggle]: https://github.com/elmw/extra-bit/wiki/toggle
