# This wiki is deprecated please go to [https://github.com/BICCN/nemo-terra-cloud-computing/wiki](https://github.com/BICCN/nemo-terra-cloud-computing/wiki) 

# Summary

**After you have run the workflow without error, one should synchronize those results to their study.** The portal is made to allow you to inspect your outputs of your workflows before officially putting them in your study. This is particularly important if your study is public or shared, it gives you the ability to catch bad runs before publicizing or sharing the files.

After running a workflow, you have access to the files if you want to inspect them, but you will need them to be "Sync"ed to the portal study before you can make interactive plots with them. Click the Sync button to select what files to link to the portal. A couple of quick details:
   - You do not have to Sync all files.   
   - Un-Synced files will stay in your bucket unless deleted.   
   - You can sync some files now and some files later.

## Workflow Specific Syncs

After a workflow has run in the portal, we provide a custom sync for you; we make guesses on what files you want to move over and how to maximize your outputs and make this step simple.

It is important to review what files will be synced or moved over to the portal study, but we hope this step is as simple as sanity checking what we are doing and clicking ok at the bottom.

## Step 1. Log in and view list of studies

**After logging in, select 'My Studies' from the profile dropdown.**

![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/sharing_private_studies/00_my_studies_btn.png)

### Synchronize your study

**Click 'Sync Workspace' for the corresponding study.**

![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/sync_data/03_sync_study_btn.png)

**You will see a dialog while the portal is synchronizing your study.  Depending on how many files there are in your workspace, this make take a little while.**

![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/sync_data/03a_sync_modal.png)

### View list of discovered files

**You will see a list of all files that were found in the workspace that the portal does not have a record of.**

![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/sync_data/04_sync_overview.png)

### Check and Update File Information

**You will be prompted to provide details for each file and our best guess on how best to use it.** Feel free to update the information. When you are finished, click 'Sync' to save your file your study.

**NOTE: If you do not want a file to show up in your study, click "Don't Sync" to remove the form from the page.  The portal will ignore that file for now.  You can add it in at a later date if you wish by re-running the 'Sync Workspace' function for this study.**

Here we see an example of an entry for an expression matrix.
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/sync_data/07_sync_expression_info.png)

### Review Synchronized Files

After you have completed entering information about all of your files, you can review the current information for each file as it is now by clicking the 'Synced Data' header.  You can also use these forms to make any edits to the files (like names, descriptions, etc.) if you wish.

![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/sync_data/12_sync_completed.png)
