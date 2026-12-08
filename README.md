# nmrsync

nmrsync is a bash script for periodic synchronization of Bruker NMR data to a data server
using [rsync](https://download.samba.org/pub/rsync/rsync.html). It takes an input file
as an argument which provides information including paths, SSH aliases, and rsync
options. The script searches for files that have been modified recently (< x days/hr/min
as specified in the input file), searching in folders up to the level of
SourceDataPath/(user)/nmr/(data set). For example, if a new spectrum 1/ or 2/ appears in
the data set folder, the data set is flagged for syncing, but if something deeper
(e.g. a proc file in a pdata folder) is changed, it won't be flagged.

Before syncing, the script can search for folders that are identically named except for
case differences (which are unique in Linux but indistinguishable on Windows and Mac), as
well as for folders that end in a period (which is permissible on Linux and Mac but not
on Windows). The names of these spectra are placed in a skip list and are not synced. An
email is instead sent to the NMR manager who can then manually change the folder names
once the data has finished acquiring. This can also be accomplished automatically using
[nmrfolderfix](https://github.com/greenwoodad/nmrfolderfix/).

I personally run this as a cron job every five minutes as well as every week with a second
input file to ensure data is still eventually transferred after network or power outages.
This can also be run (usually with the `-f` flag) occasionally to back up pp/wave/par
folders from the Topspin directories if desired.

## Prerequisites

This script requires a Linux operating system with rsync, perl, and awk. It has been
tested on CentOS 6.8, 7.5, AlmaLinux 9.6, and Ubuntu 20 on the local side and CentOS
7.5, CentOS 5.1, AlmaLinux 9.6, and RHEL 7.3 on the remote side. Only Bruker NMR data
file structures have been tested but future releases may be able to handle Varian/JEOL.

The email alert feature requires that `sendmail` is working on the machine running the
script.

## Installing

```sh
git clone https://github.com/greenwoodad/nmrsync
```
or

```sh
git clone https://(your github username)@github.com/greenwoodad/nmrsync.git
```

followed by:

```sh
chmod +x ./nmrsync/nmrsync
```

## Getting Started

### 1. Set up sendmail

Check whether a sendmail-compatible binary is available:

```sh
which sendmail
```

If it is not installed, install it with your package manager:

```sh
sudo apt-get install sendmail   # Debian/Ubuntu
sudo yum install sendmail       # RHEL/CentOS
sudo dnf install sendmail       # Fedora/Rocky/Alma
```

Then start the service with:

```sh
sudo systemctl start sendmail
sudo systemctl enable sendmail
```

The script defaults to `/usr/sbin/sendmail`. If your binary is elsewhere, update the
`SendmailPath` variable near the top of the script. Common alternative locations are
`/usr/bin/sendmail` and `/usr/lib/sendmail`.

To verify that sendmail is correctly configured (run as root or a privileged user):

```sh
sudo /usr/sbin/sendmail -bv your@email.address
```

Expected output: `your@email.address... deliverable: mailer esmtp, host mail.university.edu, user your@email.address`

### 2. Set up passwordless SSH logins to instrument computers

Because this script is intended to be run as a cron job, the local machine must be
authorized to access each remote instrument computer with passwordless SSH using key-based
authentication. Useful references:

- [How To Set Up Passwordless SSH Login](https://linuxize.com/post/how-to-setup-passwordless-ssh-login/)
- [OpenSSH Config File Examples](https://www.cyberciti.biz/faq/create-ssh-config-file-on-linux-unix/)

Briefly:

**1.** On the local machine (as the user that will run the cron job), generate an SSH key pair:

```sh
ssh-keygen -t rsa -b 4096
```

Press Enter at the passphrase prompt to skip passphrase generation. This creates
`~/.ssh/id_rsa` and `~/.ssh/id_rsa.pub`.

**2.** Copy the public key to each remote instrument computer:

```sh
ssh-copy-id remote_username@remote_ip_or_hostname
```

You will be prompted for the remote password once. If `ssh-copy-id` is unavailable:

```sh
cat ~/.ssh/id_rsa.pub | ssh remote_username@remote_ip_or_hostname \
  "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

**3.** Add a `Host` entry to `~/.ssh/config` for each instrument, for example:

```
Host NEO400
    Hostname chneo400.chem.university.edu
    User nmr
    ConnectTimeout 30
    ServerAliveInterval 15
    ServerAliveCountMax 3

Host AV400
    Hostname chav400.chem.university.edu
    User nmr1
    ConnectTimeout 30
    ServerAliveInterval 15
    ServerAliveCountMax 3
```

The `Host` values here must match the `SSHAlias` entries in the nmrsync input file. The
`ConnectTimeout`, `ServerAliveInterval`, and `ServerAliveCountMax` settings are recommended
to prevent the script from hanging indefinitely if an instrument computer is unreachable.

The first time you SSH to each host you may be prompted to accept the host key ("Are you
sure you want to continue connecting?"). Do this interactively before relying on the cron
job.

### 3. Configuring the input file

The input file (`nmrsync_input`) has two sections: global parameters at the top, and a
per-instrument table below. Entries must be separated by tabs or multiple spaces.
Lines beginning with `#` are treated as comments. See `input/sample_input` for a
full example.

#### Global parameters

| Parameter | Description |
|-----------|-------------|
| `ScriptsPath` | Full path to the directory containing the nmrsync script and the `input/`, `emailtxt/`, and `log/` subdirectories. |
| `ManagerEmail` | Email address of the NMR facility manager. Used for skip-list and stale-lock alerts. |
| `Age` | How far back to look for recently modified experiments (in units set by `Timescale`). A value of 1–3 days works well under normal conditions. |
| `Timescale` | Units for `Age`: `day`, `hr`, or `min`. |
| `RsyncOptions` | Options passed to rsync, e.g. `-quvrltD --modify-window=1 --protect-args`. |
| `SkipFlag` | Which problematic folder names to skip: `period` (folders ending in `.`), `dup` (case-insensitive duplicates), `both`, or `none`. Can be overridden at runtime with `-s`. |

#### Instrument table

The header row must contain the word `Instrument`. Each subsequent non-comment row defines
one instrument:

| Column | Description |
|--------|-------------|
| `Instrument` | Unique name for the instrument (no spaces). |
| `/nmr directory?` | `y` if data is organized as `(user)/nmr/(dataset)/(expt#)` (standard Topspin/ICON-NMR layout); `n` if organized as `(user)/(dataset)/(expt#)`. |
| `sort data by username?` | `y` to reorganize transferred data as `username/instrument/data` instead of `instrument/username/data`. |
| `SourceDataPath` | Full path to the NMR data directory on the source (usually remote) machine. |
| `DestinationDataPath` | Full path to the destination directory on the local machine (may be a mounted share). |
| `SSHAlias` | SSH alias for the instrument computer (must match a `Host` entry in `~/.ssh/config`). Omit for local transfers. |
| `RemoteUser` | Username on the remote instrument computer. Omit for local transfers. |

> **Note:** `SSHAlias` and `RemoteUser` must both be provided or both be omitted. If
> `RemoteUser` is set but `SSHAlias` is missing, the script will exit with an error.

> IMPORTANT: When editing this file, entries should be separated by either a tab or multiple spaces. 

> Instruments in the instrument table can be commented out with a #. 

#### Default script variables

The following variables can be changed at the top of the script itself. They serve as
defaults for options that can also be set at runtime (see Usage):

| Variable | Default | Description |
|----------|---------|-------------|
| `ManualFlag` | `n` | Set to `y` to enter SSH passwords manually (not recommended for cron). |
| `ExcludeFlag` | `y` | Set to `n` to ignore the instrument exclude list and copy processed data. |
| `FullFlag` | `n` | Set to `y` to sync all data instead of only recent files. |
| `SendmailPath` | `/usr/sbin` | Path containing the `sendmail` binary. |
| `VerboseFlag` | `n` | Set to `y` for more informative output. |

## Script locking

To prevent two instances of nmrsync from running simultaneously (e.g. if a sync takes
longer than the cron interval), nmrsync uses a lock file at `/tmp/nmrsync.lock`. This
directory is created atomically when the script starts and removed when it exits — even
if the script exits due to an error.

If the lock directory already exists when the script starts, it waits 15 seconds and
retries, up to 20 times (~5 minutes total). If the lock is still held after that, the
script assumes it is stale (e.g. left behind by a crash or system reboot), sends an alert
email to the NMR manager, and exits. Because the lock lives in `/tmp`, it is automatically
cleared on system reboot.

## Usage

```sh
nmrsync [OPTIONS]... path/to/nmrsync_input
```

| Option | Description |
|--------|-------------|
| `-h`, `-?`, `--help` | Show this help message. |
| `-i`, `--input` | Set input file (flag optional). |
| `-s`, `--skip` | Set to `period` to skip folders ending in a period, `dup` to skip case-insensitive duplicates, `both` to skip both, or `none` to skip none. Default: `both`. Overrides the value in the input file. |
| `-m`, `--manual` | Manual mode: enter SSH password instead of using keys. Not recommended for cron. |
| `-p`, `--processed` | Processed data mode: ignore `excludelist.instrument` and copy processed data. |
| `-f`, `--full` | Full mode: sync all data instead of only recently modified files. |
| `-v`, `--verbose` | Verbose mode: print additional progress information. |

### Running as a cron job

The script is silent on successful runs — output is produced only on errors, so cron will
only send email when something needs attention. Make sure the full `PATH` is available to
the cron environment; the script sets this automatically.

Add entries to your crontab like this:

```sh
*/5 * * * * /path/to/nmrsync "/path/to/input/nmrsync_input"
40 6 * * 0  /path/to/nmrsync "/path/to/input/nmrsync_input_weekly"
40 5 * * 0 /path/to/nmrsync -f "/path/to/input/topspinsync_input"

```

In this example, the first entry runs every five minutes to catch new ( within 3 days) data
promptly. The second entry uses a separate input file configured with a longer `Age` (e.g. 7 
days) and runs once a week (Sunday at 6:40 AM) to catch anything missed due to network or 
power outages. The third runs once a week (Sunday at 5:40 AM) and copies everything (-f flag) 
from Topspin exp/stan/nmr and conf/instr directories to backup folders.

## Contributing
Pull requests are welcome.

## Authors

- **Alex Greenwood** — [Greenwoodad](https://github.com/Greenwoodad)

## License
[MIT](https://choosealicense.com/licenses/mit/)

