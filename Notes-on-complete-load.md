I start an r3.2xlarge

I boot up RDFeasy and go through the checklist.  After disabling fulltext I make a few changes to config;  I set `MaxCheckpointRemap` to `200000` and

```
NumberOfBuffers          = 5440000
MaxDirtyBuffers          = 4000000
```
since now I have double RAM.  Also on the tail end of large runs I've seen that the default `MaxCheckpointRemap` is being overrun,  which does seem to slow down checkpointing.