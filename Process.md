> [!NOTE]
> Contact the Data Science team members named in the CODEOWNERS file for further information or questions.
> This page explains the latest process.
> See the [Process (superseded)](https://github.com/The-Strategy-Unit/nhp_tagged_runs/wiki/Process-(superseded)) section for former.

# Requirements

Typically, we receive an internal request in the inbox to 'tag a run'.
The requestor should provide, at minimum:

1. The NHP **scheme code** (e.g. 'XYZ').
2. The **scenario name** (e.g. 'scenario-a').
3. The **creation-datetime** of the run, needed because scenario names are not unique (e.g. '2026-10-05 14:40')
4. The sets of **site codes** to be used for each of the activity types (A&E, inpatients and outpatients) separately (e.g. 'XYZ01 for IP, XYZ01 and XYZ02 for OP and all sites for A&E').
If the scheme already has tagged runs, its likely that the same set of sites will be used again for the newly-tagged run, but it's worth checking with the requestor if in doubt.

You should turn the request into an issue in [the nhp_planning repo](https://github.com/The-Strategy-Unit/nhp_planning/issues) so it can be assigned and tracked and so we have a record of it having been completed.

# Making changes

Use the terminal user interface (TUI) available from [nhp_ats_tui](https://github.com/The-Strategy-Unit/nhp_ats_tui) to add or edit run-stage values (`run_stage`) and site codes (`sites_ip`, `sites_op`, `sites_aae`) in the Azure Table Storage (ATS) lookup.
Read [the README in that repository](https://github.com/The-Strategy-Unit/nhp_ats_tui) for information on how to use it.

Note that:

* the run-stage must not contain spaces (use underscores instead)
* sites should as a comma separated list (no spaces), like 'XYZ01,XYZ02,XYZ03', or 'ALL' for all sites

It's preferable to use the TUI to guide the edits, validate input and avoid unintentional changes to other properties.
If required, however, it's possible to (carefully) add or amend values manually through Microsoft Azure Storage Explorer or the Azure web interface.

# Refreshing the table

Once the values have been updated in the ATS lookup you can go to Posit Connect and refresh the 'NHP model scenarios with a run stage' RMarkdown document (i.e. the deployment sourced from this repo, nhp_tagged_runs) so that the latest data is refreshed and displayed.
Otherwise, the data will be updated on schedule overnight.

This table can be a good way to check that the changes that you made are what you expected them to be.

You can visit the:

* [content view](https://connect.strategyunitwm.nhs.uk/connect/#/apps/d4f15471-d2ef-45c2-b52f-40822e450d7e) of the app (has the 'refresh' button in the upper-right)
* [standalone app](https://connect.strategyunitwm.nhs.uk/nhp/tagged_runs/) (for sharing with people who have permission to view it)