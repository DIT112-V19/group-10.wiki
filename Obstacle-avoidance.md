### Requirements:
1. (F) Car should be able to detect obstacles in front.
2. (F) Car should avoid obstacles in front.
3. (NF) Car should detect obstacles as early as possible.

### Implementation:
The car is able to detect obstacles in front using an `Infrared Sensor`. The car changes its direction on its own accord, whenever it faces an obstacle.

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