![Plugin Configuration](img/img_bike_share_trigger.png)

### Station Out of Service
If enabled and configured, the <kbd>Station Out of Service</kbd> trigger will fire when a particular sharing station
has been taken down. The trigger fires when the station's `is_renting` state is `False` (the station is not
currently renting bikes).

To configure a trigger, select the station you want to monitor from the **Station** dropdown in the trigger's
configuration dialog.
