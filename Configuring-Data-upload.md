# Usage: Uploading data to Google Sheets

**DISCLAIMER: The usage of a Google Spreadsheet is based on the proof-of-concept nature of this application. There are better more efficient methodologies to push data to a backend, and to store it**

The app allows to upload metric data (automatically only when there is a wifi connection activated) to a Google Spreadsheet backend. From there it can be exported/parsed/edited as desired.

## Steps to enable data uploading 

### Set up the Google Spreadsheet

1. Open a copy of this [Google Spreadsheet template](https://docs.google.com/spreadsheets/d/1NEwB7BU7DVti3vUMnsFyHS9EJwZSEHi8zx6UbDh4BFQ/edit?usp=sharing) on your Google Drive.
2. From the URL, identify the Spreadsheet ID [more info](https://developers.google.com/apps-script/reference/spreadsheet/spreadsheet-app#openbyidid)
   For example, the URL for the Template sheet is *1NEwB7BU7DVti3vUMnsFyHS9EJwZSEHi8zx6UbDh4BFQ*.
3. Now we need to edit the script to provide this ID:  In the Google Spreadsheet, go to Tools->Script Editor
4. In the script editor, replace in line 24, the ID with the spreadsheet id.
5. The API has to be published: click on "Publish" -> Deploy as Web App
6. Select Project Version = "New", select Execute the app as = "Me"
7. Select Who has access = "Anyone, Even anonymous"
8. Click OK, take note of the "Current Web App URL"
9. Paste the URL in a browser, check the following result (means API succesfully published):
`{\"result\": \"Uploaded OK\"}`

### Set up Mobile App
1. Open the mobile app
2. Go to Configuration
3. Paste the URL in step 8 above into the *Google Web App URL for log uploading*

If a URL is not provided in the specific field in the mobile app, the app will not store locally the data, only display it.

Once a value is provided, the app will store the data locally, and will attempt to upload whenever a new wifi connection is enabled.
