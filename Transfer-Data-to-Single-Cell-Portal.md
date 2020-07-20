# This wiki is deprecated please go to [https://github.com/BICCN/nemo-terra-cloud-computing/wiki](https://github.com/BICCN/nemo-terra-cloud-computing/wiki) 

# Summary
This section describes how to take the manifest (produced by searching for data in the NeMO archives) and use it to upload data to the Single Cell Portal bucket you have created.


1. [Install gsutil](#install-gsutil)
1. [Configure gsutil](#config-gsutil)
1. [Install NeMO FireCloud client](#install-client)
1. Use nemo_firecloud_client to [transfer data to FireCloud](#transfer)
1. [Confirm data transferred correctly](#confirm)


## Step 1. Install gsutil<a name="install-gsutil"></a>
FireCloud uses [Google Cloud Platform](https://cloud.google.com) to offer storage and analysis. To transfer data to GCP you will need to install gsutil, the utility provided by GCP for data transfers. You can find gsutil [here](https://cloud.google.com/storage/docs/gsutil_install) for your particular OS.

[top](#top)

## Step 2. Configure gsutil<a name="config-gsutil"></a>
Please configure gsutil on your local machine by authenticating against GCP/FireCloud. This is accomplished by executing the following command:

```
gcloud auth login
```

This will interactively take you through steps to establish your environment to be able to work with gsutil and FireCloud. If your configuration is successful you should be able to execute the following command without any errors.

```
gsutil ls gs://<bucket ID>
```
If you have any files in this bucket you should be able to see the contents of the bucket.

[top](#top)

## Step 3. Install NeMO FireCloud Client<a name="install-client"></a>
Please install the [NeMO-FireCloud client](https://github.com/nemoarchive/firecloud-client) to your local machine. This script takes your manifest file, and the bucket ID obtained from the FireCloud Workspace creation process, to transfer the data from the NeMO Archive to your FireCloud workspace's bucket.

[top](#top)

## Step 4. Transfer Data to FireCloud<a name="transfer"></a>
Run the nemo_firecloud_client script on the command line to transfer files from the NeMO Archive to the FireCloud storage bucket. To be able to run the client you will need the manifest file downloaded from NeMO. The script downloads data files from NeMO, unpacks them in working directory that you specify, and transmits them to a GCP bucket using a special structure that FireCloud requires. The script handles these details automatically for you.

```
Usage: nemo_firecloud_client
    [-h|--help]
    --directory <working directory>
    --manifest <manifest file>
    --bucket <bucket ID>

```

Example:
```
$ nemo_firecloud_client --bucket fc-c05a1b47-ce4a-8689-d8e8fca2dc0f \
                        --manifest manifest.tsv \
                        --directory /path/to/some/dir
```

## Step 5. Confirm data transferred correctly<a name="confirm"></a>
Once the data transfer has completed, one should verify that the data has been placed in the GCP bucket so that the FireCloud system can access it. In the FireCloud workspace dashboard, there is a hyperlink with the ID of the bucket. If one clicks on the link, you will be able to browse the data that has been uploaded to GCP. The tree structure should look something like:

```
uploads-TIMESTAMP/
├── fastqs
│   ├── file1-I1.fastq.gz
│   ├── file1-R1.fastq.gz
│   └── file1-R2.fastq.gz
│   ├── fileN-I1.fastq.gz
│   ├── fileN-R1.fastq.gz
│   └── fileN-R2.fastq.gz
└── sample-TIMESTAMP.txt
```
