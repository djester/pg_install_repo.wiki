* ~~Split __pg_install.sh__ to 3 scripts: __pg_soft_install.sh__, __pg_user_create.sh__, __pg_db_init.sh__~~
* ~~Create pre-install postgres tasks scripts:~~
    * ~~create directories~~
    * ~~create postgres user~~
    * ~~create ssh-key pair~~
* ~~Add __sysctl.conf__, __limits.conf__ configuration~~
* ~~Add examples for __postgresql.conf__, __recovery.conf__, __pg_hba.conf__~~
* Add check on installed soft and created users to avoid twice scripts calls.
* ~~Add creation replica database user script.~~
* Add building log for all scripts
* Add check if DB was started before creation DB-objects