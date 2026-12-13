
```bash
apt update
apt install curl
```

install-postgre-repo :

```bash
#!/usr/bin/bash
set -Eeuf -o pipefail
shopt -s inherit_errexit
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
apt update
```

list-postgre-packages :

```bash
#!/usr/bin/bash
set -Eeuf -o pipefail
shopt -s inherit_errexit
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
postgre_srv_apt_meta_pkg_name='postgresql'
postgre_srv_apt_meta_pkg_regex='^postgresql-[0-9]+$'
postgre_srv_meta_pkg_deps_list=()
apt::get_meta_pkg_deps $postgre_srv_apt_meta_pkg_name $postgre_apt_repo_sut_name postgre_srv_meta_pkg_deps_list
for this_dep_name in "${postgre_srv_meta_pkg_deps_list[@]}"
do
	if [[ $this_dep_name =~ $postgre_srv_apt_meta_pkg_regex ]] 
	then
		printf '%s\n' $this_dep_name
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
		printf '%s\n' $this_dep_name
		break
	fi
done
```





























hostname:port:database:username:password

export PGPASSFILE






#!/usr/bin/bash
set -Eeuf -o pipefail
shopt -s inherit_errexit
postgre::is_name_valid() {
	(( $# == 1 ))
	local postgre_name=$1
	postgre_name_regex='^[A-Za-z_]*$'
	[[ $postgre_name =~ $postgre_name_regex ]]
}
postgre::is_pass_valid() {
	(( $# == 1 ))
	local -n postgre_pass_ref=$1
	postgre_pass_regex='^[a-zA-Z0-9]*$'
	[[ $postgre_pass_ref =~ $postgre_pass_regex ]]
}
postgres_super_user_name='postgres'
postgres_main_db_name='postgres'
postgre::is_name_valid $postgre_db_name
postgre::is_name_valid $postgre_db_user
postgre::is_pass_valid postgre_db_pass
psql --no-psqlrc -v ON_ERROR_STOP=1 --username=$postgres_super_user_name --dbname=$postgres_main_db_name <<-EOSQL
	BEGIN ;
	CREATE ROLE "$postgre_db_user" WITH LOGIN PASSWORD '${postgre_db_pass}' ;
	COMMIT ;
	CREATE DATABASE "$postgre_db_name" OWNER "$postgre_db_user" ;
EOSQL





solutions :

1. running script under postgres user 

sudo -u postgres

2.tmpfs pass file :



file 600
dir 700




TMPDIR_SECURE=$(mktemp -d)
PGPASSFILE_PATH="$TMPDIR_SECURE/pgpass"
touch $PGPASSFILE_PATH
chmod 600 "$PGPASSFILE_PATH"

cleanup() {
    rm -f "${PGPASSFILE_PATH:-}" 2>/dev/null || true
    rmdir "${TMPDIR_SECURE:-}" 2>/dev/null || true
}
trap cleanup EXIT INT TERM

printf '*:*:*:%s:%s\n' "$postgres_super_user_name" "$pg_super_pass" >> "$PGPASSFILE_PATH"

printf '*:*:*:%s:%s\n' "$postgre_db_user" "$postgre_db_pass" >> "$PGPASSFILE_PATH"

export PGPASSFILE="$PGPASSFILE_PATH"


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












