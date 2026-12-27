# Math and Geometry

## Patterns

### Matrix transformations

- Rotate 90 degrees clockwise: transpose, then reverse each row.
- Set rows/columns: scan twice or use first row/column markers.
- Spiral: maintain `top`, `bottom`, `left`, `right` boundaries.

### Number patterns

- Plus one: reverse scan and carry.
- Happy number: detect a repeated sum in Floyd or a set.
- Fast power: exponentiation by squaring.

### Hash formula

Use the formula that directly compares values:

- Rotate image uses reversed coordinates.
- Matrix zero uses row/column state.
- Power uses `base * base`, exponent halves.

## Critical points

- Reverse first for clockwise rotation.
- Use modulo or overflow-safe operations.
- For Happy Number, once a cycle appears, the answer repeats.
- In spiral matrices, check boundaries after every direction change.
- Fast exponent handles negative exponent separately.
