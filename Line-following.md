### Requirements:
1. (F) Car should be able to follow the line until the line ends
2. (F) Car should turn if there is a turn in the line 
3. (F) Car should be able to avoid an obstacle and return to the line

### Implementation:
The car follows the line when the mode is chosen as long as the line does not bend sharply or does not end.

### User Scenarios:
Basic flow:
1. User opens the application.
2. The application asks for Bluetooth permission.
3. The user allows Bluetooth access.
4. The user connects to the car.
5. The application takes the user to the main page.
6. The user selects `Autonomous Mode`.
7. The application takes the user to `Autonomous Mode` page.
8. The user clicks on the `Line Following` button.
9. The application sends a command to the car via Bluetooth.