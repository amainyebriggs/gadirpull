# Gadirpull

***Automated Server Management & Deployment Daemon***

Gadirpull is a production-grade, all-in-one server management and deployment daemon for Linux systems. It monitors, syncs, and deploys content from multiple sources — including Git repositories, local directories, and network shares — while continuously managing multiple projects simultaneously through a real-time web dashboard and a companion gadirpull CLI.

Beyond file sync and auto-deployment, Gadirpull functions as a full infrastructure control panel:

- Email server(Maddy mail server) — built-in mail handling for sending and receiving email, with full account, domain, and alias management.
- Database provisioning — configure and manage MySQL, MariaDB, PostgreSQL, SQLite, and MongoDB instances directly from the dashboard.

- Domain & SSL management — manage domains with automatic SSL via Let's Encrypt or ZeroSSL, plus support for manually importing custom/user-provided certificates.

- Proxy management — configure and manage reverse proxies including Traefik, Nginx, Apache, and HAProxy.
- Firewall management — define and enforce network access rules to secure the host and its services.
- Request logging — real-time visibility into incoming requests for monitoring and auditing.
- Software hub — install and manage software packages from the OS's native repositories without leaving the dashboard.
- User management — centralized control over accounts, roles, and permissions across the platform.
- OS configuration — tune system limits (open files, processes) and kernel/memory settings (sysctl) from safe, hardware-calculated values, root only.

### Installation


Choose the file for your processor: `amd64` for most servers, `arm64` for ARM. These links always get the latest version.

#### Curl

```
curl -fL -o gadirpull https://github.com/amainyebriggs/gadirpull/releases/latest/download/gadirpull_linux_amd64
sudo install -m 755 gadirpull /usr/bin/gadirpull
```

#### Wget

```
wget -O gadirpull https://github.com/amainyebriggs/gadirpull/releases/latest/download/gadirpull_linux_amd64
sudo install -m 755 gadirpull /usr/bin/gadirpull
```

Now `gadirpull` works in every folder. Check it with `gadirpull -help`.

####  First initialization      
#####  Step1 
  ```    
gadirpull -service # create the gadirpull as a service and start the gadirpull service on port 8445 or custom port   
```

#####  Step 2
  ```    
gadirpull -authsetup # create gadirpull users(create custom user with user "root" or select user "root" from the list of users and select password type, note account created by gadirpull are only for gadirpull usage and are not use in context of your OS management, only system users can use pam authentication) if you want to use web dashboard 
```


#####  Step 3(optional)
  ```    
If gadirpull is is not allowed by firewall allow it or install a proxy(nginx,haproy,apache2,traefik) then expose gadirpull via any of the proxy

gadirpull -manageproxy
```


#####  Step 3
  ```    
Login to gadirpull dashboard

```

## Usage steps with pictures

These steps take you from a new server to a running app with a domain. The names, passwords and domains in the pictures are examples.

| | |
|---|---|
| [1. First setup](#step-1-first-setup) | [9. Domain](#step-9-add-a-domain) |
| [2. Log in](#step-2-log-in) | [10. Proxy](#step-10-connect-the-domain-to-the-app) |
| [3. Add a repository](#step-3-add-a-repository) | [11. Database](#step-11-create-a-database) |
| [4. Manage a repository](#step-4-manage-a-repository) | [12. Route protect](#step-12-block-attackers) |
| [5. Updates and logs](#step-5-updates-and-logs) | [13. Firewall](#step-13-firewall) |
| [6. Backups](#step-6-go-back-to-a-backup) | [14. Users](#step-14-give-other-people-access) |
| [7. Local folders and conflicts](#step-7-local-folders-and-conflicts) | [15. Email](#step-15-email-accounts) |
| [8. App Health](#step-8-app-health) | [16. Logs, software, password, CLI](#step-16-logs-software-password-and-cli) |

### Step 1: First setup

Run this as root:

```
gadirpull -service
```

It first asks who may log in to the dashboard. Choose **Enter custom username**, type `root`, choose **Password** and type a password of 14 to 32 characters. The password is visible while you type it.

![First setup, login](screenshots/01-setup-login.png "First setup: the login")

Then it asks how the dashboard runs. For most servers these answers are good:

| Question | Answer |
|---|---|
| Admin email | your email address, for alerts and SSL |
| Where should the dashboard be accessible | `1` (127.0.0.1), it is the safest |
| Default port | `y` (8445) |
| Webhook endpoint | `y`, if GitHub or GitLab must tell gadirpull about new code |
| Email notifications | `y` or `n` |
| Start on boot | `y` |

![First setup, service](screenshots/02-setup-service.png "First setup: the service")

### Step 2: Log in

With `127.0.0.1` the dashboard can't be opened from outside. Open a tunnel from your own computer:

```
ssh -L 8445:127.0.0.1:8445 root@your-server
```

Leave it open and go to `http://127.0.0.1:8445` in your browser. To put the dashboard on its own domain later, run `gadirpull -manageproxy` on the server.

![Login](screenshots/03-login.png "Login")

After login you see the server: CPU, memory, storage and network.

![Server statistics](screenshots/04-server-statistics.png "Server statistics")

### Step 3: Add a repository

Open **Repositories**, click **Add Repo** and fill in the form.

![Add a repository](screenshots/05-add-repository.png "Add a repository")

| Field | What to put |
|---|---|
| Repository Type | Git, or a folder on this server or network |
| Repository URL / Path | the address of the repository |
| Authentication | only for a private repository: token, password or SSH key |
| Update Strategy | check every 60 seconds, or only when the webhook is called |
| Create as Service | tick it for an app that must keep running |
| Start Command | starts the app, for example `node server.js` |
| Build Command | runs after every update, for example `npm install` |
| Memory and CPU Limit | optional, for example `512M` and `1` |
| Protect Upload Paths | nothing can be executed in these folders |
| Encrypted Env Files | for example `.env`. The app reads it from `$CREDENTIALS_DIRECTORY/env` |

Every app gets its own limited Linux user, so it does not run as root.

The same from the command line. Go to the folder where the app must be first:

```
cd /var/www/apps
gadirpull -r https://github.com/your-name/shop.git -s -buildcmd "npm install" -startcmd "npm start"
```

![Add from the command line](screenshots/07-cli-add-repository.png "Add from the command line")

### Step 4: Manage a repository

Every repository has its own row with the port, domain, uptime and status.

![Repositories](screenshots/06-repositories.png "Repositories")

| Button | What it does |
|---|---|
| Pull | update now |
| Pause Pull | stop automatic updates |
| Restart / Stop Service | control the app |
| Backups | go back to an older version |
| Edit | change the commands, limits and files |
| Delete | remove the app and its service |
| View logs | what happened during updates and builds |

### Step 5: Updates and logs

Push new code to your branch. gadirpull gets it, runs the build command and restarts the app. If the build fails, the old version keeps running and the status shows the error.

Click **View logs** to see every build and restart.

![Repository logs](screenshots/08-repository-logs.png "Logs of a repository")

### Step 6: Go back to a backup

Click **Backups** and then **Restore** at the version you want. Automatic updates are paused after a restore, so the old version stays. Resume them in the row of the repository when you are ready.

![Backups](screenshots/09-backups.png "Backups")

### Step 7: Local folders and conflicts

gadirpull can also follow a normal folder on the server:

```
gadirpull -r file:///srv/site -s -startcmd "node server.js"
```

If a file was changed in your folder **and** on the server, nothing is overwritten. The app waits until you choose. A **Conflicts** button appears in the row of the repository.

![Conflict](screenshots/10-conflict.png "A file changed on both sides")

**View Diff** shows the lines that changed.

![Conflict lines](screenshots/11-conflict-diff.png "The lines that changed")

| Button | What it does |
|---|---|
| Keep Local | keeps the file on the server |
| Keep Remote | takes the file from your folder |
| Merge both | keeps both changes, when they are on different lines |

### Step 8: App Health

**App Health** shows if every app is running, with its uptime, port and domain.

![App Health](screenshots/12-app-health.png "App Health")

Click an app to see its CPU and memory live.

![App Health details](screenshots/13-app-health-details.png "CPU and memory of one app")

### Step 9: Add a domain

At your domain provider, point the domain to the IP of your server first (an A record). Then open **Domains** and click **Add Domain**.

![Add a domain](screenshots/14-add-domain.png "Add a domain")

Choose **SSL (Let's Encrypt/ZeroSSL)** for HTTPS, or click **Install SSL** later.

![Domains](screenshots/15-domains.png "Domains")

### Step 10: Connect the domain to the app

Install Nginx, Apache, Traefik or HAProxy in **Software hub** and make sure it is running. Then open **Proxies** and click **Create Proxy**. Choose the app, the proxy, **Root domain mode** and your domain.

![Create a proxy](screenshots/16-create-proxy.png "Create a proxy")

Your app is now open at `http://example.com/`.

![Proxies](screenshots/17-proxies.png "Proxies")

### Step 11: Create a database

Install MariaDB or PostgreSQL in **Software hub**. Then open **Database** and click **Create Database**.

![Create a database](screenshots/18-create-database.png "Create a database")

The result shows the connection details for your app. All databases are in the list.

![Databases](screenshots/19-databases.png "Databases")

Optional: **Database proxy** gives your app one address for a main database and its copies (replicas). After you create it, click **Start proxy**.

![Database proxy](screenshots/20-database-proxy.png "Database proxy")

### Step 12: Block attackers

**Route protect** blocks an IP address that gets too many errors from your app. It needs Fail2ban, which you can install in **Software hub**. Click **Create Route Protect**, choose the app and type the status codes.

![Create route protect](screenshots/21-create-route-protect.png "Create route protect")

![Route protect](screenshots/22-route-protect.png "Route protect")

### Step 13: Firewall

**Firewall** shows every port. Click **Deny** to close one. If you switch **Incoming** to deny everything, ports 80, 443, SSH, DNS and gadirpull stay open, so you don't lock yourself out.

![Firewall](screenshots/23-firewall.png "Firewall")

### Step 14: Give other people access

Open **User management**, click **Create User** and tick only what this person needs. Without the ticks **View all** and **Edit all**, a user only sees and changes the repositories they added.

![Create a user](screenshots/24-create-user.png "Create a user")

![Create a user with an allowance](screenshots/33-user-allowance.png "Max RAM / Max CPU allowance and App Health View all")

You can also give the user a **Max RAM** and **Max CPU** allowance — the total they may hand out across all their repositories. Leave it blank for unlimited. A user with an allowance must set a limit when they add a service repository, and the total of their repositories cannot go over what you gave them. The **App Health** permission has its own **View all** tick: without it a user sees only their own apps in App Health, with it they see every app.

Then choose how they log in: password, one-time codes, or their Linux account (PAM).

![Users](screenshots/25-users.png "Users")

### Step 15: Email accounts

Install the Maddy mail server in **Software hub** and add your domain in **Domains**. Then open **Email** and click **Create Email**. **View DNS Records** shows what to add at your domain provider.

![Create an email account](screenshots/26-create-email.png "Create an email account")

### Step 16: Logs, software, password and CLI

**Request logs** shows what an app prints. Choose the service and click **View Logs**, or **View Stream** to see it live.

![Request logs](screenshots/27-request-logs.png "Request logs")

**Software hub** installs and removes the programs gadirpull works with.

![Software hub](screenshots/28-software-hub.png "Software hub")

To change your password, or to switch to one-time codes, click your user icon at the top right and then **Change Password**.

![Change password](screenshots/29-account.png "Change the login")

On the command line, `gadirpull -list` shows all repositories:

![List](screenshots/30-cli-list.png "gadirpull -list")

`gadirpull -help` shows the topics, and `gadirpull -help proxy` explains one of them:

![Help](screenshots/31-cli-help.png "gadirpull -help")

![Help for one topic](screenshots/32-cli-help-proxy.png "gadirpull -help proxy")

## Features

### Email Server (Maddy)

- Built-in mail server powered by Maddy MTA for sending and receiving email

- Full domain, mailbox, and alias management via CLI or web dashboard

- Automatic maddy.conf generation and updates on account/domain changes

- Interactive account deletion with confirmation handling

- Cleanup of stale config entries when the last mailbox on a domain is removed

### Database Management

- Provision and manage MySQL, MariaDB, PostgreSQL, SQLite, and MongoDB

- Create one or multiple databases in a single command (comma-separated)

- Database user creation with scoped credentials

- Import existing databases

### Domain & SSL Management

- Add, list, and delete domains

- Automatic SSL certificate issuance and renewal (Let's Encrypt / ZeroSSL via certbot)

- Manual SSL import — bring your own fullchain and private key

- SSL removal and manual renewal on demand

### Proxy Management

- Configure and manage reverse proxies: Nginx, Apache, Traefik, HAProxy

- Root domain, sub-path, or catch-all routing modes

- Static file serving mode (serve directly instead of proxying to a backend)

- Static asset caching (30-day cache for CSS, JS, images, fonts, and more)

- Interactive wizard for exposing repositories or the gadirpull daemon itself via proxy

### Firewall Management

- Define and enforce network access rules for the host and its services

- Manage allowed/blocked ports and services from the dashboard or CLI

### Request Logging

- Real-time logging of incoming requests across managed services

- Searchable/filterable request history for monitoring and auditing

### Software Hub

- Install and manage software packages from the OS's native repositories

- Browse and search available packages directly from the dashboard

### User Management

- Centralized account, role, and permission control across the platform

- Per-user resource allowance — cap the total RAM and CPU a user may give to all their repositories (set in the web form or in `-authsetup`); a capped user must set a limit per service repo and cannot exceed the allowance, while root and uncapped users are unrestricted

- App Health "View all" permission — a user sees only their own apps in App Health unless granted View all

- Separate from OS-level users — gadirpull dashboard accounts are scoped to gadirpull only

- Supports PAM-based or password-based authentication (see `-authsetup`)

### Multi-Source Synchronization

- Git Repositories - HTTP/HTTPS with token/password, SSH with key authentication

- Local Directories - Watch any non-Git directory using file:// protocol

- NFS Shares - Mount and sync from NFS exports

- SMB/CIFS Shares - Windows/Samba file shares with authentication

- SSHFS - SSH File System mounts with key authentication

- FTP/FTPS - FTP servers with TLS support and fallback local copy

### Multi-User Isolation

- User-Based Repository Ownership - Each repository is tagged with the user who added it (AddedBy field). Only the original owner or root can view,list,find delete or update repository settings and actions via Cli or webdashboard, preventing unauthorized tampering in shared environments.

### Synchronization

- Configurable polling intervals (default 60 seconds)

- SHA256 file hashing for intelligent change detection

- Bidirectional conflict detection

- Multiple conflict types: modified\_both, deleted\_local, deleted\_remote, added\_both, dir\_file\_conflict

- Resolution options: keep\_local, keep\_remote, merge

- Interactive conflict resolution with file diff viewer

### Backup & Recovery

- Automatic ZIP backups before each sync operation

- Configurable retention (keep up to 10 backups per repository)

- One-click restore from any backup via web dashboard

- Specific backup version selection

- Backup metadata tracking (timestamps, sizes, branch info)

- Backup statistics per repository

### Build & Deployment

- Pre-commands (buildcmd) after successful sync (npm install, make install, composer install, etc. or use gadirpull-tester as internal tester eg, -buildcmd "gadirpull-tester node" this runns internal test for your node application . eg 2 -buildcmd "gadirpull-tester go:build" for internal testing and build release)

- Systemd service management (create, start, stop, restart)

- Command validation before service creation

- Working directory isolation for services

- Environment variable support

### Security

- PAM authentication for web dashboard login

- Session management with inactivity timeout (10 minutes)

- Session persistence across daemon restarts

- Rate limiting for login attempts (3 attempts per 1 minute)

- Command whitelisting - restrict service commands to allowed list

- Command blacklisting - prevent service from accessing certain commands(-disallowedcmd)

- Systemd-run isolation for build/start commands

- Systemd credential encryption for sensitive files

- ProtectSystem=strict for services (read-only root)

- Private /tmp for services

- Credential auto-cleanup on repository deletion

### Web Dashboard

- Real-time updates with Server-Sent Events (SSE)

- System metrics: CPU, memory, disk I/O, network

- Interactive Chart.js graphs for CPU and memory history

- Repository management: view, pull, pause, resume, delete

- Service control: start, stop, restart

- Automatic service port detection and display

- Backup management UI (browse, restore, delete)

- Conflict resolution UI with file diff viewer

- Side-by-side file diff for conflicts

- Per-repository action logs (clone, pull, buildcmd, restart, stop, start, restore)

- Search and filter repositories by name, path, or URL

- Dark/light theme toggle with system preference detection

- Session timeout warning

- Network and local access URL display

### Monitoring & Metrics

- CPU usage percentage, model, core count

- Memory total, used, free, usage percentage

- Per-partition storage usage

- Disk I/O: read/write MB/s, total bytes

- Network: download/upload MB/s, total bytes

- Process: uptime, goroutines, open files, CPU%, memory MB

- Pull statistics: totals, success rate, average time

- Recent pull history (last 100 pulls)

### Notifications

- SMTP email alerts

- TLS support for secure delivery

- Event types: pull, clone, resume, pause, buildcmd, delete, restore

- Status filtering: success only, failure only, or both

- Configurable event selection

- Test email verification

### Network Share Management

- Temporary mounts (unmount on daemon shutdown)

- Persistent mounts via systemd units or /etc/fstab

- Secure credential storage (0600 permissions)

- Automatic remount on daemon startup

- Unique mount point generation

- FTP fallback to local copy if curlftpfs unavailable

### Hardware limiting(memory,cpu)

- limit cpu and memory usage in service or restricted scope using -memlimit, -cpulimit

### OS Configuration (system limits & kernel tuning)

Root-only tab and CLI for tuning the host. gadirpull calculates safe values from the server's RAM, CPU cores and disk type, and refuses any value that would starve the OS. Every value must be a whole number inside a hardware-derived safe range (for example `nofile` >= 1024, `nproc` >= 512, `fs.file-max` <= 10% of RAM); files are backed up and rolled back if applying fails.

- **System limits** - open files (`nofile`) and processes (`nproc`), soft and hard. Written to `/etc/security/limits.conf` and as the systemd manager default (`DefaultLimitNOFILE` / `DefaultLimitNPROC`), so login sessions and services inherit them.

- **Kernel & memory tuning** - sysctl values written to `/etc/sysctl.d/99-gadirpull.conf` and applied live with `sysctl -p`: `fs.file-max`, `fs.aio-max-nr`, `net.core.somaxconn`, `net.core.netdev_max_backlog`, `net.netfilter.nf_conntrack_max`, `vm.min_free_kbytes`, `vm.dirty_background_ratio`, `vm.dirty_ratio`, `vm.swappiness`, `vm.vfs_cache_pressure`. A **Recommend from this server** button fills every field from the detected hardware; you can edit any value before saving.

- **Per-repo limits** - a repository's `-memlimit` / `-cpulimit` also set that service's `LimitNOFILE` (about 37,500 per GB of RAM) and `LimitNPROC` (cores x 8,192), capped at the system limits. A repository with no limit inherits the systemd default above.

Only root sees the tab and may use the flag; the dashboard applies only the command the change needs (`sysctl -p` for tuning, `systemctl daemon-reexec` for the systemd default, a per-service reload+restart for a repo's own limits).

- -osconfig \<key\> \<value\>
Set one OS Configuration value from the command line (root only). Keys: `nofilesoft`, `nofilehard`, `nprocsoft`, `nprochard`, or any sysctl key such as `vm.swappiness`.
Examples:
gadirpull -osconfig nofilesoft 200000
gadirpull -osconfig nprocsoft 65535
gadirpull -osconfig vm.swappiness 10
gadirpull -osconfig fs.file-max 800000

### Command Line Interface

## **Command  Description**

-r repo  Add repository 

-delete -r repo  Delete repository 

-list  List all tracked repositories 

-find repo  Find repository location 

-d  Start daemon with dashboard 

-service  Create/remove systemd daemon service 

-auth \<type\>  Authentication type (none/token/password/ssh) 

-token \<value\>  Token or password 

-user \<username\>  Username for HTTPS auth 

-sshkey \<path\>  SSH private key path 

-buildcmd \<cmd\>  Build command to execute after clone/update 

-startcmd \<cmd\>  Service start command 

-s  Create systemd service for repository 

-allowedcmd \<cmds\>  Comma-separated command whitelist 

-disallowedcmd \<cmds\>  Comma-separated command blacklist 

-authsetup            Interactive user login mode management (add/update/delete users with PAM or password base auth 


-noexecpath Comma-separated directories to block executions in directories (e.g., 'public,uploads,doc'). The app of the service can still write there. 

-memlimit \<limit\>     Memory limit for service (e.g., '512M', '1G', '2G'). Used with -s,-disallowedcmd,-allowedcmd flag. 

-cpulimit    CPU quota percentage (e.g., -cpulimit 1, -cpulimit 1.5 cpu limit 2, the float value represent your limit to apllication from total cpu logical cores). Used with -s,-disallowedcmd,allowedcmd flag 

-osconfig \<key\> \<value\>  Set a system limit or kernel/memory (sysctl) value (root only), e.g. -osconfig nofilesoft 200000 or -osconfig vm.swappiness 10. Validated against hardware-safe ranges. 

-envencrypt \<files\>  Encrypt files with systemd-creds -envunencrypt  Remove encrypted credentials -createfile text\\file  Create file in repository 

-filename \<name\>  Destination filename -text "\<content\>"  Inline content for text mode -file \<path\>  Source file for file mode 

-c \<seconds\>  Pull interval (default 60) or webhook -c webhook 
-b \<branches\>  Comma-separated branches 
-host \<addr\>  Gadirpull daemon listen address 
-port \<port\>  Gadirpull daemon listen port 


### **Internal Testing And Build**

- -buildcmd "gadirpull-tester"  
Internal test/build runner for gadirpull - Automatically detects and executes appropriate test/build commands for your programming language. 
Supported languages:node, node-yarn, node-pnpm, python, python-uv, go, rust, java, java-gradle, php, ruby, dotnet, elixir, swift, kotlin, dart, flutter, c, cpp 
Examples:  

Add repository with tester as build command 
gadirpull -r https://github.com/user/node-app.git -buildcmd "gadirpull-tester node" -startcmd "node server.js" -s 

Update existing repository
gadirpull -r /path/to/repo -buildcmd "gadirpull-tester node go" 

Block dangerous commands only (disallowedcmd): 
gadirpull -r https://github.com/user/app.git -buildcmd "gadirpull-tester node" -disallowedcmd "curl,wget,rm,chmod" 

Strict whitelist (allowedcmd):
gadirpull -r https://github.com/user/app.git -buildcmd "gadirpull-tester go" -allowedcmd "npm,node" 

Add a Node.js app with testing, building, and security 
gadirpull -r https://github.com/user/express-app.git -buildcmd "gadirpull-tester node:test node:build" -startcmd "node server.js" -allowedcmd "npm,node" -s -c webhook 

Test with internal build using(:build) 
gadirpull -r https://github.com/user/app.git -buildcmd "gadirpull-tester node:build" -startcmd "node server.js" -s 

Test with internal build using(:build) multi test and build 

gadirpull -r https://github.com/user/app.git -buildcmd "gadirpull-tester node:build go" -startcmd "node server.js" this will test and build for  node, test only for go  

gadirpull -r https://github.com/user/app.git -buildcmd "gadirpull-tester node:build go:build" -startcmd "node server.js" this will test and build for node and go  


Testing with custom command using(--) 

gadirpull -r https://github.com/user/app.git -buildcmd "gadirpull-tester node --npm install @latest" -startcmd "node server.js" this will test  and run custom command if test succeeds  

gadirpull -r https://github.com/user/app.git -buildcmd "gadirpull-tester node:build go:build --npm install @latest" -startcmd "node server.js" this will multi test and build, run custom command if test succeeds  


Run builds regardless of test or  build fail failures 
gadirpull-tester node:test node:build -- || true 

Issue: test/build command fails with exit code 

Solution: Check if build script exists in package.json,yarn.json,composer.json,etc. 
{
  "scripts": {
  "    "test": "your-build-command",
    "build": "your-build-command"
  }
} 

### **Reverse Proxy Configuration**

- -proxy \<type\>  
Setup reverse proxy server. Supported(requires, apache,nginx,traefik,haproxy installed): nginx, apache, traefik, haproxy.  
Examples:  
gadirpull -r repo -proxy nginx  
gadirpull -r repo -proxy apache  

- -proxydomain \<domain\>  
Domain name configuration:  
• example.com — Root domain mode (application or repo service or repo serve at http://example.com/)  
• example.com# — Sub-path mode (application or repo service or repo serve at http://example.com/repo-name/)  
• # — Catch-all mode (application or repo service or repo serve at http://YOUR\_IP/repo-name/ — recommended for multiple apps)  
• "" — Same as catch-all mode  
Default: # (catch-all mode)  

- -proxystaticpath \<path|indexes\>  
Serve static files instead of proxying to a backend service.  
• "index.html,index.php" — Serve from repo root with specified index files  
• /var/www/mysite — Serve from custom absolute path  
Examples:  
gadirpull -r repo url/file -proxystaticpath "index.html,index.htm,index.php"  

- -proxyssl \<mode\>  
Enable SSL/TLS encryption(requires certbot installed if you want to auto generate your own ssl certificate):  
• false — HTTP only (default)  
• true — Manual SSL certificates (place in /etc/\{nginx,apache2\}/ssl/domain/)  
• certbot — Auto-generate with Let's Encrypt (requires real domain)  
Examples:  
gadirpull -r repo -proxydomain example.com -proxyssl true  
gadirpull -r repo -proxydomain example.com -proxyssl certbot 

- -proxycache  
Enable static asset caching (30 days) for images, CSS, JS, fonts, etc.  
Cached extensions: .css, .js, .jpg, .png, .gif, .svg, .mp4, .pdf, .doc, .docx, .zip, .tar, and 30+ more.  
Example: gadirpull -r repo -proxy nginx -proxycache  

- -manageproxy  
Interactive wizard for proxy configuration management for exposing gadirpull-daemon or repository via a proxy(eg, for repo "gadirpull -r repo -manageproxy" then follow the wizard . for gadirpull daemon "gadirpull -manageproxy" then follow wizard)**

- -Example: gadirpull -r repo -manageproxy- for repo   

- -Example: gadirpull -manageproxy- for gadirpull daemon  

### File Operations

- Recursive directory copy with permission preservation

- 30-second interval change detection for non-Git directories

- SHA256 file hashing for change detection

- Merge of both changes when they are on different lines

- Binary file detection to prevent corrupt merges

- CreateFile feature with text or file mode

- Overwrite confirmation for interactive mode

### Repository Management

- Multi-branch tracking per repository

- Branch status: last status, check time, pull time, retry count

- Pause/resume syncing

- Automatic stashing of local changes before pull

- Force pull with reset --hard and clean -fd

- Git authentication injection into remote URLs

- SSH command customization with GIT\_SSH\_COMMAND

- Exponential backoff retry logic (5 retries, 5-60s backoff)

### System Integration

- Systemd daemon (gadirpull-daemon.service)

- Optional auto-start on boot

- Graceful shutdown with state saving (SIGINT, SIGTERM)

- Service state persistence across restarts

- Automatic restoration of previously running services

- Configuration directory: /etc/gadirpull/

- Credential directory: /etc/gadirpull/credentials/

- Backup directory: /etc/gadirpull/backups/

- JSON-based configuration (no external database)

### Error Handling

- Retry on transient errors (network, timeouts, SSL)

- Partial clone rollback on failure

- Backup restore if post-sync operations fail

- Conflict detection prevents data loss

- Graceful degradation (FTP fallback to local copy)

### Developer-Friendly Features

- No External Database - Uses JSON files for all configuration

- Simple Configuration - Human-readable JSON in /etc/gadirpull/repos.json

- Comprehensive Logging - Per-action logs with command output

- API Endpoints - REST-like endpoints for all operations

- Event Streaming - SSE for real-time UI updates

- Cross-Platform - runs on any Linux system


![](dashboard.png "dashboard")

```
##	Basic usage cli      
      
# Add a repository with default settings (main branch, 60s interval)      
gadirpull -r https://github.com/user/repo.git      
      
# Add with specific branch      
gadirpull -r https://github.com/user/repo.git -b develop      
      
# Add with multiple branches      
gadirpull -r https://github.com/user/repo.git -b main,develop,staging,feature-x      
      
# Add with custom pull interval (120 seconds)      
gadirpull -r https://github.com/user/repo.git -c 120      
      
# Add repository in specific directory (run from that directory)      
cd /var/www/ && gadirpull -r https://github.com/user/webapp.git      
      
# Add multiple repositories in different folders      
cd /home/user/projects      
gadirpull -r https://github.com/user/backend.git      
      
cd /var/services && gadirpull -r https://github.com/user/api-gateway.git      
      
##	Authentication Usage      
      
# HTTPS with GitHub Personal Access Token      
gadirpull -r https://github.com/user/private-repo.git -auth token -token ghp\_xxxxxxxxxxxx      
      
# HTTPS with username and password      
gadirpull -r https://gitlab.com/user/repo.git -auth password -user myusername -token mypassword      
      
# SSH with default key (~/.ssh/id\_rsa)      
gadirpull -r git@github.com:user/repo.git      
      
# SSH with custom private key      
gadirpull -r git@github.com:user/repo.git -auth ssh -sshkey /home/user/.ssh/deploy-key      
      
# SSH with custom key and specific branch      
gadirpull -r git@github.com:user/repo.git -auth ssh -sshkey /etc/ssh/repo-key -b production      
      
##	Service Management      
      
# Add repository with systemd service (auto-start on boot, auto-restart on failure)      
gadirpull -r https://github.com/user/node-app.git -s -startcmd "node server.js"      
      
# Add with service and custom interval      
gadirpull -r https://github.com/user/python-app.git -s -startcmd "python app.py" -c 30      
      
# Add Go service with build step      
gadirpull -r https://github.com/user/golang-api.git -s -startcmd "./api-server" -buildcmd "go build -o api-server"      
      
# Add Docker service      
gadirpull -r https://github.com/user/docker-app.git -s -startcmd "docker-compose up -d"      
      
# Add systemd service for a specific branch      
gadirpull -r https://github.com/user/app.git -b production -s -startcmd "/usr/bin/myapp --prod"      
      
# Update existing repo to add service      
gadirpull -r https://github.com/user/app.git -s -startcmd "node server.js"      
      
      
##	File Creation      
      
# Run build command after pull      
gadirpull -r https://github.com/user/app.git -buildcmd "make build"      
      
# Run multiple commands      
gadirpull -r https://github.com/user/app.git -buildcmd "npm install && npm run build"      
      
# Run with service restart      
gadirpull -r https://github.com/user/app.git -buildcmd "systemctl restart myapp"      
      
# Run database migrations after pull      
gadirpull -r https://github.com/user/app.git -buildcmd "python manage.py migrate"      
      
# Run tests after update (optional, can fail without stopping)      
gadirpull -r https://github.com/user/app.git -buildcmd "go test ./... || true"      
      
# Combine pre-startcmd with service management      
gadirpull -r https://github.com/user/webapp.git -s -startcmd "gunicorn app:app" -buildcmd "pip install -r requirements.txt"      
      
      
##	Repository Management      
      
# Delete a repository (removes files and service)      
gadirpull -r https://github.com/user/repo.git -delete      
      
# List all respository      
      
gadirpull -list # List all respository      
      
gadirpull -find https://github.com/user/repo.git #find a respository      
      

## Database Management:
  -db                   Database type: mariadb,mysql, postgresql, mongo, sqlite -db mysql or -db postgresql
  -dbname               Database name(s) to create (comma-separated for multiple databases) -dbname mydbname1,mydbname2,mydbname3
  -dbuser             	Database username to create -dbuser mydatabaseusername
  -dbpass               Database password for the user -dbpass mypassword
  -dbimport  

example > # gadirpull -db mariadb -dbname mydb -dbuser mydb -dbpass 12345678901234:123456789012345                                                                                                                               


##	Domain Management      
      
gadirpull -domain example.com # add domain      
gadirpull -domain example.com -delete # delete domain      
 
 gadirpull -domain example.com -proxyssl auto # auto ssl to  domain      
 gadirpull -domain example.com -proxyssl /path/to/folder # import own ssl, the folder has fullchain.pem and privkey.pem,  to  domain      

 gadirpull -domain example.com -proxyssl remove # remove ssl from  domain      

 gadirpull -domain example.com -proxyssl renew # renew domain ssl        
 gadirpull -domain list # list domains       


      
# Network share  and file      
      
# Network share with full deployment pipeline for Git Directories      
gadirpull -r smb://buildserver/releases -b main -buildcmd "npm ci && npm run build" -s -startcmd "node dist/server.js" -allowedcmd "node,npm,pm2"      
      
# Local directory watch with encrypted credentials      
gadirpull -r file:///etc/app/config -c 10 -b master -s -startcmd "./app" -envencrypt ".env,secrets.json"      
      
# NFS share with backup and restore      
gadirpull -r nfs://storage.local/database -c 10 -b dev -buildcmd "./validate.sh"      
      
# SSHFS with allowed commands restriction      
gadirpull -r sshfs://deployer@server.com/app -c 10 -b nightbuild -s -startcmd "gunicorn app:application" -allowedcmd "gunicorn,python,nginx"      
      
# FTP watch with build automation      
gadirpull -r ftp://updates.server.com/patches -c 10 -b master -buildcmd "./apply-patches.sh" -s -startcmd "systemctl reload service"      
      
      
# Watch and sync a local non-Git directory      
gadirpull -r file:///path/to/source/directory      
      
gadirpull -r file:///home/user/myapp -c 10 -b 13.x -c 10 -buildcmd "npm install"  -startcmd "npm start" -allowedcmd "node, npm"      
      
      
      
# Example: Watch application assets      
gadirpull -r file:///var/www/html/assets      
      
# With build command and service      
gadirpull -r file:///home/user/myapp -buildcmd "npm install" -s -startcmd "npm start"      
      
# With allowed commands restriction      
gadirpull -r file:///opt/app -s -startcmd "php artisan serve" -allowedcmd "php,node,npm"      
      
# Block network tools and dangerous commands      
gadirpull -r https://github.com/user/app.git -s -startcmd "npm start" -disallowedcmd "curl,wget,nc,ssh,rm,chmod"      
      
# Block package managers and compilers      
gadirpull -r file:///opt/app -s -startcmd "node server.js" -disallowedcmd "apt,dnf,yum,gcc,make"      
      
# Combine both allowed and disallowed (cannot be used for same binary)      
gadirpull -r https://github.c      
      
# Mount NFS share and block dangerous commands      
gadirpull -r nfs://192.168.1.100/exports/app -s -startcmd "python3 app.py" -disallowedcmd "curl,wget,nc,ssh"      
      
# SMB share with command restrictions      
gadirpull -r smb://server/share/app -s -startcmd "./start.sh" -allowedcmd "./start.sh,node" -disallowedcmd "rm,chmod,sudo"      
      
# Watch local directory and block network commands      
gadirpull -r file:///var/www/legacy-app -s -startcmd "apache2 -DFOREGROUND" -disallowedcmd "curl,wget,telnet,nc"      
      
# FTP mount with command restrictions      
gadirpull -r ftp://files.example.com/webapp -s -startcmd "node index.js" -disallowedcmd "curl,wget,ssh,scp"      
      
# This will FAIL with an error:Error: Command 'node' cannot be both allowed and disallowed      
gadirpull -r https://github.com/user/app.git -allowedcmd "node,npm" -disallowedcmd "node,curl"      
      
      
# Web applications (block network tools)      
-disallowedcmd "curl,wget,nc,telnet,ssh,scp,sftp"      
      
      
#Security      
# Database services (block shell access)      
-disallowedcmd "bash,sh,dash,zsh,su,sudo"      
      
# High-security environments (block everything except whitelist)      
-allowedcmd "/opt/app/bin/app" -disallowedcmd "curl,wget,nc,ssh,rm,chmod,chown,kill,pkill"      
      
# Development servers (block package managers to prevent tampering)      
-disallowedcmd "apt,apt-get,dnf,yum,pacman,dpkg,rpm"      
      
# With noexecpath restriction prevents directories from being executable this is good to prevent shell execution in  upload, public , document directories       
gadirpull -r https://github.com/user/app.git -s -startcmd "node server.js" -allowedcmd "node,npm" -noexecpath "public,uploads,tmp,storage"      
      
# Microservices (block process manipulation)      
-disallowedcmd "kill,pkill,killall,nohup,screen,tmux"      
      
# Basic NFS mount and sync      
gadirpull -r nfs://192.168.1.100/exported/path      
      
# NFS with specific export path      
gadirpull -r nfs://server.example.com/srv/nfs/share      
      
# NFS with authentication (if required)      
gadirpull -r nfs://server/share -user username -token password      
      
# NFS with persistent mount (systemd)      
# Will prompt: Choose  [1/2/3\]  select 2 for systemd persistent      
gadirpull -r nfs://192.168.1.100/exports/data      
      
# Basic SMB share (guest access)      
gadirpull -r smb://server/sharename      
      
# SMB with username and password      
gadirpull -r smb://192.168.1.50/shared -user myuser -token mypassword      
      
# CIFS protocol (alias for SMB)      
gadirpull -r cifs://server/documents -user domain\\\\user -token pass123      
      
# SMB with persistent mount via fstab      
# Will prompt: Choose  [1/2/3\]  select 3 for fstab persistent      
gadirpull -r smb://storage.local/files -user smbuser -token secret      
      
# SMB with build command      
gadirpull -r smb://buildserver/releases -buildcmd "make install" -s -startcmd "php serve"      
      
# Basic SSHFS with default SSH key (~/.ssh/id\_rsa)      
gadirpull -r sshfs://user@server.com/remote/path      
      
# SSHFS with specific SSH key      
gadirpull -r sshfs://user@192.168.1.100/var/www -sshkey /home/user/.ssh/deploy\_key      
      
# SSHFS with username in URL      
gadirpull -r sshfs://deployer@example.com/opt/apps      
      
# SSHFS with persistent systemd mount      
# Will prompt: Choose  [1/2/3\]  select 2 for systemd persistent      
gadirpull -r sshfs://git@github.com/user/repo.git -sshkey /root/.ssh/github\_key      
      
# SSHFS with build and service      
gadirpull -r sshfs://builder@buildserver.internal/builds -buildcmd "docker compose build" -s -startcmd "docker compose up"      
      
# Basic FTP (anonymous)      
gadirpull -r ftp://ftp.example.com/pub/files      
      
# FTP with username and password      
gadirpull -r ftp://example.com/uploads -user myuser -token mypassword      
      
# FTPS (FTP over TLS)      
gadirpull -r ftps://secure.server.com/data -user secureuser -token securepass      
      
# FTP with credentials in URL      
gadirpull -r ftp://user:pass@ftp.server.com/directory      
      
# FTP fallback mode (if curlftpfs not available)      
# Automatically uses local copy fallback      
gadirpull -r ftp://backup.server.com/archives      
      
# FTP with build command (for non-Git content)      
gadirpull -r ftp://assets.server.com/static -buildcmd "make && make install"
```

![](Screenshot_20260403_223815.png "gadirpull")

```
      
##	Daemon Management- Daemon can be used if gadirpull is not running as a systemd service       
      
# Start daemon in foreground (for testing)      
sudo gadirpull -d      
      
# Start daemon on specific network interface (local only - default)      
sudo gadirpull -d -host 127.0.0.1      
     
     
# Start daemon accessible from network (all interfaces)      
sudo gadirpull -d -host 0.0.0.0      
    
# Start daemon on specific port(Default:8445)      
sudo gadirpull -d -host 127.0.0.1  -port 3008

# Start daemon with custom folders config      
sudo gadirpull -d -f /etc/myconfig/folders.txt      
      
# Enable webhook API endpoint for the daemon and gadirpull must be started with a webhook daemon before a webhook repository can be added       
sudo gadirpull -d -webhook      
      
# Create systemd service (interactive)      
sudo gadirpull -service      
      
# Remove systemd service and config (interactive)      
sudo gadirpull -service      
      
# Check service status      
sudo systemctl status gadirpull-daemon      
      
# Restart daemon      
sudo systemctl restart gadirpull-daemon      
      
# View gadirpull daemon service logs      
sudo journalctl -u gadirpull-daemon -f      
      
# Stop daemon      
sudo systemctl stop gadirpull-daemon      
      
## Security-Command restriction##      
         
sudo gadirpull -r https://github.com/company/auth.git -s -startcmd "node server" -buildcmd "npm install && mkdir foldername" -allowedcmd "node,npm,mkdir" ## this only expose the service to the allowed commands      
sudo gadirpull -r https://github.com/company/auth.git -s -startcmd "node server" -buildcmd "npm install && mkdir foldername" -envencrypt "myfile.env,myfile.txt,myfile1.cert" ## encrypt files and only decrypt during runtome and send to memory then make it available via memory path to the os.env($CREDENTIALS\_DIRECTORY/yourfilename). This approach combines hardware locking, file system isolation, and memory protection      
      
    # DON'T allow dangerous wildcards      
-allowedcmd "\*"                    # Defeats the purpose      
      
# DON'T allow shell access      
-allowedcmd "sh,bash,dash"         # Allows arbitrary command execution      
      
# DON'T allow system modification      
-allowedcmd "systemctl,chmod,chown,useradd"      
          
##	Docker Microservices Stack      
      
# Service 1: API Gateway      
cd /opt/services && gadirpull -r https://github.com/company/gateway.git -s -startcmd "docker-compose up -d gateway"      
      
# Service 2: Auth Service        
gadirpull -r https://github.com/company/auth.git -s -startcmd "docker-compose up -d auth"      
      
# Service 3: Worker Service      
gadirpull -r https://github.com/company/worker.git -s -startcmd "docker-compose up -d worker"      
      
# Pull static site and reload nginx      
cd /var/www/html && gadirpull -r https://github.com/company/website.git -b main -buildcmd "chown -R www-data:www-data . && systemctl reload nginx"      
      
#	Auto-Deploy Node.js Application      
# Add repository with auto-restart      
      
cd /var/www && gadirpull -r https://github.com/company/webapp.git -b production -s -startcmd "node server.js" -buildcmd "npm install && npm run build" -createfile text -filename .env -text "NODE\_ENV=production\\nPORT=4000"      
        
#CI/CD Pipeline Integration      
      
# Build and test on pull      
gadirpull -r https://github.com/company/app.git -buildcmd "make test && make build && systemctl restart app" -createfile text -filename .version -text "v1.0.0"
```

