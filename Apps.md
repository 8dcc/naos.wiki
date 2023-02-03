
> **Note**
> Hopefully I will add proper app support soon and this section will need to change.

### sh
Located under `src/apps/sh/sh.c`. This simple shell is used to [read user's input](https://github.com/fs-os/fs-os/blob/80cb16ac0e9c11fbd5e85686da6e77b93724c3c5/src/apps/sh/sh.c#L35)
using `getchar` ([`kb_getchar`](https://github.com/fs-os/fs-os/blob/80cb16ac0e9c11fbd5e85686da6e77b93724c3c5/src/kernel/keyboard.c#L206-L207))
and check if it's a valid command from the [`cmd_list`](https://github.com/fs-os/fs-os/blob/94483311ced993683a3a97e4dd5c8886432171e4/src/apps/sh/commands.h#L49-L55)
[`Command`](https://github.com/fs-os/fs-os/blob/94483311ced993683a3a97e4dd5c8886432171e4/src/apps/sh/sh.h#L5-L10)
array (the array is defined in `src/apps/sh/commands.h`) using [`strcmp`](https://github.com/fs-os/fs-os/blob/94483311ced993683a3a97e4dd5c8886432171e4/src/libk/string.c#L82-L84).

It [stores the command](https://github.com/fs-os/fs-os/blob/94483311ced993683a3a97e4dd5c8886432171e4/src/apps/sh/sh.c#L34-L37),
and [separates the arguments](https://github.com/fs-os/fs-os/blob/94483311ced993683a3a97e4dd5c8886432171e4/src/apps/sh/sh.c#L39-L59),
getting the `argc` count and the `argv` vector. Once we have `argv` filled with all
the command parameters, we check if `argv[0]` (command name) [is in `cmd_list`](https://github.com/fs-os/fs-os/blob/94483311ced993683a3a97e4dd5c8886432171e4/src/apps/sh/sh.c#L72).
The `Command` struct contains a pointer to a function with the standard `main`
format:
```c
int func(int argc, char** argv);

/* If a function doesn't use argc and argv, we can declare it like this: */
int func();
```
With this function pointer, we can [call it](https://github.com/fs-os/fs-os/blob/94483311ced993683a3a97e4dd5c8886432171e4/src/apps/sh/sh.c#L74)
using the `argc` and `argv` values we got earlier, storing the return value to
[`last_ret`](https://github.com/fs-os/fs-os/blob/94483311ced993683a3a97e4dd5c8886432171e4/src/apps/sh/commands.h#L32).

### piano
The piano command is more complex than the other commands inside `sh/commands.h`, and
it uses it's own file.

[`piano_main`](https://github.com/fs-os/fs-os/blob/94483311ced993683a3a97e4dd5c8886432171e4/src/apps/piano/piano.c#L61-L62)
can be found inside `src/apps/piano/piano.c`.

<!-- TODO -->

