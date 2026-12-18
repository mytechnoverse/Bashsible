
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
	local -n sec_scnd_prmt_ref=$3
	local vald_func_name=$4
	local sec_frst_atmt_var
	local sec_scnd_atmt_var
	while true
	do
		IFS= read -r -s -p "$sec_frst_prmt_ref" sec_frst_atmt_var </dev/tty
		printf '\n' >&2
		IFS= read -r -s -p "$sec_scnd_prmt_ref" sec_scnd_atmt_var </dev/tty
		printf '\n' >&2
		[[ $sec_frst_atmt_var == $sec_scnd_atmt_var ]] || continue
		$vald_func_name sec_frst_atmt_var && break
	done
	sec_var_ref="$sec_frst_atmt_var"
}
```

Create `/usr/local/lib/crpt.bash` :

```bash
crpt::is_proc_hide() {
	local proc_mnt_opts
	local proc_mnt_opts_list
	proc_mnt_opts=$(findmnt --noheadings --types proc --target /proc --output OPTIONS)
	IFS=, read -r -a proc_mnt_opts_list <<< "$proc_mnt_opts"
	local is_proc_hide=0
	local this_proc_mnt_opt
	for this_proc_mnt_opt in "${proc_mnt_opts_list[@]}"
	do
		[[ $this_proc_mnt_opt != 'hidepid=1' ]] || {
			is_proc_hide=1
			break
		}
	done
	(( is_proc_hide ))
}
crpt::is_str_pos_num() {
	(( $# == 1 ))
	local -n $str_pos_num_ref=$1
	[[ -n $str_pos_num_ref ]]
	local pos_num_rgx='^[1-9][0-9]*$'
	[[ $str_pos_num_ref =~ $pos_num_rgx ]]
}
crpt::is_str_asc() {
	(( $# == 1 ))
	local -n str_asc_ref=$1
	[[ -n $str_asc_ref ]]
	local LC_ALL=C
	local str_asc_rgx='^[!-~]+$'
	[[ $str_asc_ref =~ $str_asc_rgx ]]
}
crpt::prmt_sudo_user_pass() {
	local sudo_user_pass_var=$1
	local sudo_user_pass_prmt='Enter Sudo User Password : '
	declare -F bash::prmt_sec_twic >/dev/null
	bash::prmt_sec_twic sudo_user_pass_var sudo_user_pass_prmt crpt::is_str_asc
}
crpt::is_str_hex() {
	(( $# == 1 ))
	local -n str_hex_ref=$1
	[[ -n $str_hex_ref ]]
	local str_hex_len=${#str_hex_ref}
	(( str_hex_len % 2 == 0 ))
	local str_hex_rgx='^[0-9a-fA-F]*$'
    [[ $str_hex_ref =~ $str_hex_rgx ]]
}
crpt::conv_asc_to_hex() {
	(( $# == 2 ))
	local -n str_asc_ref=$1
	local str_asc_var=$1
	local -n str_hex_ref=$2
	crpt::is_str_asc $str_asc_var
	local str_hex_val=''
	local str_asc_len=${#str_asc_ref}
	local str_asc_indx
	for(( str_asc_indx = 0 ; str_asc_indx < str_asc_len ; str_asc_indx++ ))
	do
		printf -v str_hex_val '%s%02x' "$str_hex_val" "'${str_asc_ref:str_asc_indx:1}"
	done
	str_hex_ref=$str_hex_val
}
crpt::echo_hex_to_bin() {
	(( $# == 1 ))
	local str_hex_var=$1
	local -n str_hex_ref=$1
	crpt::is_str_hex $str_hex_var
	printf '%b' "${str_hex_ref//??/\\x&}"
}
crpt::conv_hex_to_b64_std() {
	(( $# == 2 ))
	local str_hex_var=$1
	local -n str_hex_ref=$1
	local -n str_b64_std_ref=$2
	crpt::is_str_hex $str_hex_var
	str_b64_std_ref=$(printf '%b' "${str_hex_ref//??/\\x&}" | base64 --wrap=0)
}
crpt::is_str_b64_std() {
	(( $# == 1 ))
	local -n str_b64_std_ref=$1
	[[ -n $str_b64_std_ref ]]
	local str_b64_std_len=${#str_b64_std_ref}
	(( str_b64_std_len % 4 == 0 ))
	local str_b64_std_rgx='^[A-Za-z0-9+/]+={0,2}$'
	[[ $str_b64_std_ref =~ $str_b64_std_rgx ]]
}
crpt::is_str_b64_url() {
	(( $# == 1 ))
	local -n str_b64_url_ref=$1
	[[ -n $str_b64_url_ref ]]
	local str_b64_url_len=${#str_b64_url_ref}
	(( str_b64_url_len % 4 != 1 ))
	local str_b64_url_rgx='^[A-Za-z0-9_-]*$'
	[[ $str_b64_url_ref =~ $str_b64_url_rgx ]]
}
crpt::echo_b64_std_to_bin() {
	(( $# == 1 ))
	local str_b64_std_var=$1
	local -n str_b64_std_ref=$1
	crpt::is_str_b64_std $str_b64_std_var
	printf '%s' $str_b64_std_ref | base64 --decode
}
crpt::conv_b64_std_to_url() {
	(( $# == 2 ))
	local str_b64_std_var=$1
	local -n str_b64_std_ref=$1
	local -n str_b64_url_ref=$2
	local str_b64_url_rep
	crpt::is_str_b64_std $str_b64_std_var
	str_b64_url_rep=${str_b64_std_ref//+/-}
	str_b64_url_rep=${str_b64_url_rep//\//_}
	str_b64_url_ref=${str_b64_url_rep//=/}
}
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
crpt::calc_iden_name_pass() {
	(( $# == 3 ))
	local iden_name_var=$1
	local mast_sec_var=$2
	local ident_pass_var=$3
	local mast_sec_hex
	local iden_pass_b64_std_var
	crpt::conv_asc_to_hex $mast_sec_var mast_sec_hex
	crpt::calc_hmac_sec_hex_code_b64_std mast_sec_hex iden_pass_b64_std_var $iden_name_var
	crpt::conv_b64_std_to_url iden_pass_b64_std_var $ident_pass_var
}
crpt::read_bin_echo_dgst_sha_256_hex() {
	[[ ! -t 0 ]]
	local dgst_sha_256_hex_val
	dgst_sha_256_hex_val=$(openssl dgst -sha256 -hex)
	dgst_sha_256_hex_val=${dgst_sha_256_hex_val##* }
	dgst_sha_256_hex_val=${dgst_sha_256_hex_val,,}
	printf '%s\n' $dgst_sha_256_hex_val
}
crpt::calc_hash_sha_256_data_dgst_b64_std() {
	(( $# == 2 ))
	local hash_sha_256_data_var=$1
	local hash_sha_256_dgst_var=$2
	crpt::is_str_b64_std $hash_sha_256_data_var
	local dgst_sha_256_hex_var
	dgst_sha_256_hex_var=$(crpt::echo_b64_std_to_bin $hash_sha_256_data_var | crpt::read_bin_echo_dgst_sha_256_hex)
	crpt::conv_hex_to_b64_std dgst_sha_256_hex_var $hash_sha_256_dgst_var
}
crpt::calc_rand_hex() {
	(( $# == 2 ))
	local -n rand_byte_len_ref=$1
	local -n rand_hex_ref=$2
	[[ -n $rand_byte_len_ref ]]
	rand_hex_ref=$(openssl rand -hex $rand_byte_len_ref)
}
crpt::calc_salt_key_hex() {
	(( $# == 6 ))
	local -n salt_key_hash_alg_ref=$1
	local salt_key_iter_var=$2
	local -n salt_key_iter_ref=$2
	local salt_key_byte_len_var=$3
	local -n salt_key_byte_len_ref=$3
	local salt_hex_var=$4
	local -n salt_hex_ref=$4
	local key_hex_var=$5 
	local -n key_hex_ref=$5
	local -n salt_key_hex_ref=$6
	crpt::is_proc_hide
	crpt::is_str_pos_num $salt_key_iter_var
	crpt::is_str_pos_num $salt_key_byte_len_var
	crpt::is_str_hex $salt_hex_var
	crpt::is_str_hex $key_hex_var
	local kdf_opts_list=(
		"-keylen"
		"${salt_key_byte_len_ref}"
		"-kdfopt"
		"digest:${salt_key_hash_alg_ref}"
		"-kdfopt"
		"hexpass:${key_hex_ref}"
		"-kdfopt"
		"hexsalt:${salt_hex_ref}"
		"-kdfopt"
		"iter:${salt_key_iter_ref}"
		"PBKDF2"
	)
	local salt_key_hex_val
	salt_key_hex_val=$(openssl kdf "${kdf_opts_list[@]}")
	salt_key_hex_val=${salt_key_hex_val//[:[:space:]]/}
	salt_key_hex_ref=${salt_key_hex_val,,}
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
	crpt::calc_rand_hex user_pass_scrm_salt_byte_len_var user_pass_scrm_salt_hex_var
	local user_pass_scrm_salt_key_hex_var
	crpt::calc_salt_key_hex $user_pass_scrm_hash_alg_name_var $user_pass_scrm_iter_var $user_pass_scrm_key_byte_len_var user_pass_scrm_salt_hex_var user_pass_hex_var user_pass_scrm_salt_key_hex_var
	local user_pass_scrm_salt_b64_std_var
	crpt::conv_hex_to_b64_std user_pass_scrm_salt_hex_var user_pass_scrm_salt_b64_std_var
	local user_pass_scrm_clit_key_hmac_data='Client Key'
	local user_pass_scrm_clit_key_b64_std_var
	crpt::calc_hmac_sec_hex_code_b64_std user_pass_scrm_key_hex_var user_pass_scrm_clit_key_b64_std_var user_pass_scrm_clit_key_hmac_data
	local user_pass_scrm_stor_key_b64_std_var
	crpt::calc_hash_sha_256_data_dgst_b64_std user_pass_scrm_clit_key_b64_std_var user_pass_scrm_stor_key_b64_std_var
	local user_pass_scrm_serv_key_hmac_data='Server Key'
	local user_pass_scrm_serv_key_b64_std_var
	crpt::calc_hmac_sec_hex_code_b64_std user_pass_scrm_key_hex_var user_pass_scrm_serv_key_b64_std_var user_pass_scrm_serv_key_hmac_data
	local user_pass_scrm_hash_alg_dgst_size="${user_pass_scrm_hash_alg_name_ref//[!0-9]/}"
	user_pass_scrm_verf_ref="SCRAM-SHA-${user_pass_scrm_hash_alg_dgst_size}\$${user_pass_scrm_iter_ref}:${user_pass_scrm_salt_b64_std_var}\$${user_pass_scrm_stor_key_b64_std_var}:${user_pass_scrm_serv_key_b64_std_var}"
}
```

create `/usr/local/lib/psql.bash` :

```bash
psql::is_name_vald() {
	local -n psql_name_ref=$1
	local psql_name_rgx='^[A-Za-z0-9-]*$'
	[[ -n $psql_name_ref ]] && [[ $sql_name_ref =~ $psql_name_rgx ]]
}
psql::prmt_user_name() {
	local psql_user_name_var=$1
	local psql_user_name_prmt='Enter PostgreSQL User Name : '
	declare -F bash::prmt_data >/dev/null
	bash::prmt_data psql_user_name_var psql_user_name_prmt psql::is_name_vald
}
psql::calc_user_name_iden_name() {
	(( $# == 2 ))
	local psql_user_name_var=$1
	local psql_user_iden_name_ref=$2
	psql::is_name_vald $psql_user_name_var
	local psql_user_inde_pref='psql_user_'
	psql_user_iden_name_ref="${psql_user_inde_pref}${psql_user_name_var}"
}
psql::calc_user_name_pass() {
	(( $# == 3 ))
	local sudo_user_pass_var=$1
	local psql_user_name_var=$2
	local psql_user_pass_var=$3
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
	psql_user_pass_scrm_hash_alg='SHA256'
	psql_user_pass_scrm_iter='4096'
	psql_user_pass_scrm_key_len='32'
	psql_user_pass_scrm_salt_len='16'
	crpt::calc_user_pass_scrm_verf psql_user_pass_scrm_hash_alg psql_user_pass_scrm_iter psql_user_pass_scrm_key_len $psql_user_pass_var psql_user_pass_scrm_salt_len $psql_user_pass_scrm_verf_var
}
psql::calc_qury_file_cret_user_scrm() {
	(( $# == 3 ))
	local -n psql_user_name_ref=$1
	local -n psql_user_pass_scrm_verf_ref=$2
	local -n psql_cert_user_query_file_ref=$3
	read -r -d $'\x1c' psql_cert_user_query_file_ref <<-EOF
		BEGIN ;
		CREATE USER "$psql_user_name_ref" WITH PASSWORD '${psql_user_pass_scrm_verf_ref}' ;
		COMMIT ;
	$(printf '\x1c')
	EOF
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
	local psql_user_pass_file_mode_var='600'
	local psql_trns_user_pass_file_path_var
	local psql_trns_user_pass_file_path_var="${psql_trns_tmp_pref_ref}/.pgpass"
	touch $psql_trns_user_pass_file_path_var
	chmod $psql_user_pass_file_mode_var $psql_trns_user_pass_file_path_var
	printf '*:*:%s:%s:%s\n' $psql_trns_user_db_name_ref $psql_trns_user_name_ref $psql_trns_user_pass_ref > $psql_trns_user_pass_file_path_var
	psql_trns_user_pass_file_path_ref=$psql_trns_user_pass_file_path_var
}
psql::cret_trns_admn_pass_file() {
	(( $# == 3 ))
	local psql_trns_tmp_pref_var=$1
	local psql_trns_user_pass_var=$2
	local psql_trns_user_pass_file_path_var=$3
	local psql_trns_user_name_var='postgres'
	local psql_trns_user_db_name_var='postgres'
	psql::cret_trns_user_pass_file $psql_trns_tmp_pref_var $psql_trns_user_pass_var $psql_trns_user_pass_file_path_var $psql_trns_user_name_var $psql_trns_user_db_name_var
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
	export PGCONNECT_TIMEOUT='5'
	psql_trns_qury_resp_ref=$(psql --quiet --no-password --no-psqlrc --no-align --tuples-only -v ON_ERROR_STOP=1 --host=$psql_trns_serv_ip_ref --port=$psql_trns_serv_port_ref --dbname=$psql_trns_db_name_ref --username=$psql_trns_user_name_ref --file=$psql_trns_qury_file_path_ref)
}
psql::run_admn_trns() {
	(( $# == 3 ))
	local psql_trns_user_pass_file_path_var=$1
	local psql_trns_qury_file_path_var=$2
	local psql_trns_qury_resp_var=$3
	local psql_serv_ip='127.0.0.1'
	local psql_serv_port='5432'
	local psql_db_name='postgres'
	local psql_user_name='postgres'
	psql::run_trns psql_serv_ip psql_serv_port psql_db_name psql_user_name $psql_trns_user_pass_file_path_var $psql_trns_qury_file_path_var $psql_trns_qury_resp_var
}
```

Create `create-postgres-user.sh` :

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
	declare -p postgre_qury_tmp_pref &>/dev/null || return
	[[ ! -d $postgre_qury_tmp_pref ]] || rm --recursive --force $postgre_qury_tmp_pref
}
trap script_exit_trap EXIT
trap 'exit 130' INT
trap 'exit 143' TERM
command -v openssl >/dev/null
command -v psql >/dev/null
declare psql_trns_tmp_pref
psql_trns_tmp_pref=$(mktemp --directory)
declare sudo_user_pass
crpt::prmt_sudo_user_pass sudo_user_pass
declare psql_supr_user_pass
psql::calc_user_name_pass sudo_user_pass psql_supr_user_name psql_supr_user_pass
declare psql_admn_pass_file_path
psql::cret_trns_admn_pass_file psql_trns_tmp_pref psql_supr_user_pass psql_admn_pass_file_path
declare psql_user_name
psql::prmt_user_name psql_user_name
declare psql_user_pass
psql::calc_user_name_pass sudo_user_pass psql_user_name psql_user_pass
psql::calc_user_pass_scrm_verf psql_user_pass psql_user_pass_scrm_verf
declare psql_cert_user_query_file
psql::calc_qury_file_cert_user_scrm psql_user_name psql_user_pass_scrm_verf psql_cert_user_query_file
declare psql_cert_user_query_file_path
psql::cert_trns_qury_file psql_trns_tmp_pref psql_cert_user_query_file psql_cert_user_query_file_path
declare psql_admn_trns_resp
psql::run_admn_trns psql_admn_pass_file_path psql_cert_user_query_file_path psql_admn_trns_resp
```






