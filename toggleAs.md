Toggles bits as per mask. [:newspaper:] [:blue_book:]
> Alternatives: [toggle], [toggleAs].<br>
> Similar: [get], [set], [toggle].

```elm
toggleAs(x, m);
-- x: an Int
-- m: bit mask
```

```elm
import Bit exposing (..)

toggleAs(6, 1);
-- 7 (110,000 => 111)

toggleAs(6, 7);
-- 1 (110,111 => 001)

toggleAs(6, 3);
-- 5 (110,011 => 101)
```

<br>
<br>


## References

- [codezilla: @Asiatik](https://github.com/Asiatik/codezilla/blob/master/Bit%20Algorithms/Toggle%20Bits/C%2B%2B/toggle_bits.cpp)
- [Toggling k-th bit of a number: @GeeksforGeeks](https://www.geeksforgeeks.org/toggling-k-th-bit-number/)
- [How do you set, clear, and toggle a single bit?](https://stackoverflow.com/a/47990/1413259)
- [bitwise: @FlorianWendelborn](https://www.npmjs.com/package/bitwise)

[:newspaper:]: https://package.elm-lang.org/packages/elmw/extra-bit/latest/Bit#toggle-as
[:blue_book:]: https://github.com/elmw/extra-bit/wiki/toggle-as
[:moon:]: https://www.npmjs.com/package/@extra-bit/toggle-as.min
[:ledger:]: https://unpkg.com/@extra-bit/toggle-as/
[toggle]: https://github.com/elmw/extra-bit/wiki/toggle
[toggleAs]: https://github.com/elmw/extra-bit/wiki/toggleAs
[get]: https://github.com/elmw/extra-bit/wiki/get
[set]: https://github.com/elmw/extra-bit/wiki/set
