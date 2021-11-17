## What are terms?

Terms are the individual blocks that compose the help string. For instance, in the following code:
```python
[
    ["plain", "foobar"],
    ["rule"],
]
```
We can find one `plain` and one `rule` term. \
We place terms inside `build({"terms": <terms>})`.

## List of terms
Here follow the different types of terms.

* Plain text - `["plain", <text:str>]` \
  Regular ol' plain text. `<text>` is the text displayed. \
  **Styling:**
  | Param      | Type  | Default | Description                              |
  | ---------- | ----- | ------- | ---------------------------------------- |
  | `trailing` | *str* | `"\n"`  | Characters added to the end of the text. |

  | Style   | Type        | Default           | Description        |
  | ------- | ----------- | ----------------- | ------------------ |
  | `color` | *ANSI Code* | `AnsiColor.RESET` | Color of the text. |

* Command list - `["commands", <cmd:list>...]` \
  A list of commands, parameters, and their descriptions. \
  Repeat `<cmd>` for every command. \
  `<cmd> = [<name:str>, <params:str>, <desc:str>]` \
  **Styling:**
  | Param          | Type   | Default | Description                                 |
  | -------------- | ------ | ------- | ------------------------------------------- |
  | `align_descs`  | *bool* | `True`  | Aligns the start of all descriptions.       |
  | `desc_spacing` | *int*  | `4`     | The space between the params and the descs. |

  | Style    | Type        | Default                                       | Description                     |
  | -------- | ----------- | --------------------------------------------- | ------------------------------- |
  | `name`   | *ANSI Code* | `AnsiColor(AnsiColor.YELLOW, AnsiColor.BOLD)` | The color of the command names. |
  | `params` | *ANSI Code* | `AnsiColor(AnsiColor.GRAY, AnsiColor.BOLD)`   | The color of the parameters.    |
  | `desc`   | *ANSI Code* | `AnsiColor(AnsiColor.WHITE)`                  | The color of the descriptions.  |

* Horizontal rule - `["rule", <width:int>?]` \
  A horizontal rule. Width parameter is optional. \
  **Styling:**
  | Param           | Type  | Default | Description                                                                                                     |
  | --------------- | ----- | ------- | --------------------------------------------------------------------------------------------------------------- |
  | `left_chars`    | *str* | `""`    | Character(s) to the left of the rule.                                                                           |
  | `mid_char`      | *str* | `"="`   | Character in the middle of the rule. **Must only be one character!**                                            |
  | `right_chars`   | *str* | `""`    | Character(s) to the right of the rule.                                                                          |
  | `default_width` | *int* | `30`    | Default width of the rule, in characters. **Must not be smaller than `left_chars` and `right_chars` combined!** |

  | Style   | Type        | Default                                      | Default            |
  | ------- | ----------- | -------------------------------------------- | ------------------ |
  | `color` | *ANSI Code* | `AnsiColor(AnsiColor.WHITE, AnsiColor.BOLD)` | Color of the rule. |