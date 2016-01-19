#Install PostgreSQL from source Wiki
## What is it
This is set of scripts that should help assembly working PostgreSQL envirement for real production from sources.
I hope it speed up you in preparing PostgreSQL-system for stable life.
## How to use it
For start use it you should view config directory and change if you neen paths and versions of installed software.
Next step is choice of installed software in **pg_run_install.sh** file by comment or uncomment apropriate lines
After it run **pg_run_install.sh**. All uncomment scripts will be run.
Startup scripts you should copy from **init.d** folder
Configuration files of installed software you could find in etc directory. You should copy it to they locations on system.

## Components
### Dependencies and auxilary tools
* __libevent__ - requeried by __tmux__ and __pgbouncer__
* __tmux__ - IMHO best console terminal multiplexer
* __pgbouncer__ - Lightweight connection pooler for PostgreSQL
* __lsyncd__ - inotify syncing daemon

### Install order
1. __libevent__ - need only for auxilary tools
2. __tmux__ - must have for each nix admin
3. __PostgreSQL__
4. __pgbouncer__ - if you want pooling for your connections
5. __lsyncd__ - if you have single node (without replication) you not need it

I recommend to install __libevent__ and __tmux__ first.
__tmux__ is a powerfull terminal muliplexer that allow you to attach and to deattach to your session on server and use multiple window into it. It's highly recomended tool for any *NIX administrator.
After it other software could be installed from __PostgreSQL__.
