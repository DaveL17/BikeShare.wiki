You can invoke plugin actions through Python code using 
the steps outlined below. Each action may be different 
in the way the method is used, so it's best to follow 
the steps for that particular action.

The bundle identifier for the Matplotlib plugin is:
`com.fogbert.indigoplugin.bikeShare`

---

### Refresh Bike Data
  You can invoke the Indigo Action item <kbd>Refresh Bike Data</kbd>
  through a simple Python script:

```python
plugin=indigo.server.getPlugin("com.fogbert.indigoplugin.bikeShare")
plugin.executeAction("refresh_bike_data")
```

  <kbd>refresh_bike_data</kbd> (Required)

  If successful, the plugin will write an informational message to 
  the log (you must have debugging set to informational messages
  for the message to appear in the Indigo Events log.) 