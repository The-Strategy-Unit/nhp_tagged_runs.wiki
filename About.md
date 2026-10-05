> [!NOTE]
> Contact the Data Science team members named in the CODEOWNERS file for further information or questions.

# Purpose

Some of our New Hospital Programme (NHP) products use parameters and results from specific model scenarios.
In particular, the [output reports repository](https://github.com/The-Strategy-Unit/nhp_output_reports), but also in tools like the [Compare NHP Activity Mitigation Predictions](https://github.com/The-Strategy-Unit/nhp_mitigator_comparisons_app) app.
We label these special scenarios with a 'run stage' tag to flag them for use.

This wiki contains information about these tags and how to perform the tagging process.

# Information we record

For nominated scenarios we record:

1. A run-stage tag.
2. A set of desired site codes, split by activity type (inpatients, outpatients and A&E).

See below sections for information about these.

## 1. Run-stage

Run-stage labels ('tags') are strings in the form 'final_report_ndg2', 'validation_report_ndg2', etc.

Typically the string contains information like the type of report (e.g. 'final', 'validation') and non-demographic growth (NDG) variant used in that scenario (e.g. 'ndg2' or 'ndg3').
They are usually lowercase and use underscores instead of spaces.

> [!NOTE]
> More tags may be added or retired in future and this wiki may not reflect the current state.
> See [the interactive tagged-runs table](https://connect.strategyunitwm.nhs.uk/nhp/tagged_runs/) (requires permissions) for the existing labels.

The main tags in use are:

* final_report_ndg2 (primary scenario for outputs reports)
* final_report_ndg3 (secondary 'comparison' scenario for outputs reports)
* validation_report_ndg2 (primary scenario for validation reports)
* validation_report_ndg3 (secondary 'comparison' scenario for validation reports)

'Retired' main tags are:

* final_report_ndg1 (original 'comparison' scenario for outputs reports, superseded by the NDG3 variant)

> [!WARNING]
> The main tags above are integral to reporting process and **should not** be amended unless directed by a scheme via a model relationship manager (MRM), or if a mistake has been made.

Optional tags include:

* initial_ndg* (schemes' first-recognised runs)
* intermediate_ndg* (scenarios tagged as a 'savepoint' for reference, but not used in reporting)

Every scheme should eventually have scenarios labelled with the main tags (or retired tags).
Optional tags should be considered ephemeral and are mainly used for ad hoc work.

## 2. Sites

For each scenario with a run-stage tag, we must also record information about the sites of interest (hospitals, etc) for that given scenario.

This is because NHP schemes can choose to filter the results in their output reports on the basis of activity type (i.e. A&E, inpatients and outpatients).
Each NHP scheme is represented by [an ODS code](https://www.odsdatasearchandexport.nhs.uk/), but the the scheme may not want to include all activity across every site in that given trust.

These should be provided as a list of site codes (e.g. XYZ01, XYZ02), otherwise it should be confirmed if the scheme wants no filtering (i.e. keep results for all sites).

>[!NOTE]
>It isn't possible to filter A&E results by site if the scenario was run on a [model version prior to v1.1](https://connect.strategyunitwm.nhs.uk/nhp/project_information/project_plan_and_summary/model_updates.html#site-level-information-now-available-for-ae).

# Storage

## Location

Currently, we store a lookup table of all scenarios in [Azure Table Storage](https://learn.microsoft.com/en-us/azure/storage/tables/table-storage-overview) (ATS).
There's one row ('entity' in ATS parlance) per tagged scenario.
Columns ('properties') contain some useful metadata, like scenario name, create-datetime and the path to where the results blobs can be downloaded from.
Of course, it also has the run-stage and site information for any tagged runs, as noted above.

Originally, we tagged scenario results files directly in the Azure blob container.
This was not optimal, given the chance for error and the need to tag multiple files, given we have older-style zipped results files _and_ newer-style results directories.
An ATS table lets us handle tagging in one location only.

> [!NOTE]
> At time of writing, the ATS table is the canonical source for tags. Active and new products should consult the table. 
> Some older products may still contain code that consults results-file metadata directly (nhp_output_adhocs, for example), but these can be updated when needed.

ATS lookups are faster than crawling all the scenario results files for metadata.
Queries can also be run on the server-side.
Reading an ATS table also limits the number of requests we need to make to Azure.

## Dictionary

Each ATS table entity (row) is a scenario. 
There are many properties (columns), though many of these are 'legacy' fields that may not be in active use.

Columns that are useful in a reporting context are: 

* `PartitionKey` (string type): scheme code (a useful grouping to help partition entities)
* `RowKey` (string): unique ID (also used in the URL for the outputs app)
* `scenario` (string): the scenario name (not unique, so often used in conjunction with `create_datetime`)
* `sites_ip`, `sites_op`, `sites_aae` (string): comma-delimited (e.g. 'XYZ1,XYZ2', could be 'unknown', 'ALL' if all of them) set of site codes that the scheme has specified for their reports 
* `create_datetime` (DateTime): when the `scenario` was created (sometimes used in the form `YYYYMMDD_HHMMSS`)
* `run_stage` (string): 'final_report_ndg2', etc 
* `app_version` (string): the model version that the scenario was run on, e.g. 'v4.2'
* `results_json_gz_path` (string): path to directory containing aggregated results (parquets + params.json), which only exist for runs under model version 3.1 or greater (this is the preferred place to read results from)
* `aggregated_results_path` (string): path to the 'old-style' results file in a single zipped json (only supported up to NHP model v5.1)

# Access

## Deployed table

This repository, nhp_tagged_runs, contains a document that, when rendered on schedule, grabs a snapshot of the ATS table and presents it in [a deployed interactive lookup table](https://connect.strategyunitwm.nhs.uk/nhp/tagged_runs/) (login/permissions required).
Note that this:

* is intended primarily as a lookup tool for the Data Science team
* may not reflect the current up-to-the-moment 'truth'
* is not intended for purposes of governance
* does not avoid the need for schemes and MRMs to keep their own records

The table contains a link to the outputs app for each scenario so you can see visualisations of the results and download the data.

## Azure

If authorised and logged in, developers can view the ATS lookup table directly through the web interface or Microsoft Azure Storage Explorer.
You can also work programmatically with the table via the [Azure Tables client library](https://learn.microsoft.com/en-us/python/api/overview/azure/data-tables-readme?view=azure-python) in Python, or [httr2](https://httr2.r-lib.org/) in R to query the table API (there is no dedicated ATS package for R).

> [!NOTE]
> Please ask a member of the Data Science team for the location and name of this table, if you are authorised to access it.