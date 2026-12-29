# nuni/markdown

Reads [CommonMark](https://commonmark.org) 0.31.2, with the tables and the `~~struck~~` text of GitHub, in [nuni](https://github.com/nuni-lang/nuni).

```sh
nuni add github.com/nuni-lang/markdown
nuni add github.com/nuni-lang/html          # for `Html`, if the program names it
```

```nuni
module Main exposing (main)

import Html
import Markdown


main : String
main =
    Markdown.parse "# Tea\n\nIt is *hot*."
        |> Markdown.safe
        |> Markdown.toHtml
        |> List.map Html.toString
        |> String.concat
```

`parse` gives a tree that can be changed before it is written. HTML in the text is kept unless it goes through `safe`, which belongs to
every text that somebody else wrote. The tests compare the examples of the specification allowing differences in HTML escaping, empty tags and line breaks.

The input is a complete string. Every input has a tree. The output is HTML, so there is no Markdown writer or source round trip. To bound resource use,
the parser limits nesting (see `Markdown.parse`), reference expansion and the number of empty cells added to short table rows.

All of it: `nuni doc Markdown`.

## Status

nuni is an alpha version, so both the language and this package may change.

It is under the [MIT licence](LICENSE).
