# Assumptions

We're assuming your RDF data is stored on an EBS volume (called `DATA`) in some specific availability zone (called `ZONE`).  (Note: Add link to a test snapshot)

(An alternative strategy is to create a new `DATA` volume,  attach, format and mount,  then copy the data from some other location such as S3 before you schedule the load.)

# Creating the Machine.

1. Start up instance from Base AMI ami-38739950 in same AZ as the data drive;  log in but do not proceed until database password (visible on login) is assigned -- currently this product targets the `r3` machine service in AWS.

# Update operating system

Strictly speaking,  this step is optional,  but if you're going to burn a machine image,  you might as well burn one that has the latest security fixes on it.

You DO NOT want to update the operating system during the first boot,  before the new password has been installed in the database. 

The following procedure is overkill but bulletproof.

1. sudo service virtuoso stop
2. sudo apt-get update
3. sudo apt-get upgrade -y
4. sudo reboot

# Prepare Machine For Loading

1. initialize_ssd
2. disable_fulltext # after some delay so Virtuoso can get back up (need wait on Virtuoso function)
3. [mount data drive on /dev/xvdp1]
4. sudo mkdir /mnt/data ; sudo mount /dev/xvdp1 /mnt/data


9. schedule_small_load
10. rdf_loader_run
11. wait_and_beep still_loading
12. [create EBS database volume]
13. [add EBS database volume /dev/xvdf
14. copy_to_ebs
15. add_ebs_database_to_fstab
16. shred_evidence_and_halt