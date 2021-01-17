[Sign extends] [variable bit-width integer]. [:newspaper:] [:blue_book:]

```elm
signExtend(x, [w]);
-- x: variable bit-width integer
-- w: bit width (32)
```

```elm
import Bit exposing (..)

signExtend(15, 4);
-- -1 (1111 => -1)

signExtend(3, 3);
-- 3  (011 => 3)

signExtend(4, 3);
-- -4 (100 => -4)
```

<br>
<br>


## References

- [Bit Twiddling Hacks: By Sean Eron Anderson](https://graphics.stanford.edu/~seander/bithacks.html)

[Sign extends]: https://en.wikipedia.org/wiki/Sign_extension
[variable bit-width integer]: https://en.wikipedia.org/wiki/Variable-length_quantity
[:newspaper:]: https://package.elm-lang.org/packages/elmw/extra-bit/latest/Bit#sign-extend
[:blue_book:]: https://github.com/elmw/extra-bit/wiki/sign-extend
[:moon:]: https://www.npmjs.com/package/@extra-bit/sign-extend.min
[:ledger:]: https://unpkg.com/@extra-bit/sign-extend/
