This is a list of boundary cases and confusing things you might experience working with RDFeasy.

## System takes 10-20 minutes to initialize on first boot

If you log into your instance shortly after launching it,  you will see the message.

```
Database is still initializing.  When initialization is complete
database credentials will appear on login
```

This is not unusual because it can take a few minutes (often 10 or so) for Virtuoso to boot up for the first time with a large database.  In this period of time you cannot log into the database with either the `sql` command or the web interface at port `8890`.  All you can do is wait until Virtuoso comes up,  after which a new password is assigned and the database becomes available.

The best remedy is to take a break for ten minutes,  log in again via ssh,  and you will hopefully see something like:

```
Log into the virtuoso database with the following credentials:

username: dba
password: 0jzSyNOhvfchQfLL
```

Note this password is randomly generated,  so it is safe for me to cut and paste this into the wiki because I just terminated the machine in question.  (This is the whole point,  because generating a random password on boot is a [requirement](https://aws.amazon.com/marketplace/help/200897460/ref=help_ln_sibling) of the AWS marketplace.)

You shouldn't do anything which the machine (including OS updates) until the system has booted for the first time and the password is assigned.