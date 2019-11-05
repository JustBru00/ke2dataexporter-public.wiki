### KE2DataExporter Command Line Usage
This feature requires KE2DataExporter version 1.2 or higher.    

Command Line Arguments:      
`--noGui()` - Disables the GUI of KE2DataExporter.

`--exportFrom(IpFormulaHere)` - Sets the export ip formula. If the GUI is not disabled then it will fill in the "IP Formula" box in the GUI.     

`--exportTo(FolderLocationHere)` - Sets the export folder location. The following variables are permitted: `%USERPROFILE%`, `%REALDATE%`, `%MONTH%`, `%DAYOFMONTH%`, `%YEAR%`. If the GUI is not disabled then it will fill in the "Export To" box in the GUI.      

`--exportedFileNameFormat(ExportedFileNameFormat)` - Sets the file name format for the exported excel files. The program will add .xlsx to the end of the provided format. The following variables are permitted: `%REALDATE%`, `%MONTH%`, `%DAYOFMONTH%`, `%YEAR%`, `%KE2LOCATION%`, `%KE2IP%`. The default format is `%KE2LOCATION%_%REALDATE%`.

`--downloadAll()` - If the GUI is disabled this argument will download all data to the exported files. This is equivilent of pressing the "All Data" button in the GUI. This argument will only work if GUI is disabled by `--noGui()`.

`--debug()` - Enables debug messages.
### Example Usage
`java -jar "KE2DataExporter.v1.2.1.jar" --exportFrom(10.0.0.100:X 2000 2010) --noGui() --exportTo(%USERPROFILE%\Downloads)`
