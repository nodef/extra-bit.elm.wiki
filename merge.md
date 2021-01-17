Merges bits as per mask. [:newspaper:] [:blue_book:]
> Similar: [merge], [interleave].

<br>

```elm
merge(x, y, m);
-- x: first Int
-- y: second Int
-- m: bit mask (0 => from x)
```

```elm
import Bit exposing (..)

merge(0x12, 0x24, 0x0F);
-- 20 (0x14)

merge(0x1234, 0xABCD, 0x0F0F);
-- 6973 (0x1B3D)

merge(0xAAAA, 0xBBBB, 0x3333);
-- 48059 (0xBBBB)
```

<br>
<br>


## References

- [XOR method: Bit Twiddling Hacks](http://graphics.stanford.edu/~seander/bithacks.html#MaskedMerge)

[:newspaper:]: https://package.elm-lang.org/packages/elmw/extra-bit/latest/Bit#merge
[:blue_book:]: https://github.com/elmw/extra-bit/wiki/merge
[merge]: https://github.com/elmw/extra-bit/wiki/merge
[interleave]: https://github.com/elmw/extra-bit/wiki/interleave
