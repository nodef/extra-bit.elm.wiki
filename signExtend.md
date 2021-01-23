Sign extend variable bit-width integer. [:newspaper:] [:blue_book:]

<br>

```elm
signExtend x w
-- x: variable bit-width integer
-- w: bit width (32)
```

```elm
import Bit exposing (..)

signExtend 15 4
-- -1 (1111 => -1)

signExtend 3 3
-- 3  (011 => 3)

signExtend 4 3
-- -4 (100 => -4)
```

<br>
<br>


## References

- [Bit Twiddling Hacks, By Sean Eron Anderson](https://graphics.stanford.edu/~seander/bithacks.html)
- [Sign extension](https://en.wikipedia.org/wiki/Sign_extension)
- [Variable-length quantity](https://en.wikipedia.org/wiki/Variable-length_quantity)

[:newspaper:]: https://package.elm-lang.org/packages/elmw/extra-bit/latest/Bit#sign-extend
[:blue_book:]: https://github.com/elmw/extra-bit/wiki/sign-extend
