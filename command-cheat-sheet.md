# Syntax
here are the possible syntaxes

| interpretable                    | function                                                                    |
|:--------------------------------:| --------------------------------------------------------------------------- |
| `"text with spaces"`             | a normal string, can have spaces *NOTE: `""` is not the same as `''`. `''` is only used in certain cases to specify a variable so do not confuse them* |
| `'name'`                         | a name used to specify a variable. Read above warning.|
| `#comment text`                  | a comment that is disregarded during compilation. *NOTE: `#text` is not the same as `comment("text")` because only `comment("text")` is included as a gcode comment after compilation.* |
| `c=`                             | the bit offset or 'center' of the cut. `center` is equal to cutting on the line. `inside` is equal to cutting inside the circle or arc. `outside` is equal to cutting outside the circle or arc. `above`, `below`, `left`, `right` specify the biased direction of the line to be cut, ~~see the tutorial on line biasing~~ *(after I make it)*. |

# Commands and Uses

| command                            | usage                                                                       |
|:----------------------------------:| --------------------------------------------------------------------------- |
| `circle(c="center", x, y, r)`      | creates a circle with a radius of `r` with a center at `x`, `y`.            |
| `line(c="center", x1, y1, x2, y2)` | creates a line between the points at (`x1`, `y1`) and (`x2`, `y2`).         |
| `arc(c="center", sx, sy, ex, ey, cx, cy)` | creates an arc that starts at (`sx`, `sy`) and ends at (`ex`, `ey`) with a center of (`cx`, `cy`). |
| `hole(x, y)`                       | creates a hole with current drill size at (`x`, `y`). |
| `comment("text")`                  | creates a comment that you specify in the gcode output. The comment is whatever you specify in `"text"`. ~~a blank comment, or a comment() with no value throws an error.~~ |

# Planned But not Implemented (Yet)
| command                            | usage                                                                       |
|:----------------------------------:| ---------------------------------------------------------------------------|
| `line(c="center", x, y, a, l)`     | creates a line that has a point at (`x`, `y`) and extends at `a` degrees a lenght of `l` *note: `a` needs to end in `"deg"` otherwise it is thought of as a line with x1, y1, x2, y2 also the degrees character works.* |
| `arc(c="center", cx, cy, x, y, r, a)` | create an arc that has a center of (`cx`, `cy`) that starts at point (`x`, `y`) and then turns `a` degrees |
| `layer(z)`                          | move to next layer at height `z` |
| `cut()` or `cut(z)`                 | cut next shapes completely out of material or if `z` specified until bit is `z` deep |
| `go(z)`                             | temporarily go to height `z` to do next commands *(goes all the way up, goes to next cutting place, and then goes down)*, returns to layer height when `returnZ()` called. |
| `returnZ()                          | return to current layer height. |
| `hole(x, y, s)`                     | a hole with a secified size at (`x`, `y`) |
| `patern(name)`                      | defines a new patern, *note: defining a patern does not cut it out. paterns have their own relative x,y, and z every time you execute a patern its x,y, and z are relative to the values you give them, paterns cannot be named any of the reserved names AKA any of these commands, names cannot have spaces and they are called by using `name(x, y, z)` where name is the name you gave it. the parn is everything between `patern('name')` and `endPatern()`. ~~See the patern tutorial~~ *(when I make it)* |
| `endPatern()`                       | ends patern definition |