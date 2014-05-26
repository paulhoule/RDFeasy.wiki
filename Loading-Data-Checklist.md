# Checklist

1. Start up instance from Base AMI ami-38739950 in same AZ as the data drive;  log in but do not proceed until database password (visible on login) is assigned -- currently r3.xlarge is the smallest configuration officially supported.  I know the m1.medium is too small with the current settings and will cause an OOM condition that crashes Virtuoso immediately.
2. sudo apt-get update
3. sudo apt-get upgrade -y     # this will update the kernel if necessary;  reboot if the kernel was updated.
4. In pre-packaging development I'd do cd RDFeasy; git pull
5. initialize_ssd
6. disable_fulltext # after some delay so Virtuoso can get back up (need wait on Virtuoso function)
7. [mount data drive on /dev/xvdp1]
8. sudo mkdir /mnt/data ; sudo mount /dev/xvdp1 /mnt/data
9. schedule_small_load
10. rdf_loader_run
11. wait_and_beep still_loading
12. [create EBS database volume]
13. [add EBS database volume /dev/xvdf
14. copy_to_ebs
15. add_ebs_database_to_fstab
16. shred_evidence_and_halt