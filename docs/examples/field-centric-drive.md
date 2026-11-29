# Field-centric Drive

With the driving loop from [Mecanum Drive](mecanum-drive.md#driver-control),
the sticks are relative to the robot. Pushing the left stick forward drives
the way the robot faces. Once the robot has turned around, forward on the
stick drives it toward the driver, and the driver has to think from the
robot's point of view.

In a [field-centric drive](https://www.studica.com/blog/field-centric-drive-ftc/),
the sticks are relative to the field instead. Pushing the left stick forward
always drives the robot away from the driver, and pushing it right always
drives it to the driver's right, whichever way the robot faces. The right
stick does not turn the robot anymore. It points in the direction the robot
should face, and the robot turns until it faces that way.

![Two top views of the field, with a gamepad below each, its left stick highlighted and pushed forward. In both, the robot faces up and to the left. On the left, robot-centric, it moves the way it faces, up and to the left. On the right, field-centric, it moves straight away from the driver, not toward its own front.](field-centric-drive.svg#only-light)
![Two top views of the field, with a gamepad below each, its left stick highlighted and pushed forward. In both, the robot faces up and to the left. On the left, robot-centric, it moves the way it faces, up and to the left. On the right, field-centric, it moves straight away from the driver, not toward its own front.](field-centric-drive-dark.svg#only-dark)

This example uses `mecanum-drive` from [Mecanum Drive](mecanum-drive.md) and
the heading from a [Pinpoint](../robot/pinpoint.md), set up as in
[Location Tracking](location-tracking.md) and
[Pinpoint Calibration](pinpoint-calibration.md).

## From the field to the robot

The Pinpoint gives the heading, how far the robot has turned to the left since
`pinpoint/init` (see [pose](../robot/pinpoint.md#pose)). Start with the robot
right in front of the driver, facing away, so that the rear of the robot is
closest to the driver. Then a heading of 0 means "away from the driver".

To drive in a direction on the field, turn that direction by the heading the
other way, so it is seen from the robot:

```clojure
(defn field-to-robot
  "Turns a forward and right move on the field into one seen from the robot."
  [forward right heading]
  (let [cos-h (Math/cos heading)
        sin-h (Math/sin heading)]
    [(- (* forward cos-h) (* right sin-h))
     (+ (* right cos-h) (* forward sin-h))]))
```

While the heading is 0, nothing changes. After a quarter turn to the left, the
robot faces the driver's left, so a move away from the driver is a move to the
robot's right:

```clojure
user=> (field-to-robot 1 0 0)
[1.0 0.0]
user=> (field-to-robot 1 0 (/ Math/PI 2))
[6.123233995736766E-17 1.0]
```

The first number is the robot's forward, and the second its strafe to the
right, the two values `mecanum-drive` needs. The tiny first number is 0, apart
from rounding.

## Facing a direction

The right stick gives a direction, for example right for "face the driver's
right". `Math/atan2` turns the stick into a heading in radians, measured the
same way as the Pinpoint. A heading of 0 is away from the driver, and a
positive one is to the left.

![Two top views of the field, with a gamepad below each, its right stick highlighted and pushed up and to the right. On the left, the robot faces the driver's left and makes a long turn to the right, about 135°, until it faces up and to the right. On the right, the robot faces the driver's right and makes a short turn to the left, about 45°, to face the same way.](field-centric-turn.svg#only-light)
![Two top views of the field, with a gamepad below each, its right stick highlighted and pushed up and to the right. On the left, the robot faces the driver's left and makes a long turn to the right, about 135°, until it faces up and to the right. On the right, the robot faces the driver's right and makes a short turn to the left, about 45°, to face the same way.](field-centric-turn-dark.svg#only-dark)

The same stick gives the same heading. Only the turn is different.

To turn toward that heading, take the difference to the heading now and turn
harder the bigger it is:

```clojure
(defn turn-toward
  "The rotate power that turns the robot from heading to target."
  [target heading]
  (let [error (- target heading)
        error (Math/atan2 (Math/sin error) (Math/cos error))] ; the short way round
    (max -1 (min 1 (* -2 error)))))
```

The difference is wrapped to between -π and π, so that the robot turns the
short way. From 170° to -170°, it turns 20° to the left, not 340° to the right.
A positive rotate turns right, which lowers the heading, so the power has the
opposite sign of the difference. The factor 2 decides how hard it turns. With
it, half a radian (about 30°) off is already full power. Lower it if the robot swings
past the heading, and raise it if it stops short.

```clojure
user=> (turn-toward 0 0.25)
0.5
user=> (turn-toward (/ Math/PI 2) 0)
-1.0
```

A stick that is let go reads 0 and 0, which has no direction. `turn-to-stick`
then gives no rotate at all, so the robot keeps its heading. Otherwise, it
turns the stick into a heading with `Math/atan2` and turns toward it:

```clojure
(defn turn-to-stick
  "The rotate power that turns the robot the way the right stick points."
  [aim-x aim-y heading]
  (if (= 0 aim-x aim-y)                                ; stick let go
    0
    (turn-toward (Math/atan2 (- aim-x) aim-y) heading)))
```

## Driver control

Now put it all together. Pressing both bumpers together tells the robot that
it is in front of the driver, facing away. Two buttons at once are hard to
press by accident. The loop then remembers the Pinpoint's heading at that moment as `zero`, and
measures the heading from there:

```clojure
(defonce speed (atom 0.5))

(defn drive-field-centric []
  (pinpoint/init :4-bar -3 -7 :forward :reverse) ; set up once, robot still
  (loop [zero 0]
    (let [pad              (gamepad 1)
          reset?           (and (:left-bumper pad) (:right-bumper pad))
          raw              (:heading (pinpoint/pose))
          zero             (if reset? raw zero)
          heading          (- raw zero)
          move-x           (:left-stick-x pad)
          move-y           (- (:left-stick-y pad))
          aim-x            (:right-stick-x pad)
          aim-y            (- (:right-stick-y pad))
          [forward strafe] (field-to-robot move-y move-x heading)
          rotate           (turn-to-stick aim-x aim-y heading)]
      (mecanum-drive (* @speed forward)
                     (* @speed strafe)
                     (* @speed rotate))
      (time/sleep 0.02)
      (recur zero))))
```

As in [Location Tracking](location-tracking.md), `pinpoint/init` runs only
once, before the loop, and its arguments describe one particular robot.
Replace it with the `pinpoint/init` that
[Pinpoint Calibration](pinpoint-calibration.md) printed for your robot.

Place the robot in front of you, facing away, then run
`(task/start drive-field-centric)`. Turn it with the right stick, then push the
left stick forward. The robot drives away from you, even when it faces
sideways. As in [Speed Adjustment](speed-adjustment.md), `(reset! speed 1)`
makes it faster.

If the robot drifts the wrong way after a while, or was not facing away at the
start, put it back in front of you, facing away, and press both bumpers.

The bumpers do not call [`pinpoint/reset`](../robot/pinpoint.md#reset). That
calibrates the IMU again, which needs the robot to be still, so it does not
belong in a driving loop. It would also set `x` and `y` back to 0, and they
still tell where the robot is on the field.
