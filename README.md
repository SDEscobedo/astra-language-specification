# _Astra_ language specification
Version 1.1

This is the standard for _Astra_, a language designed for astronomy and astronautics simulation, modeling and visualization.

| | |
| --- | --- |
| Version | 1.1 |
| Formal grammar | [`grammar/astra-1.1.ebnf`](grammar/astra-1.1.ebnf) |
| Changes | [ChangeLog.md](ChangeLog.md) |

## _Philosophy_
Astra defines its commands and sentences in such a way that they are most similar to natural language spoken in plain English. Also, for some expressions, Astra is inspired by mathematical notation and by the ways physics expresses concepts and facts. In practical terms, the objective of Astra is to simplify to the maximum the code needed to produce an astronomical simulation, model, image or diagram.

## _Usage_
This is a [_**language specification**_](https://en.wikipedia.org/wiki/Programming_language_specification), which means that it does not choose the programming language used to create an interpreter, debugger or compiler. Any implementation that follows the rules presented in this document is an _Astra Language Implementation_. Section 14 says what a full and a partial implementation must do.

The syntax is defined by the formal grammar in [`grammar/astra-1.1.ebnf`](grammar/astra-1.1.ebnf). This document explains it in plain English and adds the rules a grammar cannot express (section 13).

## 1. Script layout and environment blocks
Any Astra script file is divided into environment blocks. There are three block types:
+ `space`
+ `observer`
+ `output`

The general structure to follow is the next:
```
Start <block_type> <attribute_1> <attribute_2> ...
   <my code...>
End <block_type>
```
If attributes are not specified, default attributes are taken: `space` is `euclidean static`, `observer` is `heliocentric` and `output` is `scene`.

If the definition of an environment fits in one line, the end marker is optional. For instance this code is valid:

```
Start space euclidean static
  <more definitions...>
End space
Start observer heliocentric
Start output scene
```
A block without its end marker has no statements: it ends where the next `Start` line or the end of the file begins.

A script has at most one `space` block and at most one `observer` block, and any number of `output` blocks. The blocks may come in any order. When a script has no `observer` block, the observer has the default settings and looks at the space from in front of its first object. When it has no `output` block, it makes a `scene`.

Outside the blocks, a script holds only the version line, definitions (sections 7 to 9), comments and empty lines (section 11).

## 2. Objects
Astra has several _types_ of object variables that represent different entities from nature and human technology. There are also types to represent auxiliary geometric objects, like orbits and planes.

### 2.1 Declaring objects
When declaring an object, the type of the object comes before its name. For instance, to declare that variable `x` is a planet we state:

```
planet x
```
If we want `planet x` to exist in our defined space, we declare the object inside a space definition block:
```
Start space
  planet x
End space
```
Any object that has an official name can be referred to by its constant (see [Reserved constants](#reserved-constants)). So we can declare

```
Start space
  Venus
End space
```
to create a euclidean space that hosts the planet Venus alone. Declaring a constant brings the real object into the space, with its properties and its components.

A declared object can be made a component of another object with `of`:
```
Start space
  planet x
  moon m1 of x
End space
```

For example, the code
```
Start space
  Venus
End space

Start observer heliocentric
 in front of Venus
End observer

Start output image
```
should return a picture similar to the next:

![Venus image](images/Venus.jpg)

### 2.2 Object types
Here is the list of native object types:

#### Physical natural
+ `planet`
+ `atmosphere`
+ `moon`
+ `ring`
+ `asteroid`
+ `star`
+ `belt`
+ `shell`
+ `nebulae`
+ `black hole`
+ `cluster`
+ `galaxy`
+ `flux`
+ `field`
+ `particle`

#### Man-made
+ `satellite`
+ `spacecraft`
+ `launcher`
+ `lander`

#### Auxiliary
+ `orbit`
+ `path`
+ `axis`
+ `point`
+ `angle`
+ `plane`
+ `surface`
+ `volume`
+ `label`

### 2.3 Properties, components and references
Objects can have _properties_ and _components_.
To refer to a component, mention the object and then the type of the component.
For instance, `Earth atmosphere` uses the constant `Earth` and the object type `atmosphere`.

In some cases components have proper names. For example the constant `Moon` is equivalent to `Earth moon` (`Moon` is a component of the `Earth-Moon` system). Other components are named by the implementation's catalog, such as `Earth North pole` or `Earth rotational axis`.

A _reference_ is the sequence of words that names an object, a component, a set or a system. It is read from left to right:

1. The first words name an object: a constant, a declared name, a set or a system. The longest match is taken, so `Earth-Moon system` is the system and not `Earth-Moon` followed by `system`.
2. Each following word, or group of words, names a component of the object named so far: a component type (`atmosphere`), a component's proper name (`North pole`) or a property shown as an object (`orbit`, `rotational axis`, `label`).
3. When a type matches more than one component, as `Jupiter moon` does, the reference is ambiguous and is an error. Name the component instead (`Io`).
4. In an observer action, a reference that does not start with an object is read as a component of the observer's current target. After `zoom to Earth North pole`, the line `show North pole label` shows the label of Earth's North pole.

A property is changed with `set … of … to …`, as in plain English:
```
set radius of x to 3000 km
set color of Earth atmosphere to "pale blue"
```
Which properties an object type has, and their units, is listed by the implementation. A property that the type does not have is an error.

## 3. Environments (Space)
The block type `space` defines the physical environment: its geometry, its time and the objects in it.

Space attributes:
+ `euclidean`: three-dimensional euclidean geometry. It is the default and the only geometry in 1.1.
+ `static`: time does not pass. Every object stays where it is at the space's date. This is the default.
+ `dynamic`: time passes. Objects move along their orbits and paths, and processes run.

The space's date is set with `set date to <date>`. Without it, the date is the epoch J2000.0.
```
Start space euclidean dynamic
  set date to 2030-06-01T00:00Z
  Sun
  Earth
  Moon
End space
```

### Universe _actions_
Universe actions change the space. They can appear directly in the space block, where they act at the space's date, or in a process (section 6).

| Action | Form | Meaning |
| --- | --- | --- |
| `set` | `set date to <date>`, `set <property> of <object> to <value>` | sets the space's date, or a property of an object |
| `orbit` | `orbit <object> around <object> [in <orbit>]` | puts the first object in orbit around the second, along the given `orbit` object if there is one |
| `move` | `move <object> to <point>`, `move <object> in <path>` | moves an object to a point, or along a path |
| `gravitate` | `gravitate <set or system>` | lets the objects attract each other by gravity, so that they move under their mutual attraction |
| `create` | `create <type> [<name>] on <object>`, `create <type> [<name>] at <object>` | creates a new object on or at another object, usually a `point` |
| `destroy` | `destroy <object>` | removes an object from the space |

## 4. Observer
The block type `observer` defines the coordinate reference frame, the camera settings and the observer's movements. For instance:

```
Start observer heliocentric

End observer
```

The observer has settings and actions. Settings are properties that are settled before the creation of the observer object, so inside the block they come before the first position or action. Actions are instructions that make the camera do something.

### 4.1 Settings
The frame can be given as an attribute of the block (`Start observer geocentric`) or as a setting. Valid observer settings:
+ `frame`
  + `heliocentric`: origin at the Sun's center
  + `heliocentric baryonic`: origin at the barycenter of the Solar System
  + `geocentric`: origin at the Earth's center
  + `user_defined`: origin at the object given by `set frame origin to <object>`
+ `frame axes`: `ecliptic` (the default) or `equatorial`
+ `lens`: an angle sets the field of view (`set lens to 40 deg`); a length sets the focal length (`set lens to 50 mm`)
+ `position`: where the observer is (`set position to point_1`)
+ `orientation`
    + `target`: the object the observer looks at (`set orientation target to Earth`)
+ `vision_type`
    + `visible` (the default)
    + `infrared`
    + `ultraviolet`
    + `gamma-rays`
    + `user_defined`
+ `controller`: how a person moves the observer in an interactive product, such as `none`, `keyboard` or `mouse`. The values beyond `none` are listed by the implementation.

The frame is heliocentric when no frame is given.

### 4.2 Position
A position places the observer relative to an object and looks at it:
+ `in front of <object>`: on the side of the object that faces the frame's origin
+ `behind <object>`: on the opposite side
+ `above <object>`, `below <object>`: on the north or south side of the frame's axes

An optional distance from the object's center can follow: `in front of Venus at 50000 km`. Without it, the implementation chooses a distance at which the object fills a good part of the view.

### 4.3 Actions
Valid observer _actions_:

| Action | Form | Meaning |
| --- | --- | --- |
| `goto` | `goto <object>` | travels to the object with a visible transition and makes it the target |
| `jump to` | `jump to <object>` | as `goto`, without the transition |
| `show` | `show <object>` | makes the object visible |
| `hide` | `hide <object>` | makes the object invisible |
| `around` | `around [<object>] [by <angle>]` | turns around the object, or around the current target, by the angle; the default angle is chosen by the implementation |
| `zoom` | `zoom [in or out] [to <object>] [by <factor>]` | zooms in (the default) or out, toward the object if one is given, by the factor; the default factor is chosen by the implementation |
| `set` | `set <setting> to <value>` | changes a setting while the observer moves |

## 5. Output
The block type `output` defines the output product and its properties. For example, the next code is used to get a 3D scene as output.
```
Start output scene

End output
```

Product types:
+ `scene`: a 3D scene that a person can explore
+ `image`: a picture
+ `video`: a moving picture of the observer's sequence and the space's processes
+ `diagram`: a drawing of the objects, orbits and auxiliary objects, with labels

The product type is `scene` when no type is given. A script may have more than one output block; each one makes one product from the same space and observer.

### Product settings
Settings are written `set <setting> to <value>`. These settings have the same meaning in every implementation:

| Setting | Value | Example |
| --- | --- | --- |
| `file` | the name of the file to write | `set file to "venus.png"` |
| `format` | the file format | `set format to "png"` |
| `resolution` | width and height in pixels | `set resolution to 1920x1080` |
| `duration` | the length of a video | `set duration to 30 s` |
| `frame rate` | pictures per second in a video | `set frame rate to 30` |
| `title` | a title shown with the product | `set title to "Moon phases"` |

An implementation may add settings, and lists them with the products it makes.

## 6. Sequences and processes
A _sequence_ is an ordered collection of observer actions, written in the observer block. A _process_ is an ordered collection of universe actions, written in a space block. Both are divided into steps. A `Step` line starts a step, and the actions under it belong to it until the next `Step` line or the end of the block.

```
Step [<number>] [for <duration>]
```
+ The number labels the step, so that messages can name it. It is optional, and when steps are numbered the numbers increase.
+ `for` gives the time the step takes in a video or an animated scene, as in `Step 2 for 5 s`. Without it, the implementation chooses.
+ Steps run one after another, in the order they are written. The actions of a step run in the order they are written.
+ Actions written before the first `Step` line run once, before the steps.

Sequence example:
```
Step 2
goto Earth
hide Earth atmosphere
show Earth rotational axis
show Earth orbit
zoom to Earth North pole
show North pole label
```

Process example:
```
Step
move Jupiter to point_1
move Io in path_4
create asteroid on point_3
```
Processes need time to pass, so they are written in a `dynamic` space.

## 7. Sets
Sets of objects are defined as in mathematical notation:

```
<Set_name> := {<object_1>, <object_2>, ..., <object_n>}
```
```
<Set_name> := {all <variable> such that <variable> is <object_type>}
```
The condition may name an owner and combine conditions with `and`, `or` and `not`:
```
Galilean := {all m such that m is moon of Jupiter}
Rocky := {Mercury, Venus, Earth, Mars}
```
A condition ranges over the objects of the script's space, so `Galilean` holds the moons of Jupiter that the space declares. Sets are defined outside the blocks or in the space block. A set can be used wherever an object can, and an action on a set acts on each of its objects: `show Rocky` shows the four planets, and `show Rocky orbit` shows their orbits.

## 8. Systems
Systems are sets of objects that interact physically, and those interactions are considered to merge all the set's elements into a structure.

The syntactic pattern is:
```
System[<SetOfObjects>]
```
The set can be a set name, a set written in braces, or the objects listed directly: `System[Earth, Moon]`. A system can be named like a set:
```
EM := System[Earth, Moon]
```
Some systems are denoted by their own constant names. For instance `Earth-Moon system` is the system `System[Earth, Moon]`. In general, `<A>-<B> system`, where `A` and `B` are constants, is `System[A, B]`.

## 9. Functions and operators
Functions are defined outside of the blocks, in mathematical notation:
```
f(x) := 2 * x
```
A function can then be used in any value: `set radius of x to f(1500 km)`. A named value is defined the same way, without parameters: `d := 50000 km`.

Every implementation provides these operators:
+ **math operators:** `+`, `-`, `*`, `/`, `^` (power) and parentheses, with the usual precedence;
+ **comparisons:** `=`, `!=`, `<`, `>`, `<=`, `>=`;
+ **logic operators:** `and`, `or`, `not`.

An implementation may also accept functions written in the programming language it is implemented in, using that language's function syntax, as the 1.0 specification allowed. Such functions are an extension (section 14): a script that uses them runs only on implementations that accept them.

## 10. Reserved constants
Official planet names and other astronomical objects are used as fixed constants:
+ Sun
+ Mercury
+ Venus
+ Earth
+ Moon
+ Mars
+ Phobos
+ Deimos
+ Jupiter
+ Io
+ Europa
+ Ganymede
+ Callisto
+ Saturn
+ Titan
+ Uranus
+ Neptune
+ Pluto
+ Ceres
+ Vesta

In general, any astronomical object that has an unambiguous official proper name should have a constant in Astra. Every implementation knows the constants listed above; an implementation may know more, and lists them. A constant may not be declared again as a name.

## 11. Script files and lexical rules

1. **Files.** An Astra script is a UTF-8 text file. The usual extension is `.astra`.
2. **Lines.** Astra is written one statement per line. A line ends at a line feed (LF) or at a carriage return followed by a line feed (CRLF). There is no line continuation and no statement separator.
3. **Spaces.** Words are separated by one or more spaces or tabs. Indentation is allowed anywhere and has no meaning; it is only for the reader. Empty lines are ignored.
4. **Comments.** A `#` outside a string starts a comment that runs to the end of the line.
   ```
   # The planet Venus alone
   Start space
     Venus        # a reserved constant
   End space
   ```
5. **Keywords and letter case.** Keywords, block types, attributes, object types and units are read without regard to letter case, so `Start`, `start` and `START` are the same keyword, and `black Hole` is the object type `black hole`. Names and constants are case-sensitive: `Venus` is the planet, `venus` is a different name. The keywords are the block markers (`Start`, `End`, `Step`, `Astra`, `System`), the block types and their attributes, the object types, the action and setting words of sections 3 to 5, the connectives (`to`, `of`, `around`, `in`, `on`, `at`, `by`, `for`, `such`, `that`, `all`, `is`, `and`, `or`, `not`) and the units. A name may not be a keyword.
6. **Names.** A name starts with a letter and continues with letters, digits and `_`. A hyphen between two letters or digits is part of the name, as in `Earth-Moon`, so a subtraction is written with spaces: `a - 1`.
7. **Numbers and quantities.** A number is written in decimal, with an optional exponent: `3`, `0.5`, `1.5e8`. A number may be followed by a unit, making a quantity: `20000 km`, `30 s`, `90 deg`. Units: `m`, `km`, `au` (astronomical unit), `ly` (light-year), `pc` (parsec), `mm`; `s`, `min`, `h`, `d` (day), `yr` (Julian year); `kg`; `deg`, `rad`, `arcsec`. Units combine with `/`, `*` and `^`, as in `km/s` or `m/s^2`. The value of each unit is the one defined by the SI and the International Astronomical Union; an implementation takes it from those definitions.
8. **Dates.** A date follows ISO 8601: `2030-06-01`, `2030-06-01T12:00`, `2030-06-01T12:00:30.5Z`. A time scale may follow: `UTC` (the default), `TDB` or `TT`.
9. **Strings.** Text such as a label or a file name is written between double quotes: `"Venus at greatest elongation"`.
10. **Version line.** A script may start with a line that names the version it is written for, such as `Astra 1.1`. Without it, a script is read as the latest version the implementation supports.

## 12. A complete example

```
Astra 1.1
# Jupiter and its Galilean moons on 1 January 2027

Galilean := {all m such that m is moon of Jupiter}

Start space euclidean dynamic
  set date to 2027-01-01
  Jupiter
  Io
  Europa
  Ganymede
  Callisto
End space

Start observer heliocentric
  set lens to 40 deg
  in front of Jupiter
  Step 1 for 4 s
    show Galilean orbit
    around Jupiter by 90 deg
  Step 2 for 3 s
    zoom to Europa by 3
End observer

Start output video
  set file to "jupiter.mp4"
  set resolution to 1920x1080
End output
```

## 13. Constraints
These rules complete the grammar.

+ **C1.** A version line names a version the implementation supports, or the implementation stops with an error.
+ **C2.** The `End` line of a block may be left out only when the block has no statements. It names the same block type as its `Start` line.
+ **C3.** A script has at most one `space` block and at most one `observer` block.
+ **C4.** In an observer block, settings written before the first `Step` line come before the first position or action.
+ **C5.** A reference ends before the first connective of its statement (`to`, `of`, `around`, `in`, `on`, `at`, `by`, `for`, `such`, `and`, `or`), so `move Io in path_4` moves `Io` along `path_4`.
+ **C6.** Each name is declared or defined once in a script. A name may not be a keyword or a reserved constant.
+ **C7.** Every reference names exactly one object, set or system (section 2.3).
+ **C8.** A space has at most one of `static` and `dynamic`. A process is written only in a `dynamic` space.
+ **C9.** Step numbers, when given, increase.
+ **C10.** A quantity has a unit that fits its use: a distance for a position, an angle for `around … by`, a duration for `for` and for `duration`. A property takes the units the implementation lists for it.
+ **C11.** A date is a real calendar date and time.
+ **C12.** A function does not call itself, directly or through other functions.

## 14. Implementations
+ **Full implementation.** A full implementation of Astra 1.1 accepts every script that follows this specification and makes the products it describes.
+ **Partial implementation.** An implementation may support part of the language, for example only the observer actions, or only image output. It says which statements, settings and products it supports, and it reports a statement it does not support as an error, with the line, rather than ignoring it.
+ **Interactive implementations.** An implementation may run statements one at a time as a person types them, such as observer actions typed into a terminal. It reads each line as if it were inside the block whose statements it accepts.
+ **Extensions.** An implementation may add statements, settings, products, constants and host-language functions. It lists them as extensions of its own, and an extension may not change the meaning of a statement of this specification.
+ **Errors.** An implementation reports every error with its line number and stops before it makes a product from a script with errors.

## 15. Versioning
+ This is version 1.1. Each version is recorded in [ChangeLog.md](ChangeLog.md) and tagged in this repository (`v1.1`).
+ A later 1.x version may add statements, settings, products and constants. It does not remove a 1.x statement or change its meaning, so a script valid in 1.1 means the same in every later 1.x version.
+ A change that removes a statement or changes its meaning needs version 2.0.
