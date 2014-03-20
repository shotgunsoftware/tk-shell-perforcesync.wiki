We're currently working on the docs for this app but in the mean time, for a more high-level overview of how we've integrated Perforce into Shotgun Pipeline Toolkit, please see this page:

LINKBOX_DOC:54:Overview of Perforce integration in Toolkit

# Sync Perforce with Shotgun.

To sync specific changes between Perforce and Shotgun use the `sync_perforce` command that this app registers.  It's intended that this should be run using the project context, e.g.:

```
./tank Project <project id> sync_perforce -s <start change> -e <end change> -u <perforce user> -p <perforce password>
```

The command will only register changes and published files if they aren't already registered with Shotgun.

# Sync Daemon

To continually sync new changes as they are submitted to Perforce, you can use the `sync_perforce_daemon` command which should be set up as a background process running on a server (how to do this will vary depending on your OS - more details to come!).

Run the sync daemon command like:

```
./tank Project <project id> sync_perforce_daemon -u <perforce user> -p <perforce password>
```

# Large number of pre-existing changes

If you are using a Perforce server that contains a large number of changes that you know for certain Toolkit will be able to ignore, you can also pass a start argument to the daemon command - you only need to do this the first time the daemon is run though.

```
./tank Project <project id> sync_perforce_daemon -s 123456 -u <perforce user> -p <perforce password>
```

