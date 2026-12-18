









Create `get-postgres-version` :

-c 'SHOW server_version_num'



Create `create-postgre-database.sh` :

```bash
#!/usr/bin/bash
set -Eeuf -o pipefail
shopt -s inherit_errexit
script_error_trap() {
    local script_exit_code=$1 script_line_number=$2 script_bash_command=$3
    printf 'Error : Line %s : %s [ %s ]\n' $script_line_number "$script_bash_command" $script_exit_code >&2
}
trap 'script_error_trap $? $LINENO "$BASH_COMMAND"' ERR
script_exit_trap() {
	declare -p postgre_trns_tmp_pref &>/dev/null || return
	[[ ! -d $postgre_trns_tmp_pref ]] || rm --recursive --force $postgre_trns_tmp_pref
}
trap script_exit_trap EXIT
trap 'exit 130' INT
trap 'exit 143' TERM


postgre_supr_user_name='postgres'
postgre_main_db_name='postgres'
postgre_def_port='5432'
postgre_supr_user_pass_file_mode='600'
root_user_prmt='Enter Root User Password : '
bash::prmt_sec root_user_pass root_user_prmt crypto::is_str_asc
postgre_supr_user_iden_name="postgre_user_${postgre_supr_user_name}"
crypto::calc_iden_name_pass postgre_supr_user_iden_name root_user_pass postgre_supr_user_pass
postgre_db_prmt='Enter PostgreSQL New Database Name : '
bash::prmt_data postgre_db_name postgre_db_prmt postgre::is_name_vald
```


postgre_db_prmt='Enter PostgreSQL Database Name : '
bash::prmt_data postgre_db_name postgre_db_prmt postgre::is_name_vald



CREATE DATABASE "$psql_db_name" OWNER "$psql_user_name" ;




```bash
bash create-postgres-database.sh

```





postgresql.conf :

password_encryption = 'scram-sha-256'








sysd::ensu_svc_conf_appl() {}

systemctl is-active --quiet $proc_hide_svc_name || systemctl start $proc_hide_svc_name

list postgre databases
list postgre users


sql commands are seperated with ( ; )
psql meta commands are seperated by line or backslash ( \ )
\psql_meta_verb args...
psql :var_name -> value
meta commands \\ sql commands


PGCONNECT_TIMEOUT || connect_timeout ( 3 )
PGSSLMODE || sslmode ( disable )
PGHOST || host || --host=  || ( $postgre_db_addr )
PGREQUIREAUTH || require_auth ( scram-sha-256 )
PGDATABASE || || --dbname= || $postgre_db_name
PGPORT || || --port= || $postgre_db_port
PGUSER || || --username= || $postgre_db_user_name
PGPASSFILE || passfile || --no-password ( .pgpass file path )
PGAPPNAME || application_name ( app_name )

literal password : PGPASSWORD
interactive password : --password

PGSYSCONFDIR : pg_service.conf file path ???????


