# Position for Wendoo

<img src="icons/position.svg" alt="An arrow from a point, going up and to the right" width="120">

A shared way for [Wendoo](https://github.com/wendoo-lang/wendoo-lang) libraries
to describe a position, such as how far a joystick is pushed and in which
direction.

A position has two numbers, each from -100 to 100:

| | | |
| --- | --- | --- |
| <img src="icons/x.svg" alt="" width="40"> | **x** | Left (-100) to right (100) |
| <img src="icons/y.svg" alt="" width="40"> | **y** | Down (-100) to up (100) |

The center is 0 for both.

## Do I need it?

Probably not on its own. A library that uses positions adds this one to your
project automatically.

Because those libraries share the same kind of position, they work together. For
example:

- **[Yahboom Gamepad](https://github.com/wendoo-lang/lib-yahboom-gamepad)**
  reads its thumb stick as a position, and can send it over radio.
- **[Cutebot](https://github.com/wendoo-lang/lib-elecfreaks-cutebot)** uses a
  position to control the robot's speed and steering.

Together, they make a remote-controlled robot with a single rule on the robot:

```
WHEN [receive stick position]   DO [cutebot drive]
```

## Use it in your own tiles

If you write Wendoo tiles in TypeScript, use `Position` for anything with two
axes. Your tile then works with every other tile that uses positions.

In the [Wendoo micro:bit app](https://microbit.playwendoo.com), open
**Libraries** and paste this page's GitHub URL to add the library to your
project. This tile lights the LED that matches a position:

```ts
import { Position } from "@lib/wendoo-lang/lib-codal-position";
import { Actuator, type Context, param } from "wendoo";

export default Actuator({
  name: "show position",
  args: [param("position", { type: Position, anonymous: true })],
  onExecute(ctx: Context, args: { position: Position | undefined }): void {
    const position = args.position;
    if (!position) return;
    const column = Math.round((position.x + 100) / 50);
    const row = Math.round((100 - position.y) / 50);
    ctx.microbit.display.clear();
    ctx.microbit.display.setPixelValue(column, row, 255);
  },
});
```

With the gamepad library, `[show position] [stick]` makes the LED follow the
thumb stick.

To send a position between micro:bits, use `encodePosition` to turn it into
a buffer and `decodePosition` to read it back.
