## Running Rulesy

### Considerations:
Before running Rulesy on new survey, you'll need to determine any changes to fieldnames (variables) and either revert these or edit the code accordingly. Hopefully, careful review of proposed variables during the survey instrument finalization phase should help minimize unnecessary fieldname changes, but it's smart to conduct a second review after receipt of the data and make adjustments to both the data import scripts and to Rulesy where appropriate.

In addition, certain code values will also need to be verified, as spelled out in comments in Rulesy.sql itself. While Rulesy does not rely on all values in all fields, it's helpful to have a thorough understanding of changes since the last survey. In some cases, new fields or different response options might suggest additional cleaning criteria or adjustments to existing steps.

### Code structure:
[Rulesy.sql](https://github.com/psrc/travel-survey-QC-Clean/blob/main/survey_data_cleaning/Rulesy.sql) is best run from a SQL client (e.g. Azure Data Studio). The code is broken into separate stored procedures, which must be run in the specified sequence. In a few noted cases, these procedures are also triggered from the Fixie UI, so be mindful of that if considering making any changes. Each stored procedure already exists within the hhts_cleaning.HHSurvey database schema; its creation code is also checked into this repo (all files prefixed `rulesy_`). If you alter any stored procedure creation code, you'll need to run that script in order to update the database version. The procedures can be executed directly from Rulesy.sql. For troubleshooting purposes, it may be wise to execute them one at a time rather than running the entire script all at once.

 
