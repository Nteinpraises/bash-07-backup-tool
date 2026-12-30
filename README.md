# Bash Day 7: Backup Tool

A Bash script that creates compressed, timestamped backups
of directories and automatically removes older backups.

## Features

- Creates compressed `.tar.gz` backups.
- Automatically creates the backup destination.
- Supports custom backup destinations.
- Keeps only the newest backups of the selected folder.
- Validates user input and handles errors.

## Options

| Option | Description | Default |
|--------|-------------|---------|

| `-d DEST` | Backup destination directory | `~/backups` |
| `-k KEEP` | Number of backups to keep | `5` |
| `-h` | Display help and exit | None |
| `SOURCE` | Directory to back up | Required |

## Examples

Create a backup using the default destination:

```bash
./backup.sh ~/rebase
```

Use a custom destination and keep only three backups:

```bash
./backup.sh -d ~/my-backups -k 3 ~/rebase
```

Display the help message:

```bash
./backup.sh -h
```

## Backup Rotation

After each successful backup, the script removes the
oldest matching backups and keeps only the newest
number specified by `KEEP`.

By default, five backups are retained.

Backups belonging to differently named folders,
such as `rebase-old`, are not removed when rotating
backups for `rebase`.

Use separate destinations for source directories
that share the same folder name. Keep the destination
outside the source directory and allow at least one
second between backups of the same folder.

## Testing

Check the script syntax:

```bash
bash -n backup.sh
```

Inspect an archive using `tar -tzf`, followed by the
path to the generated archive.

## Author

Ntein Praises Ankinimbom
