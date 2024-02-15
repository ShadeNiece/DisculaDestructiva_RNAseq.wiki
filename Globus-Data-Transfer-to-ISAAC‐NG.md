# Globus Data Transfer
## OIT Instructions/Help: 
[https://oit.utk.edu/hpsc/isaac-open-enclave-new-kpb/data-transfer-new-cluster-kpb-2/](https://oit.utk.edu/hpsc/isaac-open-enclave-new-kpb/data-transfer-new-cluster-kpb-2/)

## 1. Globus email notification
I received an email from Globus on 2/7/2024 that my RNAseq data was available for transfer to my desired location. It gives information about the folder name, the endpoint name & ID, and the actual link to the data in Globus web-based interface. Once I clicked the link, it took me directly to the data on the file manager page.
<img width="1280" alt="image" src="https://github.com/ShadeNiece/DisculaDestructiva_RNAseq_TranscriptomeAssembly/assets/115371111/242b3d43-9cfb-4aa4-aca3-8da92e754753">


## 2. Configure endpoints before initializing data transfer
* From endpoint: the endpoint was automatically entered for me. It was also included in the initial email I received.
* To endpoint: (I chose UTK ISAAC-NG DTN1)

| Data Transfer Node | Hostname (for SCP) | Globus Endpoint   |
| ------------------ | ------------------ | ----------------- |
| dtn1               | dtn1.isaac.utk.edu | UTK ISAAC-NG DTN1 |
| dtn2               | dtn2.isaac.utk.edu | UTK ISAAC-NG DTN2 |

* In Globus, select the double panel window in the top right corner
* In the new panel, click on the "Collection" search area and enter "UTK ISAAC-NG DTN1". This should pop up something to click on below. This may then request that you login and grant consent to transfer, so do that if it pops up.
* I was redirected back to the file manager page. The new collection and path where my data will be transferred was autopopulated. I did have to specify a different path because the one that autopopulated was my login directory `/nfs/home/lwy647/`, which does not allow much storage at all and will stop the transfer if you try to do it there.
* New directory where data is being transferred to is `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_RNAseq/raw_data/`. IMPORTANT: I had to hit enter after pasting in the new path because it kept trying to transfer to `/nfs/home/lwy647/` if I just pasted the new path and started the transfer.

## 3. Data Transfer
Now that both endpoints are configured, I was able to begin transferring data from Globus to my directory in ISAAC-NG.
* I selected all files to be transferred on the left panel, and then I clicked "Start" directly above. This submitted a transfer request.
* I clicked on the transfer request, and it showed the progress of transfer, how many total files are being transferred, etc.
* I had 144 RNAseq files & 1 checksum file with a total of 94.24GB of data that took 3 minutes to transfer.

## 4. Navigate to directory in ISAAC to verify proper data transfer
```
cd /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_RNAseq/raw_data/
wc -l checksums.md5
# you can also do this to make sure hexadecimal codes match between the checksums.md5 file and the actual file
md5sum -c checksums.md5
```
* There are 144 lines in the checksum file, so we do have all our files.
* All hexadecimal codes came back as "OK", so we're good.
* I also did `ls -lh` to make sure that there were no empty files.