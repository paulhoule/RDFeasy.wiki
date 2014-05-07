Someday I want to fully automated image creation so I am writing down right now what works manually.

In the EC2 management console I left click on the instance I see I need to set a name,  and have both the Root (/dev/sda1) and EBS volume (/dev/sdf) that contains the data snapshotted.  The size I am choosing is the same as the SSD drive on the machine I am using,  which "does no harm" but may not be optimal.  Everything configured correctly when I went through the manual procedure,  but I know that procedure would also pick up other volumes.  For instance,  the current checklist doesn't say to detach the source drive,  but if you don't do that you the manual procedure will build also snapshot the source into the AMI which will bulk it up. We use standard volumes instead of provisioned IOPS because if we want performance we copy to SSD.

All volumes should be set "delete on termination".  If it doesn't do that,  each time you launch an instance and then terminate it you are left with an 80GB volume that you'll keep paying for until you delete it.  It wouldn't be hard to get 800GB of those without noticing.

That's all I had to configure,  so this step can't be hard to automate.
