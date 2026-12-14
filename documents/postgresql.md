
Create `enable-process-isolation.sh` :

```bash
#!/usr/bin/bash
set -Eeuf -o pipefail
shopt -s inherit_errexit
script_error_trap() {
    local script_exit_code=$1 script_line_number=$2 script_bash_command=$3
    printf 'Error : Line %s : %s [ %s ]\n' $script_line_number "$script_bash_command" $script_exit_code >&2
}
trap 'script_error_trap $? $LINENO "$BASH_COMMAND"' ERR
proc_hide_grp_name='proc-hide'
groupadd --force $proc_hide_grp_name || groupadd --system $proc_hide_grp_name
proc_hide_grp_ent_line=$(getent group $proc_hide_grp_name)
IFS=':' read -r _ _ proc_hide_grp_id _ <<< "$proc_hide_grp_ent_line"
proc_path_def_mnt_opts=$(findmnt --noheadings --output OPTIONS --mountpoint /proc)
proc_path_new_mnt_opts="remount,${proc_path_def_mnt_opts},hidepid=1,gid=${proc_hide_grp_id}"
IFS='' read -r -d $'\x1c' sysd_svc_proc_hide_unit_file <<-EOF
	[Unit]
	Description=Restrict access to other users process environment variables and cli options
	DefaultDependencies=no
	After=local-fs.target systemd-remount-fs.service
	Before=basic.target
	
	[Service]
	Type=oneshot
	ExecStart=/usr/bin/mount --types proc --options $proc_path_new_mnt_opts proc /proc
	RemainAfterExit=yes
	
	[Install]
	WantedBy=basic.target
$(printf '\x1c')
EOF
proc_hide_svc_name='proc-hide.service'
sysd_svc_pref='/etc/systemd/system'
sysd_svc_proc_hide_unit_path="${sysd_svc_pref}/${proc_hide_svc_name}"
printf '%s' "$sysd_svc_proc_hide_unit_file" > $sysd_svc_proc_hide_unit_path
systemctl daemon-reload
systemctl is-enabled --quiet $proc_hide_svc_name || systemctl enable $proc_hide_svc_name
IFS='' read -r -d $'\x1c' sysd_svc_logd_drpn_file <<-EOF
	[Service]
	SupplementaryGroups=$proc_hide_grp_name
$(printf '\x1c')
EOF
sysd_svc_logd_name='systemd-logind.service'
sysd_svc_logd_drpn_pref="/etc/systemd/system/${sysd_svc_logd_name}.d"
mkdir $sysd_svc_logd_drpn_pref
sysd_svc_logd_drpn_file_path="${sysd_svc_logd_drpn_pref}/${proc_hide_grp_name}.conf"
systemctl daemon-reload
```

```bash
bash enable-proc-isolation
systemctl reboot
```

```bash
apt update
apt install curl
```

Create `install-postgresql-repo.sh` :

```bash
#!/usr/bin/bash
set -Eeuf -o pipefail
shopt -s inherit_errexit
script_error_trap() {
    local script_exit_code=$1 script_line_number=$2 script_bash_command=$3
    printf 'Error : Line %s : %s [ %s ]\n' $script_line_number "$script_bash_command" $script_exit_code >&2
}
trap 'script_error_trap $? $LINENO "$BASH_COMMAND"' ERR
command -v curl >/dev/null
apt_repo_name='postgre'
apt_repo_key_url='https://www.postgresql.org/media/keys/ACCC4CF8.asc'
apt_repo_url='https://apt.postgresql.org/pub/repos/apt'
apt_repo_origin='apt.postgresql.org'
platform_dist_ver_name=$(source /etc/os-release && printf '%s\n' $VERSION_CODENAME)
apt_repo_sut_name="${platform_dist_ver_name}-pgdg"
apt_repo_comp_name='main'
apt_repo_key=$(curl --ipv4 --http2 --tlsv1.3 --silent --show-error --fail-with-body --connect-timeout 3 --location --url $apt_repo_key_url --compressed)
apt_keys_pref='/etc/apt/keyrings'
apt_repo_key_path="${apt_keys_pref}/${apt_repo_name}-archive-keyring.asc"
printf '%s\n' "$apt_repo_key" > $apt_repo_key_path
IFS= read -r -d $'\x1c' apt_repo_src_file <<-EOF
	Types: deb
	URIs: $apt_repo_url
	Suites: $apt_repo_sut_name
	Components: $apt_repo_comp_name
	Signed-By: $apt_repo_key_path
$(printf '\x1c')
EOF
apt_srcs_pref='/etc/apt/sources.list.d'
apt_repo_src_path="${apt_srcs_pref}/${apt_repo_name}.sources"
printf '%s' "$apt_repo_src_file" > $apt_repo_src_path
apt_prefs_pref='/etc/apt/preferences.d'
apt_repo_pref_path="${apt_prefs_pref}/${apt_repo_name}.pref"
IFS= read -r -d $'\x1c' apt_repo_pref_file <<-EOF
    Package: *
    Pin: origin $apt_repo_origin
    Pin-Priority: 900
$(printf '\x1c')
EOF
printf '%s' "$apt_repo_pref_file" > $apt_repo_pref_path
```

```bash
bash install-postgresql-repo.sh
apt update
```

Create `list-postgre-packages.sh` :

```bash
#!/usr/bin/bash
set -Eeuf -o pipefail
shopt -s inherit_errexit
script_error_trap() {
    local script_exit_code=$1 script_line_number=$2 script_bash_command=$3
    printf 'Error : Line %s : %s [ %s ]\n' $script_line_number "$script_bash_command" $script_exit_code >&2
}
trap 'script_error_trap $? $LINENO "$BASH_COMMAND"' ERR
apt::get_meta_pkg_deps() {
	(( $# == 3 ))
	local apt_meta_pkg_name=$1
	local apt_repo_sut_name=$2
	local -n apt_meta_pkg_deps_list=$3
	local apt_meta_pkg_relz_comb="${apt_meta_pkg_name}/${apt_repo_sut_name}"
	local apt_csh_out
	local -a apt_csh_lines_list
	local apt_csh_deps_line_regex='^[[:blank:]]*Depends:[[:blank:]]'
	apt-cache show $apt_meta_pkg_relz_comb 1>/dev/null
	apt_csh_out=$(apt-cache depends --no-pre-depends --no-recommends --no-suggests --no-conflicts --no-breaks --no-replaces --no-enhances $apt_meta_pkg_relz_comb)
	[[ -n $apt_csh_out ]]
	readarray -t apt_csh_lines_list <<< "$apt_csh_out"
	for this_out_line in "${apt_csh_lines_list[@]}"
	do
		[[ $this_out_line =~ $apt_csh_deps_line_regex ]] || continue
		read -r _ this_dep_name <<< "$this_out_line"
		[[ -n $this_dep_name ]]
		this_dep_name="${this_dep_name%%:*}"
		apt_meta_pkg_deps_list+=( $this_dep_name )
	done
}
platform_dist_ver_name=$(source /etc/os-release && printf '%s\n' $VERSION_CODENAME)
postgre_apt_repo_sut_name="${platform_dist_ver_name}-pgdg"
postgre_apt_real_pkgs_list=()
postgre_srv_apt_meta_pkg_name='postgresql'
postgre_srv_apt_meta_pkg_regex='^postgresql-[0-9]+$'
postgre_srv_meta_pkg_deps_list=()
apt::get_meta_pkg_deps $postgre_srv_apt_meta_pkg_name $postgre_apt_repo_sut_name postgre_srv_meta_pkg_deps_list
for this_dep_name in "${postgre_srv_meta_pkg_deps_list[@]}"
do
	if [[ $this_dep_name =~ $postgre_srv_apt_meta_pkg_regex ]] 
	then
		postgre_apt_real_pkgs_list+=( $this_dep_name )
		break
	fi
done
postgre_clt_apt_meta_pkg_name='postgresql-client'
postgre_clt_apt_meta_pkg_regex='^postgresql-client-[0-9]+$'
postgre_clt_meta_pkg_deps_list=()
apt::get_meta_pkg_deps $postgre_clt_apt_meta_pkg_name $postgre_apt_repo_sut_name postgre_clt_meta_pkg_deps_list
for this_dep_name in "${postgre_clt_meta_pkg_deps_list[@]}"
do
	if [[ $this_dep_name =~ $postgre_clt_apt_meta_pkg_regex ]] 
	then
		postgre_apt_real_pkgs_list+=( $this_dep_name )
		break
	fi
done
printf '%s\n' "${postgre_apt_real_pkgs_list[*]}"
```


```bash
apt install $(bash list-postgre-packages.sh)
apt install openssl
```

Create `create-postgres-database.sh` :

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
	declare -p postgre_trans_tmp_pref &>/dev/null || return
	[[ ! -d $postgre_trans_tmp_pref ]] || rm --recursive --force $postgre_trans_tmp_pref
}
trap script_exit_trap EXIT INT TERM
command -v openssl >/dev/null
bash::prom_user() {
	(( $# == 3 ))
	local -n prom_var_ref=$1
	local -n prom_str_ref=$2
	local -n prom_rgx_ref=$3
	while true
	do
		IFS= read -r -p "$prom_str_ref" prom_var_ref
		if [[ -n $prom_var_ref ]] && [[ $prom_var_ref =~ $prom_rgx_ref ]]
		then
			break
		fi
	done
}
bash::prom_user_sec() {
	(( $# == 3 ))
	local -n prom_var_ref=$1
	local -n prom_str_ref=$2
	local -n prom_rgx_ref=$3
	while true
	do
		IFS= read -r -s -p "$prom_str_ref" prom_var_ref
		printf '\n' >&2
		if [[ -n $prom_var_ref ]] && [[ $prom_var_ref =~ $prom_rgx_ref ]]
		then
			break
		fi
	done
}
postgre_super_user_name='postgres'
postgre_main_db_name='postgres'
postgre_pass_file_mode='600'
postgre_name_rgx='^[A-Za-z_]*$'
postgre_pass_rgx='^[A-Za-z0-9_-]+={0,2}$'
postgre_super_user_pass=''
postgre_super_user_pass_prom="Enter PostgreSQL Admin User Password : "
bash::prom_user_sec postgre_super_user_pass postgre_super_user_pass_prom postgre_pass_rgx
postgre_user_name=''
postgre_user_prom="Enter PostgreSQL Application User Name : "
bash::prom_user postgre_user_name postgre_user_prom postgre_name_rgx 
postgre_user_pass=''
postgre_user_pass_prom="Enter PostgreSQL Application User Password : "
bash::prom_user_sec postgre_user_pass postgre_user_pass_prom postgre_pass_rgx
postgre_db_name=''
postgre_db_name_prom="Enter PostgreSQL Application Database Name : "
bash::prom_user postgre_db_name postgre_db_name_prom postgre_name_rgx
postgre_trans_tmp_pref=$(mktemp --directory)
postgre_pass_file_tmp_path="${postgre_trans_tmp_pref}/.pgpass"
touch $postgre_pass_file_tmp_path
chmod $postgre_pass_file_mode $postgre_pass_file_tmp_path
printf '*:*:%s:%s:%s\n' $postgre_main_db_name $postgre_super_user_name $postgre_super_user_pass >> $postgre_pass_file_tmp_path
export PGPASSFILE=$postgre_pass_file_tmp_path
```








































sysd::ensu_svc_conf_appl() {}

systemctl is-active --quiet $proc_hide_svc_name || systemctl start $proc_hide_svc_name




sha256 base64 url encode for pass

base64 url padded



list postgre databases




create-

```bash






postgres_scram_salt_hex=$(openssl rand -hex 16)


postgre_scram_pass_hex=$(openssl kdf -keylen 32 -kdfopt digest:sha256 -kdfopt pass:$postgre_super_user_pass -kdfopt hexsalt:$postgres_scram_salt -kdfopt iter:4096 PBKDF2)

hexpass

def : hex stdout




SALTED_PW_B64=$( | openssl base64 -A)


SaltedPassword = PBKDF2‑HMAC‑SHA256( password , salt , iterations , keylen=32 )
ClientKey = HMAC( SaltedPassword , "Client Key" )
StoredKey = sha256( ClientKey )
ServerKey : Base64‑encoded HMAC( SaltedPassword , "Server Key" )



clit_key
stor_key
serv_key

"SCRAM-SHA-256\$4096:${postgre_scram_salt_b64}\$<StoredKey>:<ServerKey>"










postgres_scram_salt_b64=$(printf '%s' $postgres_scram_salt | openssl base64 -A)







```

























































psql --no-password --no-psqlrc -v ON_ERROR_STOP=1 --username=$postgres_super_user_name --dbname=$postgres_main_db_name <<-EOSQL
	BEGIN ;
	CREATE ROLE "$postgre_db_user" WITH LOGIN PASSWORD '${postgre_db_pass}' ;
	COMMIT ;
	CREATE DATABASE "$postgre_db_name" OWNER "$postgre_db_user" ;
EOSQL














psql --no-psqlrc -v ON_ERROR_STOP=1 --username="$postgres_super_user_name" --dbname="$postgres_main_db_name" <<-EOSQL
    BEGIN;
    CREATE ROLE "$postgre_db_user" WITH LOGIN;
    ALTER ROLE "$postgre_db_user" WITH PASSWORD '$postgre_db_pass';
    COMMIT;
    CREATE DATABASE "$postgre_db_name" OWNER "$postgre_db_user";
EOSQL
















--version
--list
--quiet




sql commands are seperated with ( ; )
psql meta commands are seperated by line or backslash ( \ )
\psql_meta_verb args...
psql :var_name -> value
meta commands \\ sql commands




important ::::

chmod 0600 .pgpass

.pgpass file format :

hostname:port:database:username:password





PGCONNECT_TIMEOUT || connect_timeout ( 3 )
PGSSLMODE || sslmode ( disable )
PGHOST || host || --host=  || ( $postgre_db_addr )
PGREQUIREAUTH || require_auth ( scram-sha-256 )
PGDATABASE || || --dbname= || $postgre_db_name
PGPORT || || --port= || $postgre_db_port
PGUSER || || --username= || $postgre_db_user_name
PGPASSFILE || passfile || --no-password ( .pgpass file path )
PGAPPNAME || application_name ( app_name )









PGSYSCONFDIR : pg_service.conf file path ???????

 



literal password : PGPASSWORD
interactive password : --password







--pset=key=value ( print format )








do single transaction


psql --file=<(printf '%s' "$var_name")












