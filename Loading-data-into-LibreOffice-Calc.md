Open the Medic Log data file you received as an attachment, in LibreOffice Calc.

You will see its Text Importer. 

Accept the default options - i.e. click OK

You should have a warning saying that this document is open in read-only mod. Click "Edit Document"

Right Click Column A - which is the Medic Log record format column, and should only contain '1' and select 'Delete Columns'

Right click the new Column A - Date and Time, to select the whole column and select 'Insert Columns Right'

The data in Column A should still be selected. Click the Menu item 'Data/Text to Columns', and click OK - should leave dates in A and times in B.

Use Shift and click to select all from A1 to G(whatever the bottom number is) to select all the data except the comments in H

Use 'Sheet/Insert Sheet...' to create a new sheet after the one with the data

On the new sheet use Inert/Chart to insert a chart
1. Chart Type should be Line/Points and Lines
2. The Data Range should be '$mediclog.$A$1:$G$  (whatever the bottom row is)' - Deselect 'First Row as Label' and 'First column as label'
3. Remove A and B from the Data Series, and label the others systolic, diastolic, heartrate, temperature and weight


Save as an ODS Spreadsheet
