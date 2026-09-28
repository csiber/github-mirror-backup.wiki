<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Installation</h1><p>GitHub Mirror Backup is designed to run on Linux servers, NAS systems and other always-on machines.</p><p>The installation consists of four basic steps:</p><ol><li><p>Install the required tools</p></li><li><p>Copy the script</p></li><li><p>Configure GitHub authentication</p></li><li><p>Run the first backup</p></li></ol><h2>Requirements</h2><p>The following commands must be available:</p><pre><code class="language-text">bash
git
curl
jq
ssh
</code></pre><p>The script requires <strong>Bash 4.4 or newer</strong> because it uses associative arrays.</p><p>Check the installed versions:</p><pre><code class="language-bash">bash --version
git --version
curl --version
jq --version
ssh -V
</code></pre><h2>Install dependencies</h2><p>On Debian/Ubuntu:</p><pre><code class="language-bash">sudo apt update
sudo apt install git curl jq openssh-client
</code></pre><p>On Arch Linux:</p><pre><code class="language-bash">sudo pacman -S git curl jq openssh
</code></pre><p>On other Linux distributions, install the equivalent packages using the distribution's package manager.</p><blockquote><p>On NAS systems, some of these packages may already be installed or provided by the NAS package manager.</p></blockquote><h2>Download the script</h2><p>Clone the project:</p><pre><code class="language-bash">git clone https://github.com/USERNAME/github-mirror-backup.git
cd github-mirror-backup
</code></pre><p>Alternatively, download <code inline="">github-backup.sh</code> directly from the repository.</p><p>Make it executable:</p><pre><code class="language-bash">chmod +x github-backup.sh
</code></pre><h2>Configure the backup destination</h2><p>Open the script:</p><pre><code class="language-bash">nano github-backup.sh
</code></pre><p>Find:</p><pre><code class="language-bash">BASE="/volume1/Archivum"
</code></pre><p>Change it to the desired backup location.</p><p>For example:</p><pre><code class="language-bash">BASE="/srv/backups/github"
</code></pre><p>The destination must be writable by the user running the script.</p><p>The script automatically creates the <code inline="">_logs</code> directory.</p><h2>Configure GitHub authentication</h2><p>Follow the instructions in:</p><p><strong><a href="https://chatgpt.com/c/GitHub-Authentication">GitHub Authentication</a></strong></p><p>You need both:</p><ul><li><p>a GitHub Personal Access Token for repository discovery</p></li><li><p>an SSH key with access to the repositories</p></li></ul><p>The token should be stored at:</p><pre><code class="language-text">~/.config/github/token
</code></pre><h2>Verify SSH</h2><p>Before running the backup, test GitHub SSH authentication:</p><pre><code class="language-bash">ssh -T git@github.com
</code></pre><p>A successful authentication should look similar to:</p><pre><code class="language-text">Hi USERNAME! You've successfully authenticated, but GitHub does not provide shell access.
</code></pre><p>If this fails, fix SSH authentication before continuing.</p><h2>Verify the token</h2><p>Make sure the token file exists:</p><pre><code class="language-bash">ls -l ~/.config/github/token
</code></pre><p>Recommended permissions:</p><pre><code class="language-bash">chmod 600 ~/.config/github/token
</code></pre><h2>Run the first backup</h2><p>Start the script manually:</p><pre><code class="language-bash">./github-backup.sh
</code></pre><p>The script will:</p><pre><code class="language-text">SYSTEM CHECK
     ↓
GITHUB API
     ↓
GITHUB SSH
     ↓
REPOSITORY DISCOVERY
     ↓
MIRRORING
     ↓
SUMMARY
</code></pre><p>The first run may take significantly longer than later runs because every repository has to be mirrored for the first time.</p><p>For a large GitHub account, this can generate considerable disk, network and CPU activity.</p><h2>Expected output</h2><p>A successful run ends with:</p><pre><code class="language-text">✓ COMPLETED SUCCESSFULLY
</code></pre><p>If some repositories could not be backed up:</p><pre><code class="language-text">✗ COMPLETED WITH 1 ERROR(S)
</code></pre><p>The script continues processing other repositories when an individual repository fails.</p><p>The exit code can be checked with:</p><pre><code class="language-bash">echo $?
</code></pre><p>Possible values:</p>
Code | Meaning
-- | --
0 | Everything completed successfully
1 | Backup completed with repository errors
2 | Fatal error

<h2>Check the backup</h2><p>After the first run:</p><pre><code class="language-bash">ls -lah "$BASE"
</code></pre><p>A mirror should look like:</p><pre><code class="language-text">project-a.git/
project-b.git/
project-c.git/
</code></pre><p>These are <strong>bare Git repositories</strong>. They intentionally do not contain a normal working directory.</p><p>To inspect a mirror:</p><pre><code class="language-bash">git --git-dir=/path/to/project.git show-ref
</code></pre><p>You can also verify that Git recognizes it as a bare repository:</p><pre><code class="language-bash">git --git-dir=/path/to/project.git rev-parse --is-bare-repository
</code></pre><p>Expected result:</p><pre><code class="language-text">true
</code></pre><h2>Running on a NAS</h2><p>The script does not require a special NAS integration.</p><p>The important requirements are:</p><ul><li><p>the backup directory is mounted and writable</p></li><li><p>Git, curl, jq and SSH are available</p></li><li><p>the user running the task has access to the SSH key</p></li><li><p>the token file is available in that user's home directory</p></li></ul><p>For Synology DSM, the script can be executed through <strong>Task Scheduler</strong> after the manual first run has been verified.</p><p>See:</p><p><strong><a href="https://chatgpt.com/c/Scheduling">Scheduling</a></strong></p><h2>File layout</h2><p>A typical installation may look like:</p><pre><code class="language-text">~/github-mirror-backup/
└── github-backup.sh

~/.config/github/
└── token

~/.ssh/
├── id_ed25519
└── id_ed25519.pub

/backup/github/
├── repository-a.git/
├── repository-b.git/
└── _logs/
    └── github-backup-YYYY-MM-DD_HH-MM-SS.log
</code></pre><p>The script itself does not need to be located inside the backup directory.</p><p>Keeping the script separate from the backup data makes upgrades and repository management easier.</p><h2>Updating the script</h2><p>If the project was installed using Git:</p><pre><code class="language-bash">cd github-mirror-backup
git pull
</code></pre><p>Review any configuration changes before running the updated version.</p><p>The backup repositories themselves are not modified by updating the script.</p><h2>First-run checklist</h2><p>Before scheduling the backup, verify:</p><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> Required commands are installed</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> GitHub API token exists</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Token permissions are sufficient</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> SSH authentication works</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Backup destination is writable</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Script is executable</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> First manual backup completed</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Failed repositories, if any, have been investigated</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Backup directory contains the expected mirrors</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Logs are being created</p></li></ul><p>Once the manual backup works correctly, the script is ready to be scheduled.</p></body></html><!--EndFragment-->
</body>
</html># Installation

GitHub Mirror Backup is designed to run on Linux servers, NAS systems and other always-on machines.

The installation consists of four basic steps:

1. Install the required tools
2. Copy the script
3. Configure GitHub authentication
4. Run the first backup

## Requirements

The following commands must be available:

```text id="m2j7v8"
bash
git
curl
jq
ssh
```

The script requires **Bash 4.4 or newer** because it uses associative arrays.

Check the installed versions:

```bash id="k2i6zj"
bash --version
git --version
curl --version
jq --version
ssh -V
```

## Install dependencies

On Debian/Ubuntu:

```bash id="4n8p2c"
sudo apt update
sudo apt install git curl jq openssh-client
```

On Arch Linux:

```bash id="z0d7hv"
sudo pacman -S git curl jq openssh
```

On other Linux distributions, install the equivalent packages using the distribution's package manager.

> On NAS systems, some of these packages may already be installed or provided by the NAS package manager.

## Download the script

Clone the project:

```bash id="7l1qf4"
git clone https://github.com/USERNAME/github-mirror-backup.git
cd github-mirror-backup
```

Alternatively, download `github-backup.sh` directly from the repository.

Make it executable:

```bash id="p8r6wk"
chmod +x github-backup.sh
```

## Configure the backup destination

Open the script:

```bash id="4x7q3b"
nano github-backup.sh
```

Find:

```bash id="t3j8w1"
BASE="/volume1/Archivum"
```

Change it to the desired backup location.

For example:

```bash id="r5e2n9"
BASE="/srv/backups/github"
```

The destination must be writable by the user running the script.

The script automatically creates the `_logs` directory.

## Configure GitHub authentication

Follow the instructions in:

**[[GitHub Authentication](https://chatgpt.com/c/GitHub-Authentication)](GitHub-Authentication)**

You need both:

* a GitHub Personal Access Token for repository discovery
* an SSH key with access to the repositories

The token should be stored at:

```text id="h6y1pf"
~/.config/github/token
```

## Verify SSH

Before running the backup, test GitHub SSH authentication:

```bash id="q4x8cs"
ssh -T git@github.com
```

A successful authentication should look similar to:

```text id="v5k2dm"
Hi USERNAME! You've successfully authenticated, but GitHub does not provide shell access.
```

If this fails, fix SSH authentication before continuing.

## Verify the token

Make sure the token file exists:

```bash id="e1v6hs"
ls -l ~/.config/github/token
```

Recommended permissions:

```bash id="j9c4ya"
chmod 600 ~/.config/github/token
```

## Run the first backup

Start the script manually:

```bash id="s7d3ke"
./github-backup.sh
```

The script will:

```text id="q8w2nm"
SYSTEM CHECK
     ↓
GITHUB API
     ↓
GITHUB SSH
     ↓
REPOSITORY DISCOVERY
     ↓
MIRRORING
     ↓
SUMMARY
```

The first run may take significantly longer than later runs because every repository has to be mirrored for the first time.

For a large GitHub account, this can generate considerable disk, network and CPU activity.

## Expected output

A successful run ends with:

```text id="c3v9ka"
✓ COMPLETED SUCCESSFULLY
```

If some repositories could not be backed up:

```text id="p2m6xr"
✗ COMPLETED WITH 1 ERROR(S)
```

The script continues processing other repositories when an individual repository fails.

The exit code can be checked with:

```bash id="h8w1qt"
echo $?
```

Possible values:

| Code | Meaning                                 |
| ---: | --------------------------------------- |
|  `0` | Everything completed successfully       |
|  `1` | Backup completed with repository errors |
|  `2` | Fatal error                             |

## Check the backup

After the first run:

```bash id="a4q7fs"
ls -lah "$BASE"
```

A mirror should look like:

```text id="u9n3vx"
project-a.git/
project-b.git/
project-c.git/
```

These are **bare Git repositories**. They intentionally do not contain a normal working directory.

To inspect a mirror:

```bash id="j4f7bz"
git --git-dir=/path/to/project.git show-ref
```

You can also verify that Git recognizes it as a bare repository:

```bash id="s1k6we"
git --git-dir=/path/to/project.git rev-parse --is-bare-repository
```

Expected result:

```text id="e7r2nc"
true
```

## Running on a NAS

The script does not require a special NAS integration.

The important requirements are:

* the backup directory is mounted and writable
* Git, curl, jq and SSH are available
* the user running the task has access to the SSH key
* the token file is available in that user's home directory

For Synology DSM, the script can be executed through **Task Scheduler** after the manual first run has been verified.

See:

**[[Scheduling](https://chatgpt.com/c/Scheduling)](Scheduling)**

## File layout

A typical installation may look like:

```text id="f6q2wr"
~/github-mirror-backup/
└── github-backup.sh

~/.config/github/
└── token

~/.ssh/
├── id_ed25519
└── id_ed25519.pub

/backup/github/
├── repository-a.git/
├── repository-b.git/
└── _logs/
    └── github-backup-YYYY-MM-DD_HH-MM-SS.log
```

The script itself does not need to be located inside the backup directory.

Keeping the script separate from the backup data makes upgrades and repository management easier.

## Updating the script

If the project was installed using Git:

```bash id="d3k8mf"
cd github-mirror-backup
git pull
```

Review any configuration changes before running the updated version.

The backup repositories themselves are not modified by updating the script.

## First-run checklist

Before scheduling the backup, verify:

* [ ] Required commands are installed
* [ ] GitHub API token exists
* [ ] Token permissions are sufficient
* [ ] SSH authentication works
* [ ] Backup destination is writable
* [ ] Script is executable
* [ ] First manual backup completed
* [ ] Failed repositories, if any, have been investigated
* [ ] Backup directory contains the expected mirrors
* [ ] Logs are being created

Once the manual backup works correctly, the script is ready to be scheduled.