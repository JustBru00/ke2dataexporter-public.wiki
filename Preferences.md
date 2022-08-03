KE2DataExporter versions 1.3 or greater include the preferences feature.     
The preferences can be saved or loaded with the dedicated buttons near the top of the program window.     

This feature allows easy recall of all text boxes which are included in the program window.     
The preferences are stored in a dedicated file located at /KE2DataExporter/preferences.yml.    

Below is an example of the preferences.yml file:      
```Yaml
textboxes:
  ip_formula: 10.0.0.100:2015 10.0.0.100:2007 10.0.0.100:2009
  export_location: '%USERPROFILE%\Downloads'
  high_low_average_room_names: Blast Freezer, Freezer, Dock
options:
  menu:
    edit:
      exclude_defrost_temperatures_from_high_low_and_average_report: true
```