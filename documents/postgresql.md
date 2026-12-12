
```bash
apt update
apt install curl
```

install-postgres-repo :

```bash
#!/usr/bin/bash
set -Eeuf -o pipefail
shopt -s inherit_errexit
command -v curl >/dev/null
apt_repo_name='postgres'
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

list-postgres-packages :

```bash
#!/usr/bin/bash
set -Eeuf -o pipefail
shopt -s inherit_errexit
apt::get_meta_pkg_deps() {
	(( $# == 3 ))
	local apt_meta_pkg_name=$1
	local apt_repo_sut_name=$2
	local -n apt_meta_pkg_deps_list=$3
	apt_meta_pkg_relz_comb="${apt_meta_pkg_name}/${apt_repo_sut_name}"
	apt-cache show $apt_meta_pkg_name 1>/dev/null
	apt_csh_out=$(apt-cache depends --no-pre-depends --no-recommends --no-suggests --no-conflicts --no-breaks --no-replaces --no-enhances $apt_meta_pkg_relz_comb)
	[[ -n $apt_csh_out ]]
	readarray -t apt_csh_lines_list <<< "$apt_csh_out
	apt_csh_deps_line_regex='^[[:blank:]]*Depends:[[:blank:]]'
	for this_out_line in "${apt_csh_lines_list[@]}"
	do
		if [[ $this_out_line =~ $apt_csh_deps_line_regex ]]
		then
			read -r _ this_dep_name <<< "$this_out_line"
			[[ -n $this_dep_name ]]
			this_dep_name="${this_dep_name%%:*}"
			apt_meta_pkg_deps_list+=( $this_dep_name )
		fi
	done
}
platform_dist_ver_name=$(source /etc/os-release && printf '%s\n' $VERSION_CODENAME)
postgres_apt_repo_sut_name="${platform_dist_ver_name}-pgdg"
postgres_srv_apt_meta_pkg_name='postgresql'
postgres_srv_apt_meta_pkg_regex='postgresql-[0-9]+'
postgres_srv_meta_pkg_deps_list=()
apt::get_meta_pkg_dep $postgres_srv_apt_meta_pkg_name $postgres_apt_repo_sut_name postgres_srv_meta_pkg_deps_list
for this_dep_name in "$postgres_srv_meta_pkg_deps_list{[@]}"
do
	if [[ $this_dep_name =~ $postgres_srv_apt_meta_pkg_regex ]] 
	then
		printf '%s\n' $this_dep_name
		break
	fi
done
postgres_clt_apt_meta_pkg_name='postgresql-client'
postgres_clt_apt_meta_pkg_regex='postgresql-client-[0-9]+'
postgres_clt_meta_pkg_deps_list=()
apt::get_meta_pkg_dep $postgres_clt_apt_meta_pkg_name $postgres_apt_repo_sut_name postgres_clt_meta_pkg_deps_list
for this_dep_name in "$postgres_srv_meta_pkg_deps_list{[@]}"
do
	if [[ $this_dep_name =~ $postgres_clt_apt_meta_pkg_regex ]] 
	then
		printf '%s\n' $this_dep_name
		break
	fi
done
```

