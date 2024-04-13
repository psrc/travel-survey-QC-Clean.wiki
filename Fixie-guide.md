## What it is 
Fixie is a pass-through frontend user interface for the purpose of manual travel survey data cleaning. The user guide is located [here](https://psrcwa.sharepoint.com/:w:/r/sites/DataScience/Shared%20Documents/Household%20Survey%20Data%20Cleaning/2021/FixieUI%20guide.docx?d=w0a989867236c4a8bb5387890699ab93b&csf=1&web=1&e=LknWgS) (MS Teams). Fixie pairs a way to view a respondent's travel data in one table, with a form to edit trip details, and buttons that enable trip linking, deletion, inserts, and lookup functions. The MS Access platform has functionality limitations but is closely linked to SQL Server and is efficient for what it does. Fixie's Sockeye connection works best on the cloud, running as a virtual machine.

## Continuity is Golden

With Fixie, it's best not to break anything unnecessarily. Established referencing is a key case in point. Our scripts keep survey data in the `hhts_cleaning.HHSurvey` schema and help maintain established table and field names. If references change, the views, sprocs and Fixie UI internal references must all be changed to match, which can prove difficult (especially the internal referencing). Be very aware of potential changes and work to preserve continuity wherever possible. If it becomes necessary to change references, budget adequate time to work through the repercussions. 

## Prerequisites

After Rulesy.sql is run, review and run the scripts [fixie_views.sql](survey_data_cleaning/fixie_views.sql) and [fixie_sprocs.sql](survey_data_cleaning/fixie_sprocs.sql. These create the objects Fixie will be looking for.

## Setting up a new survey in Fixie

Fixie relies on linked tables and views. Once the scripts have created them, you can right-click on any of these to open the Linked Table Manager. Select all and update (or if necessary, update the connection string).

If an object is missing, is deleted, or cannot be updated via the Linked Table Manager, you'll need to add it: 
`External Data > New Data Source > From database > From SQL Server > Link to the data source by creating a linked table`
You will then need to navigate to the file `hhts_cleaning.dsn`, which can be copied from the prior project directory, e.g. `J:\Projects\Surveys\HHTravel\Survey2023\Cleaning`. The .dsn should not need to change, but can be opened and edited if the database connection parameters change. Once you've opened it, the MS Access interface will show a list of the available database objects. Keep the name of the object as it appears in hhts_cleaning, with the prefix `HHSurvey_`, e.g. `HHSurvey_data2fixie` or `HHSurvey_person_all`.

Currently, the subforms and views that feed them have names of staff that participated in 2019 cleaning. This was done with the best intentions (to help staff connect with the project, and avoid confusion); because changing internal MS Access references is so fraught, we've just maintained the same objects ever since.

Fixie references stored procedures as pass-through queries. To refresh or add one, select `Create > Query Design` from the ribbon; this opens a query interface and also enables the `Query Design` tab on the ribbon. Select `Query Design > Pass-through query`. You can then enter the command, in the format `EXECUTE HHSurvey.some_stored_procedurename optional_parameter`, and save the query. 

## Changing records fed through Fixie views
Once all the proper connections to Fixie are made, they can be left in place when views are updated through MSSQL. The code for staff-named views can be altered in [fixie_views.sql](survey_data_cleaning/fixie_views.sql) and run to specify particular error types or even specific person_ids. (While ideally analysts should be able to select or type a specific `person_id` using the combo box on their named form, this element is notoriously touchy. It's easier to specify person_ids through the underlying view, instead.)
