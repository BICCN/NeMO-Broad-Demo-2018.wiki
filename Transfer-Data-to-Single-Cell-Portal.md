# Summary
This section describes how to take the manifest (produced by searching for data in the NeMO archives) and use it to upload data to a Single Cell Portal you have created.

* Use NeMO client to [transfer the data to FireCloud](#transfer-data-to-firecloud)
* [Install gsutil](#install-gsutil)
* [Configure gsutil](#config-gsutil)
* [Install NeMO data client](#install-nemo-client)


## Step 1. Install gsutil
FireCloud uses [Google Cloud Platform](https://cloud.google.com) to offer storage and analysis. To transfer data to GCP you will need to install gsutil, the utility provided by GCP for data transfers. You can find [gsutil](https://cloud.google.com/storage/docs/gsutil_install) here for your particular OS.

[top](#top)

## Step 2. Configure gsutil
Please configure the gsutil so you have already authenticated against FireCloud.

[top](#top)

## Step 3. Install NeMO Client
Please install the NeMO-FireCloud client to your local computer. This client takes the downloaded manifest file and your FireCloud credentials to transfer the file(s) from NeMO Archive to FireCloud storage bucket.

[top](#top)

## Step 4. Transfer Data to FireCloud
Run the NeMO-FireCloud client on the command line to transfer files from NeMO Archive to FireCloud storage bucket. To be able to run the client you will need the manifest file downloaded from NeMO and your FireCloud credentials.

```
Usage: nemo_firecloud_client.py
    [-h|--help]
    --directory WORKING_DIRECTORY
    --manifest MANIFEST
    --bucket BUCKET_ID

```

[top](#top)
## Run Script (TODO)
### Inputs for the script
NeMO Manifest  
Study Bucket  
AUTH