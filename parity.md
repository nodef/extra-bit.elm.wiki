Gets n-bit [parity]. [:newspaper:] [:blue_book:]
> Similar: [count], [parity].

<br>

```elm
parity(x, [n]);
-- x: an Int
-- n: number of bits (1)
```

```elm
import Bit exposing (..)

parity(7);
-- 1 (1,1,1 => 1)

parity(5);
-- 0 (1,0,1 => 0)

parity(8, 2);
-- 2 (10,00 => 10)

parity(63, 4);
-- 12 (11,1111 => 1100)
```

<br>
<br>


## References

- [Bit Twiddling Hacks: By Sean Eron Anderson](https://graphics.stanford.edu/~seander/bithacks.html)
- [bit-twiddle: @mikolalysenko](https://www.npmjs.com/package/bit-twiddle)

[parity]: https://en.wikipedia.org/wiki/Parity_bit
[:newspaper:]: https://package.elm-lang.org/packages/elmw/extra-bit/latest/Bit#parity
[:blue_book:]: https://github.com/elmw/extra-bit/wiki/parity
[count]: https://github.com/elmw/extra-bit/wiki/count
