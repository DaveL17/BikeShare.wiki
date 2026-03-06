![Plugin Configuration](img/img_bike_share_config.png)

The Plugin Configuration dialog is accessed from the Indigo Plugins menu. The following settings are available:

### Language
  The GBFS standard allows for sharing services to provide their data in multiple languages. The plugin supports this 
  feature. 
  
> [!NOTE]
> Please note that the plugin merely presents the data as delivered by the API and does not provide any language 
> translation services on its own. It is up to the sharing service to provide multilingual data.

### System
  The BikeShare plugin supports a select group of bike sharing services that provide data in a particular format. The 
  dropdown menu provides all known sharing services that are compatible with the plugin. This can include bicycles, 
  scooters and other sharing services.

### Download Interval
  Use this control to set the frequency with which the plugin will reach out to the selected bike sharing service to 
  download new information. 

### Display State
  Use this control to select what is shown for each BikeShare device in the main Indigo device list.

  - **Bikes Available** — shows only the number of available bikes (e.g., `3`)
  - **Bikes Available/Docks Available** — shows bikes and docks together (e.g., `3/10`)

### Business Hours
  The plugin configuration allows the user to set standard hours of operation. By setting the hours, data will only be 
  downloaded within the window specified. To have the plugin download data continuously throughout the day, set the 
  hours to 00:00 and 24:00. If some other setting is used, for example, 06:00 and 19:00, the plugin will only download 
  data between 6:00 AM and 7:00 PM local time.

### Debug Level  
  Use this control to set the level of information that will be printed to the Indigo log. 
