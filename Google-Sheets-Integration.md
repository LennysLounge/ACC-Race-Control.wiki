## Google sheets integration

The Google Sheets feature is considered the most useful by multiple sim racing communities, in order to use this function you will need to supply your own API Key.
The API Key should remain secret but you can pass them around your team without a problem so this only has to be done once.
To create your own, first follow the steps outlined here to create a Google Cloud Platform project.
https://developers.google.com/workspace/guides/create-project

Once you have done that, you need to follow the next steps:

1. Open your project and navigate to "API's & Services" -> "OAuth consent screen.
2. Select external and click create
3. Add an App name and an email adress and click continue
4. Click Add or remove scopes
5. Add the "See, edit create and delete spreadsheets" scope
6. Save and continue through the rest
7. Navigate to "Credentials"
8. Click on "+Create Credentials" -> "OAuth client ID"
9. Select Application type "Desktop app", give it a nice name and click create
10. Download the credentials file and place it into the "Google Sheets API Key" folder

If you have any trouble with creating the API Key feel free to contact me under schuengel.leonard@gmail.com


### Connecting to a spreadsheet

![config](https://user-images.githubusercontent.com/25527438/116941363-d03df200-ac6f-11eb-9879-7c271a6220bc.PNG)

Before attempting to connect the client click the "Google API" tab and select enable the Spreadsheet API.
Copy the full URL of the spreadsheet which you have created and wish to use, paste into the "Spreadsheet link" text field.
Please see below a template for the stewards spreadsheet, please feel free to use.  
**Steward report template:**  
https://docs.google.com/spreadsheets/d/1AM93wWuMfkqVEmOAcOePI7mKKDs0P9aG2tRGzi_QLEA/edit?usp=sharing  
You can create a copy of the template to your own Google drive.

The tool is designed to target different sheets in the Spreadsheet depending on which session is taking place. During Practice and Qualifying any incidents will be sent to the Practice and Qualifying sheet respectively.
During the Race session the tool will count the number of race sessions, race one will be sent to "Race 1", the second to "Race 2" and the third to "Race 3" and so on. 

If you plan to use your own spreadsheet you are able to modify which cells the tool will write the incidents.
ACC Race Control will firstly look at the "Find empty row" range for an empty row to insert an incident into, it will write the session time into the session column and the involved cars into the column named the same. You can also add the lap count to the car number in brackets. ( 513[13] )

