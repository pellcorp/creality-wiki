# Backups

Every time the installer.sh is run a new backup of the existing printer_data/config directory is saved, this makes it possible
to restore an earlier version of the config in case you get yourself into trouble.

## Restoring a backup

If you wish to revert to a previous version of your config files, its possible to do this via the backup tool.  You can get a list
of all the backups with the command:

```
~/pellcorp/tools/backups.sh --list
```

!!! note

    If you run the above and receive an error like:

        ```
        root@K1Max-AF34 /root [#] ~/pellcorp/tools/backups.sh --list
        -sh: /root/pellcorp/tools/backups.sh: not found
        ```

    It means you are on an older version of Simple AF and you should instead use the old style commands:

        ```
        /usr/data/pellcorp/k1/installer.sh --branch main
        ~/pellcorp/tools/backups.sh --list
        ```

And you can revert to one of them with:

```
~/pellcorp/tools/backups.sh --restore timestamp
```

Where `filename` is one of the backup times listed, so for instance:

```
root@K1Max-AF34 /root [#] ~/pellcorp/tools/backups.sh --list
2026-12-04_10-30-17 [Some create comment - eddyng]
2026-12-04_10-26-31 [Some create comment - eddyng]
2026-12-04_10-25-51 [Some create comment - eddyng]
2026-12-04_10-25-18 [Some create comment - eddyng]
2026-12-04_10-22-50 [eddyng]
2026-12-04_10-21-35 [eddyng]
2026-12-04_10-17-48 [eddyng]
2026-12-03_10-07-28 [eddyng]
```

It can be restored like so:

```
~/pellcorp/tools/backups.sh --restore 2026-12-04_10-25-18
```

!!! danger

    Restoring a backup does **not** create a backup of your existing config before doing the restore, so you will lose
    any of you current changes, you can force a backup of your current config by first running:

    ```
    ~/pellcorp/tools/backup.sh --create "Some comment to remind you you made it before restoring"
    ```
