# Importing from .csv files

BLUF: It's complicated but possible.

If your inventory is already organized into boxes, I recommend that you import items one box at a time and add the box relation to each newly-imported item before you import another box worth of items. It is also a good idea, if starting with a blank database, to start with Warehouses and Staff, then import boxes with Warehouse IDs added in, then import Items and Keywords, then data sets to associate items with boxes and items with keywords. Lastly, you can associate individual items, boxes, or warehouses with inventory activities (ie you took an inventory on *day, month, year*). Note: the developer of the module we're using to accomplish this magic has something to say about [importing date fields](https://github.com/edcrewe/django-csvimport#datetime--data).

If you have boxes that have numeric designations, you can arrange a box list import file in the order that your boxes are numbered (so that box 2 is in the 2nd row, etc). The Boxes table model is set up to auto-number the box_id field, but you can game that by giving it your list in order. Verify whether your chosen database engine's auto-increment fields begin at 0 or 1. If 0, you'll need to put something into that first row to line up the numbers correctly.

_Note: I found that the csvimport module chokes if you try to import a csv file with only one row. _

Export the data with no headers. You'll map those in a minute.

In /admin/, there should be a section marked "CSVIMPORT". Click on "Add" next to "Csv Imports" and you will be shown a form with an attachment button.

1. In the **Model Name** field, enter "inv." followed by the name of the table you're adding to. 
````
inv.Items
````
2. In the **Field List** box, enter column mappings from your csv file. If a column is a foreign key, enter the name of the table and column it relates to, separated by a pipe (|). If you're reading through all of the instructions before following them, it might be helpful to compose your column mapping string in a text editor for later copy/paste before you delete the sheet's column headers.
````
column1=item_name,column2=Staff|staff_id,column3=... 
````
3. Attach your csv file.
4. Click "Save and Continue"
5. If the import was successful, the log entry (near the bottom) will say so. You can exit the form and view your items in the Items list. You can either manually attach them to their proper box, or you can prepare a new csv with box-linking data now that you know the item_id range for your newly-imported items.
6. Each CSVImport Entity is reusable with the same data arrangement, so if you need to repeatedly add new data to the same table, you can reuse the import entity as long as the columns are identical to what you entered in the column mapping field. All you need to do, from the Import entity you've already set up, is click on the "Choose File" button and select a new import file, and click "Save". You can set up a CSV Import entity for each kind of dataset you might be updating and they'll be there later, ready to be used.