> [!CAUTION]
> This wiki is in development.
> It's incomplete and content may change without notice.
> Contact the Data Science team members named in the CODEOWNERS file for details.

> [!CAUTION]
> This guidance is being superseded but is being retained here for posterity.
> It refers to a method of adding metadata directly to the zipped json files of results in the relevant Azure container.
> We are moving towards a system that uses Azure Table Storage instead.

# Add/update metadata 

## How to add the metadata 

We apply run-stage metadata manually to the 'old format' of the results files, i.e. the zipped jsons in `prod/` in the Azure container that hosts results. In future, we expect to use the `params.json` file in `aggregated-model-results/` (i.e. the 'new format'). 

To add labels in [Microsoft Azure Storage Explorer](https://azure.microsoft.com/en-us/products/storage/storage-explorer/) software: 

* navigate to the run's zipped json (`*.json.gz`) file 
* right-click and go to 'Properties' at the bottom of the menu 
* in the dialog window, click 'Add metadata' 
* type 'run_stage' into the left box and the appropriate value in the right-hand box (e.g. 'final_report_ndg2') 

Or, in [the Azure web interface](https://portal.azure.com) you can: 

* navigate to the zipped json file 
* click the file name to open its properties 
* type 'run_stage' into the empty left box at the bottom and the appropriate value in the right-hand box (e.g. 'final_report_ndg2') 

Programmatically, you could also use the `set_storage_metadata()` function from [the {AzureStor} package](https://github.com/Azure/AzureStor) to add metadata as name-value pairs to a known object. 

## Check labelled files 

You can check the labelling turned out as expected by [visiting the tagged-runs Quarto doc](https://connect.strategyunitwm.nhs.uk/nhp/tagged_runs) hosted on Connect (login/permissions required).
This report is scheduled to regenerate, but you can redeploy it immediately if you're in an authorised Connect group by [visiting the app in Posit Connect](https://connect.strategyunitwm.nhs.uk/connect/#/apps/9f04f47e-61c4-4f76-8e39-648839f09c5a/info/39) (login/permissions required) and refreshing the file (🔄 circular arrow in the top-right).

Alternatively, In R you could run something like: 

```r
x <- su.azure::get_nhp_result_sets() 
x |> dplyr::filter(!is.na(site_codes)) 
```

Which will filter only for the runs with `run_stage` metadata. 

# Add/update the hospital-sites lookup 

Some schemes focus on one or more sites and want their results filtered for those locations.
Some schemes want different site sets depending on the activity type (inpatients, outpatients and A&E). 

It's not very efficient to store site codes as metadata, so we store them as a JSON lookup on Azure instead, called `nhp-final-report-sites.json`.
This is held in our container of supporting data on Azure.

In the JSON file, there is an object for each scheme for which we know the site details (this includes schemes that have no specific site requirements and want all sites for all activity types).
These objects in the JSON are named with a scheme code (e.g. `"XYZ"`) and contain two children:  

1. A length-one array called `"scheme_name"` containing the name of the scheme (e.g. `"Name"`), which is just a helper to disambiguate the scheme code. 
2. An object named `"sites"`, which itself contains three arrays named for each activity type (`"aae"`, `"ip"` and `"op"`), listing out the relevant site codes. If a scheme wants all site codes, we use `null` (since this can be read into R as `NULL`, which is used in the functions of the outputs app to mean 'all sites'). 

Here's a demo example 

```json
  "XYZ": { 
    "scheme_name": ["Name"], 
    "sites": { 
      "aae": null 
      "ip": ["XYZ01", "XYZ02", "XYZ03"], 
      "op": ["XYZ01", "XYZ03"] 
    } 
  } 
```

Note that we will still include a scheme in the JSON even if it doesn't have specific site requests, i.e. they want all activity types set to `null`.

You could update this by retrieving the file programmatically with {AzureStor} functions and read it with `jsonlite::read_json()`, which generates an R list-object that you can amend.
Use the argument `simplifyVector = TRUE` to keep equivalence between vectors of site codes (R) and arrays of site codes (JSON). 
It's not recommended, but you could also achieve this manually by downloading the file from the storage container, editing it and then reuploading it.

If rewriting this list object back to JSON with `jsonlite::write_json()` for reupload, remember to use the arguments `null = "null"` (otherwise those important `NULL` values will be removed), and `pretty = TRUE` (to format the file to make it easier for humans to read). 

# Manually refreshing Connect deployments 

There are a few deployments on Posit Connect that read the run-stage metadata. These are scheduled and will pick up the changes when they rebuild.  

You may want to force the rebuild if the information is needed immediately. To do this,  visit the pages in 'dev view' (linked below) and click the 'Refresh Report' button (🔄 circular arrow in the top-right). 

You may want to refresh: 

* the [tagged-runs report](https://connect.strategyunitwm.nhs.uk/connect/#/apps/9f04f47e-61c4-4f76-8e39-648839f09c5a/output/39) (login/permissions required), since this is looked at by MRMs to see what the latest tagged runs are 
* the [pin tagged-runs params report](https://connect.strategyunitwm.nhs.uk/connect/#/apps/03b5099d-b9a9-48bf-93f9-3303ccca52b4/output/44) (login/permissions required), to regenerate the metadata and params files that are used in the mitigator comparison app and other places (this pin is a convenience, as it identifies scenarios that have run stage metadata and isolates the params part of the file; you may need to read scenario files directly from Azure if you want to use a run that isn't provided by this pin)