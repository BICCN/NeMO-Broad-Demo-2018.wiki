# This wiki is deprecated please go to [https://github.com/BICCN/nemo-terra-cloud-computing/wiki](https://github.com/BICCN/nemo-terra-cloud-computing/wiki) 

# Summary

**After you have uploaded your data, you will need to synchronize those files to run workflows.** The portal is made to allow you to have files in your bucket and are not yet recognized by the study or workflows. For workflows this helps you have a staging to upload and move all your files into the storage before moving files over to be acted on by workflows (which could be confusing if a collaborator was running workflows but you were not finished uploading data for them).

A couple of quick details:
   - You do not have to Sync all files.   
   - Un-Synced files will stay in your bucket unless deleted.   
   - You can sync some files now and some files later.
   - Files must be synced to be used as inputs of workflows.

## Synchronizing a study 

### Log in and view list of studies

[Log in details](https://github.com/BICCN/NeMO-Broad-Demo-2018/wiki/Login)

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

### Fill out forms for new files

**For every file found in the workspace, you will be prompted to provide details for each one.  Depending on what type of file it is, the forms will update to match your selection.**

**NOTE: If you do not want a file to show up in your study, you can either leave the form blank or click "Don't Sync" to remove the form from the page.  The portal will ignore that file for now.  You can add it in at a later date if you wish by re-running the 'Sync Workspace' function for this study.**

#### Primary Data Directories

If you have uploaded multiple fastq files to your workspace, rather than entering information about each file individually, the portal will instead group files together by their directory path inside the Google storage bucket in your workspace.  You will see a form for each group of files showing you the location where they were found and the number of files found there. You will be able to provide a description that will be used for all files found at that location.

In other words, if you had 3 directories at the locations /sample_a, /sample_b, and /sample_c, you would see forms for each location.  _**NOTE: The portal currently only supports one level of directory nesting.  Any subdirectories below the first will not be listed as separate entries.**_

If you are using the NeMO data client for upload, all your fastqs will be placed in a directory called "fastqs". Please sync those files as well as the uploaded sample-timestamp.txt (where "timestamp" is a data and time stamp for the sample.txt file).

![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/sync_data/11_sync_data_directory.png)

### Review Synchronized Files

**After you have completed entering information about all of your files, you can review the current information for each file as it is now by clicking the 'Synced Data' header.  You can also use these forms to make any edits to the files (like names, descriptions, etc.) if you wish.**

![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/sync_data/12_sync_completed.png)
