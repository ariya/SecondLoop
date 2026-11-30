# Tank Drive

!!! info

    If your robot has a mecanum drivetrain instead, see
    [Mecanum Drive](mecanum-drive.md).

If your robot has two driving motors and wheels, with a
[tank drivetrain](https://gm0.org/en/latest/docs/common-mechanisms/drivetrains/tank.html),
Tank Drive is one way to drive it around from the gamepad. If driving like a
tank is not for you, see [Arcade Drive](arcade-drive.md) instead.

Each stick drives one side of the robot, just like the two tracks of a tank.
Push both sticks forward to drive forward. To turn, push one stick forward and
pull the other back, so the two sides spin in opposite directions:

![Two top views of a robot with two driving wheels at the rear, with a gamepad below each. On the left, both sticks are pushed forward, both sides drive forward, and the robot drives forward. On the right, the left stick is pushed forward and the right stick is pulled back, the left side drives forward and the right side backward, and the robot turns to the right in place.](tank-drive.svg#only-light)
![Two top views of a robot with two driving wheels at the rear, with a gamepad below each. On the left, both sticks are pushed forward, both sides drive forward, and the robot drives forward. On the right, the left stick is pushed forward and the right stick is pulled back, the left side drives forward and the right side backward, and the robot turns to the right in place.](tank-drive-dark.svg#only-dark)

Assuming the two motors are named `left_drive` and `right_drive`, this loop
gives the left stick to the left motor and the right stick to the right motor:

```clojure
(defn drive-tank []
  (motor/set-direction "left_drive" :reverse)
  (motor/set-zero-power-behavior "left_drive" :brake)
  (motor/set-zero-power-behavior "right_drive" :brake)
  (loop []
    (let [pad (gamepad 1)]
      (motor/set-power "left_drive" (- (:left-stick-y pad)))
      (motor/set-power "right_drive" (- (:right-stick-y pad))))
    (time/sleep 0.02)                          ;; 50 times/sec
    (recur)))
```

The two motors face opposite ways, so one of them is reversed. If the robot
spins in place or drives backward, reverse `right_drive` instead of
`left_drive`. Pushing a stick forward gives a negative value, so the loop
negates it (see [Gamepad](../robot/gamepad.md)). Both motors brake at power 0,
so the robot stops as soon as you let go of the sticks, instead of rolling on
(see [set-zero-power-behavior](../robot/motors.md#set-zero-power-behavior)).

Paste the code into the notebook and run it, then start driving:

```clojure
user=> (drive-tank)
```

That's it, about ten lines of code, and the robot is ready to drive. The loop
keeps going until you press STOP on the Driver Hub.

Next, drive the same robot with one stick to drive and the other to turn, in
[Arcade Drive](arcade-drive.md).
