

psql.bash :

declare -r PSQL_ADMN_USER_NAME='postgres'
declare -r PSQL_MAIN_DB_NAME='postgres'
declare -r PSQL_SERV_IP_LOCL='127.0.0.1'
declare -r PSQL_SERV_PORT='5432'
declare -r PSQL_PASS_FILE_MODE='600'
declare -r PSQL_CONN_TOUT='5'

psql::calc_admn_user_pass() {
	(( $# == 2 ))
	local sudo_user_pass_var=$1
	local psql_user_pass_var=$2
	psql::calc_user_name_pass $sudo_user_pass_var $psql_user_pass_var PSQL_SUPR_USER_NAME
}

psql::cret_trns_user_pass_file() {
	(( $# == 5 ))
	local -n psql_trns_tmp_pref_ref=$1
	local psql_trns_user_pass_var=$2
	local -n psql_trns_user_pass_ref=$2
	local -n psql_trns_user_pass_file_path_ref=$3
	local -n psql_trns_user_name_ref=$4
	local -n psql_trns_user_db_name_ref=$5
	[[ -d $psql_trns_tmp_pref_ref ]]
	declare -F crpt::is_str_b64_url >/dev/null
	crpt::is_str_b64_url $psql_trns_user_pass_var
	local psql_trns_user_pass_file_path_var
	local psql_trns_user_pass_file_path_var="${psql_trns_tmp_pref_ref}/.pgpass"
	touch $psql_trns_user_pass_file_path_var
	chmod $PSQL_PASS_FILE_MODE $psql_trns_user_pass_file_path_var
	printf '*:*:%s:%s:%s\n' $psql_trns_user_db_name_ref $psql_trns_user_name_ref $psql_trns_user_pass_ref > $psql_trns_user_pass_file_path_var
	psql_trns_user_pass_file_path_ref=$psql_trns_user_pass_file_path_var
}

psql::cret_trns_admn_user_pass_file() {
	(( $# == 3 ))
	local psql_trns_tmp_pref_var=$1
	local psql_trns_user_pass_var=$2
	local psql_trns_user_pass_file_path_var=$3
	psql::cret_trns_user_pass_file $psql_trns_tmp_pref_var $psql_trns_user_pass_var $psql_trns_user_pass_file_path_var PSQL_SUPR_USER_NAME PSQL_MAIN_DB_NAME
}

psql::cert_trns_qury_file() {
	(( $# == 3 ))
	local -n psql_trns_tmp_pref_ref=$1
	local -n psql_trns_qury_file_ref=$2
	local -n psql_trns_qury_file_path_ref=$3
	[[ -d $psql_trns_tmp_pref_ref ]]
	local psql_trns_qury_file_mode_var='600'
	local psql_trns_qury_file_path_var
	local psql_trns_qury_file_path_var="${psql_trns_tmp_pref_ref}/query.sql"
	touch $psql_trns_qury_file_path_var
	chmod $psql_trns_qury_file_mode_var $psql_trns_qury_file_path_var
	printf '%s' "$psql_trns_qury_file_ref" > $psql_trns_qury_file_path_var
	psql_trns_qury_file_path_ref=$psql_trns_qury_file_path_var
}

psql::run_trns() {
	(( $# == 7 ))
	local -n psql_trns_serv_ip_ref=$1
	local -n psql_trns_serv_port_ref=$2
	local -n psql_trns_db_name_ref=$3
	local -n psql_trns_user_name_ref=$4
	local -n psql_trns_user_pass_file_path_ref=$5
	local -n psql_trns_qury_file_path_ref=$6
	local -n psql_trns_qury_resp_ref=$7
	[[ -f $psql_trns_user_pass_file_path_ref ]]
	[[ -f $psql_trns_qury_file_path_ref ]]
	export PGPASSFILE=$psql_trns_user_pass_file_path_ref
	export PGCONNECT_TIMEOUT=$PSQL_CONN_TOUT
	psql_trns_qury_resp_ref=$(psql --quiet --no-password --no-psqlrc --no-align --tuples-only -v ON_ERROR_STOP=1 --host=$psql_trns_serv_ip_ref --port=$psql_trns_serv_port_ref --dbname=$psql_trns_db_name_ref --username=$psql_trns_user_name_ref --file=$psql_trns_qury_file_path_ref)
}



create-user.sh :

script_exit_trap() {
	declare -p postgre_trns_tmp_pref &>/dev/null || return
	[[ ! -d $postgre_trns_tmp_pref ]] || rm --recursive --force $postgre_trns_tmp_pref
}
trap script_exit_trap EXIT
trap 'exit 130' INT
trap 'exit 143' TERM

declare psql_trns_tmp_pref
psql_trns_tmp_pref=$(mktemp --directory)

declare psql_supr_user_pass
psql::calc_admn_user_pass sudo_user_pass psql_supr_user_pass
declare psql_admn_pass_file_path
psql::cret_trns_admn_user_pass_file psql_trns_tmp_pref psql_supr_user_pass psql_admn_pass_file_path

declare psql_cert_user_query_file_path
psql::cert_trns_qury_file psql_trns_tmp_pref psql_cert_user_query_file psql_cert_user_query_file_path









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


