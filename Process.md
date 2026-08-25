> [!NOTE]
> Contact the Data Science team members named in the CODEOWNERS file for further information or questions.
> This page explains the latest process.
> See the [Process (superseded)](https://github.com/The-Strategy-Unit/nhp_tagged_runs/wiki/Process-(superseded)) section for former.

# Requirements

Typically, we receive an internal request in the inbox to 'tag a run'.
The requestor should provide, at minimum, the NHP scheme code, scenario name and the creation-datetime of the run.

Ideally they should also provide the sets of site codes to be used for each of the activity types (for each of A&E, inpatients and outpatients).
If the scheme already has tagged runs, its likely that the same set of sites will be used again for the newly-tagged run, but it's worth checking with the requestor if in doubt.

You should turn the request into an issue in [the nhp_planning repo](https://github.com/The-Strategy-Unit/nhp_planning/issues) so it can be assigned and tracked and so we have a record of it having been completed.

# Making changes

Use the terminal user interface (TUI) available from [nhp_ats_tui](https://github.com/The-Strategy-Unit/nhp_ats_tui) to add or edit run-stage values (`run_stage`) and site codes (`sites_ip`, `sites_op`, `sites_aae`) in the Azure Table Storage (ATS) lookup.
Read [the README in that repository](https://github.com/The-Strategy-Unit/nhp_ats_tui) for information on how to use it.

It's preferable to use the TUI to guide the edits, validate input and avoid unintentional changes to other properties.
If required, however, it's possible to (carefully) add or amend values manually through Microsoft Azure Storage Explorer or the Azure web interface.

# Refreshing the table

Once the values have been updated in the ATS lookup you can go to Posit Connect and refresh the 'NHP model scenarios with a run stage' RMarkdown document (i.e. the deployment sourced from this repo, nhp_tagged_runs) so that the latest data is refreshed and displayed.
Otherwise, the data will be updated on schedule overnight.

This table can be a good way to check that the changes that you made are what you expected them to be.