### External MG4 Dashcam Trigger

`MG4 Dashcam Trigger` is a small companion launcher app for the [MG4-360-Camera-App](https://github.com/jamakr4/MG4-Dashcam-Trigger). Its only purpose is to trigger a dashcam event save without opening the full camera interface first. This makes it useful for sidebar launchers such as SmartEdge, where a single tap can immediately mark and save the current dashcam event. 

- The `MG4-360-Camera-App` includes an exported broadcast receiver for external dashcam event triggers.
- This receiver listens for the action `com.drivehub.kamera.action.TRIGGER_DASHCAM_EVENT`.
- It allows companion apps such as `MG4 Dashcam Trigger` to request an event save without opening the full camera UI.
- When the broadcast is received, the app checks whether dashcam recording is enabled.
- It also checks whether the internal `RecordingService` is currently running.
- If both conditions are met, the app triggers the same internal event-save flow used by the manual event button inside the app.
- If dashcam recording is disabled or the recording service is not active, the external trigger is ignored.
- A short confirmation or status indication is then handled by the `MG4-360-Camera-App`, not by the trigger app itself.