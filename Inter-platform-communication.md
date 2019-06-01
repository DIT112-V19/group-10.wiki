### Requirements:
1. (F) Car and the secondary platform should be connected wireless.
2. (NF) The inter-platform connection should work 80% of the time.
3. (Constraint) The secondary platform should run on an android platform.
4. (F) The connection should stay available until it has been turned off.
5. (NF) No more than one user can be connected at the same time.

### Implementation:

The car and the phone is connected via Bluetooth. Before the first usage, the phone should be paired with the car through the phone's own Bluetooth settings.

### User Scenario:

Basic flow:
1. User opens the application.
2. The user clicks on `Turn On` Bluetooth button.
3. The application asks for Bluetooth permission access.
4. The user allows Bluetooth access.
5. The user clicks on `List Paired Devices` button.
6. The application shows a list of paired devices.
7. The user selects the Bluetooth `Car` to connect.
8. When connected, the application displays the `name` and `mac-address` of the `Car`.

Sub-flow:
1. At 2, the user clicks on `Turn On` Bluetooth button only if the device's Bluetooth is not turned on.
2. At 6, the application shows a list of paired devices only if the device has any already paired devices.