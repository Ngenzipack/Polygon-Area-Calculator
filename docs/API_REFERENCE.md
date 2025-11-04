# Shape Calculator API Reference

This document describes the public APIs exposed by the `shape_calculator` module. It covers all available classes, methods, and behaviors, alongside usage notes and runnable examples.

## Quick Start

```python
from shape_calculator import Rectangle, Square

rect = Rectangle(width=10, height=5)
print(rect.get_area())          # 50
print(rect.get_perimeter())     # 30

sq = Square(side=4)
print(sq.get_diagonal())        # 5.656854249492381
```

## Module: `shape_calculator`

### Class: `Rectangle`

Represents an axis-aligned rectangle described by a width and a height. Width and height can be any numeric type that supports multiplication and division.

- **Constructor**: `Rectangle(width, height)`
  - `width` *(number)* – Initial horizontal length.
  - `height` *(number)* – Initial vertical length.

#### Mutators

- `set_width(width)`
  - Updates the rectangle's width.
  - Returns `None`.
  - Does not validate type or value; callers must provide sensible numeric input.

- `set_height(height)`
  - Updates the rectangle's height.
  - Returns `None`.
  - Does not validate type or value.

#### Measurements

- `get_area()` → `number`
  - Computes `width * height`.

- `get_perimeter()` → `number`
  - Computes `2 * width + 2 * height`.

- `get_diagonal()` → `float`
  - Uses the Pythagorean theorem `sqrt(width ** 2 + height ** 2)`.

#### Visualization

- `get_picture()` → `str`
  - Returns an ASCII art representation composed of `*` characters.
  - The output has `height` lines; each line contains `width` asterisks followed by a newline.
  - If either dimension exceeds `50`, the method returns the literal string `"Too big for picture."` instead of a drawing.

#### Packing and Comparison

- `get_amount_inside(shape)` → `int`
  - Accepts another `Rectangle` (including `Square`) instance.
  - Returns an integer approximation of how many times `shape` fits entirely inside the receiver without rotation.
  - The calculation blends multiple integer-division heuristics depending on the relative dimensions. When the inner shape does not fit, the result can be `0` or even negative.
  - Passing objects that are not instances of `Rectangle` returns `None`.

#### Representation

- `__str__()` → `str`
  - Returns a stable string in the form `"Rectangle(width=<width>, height=<height>)"`.

#### Example

```python
from shape_calculator import Rectangle

canvas = Rectangle(7, 3)
canvas.set_width(10)
print(canvas.get_area())        # 30
print(canvas.get_picture())

# Output:
# **********
# **********
# **********
```

### Class: `Square`

Specialization of `Rectangle` where all edges have identical length. Inherits every measurement and visualization method from `Rectangle`.

- **Constructor**: `Square(side)`
  - `side` *(number)* – Initial edge length. Stored in `width`, `height`, and `side` attributes.

#### Mutators

- `set_side(side)`
  - Updates all three fields (`side`, `width`, `height`) to the new value.
  - Returns `None`.

- `set_width(width)`
  - Overrides the rectangle implementation and updates only the `side` attribute.
  - Does **not** change the inherited `width` and `height` values, so measurements such as `get_area()` remain tied to their previous state until `set_side()` is called.
  - Returns `None`.

- `set_height(height)`
  - Overrides the rectangle implementation and updates only the `side` attribute.
  - Does **not** change the inherited `width` and `height` values; call `set_side()` afterward to synchronize all dimensions.
  - Returns `None`.

All measurement methods (`get_area`, `get_perimeter`, `get_diagonal`, `get_picture`, `get_amount_inside`) are inherited from `Rectangle` and operate on the synchronized dimensions.

#### Representation

- `__str__()` → `str`
  - Returns `"Square(side=<side>)"`.

#### Example

```python
from shape_calculator import Square

tile = Square(5)
print(tile.get_area())          # 25
print(tile.get_diagonal())      # 7.0710678118654755

tile.set_side(3)
print(tile)                     # Square(side=3)
print(tile.get_amount_inside(Square(1)))  # 6
```

## Usage Patterns

- Use rectangles when width and height differ; use squares for equal sides and for convenience setters.
- Prefer `Square.set_side` to synchronize all dimensions after any change.
- Call `get_picture()` only for moderately sized shapes (≤ 50 units per dimension) to avoid fallback messages.
- Validate the output of `get_amount_inside()` in downstream code if negative counts are unexpected.

## Testing and Examples

The repository includes `main.py` and `test_module.py`:

- Run `python main.py` to execute demonstration code followed by the unit test suite.
- Review `test_module.py` for further examples on expected behaviors and edge cases (such as large-picture handling and packing counts).

