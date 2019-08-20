# Functions
## createAuditMasterRecord()
* Inputs: (string ) Site name
* Ajax success ‘data’:  array [site, id]
* **Trigger:** on Generate-button click on audit.php page
### Description: 
* Creates a master Id for test session
* Sets global variables ‘selectedSite’ and ‘createdMasterId’
## createSerialListFromDb(): Back-End Function Only
* Inputs: table name string
* Outputs: html code that contains serial number menu list
* **Trigger:** 
* Why is it back end only?
* Why do you “order descending” in query?
* This is for the Forward Check UI display. This allows the latest serial number searched for to display at the top of serial list in the left menu.
* In the case of Reverse Checks the same query is used for its serial list menu, since the list order has no significance in this case.

**Description:** Retrieves all audit review results for the selected site from audit_master table. Displays each review as an html row in the DOM.
## getAssetGrades()
Backend function name: getAssetGradesFromDb()
* Input: serial (string), table (string), master Id (integer)
* Ajax success ‘data’:
* array [data point1, data point2, data point3, data point4,..........data point9]

**Triggers:**
* In UI, Forward Check => Serial Search => Modal Pop-up on ‘Confirm’ button click
* UI left menu serial list, on serial number click
### Description:
* Handles CEP table data retrieval queries for the input serial numbers for both forward and reverse checks.
* Handles if a single record exists in CEP
* Handles if duplicate records exist with identical serial number in CEP
* Handles if no records exist in CEP
* Creates html display of asset associated with input serial number and all of the assets data points to be graded by reviewer
## getAssetGradeData()
Backend function name: getAssetGradeDataFromCep()
* Input: serial (string), master Id (integer), table name (string), alert flag (boolean)
* Ajax success ‘data’:
* Record exists: array [display html, display2 html, table name]
* Duplicate records found: array [display html, “duplicates”, *serial list html, *“record exists”]
* No Records Exist: array [html, “empty”, *”record exists]

**Triggers:**
* In UI, Forward Check => Serial Search => Modal Pop-up on ‘Confirm’ button click
* UI left menu serial list, on serial number click
### Description:
* Handles CEP table data retrieval queries for the input serial numbers for both forward and reverse checks.
* Handles if a single record exists in CEP
* Handles if duplicate records exist with identical serial number in CEP
* Handles if no records exist in CEP
* Creates html display of asset associated with input serial number and all of the assets data points to be graded by reviewer

## getSiteResults()
Backend function name: getSiteResultsFromDb()
* Inputs: Site name (string)
* Outputs: html code
* **Trigger:** when a site is selected from drop down box on UI in initial audit page view
* **Description:** Retrieves all audit review results for the selected site from audit_master table. Displays each review as an html row in the DOM.
## getForwardCheckSystemsTotal()
* Inputs: Site name (string), master ID (integer)
* The site name is needed because the ‘total check count’ is computed from the total number of systems for the site in CEP.
* Ajax success ‘data’:
* array [forward_asset_total,forward_assets_checked, serialList html]
* Index 2 value ‘serialList html’ only added to array if count total already exists
* array [total]
* If a new total count is created, only the total count will be in array
* **Trigger:** on Forward Check top-menu button-click (details.php page)
### Description:
* Creates count total in DB of Forward Check assets that need to be checked
* Retrieves from DB the count total and count of assets checked for display
* Outputs a serial list menu of serial numbers previously searched
## incrementAssetCheckedTotalAndFoundStatus()

Backend function name: getSiteResultsFromDb()
* Inputs: grade (string), table (string)

Ajax success ‘data’:
* array [serial List html, forward_assets_checked, ‘complete’]
* array [serial List html, forward_assets_checked]
* **Trigger:** when a site is selected from drop down box on UI in initial audit page view
### Description:
* Increments the assets checked count during the Forward-check. This is done each time a serial number is searched for. Updates the forward_assets_checked column in the audit_forward table.
* Updates the “System Found in CEP” Yes/No value.
## isForwardAndReverseCheckComplete()
* Inputs: master ID (integer)
* Ajax success ‘data’:  boolean

**Trigger:**
* on document load
* After all asset checks are complete for either Forward or Reverse checks
### Description: 
* Checks DB if all forward and reverse checks are complete
* If all checks are complete it makes the ‘Submit Final Results’ button accessible
## updateAssetValue()
* Backend function name: updateAssetValueInDb()
* Input: table (string), column (string), grade (string), master Id (integer), serial (string)
* Ajax success ‘data’:  this is an update query, so just a return statement from the update

**Description: **Updates the database record values for whatever record is associated with the provided serial number and table input arguments
### submitAsset()

Backend function name: submitAssetToDb()
* Input: serial (string), master Id (integer), table (string)
* Ajax success ‘data’:  
* For a reverse check, along with the update statement, html is returned that includes the newly created score. Please see description for details.
* For a forward check, this is an update query, so just a return statement from the update
### Description: 
* Calculates the score from the current asset submission and then updates the asset’s score in either the forward or reverse check table associated with the provided serial.
* In the case of a reverse check, after the update query, a second query is made that retrieves the score of the asset, just submitted. Html is returned to the frontend that includes this score.

### toggleContainers()
* Input: element ID (string)
* Onput: None
* **Trigger:** When Forward or Reverse Check top menu buttons are clicked.
### Description:
* Hides and shows (toggles) appropriate div containers in UI associated with clicked Check
* Creates left menu of serial numbers associated with selected check
