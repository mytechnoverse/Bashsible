
Create `enable-process-isolation.sh` :

```bash
#!/usr/bin/bash
set -Eeuf -o pipefail
shopt -s inherit_errexit
script_err_trap() {
	local script_exit_code=$1 script_line_num=$2 script_bash_cmd=$3
	printf 'Error : Line %s : %s [ %s ]\n' $script_line_num "$script_bash_cmd" $script_exit_code >&2
}
trap 'script_err_trap $? $LINENO "$BASH_COMMAND"' ERR
proc_hide_grp_name='proc-hide'
getent group $proc_hide_grp_name >/dev/null || groupadd --system $proc_hide_grp_name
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
IFS='' read -r -d $'\x1c' sysd_svc_logd_drpn_file <<-EOF
	[Service]
	SupplementaryGroups=$proc_hide_grp_name
$(printf '\x1c')
EOF
sysd_svc_logd_name='systemd-logind.service'
sysd_svc_logd_drpn_pref="/etc/systemd/system/${sysd_svc_logd_name}.d"
mkdir $sysd_svc_logd_drpn_pref
sysd_svc_logd_drpn_file_path="${sysd_svc_logd_drpn_pref}/${proc_hide_grp_name}.conf"
printf '%s' "$sysd_svc_logd_drpn_file" > $sysd_svc_logd_drpn_file_path
systemctl daemon-reload
systemctl restart $sysd_svc_logd_name
systemctl is-active --quiet $proc_hide_svc_name || systemctl start $proc_hide_svc_name
systemctl is-enabled --quiet $proc_hide_svc_name || systemctl enable $proc_hide_svc_name
```

```bash
bash enable-process-isolation.sh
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
script_err_trap() {
	local script_exit_code=$1 script_line_num=$2 script_bash_cmd=$3
	printf 'Error : Line %s : %s [ %s ]\n' $script_line_num "$script_bash_cmd" $script_exit_code >&2
}
trap 'script_err_trap $? $LINENO "$BASH_COMMAND"' ERR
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
	Pin: release o=$apt_repo_origin
	Pin-Priority: 900
$(printf '\x1c')
EOF
printf '%s' "$apt_repo_pref_file" > $apt_repo_pref_path
```

```bash
bash install-postgresql-repo.sh
apt update
```

Create `list-postgresql-packages.sh` :

```bash
#!/usr/bin/bash
set -Eeuf -o pipefail
shopt -s inherit_errexit
script_err_trap() {
	local script_exit_code=$1 script_line_num=$2 script_bash_cmd=$3
	printf 'Error : Line %s : %s [ %s ]\n' $script_line_num "$script_bash_cmd" $script_exit_code >&2
}
trap 'script_err_trap $? $LINENO "$BASH_COMMAND"' ERR
apt::get_meta_pkg_deps() {
	(( $# == 3 ))
	local apt_meta_pkg_name=$1
	local apt_repo_sut_name=$2
	local -n apt_meta_pkg_deps_list=$3
	local apt_meta_pkg_relz_comb="${apt_meta_pkg_name}/${apt_repo_sut_name}"
	local apt_csh_out
	local -a apt_csh_lines_list
	local apt_csh_deps_line_rgx='^[[:blank:]]*Depends:[[:blank:]]'
	apt-cache show $apt_meta_pkg_relz_comb 1>/dev/null
	apt_csh_out=$(apt-cache depends --no-pre-depends --no-recommends --no-suggests --no-conflicts --no-breaks --no-replaces --no-enhances $apt_meta_pkg_relz_comb)
	[[ -n $apt_csh_out ]]
	readarray -t apt_csh_lines_list <<< "$apt_csh_out"
	for this_out_line in "${apt_csh_lines_list[@]}"
	do
		[[ $this_out_line =~ $apt_csh_deps_line_rgx ]] || continue
		read -r _ this_dep_name <<< "$this_out_line"
		[[ -n $this_dep_name ]]
		this_dep_name="${this_dep_name%%:*}"
		apt_meta_pkg_deps_list+=( $this_dep_name )
	done
}
plat_dist_ver_name=$(source /etc/os-release && printf '%s\n' $VERSION_CODENAME)
psql_apt_repo_sut_name="${plat_dist_ver_name}-pgdg"
psql_apt_real_pkgs_list=()
psql_srv_apt_meta_pkg_name='postgresql'
psql_srv_apt_meta_pkg_regex='^postgresql-[0-9]+$'
psql_srv_meta_pkg_deps_list=()
apt::get_meta_pkg_deps $psql_srv_apt_meta_pkg_name $psql_apt_repo_sut_name psql_srv_meta_pkg_deps_list
for this_dep_name in "${psql_srv_meta_pkg_deps_list[@]}"
do
	if [[ $this_dep_name =~ $psql_srv_apt_meta_pkg_regex ]] 
	then
		psql_apt_real_pkgs_list+=( $this_dep_name )
		break
	fi
done
psql_clt_apt_meta_pkg_name='postgresql-client'
psql_clt_apt_meta_pkg_regex='^postgresql-client-[0-9]+$'
psql_clt_meta_pkg_deps_list=()
apt::get_meta_pkg_deps $psql_clt_apt_meta_pkg_name $psql_apt_repo_sut_name psql_clt_meta_pkg_deps_list
for this_dep_name in "${psql_clt_meta_pkg_deps_list[@]}"
do
	if [[ $this_dep_name =~ $psql_clt_apt_meta_pkg_regex ]] 
	then
		psql_apt_real_pkgs_list+=( $this_dep_name )
		break
	fi
done
printf '%s\n' "${psql_apt_real_pkgs_list[*]}"
```

```bash
apt install $(bash list-postgresql-packages.sh)
apt install openssl
```

Create `/usr/local/lib/bash.bash` :

```bash
bash::prmt_data() {
	(( $# == 3 ))
	local -n data_var_ref=$1
	local -n data_prmt_ref=$2
	local vald_func_name=$3
	while true
	do
		IFS= read -r -p "$data_prmt_ref" data_var_ref </dev/tty
		$vald_func_name data_var_ref && break
	done
}
bash::prmt_sec() {
	(( $# == 3 ))
	local -n sec_var_ref=$1
	local -n sec_prmt_ref=$2
	local vald_func_name=$3
	while true
	do
		IFS= read -r -s -p "$sec_prmt_ref" sec_var_ref </dev/tty
		printf '\n' >&2
		$vald_func_name sec_var_ref && break
	done
}
bash::prmt_sec_twic() {
	(( $# == 4 ))
	local -n sec_var_ref=$1
	local -n sec_frst_prmt_ref=$2
	local vald_func_name=$3
	local -n sec_scnd_prmt_ref=$4
	local sec_frst_atmt_var
	local sec_scnd_atmt_var
	while true
	do
		IFS= read -r -s -p "$sec_frst_prmt_ref" sec_frst_atmt_var </dev/tty
		printf '\n' >&2
		IFS= read -r -s -p "$sec_scnd_prmt_ref" sec_scnd_atmt_var </dev/tty
		printf '\n' >&2
		[[ $sec_frst_atmt_var == "$sec_scnd_atmt_var" ]] || continue
		$vald_func_name sec_frst_atmt_var && break
	done
	sec_var_ref="$sec_frst_atmt_var"
}
```

Create `/usr/local/lib/crpt.bash` :

```bash
crpt::is_proc_hide() {
	local crpt_proc_mnt_opts
	local crpt_proc_mnt_opts_list
	crpt_proc_mnt_opts=$(findmnt --noheadings --types proc --target /proc --output OPTIONS)
	IFS=, read -r -a crpt_proc_mnt_opts_list <<< "$crpt_proc_mnt_opts"
	local crpt_is_proc_hide=0
	local crpt_this_proc_mnt_opt
	for crpt_this_proc_mnt_opt in "${crpt_proc_mnt_opts_list[@]}"
	do
		[[ $crpt_this_proc_mnt_opt != 'hidepid=noaccess' ]] || {
			crpt_is_proc_hide=1
			break
		}
	done
	(( crpt_is_proc_hide ))
}
crpt::is_str_num_pos() {
	(( $# == 1 ))
	local -n crpt_str_num_pos_ref=$1
	[[ -n $crpt_str_num_pos_ref ]]
	local crpt_num_pos_rgx='^[1-9][0-9]*$'
	[[ $crpt_str_num_pos_ref =~ $crpt_num_pos_rgx ]]
}
crpt::is_str_asc() {
	(( $# == 1 ))
	local -n crpt_str_asc_ref=$1
	[[ -n $crpt_str_asc_ref ]]
	local LC_ALL=C
	local crpt_str_asc_rgx='^[!-~]+$'
	[[ $crpt_str_asc_ref =~ $crpt_str_asc_rgx ]]
}
crpt::prmt_sudo_user_pass() {
	(( $# == 1 ))
	local crpt_sudo_user_pass_var=$1
	local crpt_sudo_user_pass_frst_prmt='Enter Sudo User Password : '
	local crpt_sudo_user_pass_scnd_prmt='Enter Sudo User Password Again : '
	declare -F bash::prmt_sec_twic >/dev/null
	bash::prmt_sec_twic $crpt_sudo_user_pass_var crpt_sudo_user_pass_frst_prmt crpt::is_str_asc crpt_sudo_user_pass_scnd_prmt
}
crpt::is_str_hex() {
	(( $# == 1 ))
	local -n crpt_str_hex_ref=$1
	[[ -n $crpt_str_hex_ref ]]
	local crpt_str_hex_len=${#crpt_str_hex_ref}
	(( crpt_str_hex_len % 2 == 0 ))
	local crpt_str_hex_rgx='^[0-9a-fA-F]*$'
	[[ $crpt_str_hex_ref =~ $crpt_str_hex_rgx ]]
}
crpt::conv_asc_to_hex() {
	(( $# == 2 ))
	local -n crpt_str_asc_ref=$1
	local crpt_str_asc_var=$1
	local -n crpt_str_hex_ref=$2
	crpt::is_str_asc $crpt_str_asc_var
	local crpt_str_hex_val=''
	local crpt_str_asc_len=${#crpt_str_asc_ref}
	local crpt_str_asc_indx
	for(( crpt_str_asc_indx = 0 ; crpt_str_asc_indx < crpt_str_asc_len ; crpt_str_asc_indx++ ))
	do
		printf -v crpt_str_hex_val '%s%02x' "$crpt_str_hex_val" "'${crpt_str_asc_ref:crpt_str_asc_indx:1}"
	done
	crpt_str_hex_ref=$crpt_str_hex_val
}
crpt::echo_hex_to_bin() {
	(( $# == 1 ))
	local crpt_str_hex_var=$1
	local -n crpt_str_hex_ref=$1
	crpt::is_str_hex $crpt_str_hex_var
	printf '%b' "${crpt_str_hex_ref//??/\\x&}"
}
crpt::conv_hex_to_b64_std() {
	(( $# == 2 ))
	local crpt_str_hex_var=$1
	local -n crpt_str_hex_ref=$1
	local -n crpt_str_b64_std_ref=$2
	crpt::is_str_hex $crpt_str_hex_var
	crpt_str_b64_std_ref=$(printf '%b' "${crpt_str_hex_ref//??/\\x&}" | base64 --wrap=0)
}
crpt::is_str_b64_std() {
	(( $# == 1 ))
	local -n crpt_str_b64_std_ref=$1
	[[ -n $crpt_str_b64_std_ref ]]
	local crpt_str_b64_std_len=${#crpt_str_b64_std_ref}
	(( crpt_str_b64_std_len % 4 == 0 ))
	local crpt_str_b64_std_rgx='^[A-Za-z0-9+/]+={0,2}$'
	[[ $crpt_str_b64_std_ref =~ $crpt_str_b64_std_rgx ]]
}
crpt::is_str_b64_url() {
	(( $# == 1 ))
	local -n crpt_str_b64_url_ref=$1
	[[ -n $crpt_str_b64_url_ref ]]
	local crpt_str_b64_url_len=${#crpt_str_b64_url_ref}
	(( crpt_str_b64_url_len % 4 != 1 ))
	local crpt_str_b64_url_rgx='^[A-Za-z0-9_-]*$'
	[[ $crpt_str_b64_url_ref =~ $crpt_str_b64_url_rgx ]]
}
crpt::echo_b64_std_to_bin() {
	(( $# == 1 ))
	local crpt_str_b64_std_var=$1
	local -n crpt_str_b64_std_ref=$1
	crpt::is_str_b64_std $crpt_str_b64_std_var
	printf '%s' $crpt_str_b64_std_ref | base64 --decode
}
crpt::conv_b64_std_to_url() {
	(( $# == 2 ))
	local crpt_str_b64_std_var=$1
	local -n crpt_str_b64_std_ref=$1
	local -n crpt_str_b64_url_ref=$2
	crpt::is_str_b64_std $crpt_str_b64_std_var
	local crpt_str_b64_url_var
	crpt_str_b64_url_var=${crpt_str_b64_std_ref//+/-}
	crpt_str_b64_url_var=${crpt_str_b64_url_var//\//_}
	crpt_str_b64_url_ref=${crpt_str_b64_url_var//=/}
}
crpt::conv_hex_to_b64_url() {
	(( $# == 2 ))
	local crpt_hex_var=$1
	local crpt_b64_url_var=$1
	local crpt_b64_std_var
	crpt::conv_hex_to_b64_std $crpt_hex_var crpt_b64_std_var
	crpt::conv_b64_std_to_url crpt_b64_std_var crpt_b64_url_var
}
crpt::read_bin_echo_hmac_sha_256_code_hex() {
	(( $# == 1 ))
	local crpt_hmac_key_hex_var=$1
	local -n crpt_hmac_key_hex_ref=$1
	crpt::is_proc_hide
	crpt::is_str_hex $crpt_hmac_key_hex_var
	[[ ! -t 0 ]]
	local crpt_mac_cmd_out
	crpt_mac_cmd_out=$(openssl mac -digest SHA256 -macopt hexkey:$crpt_hmac_key_hex_ref HMAC)
	crpt_mac_cmd_out=${crpt_mac_cmd_out,,}
	printf '%s\n' $crpt_mac_cmd_out
}
crpt::calc_hmac_sha_256_data_asc_code_hex() {
	(( $# == 3 ))
	local crpt_hmac_data_asc_var=$1
	local -n crpt_hmac_data_asc_ref=$1
	local crpt_hmac_key_hex_var=$2
	local -n crpt_hmac_code_hex_ref=$3
	crpt::is_str_asc crpt_hmac_data_asc_var
	crpt_hmac_code_hex_ref=$(printf '%s' "$crpt_hmac_data_asc_ref" | crpt::read_bin_echo_hmac_sha_256_code_hex crpt_hmac_key_hex_var)
}
crpt::read_bin_echo_hash_sha_256_dgst_hex() {
	[[ ! -t 0 ]]
	local dgst_sha_256_hex_val
	dgst_sha_256_hex_val=$(openssl dgst -sha256 -hex)
	dgst_sha_256_hex_val=${dgst_sha_256_hex_val##* }
	dgst_sha_256_hex_val=${dgst_sha_256_hex_val,,}
	printf '%s\n' $dgst_sha_256_hex_val
}
crpt::calc_hash_sha_256_data_asc_dgst_hex() {
	(( $# == 2 ))
	local crpt_hash_sha_256_data_asc_var=$1
	local -n crpt_hash_sha_256_data_asc_ref=$1
	local -n crpt_hash_sha_256_dgst_hex_ref=$2
	crpt::is_str_asc $crpt_hash_sha_256_data_asc_var
	crpt_hash_sha_256_dgst_hex_ref=$(printf '%s' "$crpt_hash_sha_256_data_asc_ref" | crpt::read_bin_echo_hash_sha_256_dgst_hex)	
}
crpt::calc_hash_sha_256_data_hex_std_dgst_hex() {
	(( $# == 2 ))
	local crpt_hash_sha_256_data_hex_var=$1
	local -n crpt_hash_sha_256_dgst_hex_ref=$2
	crpt::is_str_hex $crpt_hash_sha_256_data_hex_var
	crpt_hash_sha_256_dgst_hex_ref=$(crpt::echo_hex_to_bin $crpt_hash_sha_256_data_hex_var | crpt::read_bin_echo_hash_sha_256_dgst_hex)	
}
crpt::calc_hash_sha_256_data_b64_std_dgst_hex() {
	(( $# == 2 ))
	local crpt_hash_sha_256_data_b64_std_var=$1
	local -n crpt_hash_sha_256_dgst_hex_ref=$2
	crpt::is_str_b64_std $crpt_hash_sha_256_data_b64_std_var
	crpt_hash_sha_256_dgst_hex_ref=$(crpt::echo_b64_std_to_bin $crpt_hash_sha_256_data_b64_std_var | crpt::read_bin_echo_hash_sha_256_dgst_hex)	
}
crpt::run_open_ssl_kdf_cmd() {
	(( $# == 2 ))
	local -n crpt_kdf_cmd_opts_list_ref=$1
	local -n crpt_kdf_cmd_out_hex_ref=$2
	crpt::is_proc_hide
	local crpt_kdf_cmd_out
	crpt_kdf_cmd_out=$(openssl kdf "${crpt_kdf_cmd_opts_list_ref[@]}")
	[[ -n $crpt_kdf_cmd_out ]]
	crpt_kdf_cmd_out=${crpt_kdf_cmd_out//:/}
	crpt_kdf_cmd_out_hex_ref=${crpt_kdf_cmd_out,,}
}
crpt::calc_iden_pass() {
	(( $# == 6 ))
	local crpt_iden_pass_len_var=$1
	local -n crpt_iden_pass_len_ref=$1
	local crpt_iden_pass_iter_var=$2
	local -n crpt_iden_pass_iter_ref=$2
	local crpt_iden_pass_ram_mby_var=$3
	local -n crpt_iden_pass_ram_mby_ref=$3
	local crpt_iden_name_var=$4
	local crpt_sudo_user_pass_var=$5
	local crpt_iden_pass_var=$6
	crpt::is_str_num_pos $crpt_iden_pass_len_var
	crpt::is_str_num_pos $crpt_iden_pass_iter_var
	crpt::is_str_num_pos $crpt_iden_pass_ram_mby_var
	local crpt_iden_pass_ram_kby_var=$(( crpt_iden_pass_ram_mby_ref * 1024 ))
	crpt::is_str_asc $crpt_iden_name_var
	crpt::is_str_asc $crpt_sudo_user_pass_var
	local crpt_iden_name_dgst_hex_var
	crpt::calc_hash_sha_256_data_asc_dgst_hex $crpt_iden_name_var crpt_iden_name_dgst_hex_var
	crpt::is_str_hex crpt_iden_name_dgst_hex_var
	local crpt_sudo_user_pass_dgst_hex_var
	crpt::calc_hash_sha_256_data_asc_dgst_hex $crpt_sudo_user_pass_var crpt_sudo_user_pass_dgst_hex_var
	crpt::is_str_hex crpt_sudo_user_pass_dgst_hex_var
	local crpt_iden_pass_hex_var
	local crpt_iden_pass_kdf_opts_list=(
		"-keylen"
		"${crpt_iden_pass_len_ref}"
		"-kdfopt"
		"iter:${crpt_iden_pass_iter_ref}"
		"-kdfopt"
		"hexpass:${crpt_sudo_user_pass_dgst_hex}"
		"-kdfopt"
		"hexsalt:${crpt_iden_name_dgst_hex_var}"
		"-kdfopt"
		"lanes:1"
		"-kdfopt"
		"threads:1"
		"-kdfopt"
		"memcost:${crpt_iden_pass_ram_kby_var}"
		"ARGON2ID"
	)
	crpt::run_open_ssl_kdf_cmd crpt_iden_pass_kdf_opts_list crpt_iden_pass_hex_var
	crpt::conv_hex_to_b64_url crpt_iden_pass_hex_var crpt_iden_pass_var
}
crpt::calc_rand_hex() {
	(( $# == 2 ))
	local -n rand_byte_len_ref=$1
	local -n rand_hex_ref=$2
	[[ -n $rand_byte_len_ref ]]
	rand_hex_ref=$(openssl rand -hex $rand_byte_len_ref)
}
crpt::calc_iden_pass_scrm_key_hex() {
	(( $# == 6 ))
	local -n crpt_iden_pass_scrm_key_hex_var=$1
	local crpt_iden_pass_hex_var=$2
	local -n crpt_iden_pass_hex_ref=$2
	local crpt_iden_pass_scrm_salt_hex_var=$3
	local -n crpt_iden_pass_scrm_salt_hex_ref=$3
	local crpt_iden_pass_scrm_key_len_var=$4
	local -n crpt_iden_pass_scrm_key_len_ref=$4
	local crpt_iden_pass_scrm_iter_var=$5
	local -n crpt_iden_pass_scrm_iter_ref=$5
	local -n crpt_iden_pass_scrm_hash_alg_ref=$6
	crpt::is_str_hex $crpt_iden_pass_hex_var
	crpt::is_str_hex $crpt_iden_pass_scrm_salt_hex_var
	crpt::is_str_num_pos $crpt_iden_pass_scrm_key_len_var
	crpt::is_str_num_pos $crpt_iden_pass_scrm_iter_var
	[[ -n $crpt_iden_pass_scrm_hash_alg_ref ]]
	local crpt_iden_pass_scrm_kdf_opts_list=(
		"-keylen"
		"${crpt_iden_pass_scrm_key_len_ref}"
		"-kdfopt"
		"iter:${crpt_iden_pass_scrm_iter_ref}"
		"-kdfopt"
		"hexpass:${crpt_iden_pass_hex_ref}"
		"-kdfopt"
		"hexsalt:${crpt_iden_pass_scrm_salt_hex_ref}"
		"-kdfopt"
		"digest:${crpt_iden_pass_scrm_hash_alg_ref}"
		"PBKDF2"
	)
	crpt::run_open_ssl_kdf_cmd crpt_iden_pass_scrm_kdf_opts_list crpt_iden_pass_scrm_key_hex_var
}
crpt::calc_user_pass_scrm_verf() {
	(( $# == 6 ))
	local user_pass_scrm_hash_alg_name_var=$1
	local -n user_pass_scrm_hash_alg_name_ref=$1
	local user_pass_scrm_iter_var=$2
	local -n user_pass_scrm_iter_ref=$2
	local user_pass_scrm_key_byte_len_var=$3
	local user_pass_var=$4
	local user_pass_scrm_salt_byte_len_var=$5
	local -n user_pass_scrm_verf_ref=$6
	crpt::is_str_b64_url $user_pass_var
	local user_pass_hex_var
	crpt::conv_asc_to_hex $user_pass_var user_pass_hex_var
	local user_pass_scrm_salt_hex_var
	crpt::calc_rand_hex $user_pass_scrm_salt_byte_len_var user_pass_scrm_salt_hex_var
	local user_pass_scrm_salt_key_hex_var
	crpt::calc_iden_pass_scrm_key_hex user_pass_scrm_salt_key_hex_var user_pass_hex_var user_pass_scrm_salt_hex_var $user_pass_scrm_key_byte_len_var $user_pass_scrm_iter_var $user_pass_scrm_hash_alg_name_var
	local user_pass_scrm_salt_b64_std_var
	crpt::conv_hex_to_b64_std user_pass_scrm_salt_hex_var user_pass_scrm_salt_b64_std_var
	local user_pass_scrm_clit_key_hmac_data='Client Key'
	local user_pass_scrm_clit_key_b64_std_var


crpt::calc_hmac_sha_256_data_asc_code_hex user_pass_scrm_clit_key_hmac_data 
crpt::conv_hex_to_b64_std hmac_code_hex $hmac_code_b64_std_var


	crpt::calc_hmac_sec_hex_code_b64_std user_pass_scrm_salt_key_hex_var user_pass_scrm_clit_key_b64_std_var user_pass_scrm_clit_key_hmac_data
	local user_pass_scrm_stor_key_hex_var
	crpt::calc_hash_sha_256_data_b64_std_dgst_hex user_pass_scrm_clit_key_b64_std_var user_pass_scrm_stor_key_hex_var
	local user_pass_scrm_stor_key_b64_std_var
	crpt::conv_hex_to_b64_std user_pass_scrm_stor_key_hex_var user_pass_scrm_stor_key_b64_std_var
	local user_pass_scrm_serv_key_hmac_data='Server Key'
	local user_pass_scrm_serv_key_b64_std_var










	crpt::calc_hmac_sec_hex_code_b64_std user_pass_scrm_salt_key_hex_var user_pass_scrm_serv_key_b64_std_var user_pass_scrm_serv_key_hmac_data
	user_pass_scrm_verf_ref="SCRAM-SHA-256\$${user_pass_scrm_iter_ref}:${user_pass_scrm_salt_b64_std_var}\$${user_pass_scrm_stor_key_b64_std_var}:${user_pass_scrm_serv_key_b64_std_var}"
}





remove :
crpt::calc_hmac_sec_hex_code_b64_std() {
	(( $# == 3 ))
	local -n hmac_sec_hex_ref=$1
	local hmac_code_b64_std_var=$2
	local -n hmac_data_ref=$3
	local hmac_code_hex
	[[ -n $hmac_sec_hex_ref ]]
	[[ -n $hmac_data_ref ]]
	crpt::is_proc_hide
	hmac_code_hex=$(printf '%s' "$hmac_data_ref" | openssl mac -digest SHA256 -macopt hexkey:$hmac_sec_hex_ref HMAC)
	crpt::conv_hex_to_b64_std hmac_code_hex $hmac_code_b64_std_var
}




```

create `/usr/local/lib/psql.bash` :

```bash
declare -r PSQL_IDEN_PREF='psql_user'
declare -r PSQL_IDEN_PASS_LEN='32'
declare -r PSQL_IDEN_PASS_ITER='4'
declare -r PSQL_IDEN_PASS_RAM_MBY='512'
declare -r PSQL_TOUT_SEC='5'
declare -r PSQL_SCRM_HASH_ALG='SHA256'
declare -r PSQL_SCRM_ITER='4096'
declare -r PSQL_SCRM_KEY_LEN='32'
declare -r PSQL_SCRM_SALT_LEN='16'
psql::is_name_vald() {
	(( $# == 1 ))
	local -n psql_name_ref=$1
	local psql_name_rgx='^[A-Za-z0-9-]*$'
	[[ -n $psql_name_ref ]] && [[ $psql_name_ref =~ $psql_name_rgx ]]
}
psql::prmt_user_name() {
	(( $# == 1 ))
	local psql_user_name_var=$1
	local psql_user_name_prmt='Enter PostgreSQL User Name : '
	declare -F bash::prmt_data >/dev/null
	bash::prmt_data $psql_user_name_var psql_user_name_prmt psql::is_name_vald
}
psql::prmt_db_name() {
	(( $# == 1 ))
	local psql_db_name_var=$1
	local psql_db_name_prmt='Enter PostgreSQL Database Name : '
	declare -F bash::prmt_data >/dev/null
	bash::prmt_data $psql_db_name_var psql_db_name_prmt psql::is_name_vald
}
psql::calc_vers_qury() {
	(( $# == 1 ))
	local -n psql_vers_query_ref=$1
	read -r -d $'\x1c' psql_vers_query_ref <<-EOF
		SHOW server_version_num ;
	$(printf '\x1c')
	EOF
}
psql::calc_list_users_qury() {
	(( $# == 1 ))
	local -n psql_list_users_query_ref=$1
	read -r -d $'\x1c' psql_list_users_query_ref <<-EOF
		SELECT rolname FROM pg_roles WHERE rolcanlogin AND rolname !~ '^pg_' ;
	$(printf '\x1c')
	EOF
}
psql::calc_list_dbs_qury() {
	(( $# == 1 ))
	local -n psql_list_dbs_query_ref=$1
	read -r -d $'\x1c' psql_list_dbs_query_ref <<-EOF
		SELECT datname FROM pg_database WHERE NOT datistemplate ;
	$(printf '\x1c')
	EOF
}
psql::calc_does_db_name_exst_qury() {
	(( $# == 2 ))
	local psql_db_name_var=$1
	local -n psql_db_name_ref=$1
	local -n psql_does_db_name_exst_qury_ref=$2
	read -r -d $'\x1c' psql_does_db_name_exst_qury_ref <<-EOF
		SELECT 1 FROM pg_database WHERE datname = '$psql_db_name_ref' AND NOT datistemplate ;
	$(printf '\x1c')
	EOF
}
psql::calc_does_user_name_exst_qury() {
	(( $# == 2 ))
	local psql_user_name_var=$1
	local -n psql_user_name_ref=$1
	local -n psql_does_user_name_exst_qury_ref=$2
	read -r -d $'\x1c' psql_does_user_name_exst_qury_ref <<-EOF
		SELECT 1 FROM pg_roles WHERE rolname = '$psql_user_name_ref' AND rolcanlogin ;
	$(printf '\x1c')
	EOF
}
psql::calc_user_name_iden_name() {
	(( $# == 2 ))
	local psql_user_name_var=$1
	local -n psql_user_name_ref=$1
	local -n psql_user_iden_name_ref=$2
	psql::is_name_vald $psql_user_name_var
	psql_user_iden_name_ref="${PSQL_IDEN_PREF}_${psql_user_name_ref}"
}
psql::calc_user_name_pass() {
	(( $# == 3 ))
	local sudo_user_pass_var=$1
	local psql_user_pass_var=$2
	local psql_user_name_var=$3
	declare -F crpt::calc_iden_name_pass >/dev/null
	local psql_user_iden_name
	psql::calc_user_name_iden_name $psql_user_name_var psql_user_iden_name
	crpt::calc_iden_name_pass psql_user_iden_name $sudo_user_pass_var $psql_user_pass_var	
}
psql::calc_user_pass_scrm_verf() {
	(( $# == 2 ))
	local psql_user_pass_var=$1
	local psql_user_pass_scrm_verf_var=$2
	declare -F crpt::calc_user_pass_scrm_verf >/dev/null
	crpt::calc_user_pass_scrm_verf PSQL_SCRM_HASH_ALG PSQL_SCRM_ITER PSQL_SCRM_KEY_LEN $psql_user_pass_var PSQL_SCRM_SALT_LEN $psql_user_pass_scrm_verf_var
}
psql::calc_cret_user_scrm_qury() {
	(( $# == 3 ))
	local -n psql_user_name_ref=$1
	local -n psql_user_pass_scrm_verf_ref=$2
	local -n psql_cert_user_query_ref=$3
	read -r -d $'\x1c' psql_cert_user_query_ref <<-EOF
		BEGIN ;
		CREATE ROLE "$psql_user_name_ref" LOGIN PASSWORD '${psql_user_pass_scrm_verf_ref}' ;
		COMMIT ;
	$(printf '\x1c')
	EOF
}
psql::calc_cret_db_qury() {
	(( $# == 3 ))
	local -n psql_user_name_ref=$1
	local psql_db_name_var=$2
	local -n psql_db_name_ref=$2
	local -n psql_cret_db_query_ref=$3
	psql::is_name_vald $psql_db_name_var
	read -r -d $'\x1c' psql_cret_db_query_ref <<-EOF
	CREATE DATABASE "$psql_db_name_ref" OWNER "$psql_user_name_ref" ;
	$(printf '\x1c')
	EOF
}
psql::run_admn_qury() {
	(( $# == 2 ))
	local -n psql_qury_ref=$1
	local -n psql_qury_resp_ref=$2
	psql_qury_resp_ref=$(cd / && runuser --user=postgres -- env --ignore-environment PGCONNECT_TIMEOUT=$PSQL_TOUT_SEC /usr/bin/psql --quiet --no-password --no-psqlrc --no-align --tuples-only -v ON_ERROR_STOP=1 --host=/var/run/postgresql <<< "$psql_qury_ref")
}
psql::get_vers() {
	(( $# == 1 ))
	local -n psql_vers_ref=$1
	local psql_vers_qury
	psql::calc_vers_qury psql_vers_qury
	local psql_vers_qury_resp
	psql::run_admn_qury psql_vers_qury psql_vers_qury_resp
	[[ -n $psql_vers_qury_resp ]]
	psql_vers_ref="$(( psql_vers_qury_resp / 10000 ))"
}
psql::does_user_name_exst() {
	(( $# == 1 ))
	local psql_user_name_var=$1
	psql::is_name_vald $psql_user_name_var
	local psql_does_user_name_exst_qury
	psql::calc_does_user_name_exst_qury $psql_user_name_var psql_does_user_name_exst_qury
	local psql_does_user_name_exst_qury_resp
	psql::run_admn_qury psql_does_user_name_exst_qury psql_does_user_name_exst_qury_resp
	[[ $psql_does_user_name_exst_qury_resp == 1 ]]
}
psql::does_db_name_exst() {
	(( $# == 1 ))
	local psql_db_name_var=$1
	psql::is_name_vald $psql_db_name_var
	local psql_does_db_name_exst_qury
	psql::calc_does_db_name_exst_qury $psql_db_name_var psql_does_db_name_exst_qury
	local psql_does_db_name_exst_qury_resp
	psql::run_admn_qury psql_does_db_name_exst_qury psql_does_db_name_exst_qury_resp
	[[ $psql_does_db_name_exst_qury_resp == 1 ]]
}
```

Create `list-postgres-users.sh` :

```bash
#!/usr/bin/bash
set -Eeuf -o pipefail
shopt -s inherit_errexit
script_err_trap() {
	local script_exit_code=$1 script_line_num=$2 script_bash_cmd=$3
	printf 'Error : Line %s : %s [ %s ]\n' $script_line_num "$script_bash_cmd" $script_exit_code >&2
}
trap 'script_err_trap $? $LINENO "$BASH_COMMAND"' ERR
declare bash_lib_pref='/usr/local/lib'
declare bash_lib_psql_path="${bash_lib_pref}/psql.bash"
[[ -f $bash_lib_psql_path ]]
source $bash_lib_psql_path
command -v psql >/dev/null
declare psql_list_users_query
psql::calc_list_users_qury psql_list_users_query
declare psql_list_users_qury_resp
psql::run_admn_qury psql_list_users_query psql_list_users_qury_resp
[[ -n $psql_list_users_qury_resp ]]
readarray -t psql_users_list <<< "$psql_list_users_qury_resp"
for psql_this_user_name in "${psql_users_list[@]}"
do
	printf '%s\n' $psql_this_user_name
done
```

Create `create-postgres-user.sh` :

```bash
#!/usr/bin/bash
set -Eeuf -o pipefail
shopt -s inherit_errexit
script_err_trap() {
	local script_exit_code=$1 script_line_num=$2 script_bash_cmd=$3
	printf 'Error : Line %s : %s [ %s ]\n' $script_line_num "$script_bash_cmd" $script_exit_code >&2
}
trap 'script_err_trap $? $LINENO "$BASH_COMMAND"' ERR
declare bash_lib_pref='/usr/local/lib'
declare bash_lib_psql_path="${bash_lib_pref}/psql.bash"
declare bash_lib_bash_path="${bash_lib_pref}/bash.bash"
declare bash_lib_crpt_path="${bash_lib_pref}/crpt.bash"
[[ -f $bash_lib_psql_path ]]
[[ -f $bash_lib_bash_path ]]
[[ -f $bash_lib_crpt_path ]]
source $bash_lib_psql_path
source $bash_lib_bash_path
source $bash_lib_crpt_path
command -v psql >/dev/null
command -v openssl >/dev/null
declare psql_user_name
psql::prmt_user_name psql_user_name
psql::does_user_name_exst psql_user_name && false
declare sudo_user_pass
crpt::prmt_sudo_user_pass sudo_user_pass
declare psql_user_pass
psql::calc_user_name_pass sudo_user_pass psql_user_pass psql_user_name
declare psql_user_pass_scrm_verf
psql::calc_user_pass_scrm_verf psql_user_pass psql_user_pass_scrm_verf
declare psql_cert_user_query
psql::calc_cret_user_scrm_qury psql_user_name psql_user_pass_scrm_verf psql_cert_user_query
declare psql_qury_resp
psql::run_admn_qury psql_cert_user_query psql_qury_resp
```

Create `print-postgres-user-password.sh` :

```bash
#!/usr/bin/bash
set -Eeuf -o pipefail
shopt -s inherit_errexit
script_err_trap() {
	local script_exit_code=$1 script_line_num=$2 script_bash_cmd=$3
	printf 'Error : Line %s : %s [ %s ]\n' $script_line_num "$script_bash_cmd" $script_exit_code >&2
}
trap 'script_err_trap $? $LINENO "$BASH_COMMAND"' ERR
declare bash_lib_pref='/usr/local/lib'
declare bash_lib_psql_path="${bash_lib_pref}/psql.bash"
declare bash_lib_bash_path="${bash_lib_pref}/bash.bash"
declare bash_lib_crpt_path="${bash_lib_pref}/crpt.bash"
[[ -f $bash_lib_psql_path ]]
[[ -f $bash_lib_bash_path ]]
[[ -f $bash_lib_crpt_path ]]
source $bash_lib_psql_path
source $bash_lib_bash_path
source $bash_lib_crpt_path
command -v openssl >/dev/null
declare psql_user_name
psql::prmt_user_name psql_user_name
declare sudo_user_pass
crpt::prmt_sudo_user_pass sudo_user_pass
declare psql_user_pass
psql::calc_user_name_pass sudo_user_pass psql_user_pass psql_user_name
printf '%s\n' "$psql_user_pass"
```

Create `list-postgres-databases.sh` :

```bash
#!/usr/bin/bash
set -Eeuf -o pipefail
shopt -s inherit_errexit
script_err_trap() {
	local script_exit_code=$1 script_line_num=$2 script_bash_cmd=$3
	printf 'Error : Line %s : %s [ %s ]\n' $script_line_num "$script_bash_cmd" $script_exit_code >&2
}
trap 'script_err_trap $? $LINENO "$BASH_COMMAND"' ERR
declare bash_lib_pref='/usr/local/lib'
declare bash_lib_psql_path="${bash_lib_pref}/psql.bash"
[[ -f $bash_lib_psql_path ]]
source $bash_lib_psql_path
command -v psql >/dev/null
declare psql_list_dbs_query
psql::calc_list_dbs_qury psql_list_dbs_query
declare psql_list_dbs_qury_resp
psql::run_admn_qury psql_list_dbs_query psql_list_dbs_qury_resp
[[ -n $psql_list_dbs_qury_resp ]]
readarray -t psql_dbs_list <<< "$psql_list_dbs_qury_resp"
for psql_this_db_name in "${psql_dbs_list[@]}"
do
	printf '%s\n' $psql_this_db_name
done
```

Create `create-postgres-database.sh` :

```bash
#!/usr/bin/bash
set -Eeuf -o pipefail
shopt -s inherit_errexit
script_err_trap() {
	local script_exit_code=$1 script_line_num=$2 script_bash_cmd=$3
	printf 'Error : Line %s : %s [ %s ]\n' $script_line_num "$script_bash_cmd" $script_exit_code >&2
}
trap 'script_err_trap $? $LINENO "$BASH_COMMAND"' ERR
declare bash_lib_pref='/usr/local/lib'
declare bash_lib_psql_path="${bash_lib_pref}/psql.bash"
declare bash_lib_bash_path="${bash_lib_pref}/bash.bash"
[[ -f $bash_lib_psql_path ]]
[[ -f $bash_lib_bash_path ]]
source $bash_lib_psql_path
source $bash_lib_bash_path
command -v psql >/dev/null
declare psql_user_name
psql::prmt_user_name psql_user_name
declare psql_db_name
psql::does_user_name_exst psql_user_name
psql::prmt_db_name psql_db_name
psql::does_db_name_exst psql_db_name && false
declare psql_cert_db_query
psql::calc_cret_db_qury psql_user_name psql_db_name psql_cert_db_query
declare psql_qury_resp
psql::run_admn_qury psql_cert_db_query psql_qury_resp
```

