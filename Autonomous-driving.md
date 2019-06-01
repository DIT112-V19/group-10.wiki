### Requirements:
1. (F) Car should be able to detect an object in its trajectory.
2. (F) Car should be able to stop in its own initiative.
3. (F) Car should be able to turn in its own initiative.
4. (F) Car should be able to avoid an obstacle and continue driving

### Implementation:
The user can choose the autonomous mode from the app that prompts the car to move forward on its own accord until it faces an obstacle. If there is an obstacle, it turns left and continues to go forwards until the next obstacle.

### User Scenarios
Basic flow:
1. User opens the application.
2. The application asks for Bluetooth permission.
3. The user allows Bluetooth access.
4. The user connects to the car.
5. The application takes the user to the main page.
6. The user selects `Autonomous Mode`.
7. The application takes the user to `Autonomous Mode` page.
8. The user clicks on the `Autonomous` button.
9. The application sends a command to the car via Bluetooth.