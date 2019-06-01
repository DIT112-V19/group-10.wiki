### Requirements:
1. (F) User should be able to set a new direction of the car
2. (F) Car should follow the command from the user
3. (F) Car should steer on its own in autonomous driving
4. (NF) User should find steering easy

### Implementation:
The user can steer in manual mode with four buttons: forward, back, left and right. The car follows the command in a few seconds.
The car changes its direction on its own accord, whenever it faces an obstacle.

### User Scenario:

Basic flow:
1. User opens the application.
2. The application asks for Bluetooth permission.
3. The user allows Bluetooth access.
4. The user connects to the car.
5. The application takes the user to the main page.
6. The user selects `Manual Mode`.
7. The application takes the user to `Manual Mode` page.
8. The user can click `forward`, `left`, `right` or `back` button to steer the car.