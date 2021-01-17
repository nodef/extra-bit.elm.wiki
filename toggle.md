Toggles a  [:newspaper:] [:blue_book:]
> Alternatives: [toggle], [toggleAs].<br>
> Similar: [get], [set], [toggle].

<br>

```elm
toggle(x, i);
-- x: an Int
-- i: bit index
```

```elm
import Bit exposing (..)

toggle(6, 0);
-- 7 (110,0 => 111)

toggle(6, 1);
-- 4 (110,1 => 100)

toggle(6, 2);
-- 2 (110,2 => 010)
```

<br>
<br>


## References

- [codezilla: @Asiatik](https://github.com/Asiatik/codezilla/blob/master/Bit%20Algorithms/Toggle%20Bits/C%2B%2B/toggle_bits.cpp)
- [Toggling k-th bit of a number: @GeeksforGeeks](https://www.geeksforgeeks.org/toggling-k-th-bit-number/)
- [How do you set, clear, and toggle a single bit?](https://stackoverflow.com/a/47990/1413259)
- [bitwise: @FlorianWendelborn](https://www.npmjs.com/package/bitwise)

[:newspaper:]: https://package.elm-lang.org/packages/elmw/extra-bit/latest/Bit#toggle
[:blue_book:]: https://github.com/elmw/extra-bit/wiki/toggle
[toggle]: https://github.com/elmw/extra-bit/wiki/toggle
[toggleAs]: https://github.com/elmw/extra-bit/wiki/toggleAs
[get]: https://github.com/elmw/extra-bit/wiki/get
[set]: https://github.com/elmw/extra-bit/wiki/set
