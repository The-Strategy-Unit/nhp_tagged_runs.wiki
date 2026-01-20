This repository, nhp_tagged_runs, contains grabs a snapshot of the ATS table on schedule and presents it in [a deployed interactive lookup table](https://connect.strategyunitwm.nhs.uk/nhp/tagged_runs/) (login required). Note that this:

* is intended primarily as a lookup tool for the Data Science team
* may not reflect the current up-to-the-moment 'truth'
* is not intended for purposes of governance
* does not avoid the need for schemes and model relationship managers to keep their own records

If authorised and logged in, developers can view the ATS lookup table directly through the web interface or Microsoft Azure Storage Explorer. You can also work programmatically with the table via the [Azure Tables client library](https://learn.microsoft.com/en-us/python/api/overview/azure/data-tables-readme?view=azure-python) in Python, or [httr2](https://httr2.r-lib.org/) in R to query the table API (there is no dedicated ATS package for R).

Please ask a member of the Data Science team for the location and name of this table, if you are authorised to access it.