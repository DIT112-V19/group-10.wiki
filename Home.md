## Welcome to the group-10 wiki!

Here you can find the feature specifications and requirements for Milestones.
`F` denotes `Functional Requirements`, `NF` denotes `Non-functional Requirements`. `Constraints` are also labeled.

### System Features

#### Manual Driving
Our car can communicate with an Android app. It sends data to the app. The app can be used to drive the car manually. This part includes the following options:

1. Pressing the `forward` button causes the car to go forward.
2. Pressing the `back` button causes the car to go backward.
3. The `right` and `left` buttons have a 'press and hold' design so that when the button keeps their finger on the button the car keeps turning (`right` or `left` respectively) and when they take their finger off, the car goes `forward` or `backward` depending on which direction the car was previously traveling in.
4. Pressing the `stop` button causes the car to stop.

#### Autonomous driving
There is also an `autonomous` driving mode that includes four different options as described below.

1. `Autonomous drive` option enables the car to drive forward and avoid obstacles in its course. In the current implementation, if the car detects an object in front of it, it turns `left` to avoid it. 
2. `Line following` option makes the car follow a line that is drawn on the ground. The contrast is important between the background and the line.
3. `Triangle` mode prompts the car to drive in a way that looks like the car is following an imaginary triangle on the ground.
4. `Stop` button enables the user to `stop` the car before completing `Autonomous drive` and `Line following` options above.

