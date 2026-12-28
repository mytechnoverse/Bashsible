
Create `/usr/local/lib/plat.bash` :

```bash
plat::dist_name() {
	(( $# == 1 ))
	local -n plat_dist_name_ref=$1
	local plat_os_relz_file_path='/etc/os-release'
	local plat_os_relz_id
	[[ -f $plat_os_relz_file_path ]]
	plat_os_relz_id=$(source $plat_os_relz_file_path && printf '%s\n' $ID)
	[[ -n $plat_os_relz_id ]]
	plat_dist_name_ref=$plat_os_relz_id
}
plat::dist_ver_name() {
	(( $# == 1 ))
	local -n plat_dist_ver_name_ref=$1
	local plat_os_relz_file_path='/etc/os-release'
	local plat_os_relz_vers_code_name
	[[ -f $plat_os_relz_file_path ]]
	plat_os_relz_vers_code_name=$(source $plat_os_relz_file_path && printf '%s\n' $VERSION_CODENAME)
	[[ -n $plat_os_relz_vers_code_name ]]
	plat_dist_ver_name_ref=$plat_os_relz_vers_code_name
}
```

Create `/usr/local/lib/apt.bash` :

```bash
apt::calc_pkg_cash_line_list() {
	(( $# == 2 ))
	local -n apt_pkg_name_ref=$1
	local -n apt_pkg_cash_line_list_ref=$2
	[[ -n $apt_pkg_name_ref ]]
	local apt_pkg_cash_out
	apt_pkg_cash_out=$(apt-cache show $apt_pkg_name_ref)
	[[ -n $apt_pkg_name_ref ]]
	readarray -t apt_pkg_cash_line_list_ref <<< "$apt_pkg_cash_out"
}
apt::is_pkg_snsh() {
	(( $# == 1 ))
	local apt_pkg_name_var=$1
	local -i apt_is_pkg_snsh=0
	local -a apt_pkg_cash_line_list
	local apt_this_pkg_cash_line
	local apt_pkg_snsh_fild
	apt::calc_pkg_cash_line_list apt_pkg_name_var apt_pkg_cash_line_list
	for apt_this_pkg_cash_line in "${apt_pkg_cash_line_list[@]}"
	do
		if [[ $apt_this_pkg_cash_line =~ ^Essential: ]]
		then
			read -r _ apt_pkg_snsh_fild <<< "$apt_this_pkg_cash_line"
			if [[ $apt_pkg_snsh_fild == 'yes' ]]
			then
				apt_is_pkg_snsh=1
				break
			fi
		fi
	done
	(( apt_is_pkg_snsh ))
}
apt::is_pkg_rqrd() {
	(( $# == 1 ))
	local apt_pkg_name_var=$1
	local -i apt_is_pkg_rqrd=0
	local -a apt_pkg_cash_line_list
	local apt_this_pkg_cash_line
	local apt_pkg_prrt_fild
	apt::calc_pkg_cash_line_list apt_pkg_name_var apt_pkg_cash_line_list
	for apt_this_pkg_cash_line in "${apt_pkg_cash_line_list[@]}"
	do
		if [[ $apt_this_pkg_cash_line =~ ^Priority: ]]
		then
			read -r _ apt_pkg_prrt_fild <<< "$apt_this_pkg_cash_line"
			if [[ $apt_pkg_prrt_fild == 'required' ]]
			then
				apt_is_pkg_rqrd=1
				break
			fi
		fi
	done
	(( apt_is_pkg_rqrd ))
}
apt::is_base_pkg() {
	(( $# == 1 ))
	local apt_pkg_name_var=$1
	if apt::is_pkg_snsh $apt_pkg_name_var || apt::is_pkg_rqrd $apt_pkg_name_var
	then
		true
	else
		false
	fi
}
apt::calc_repo_file() {
	(( $# == 5 ))
	local -n apt_repo_url=$1
	local -n apt_repo_type=$2
	local -n apt_repo_sut_list=$3
	local -n apt_repo_comp_list=$4
	local -n apt_repo_key_path=$5
	local apt_repo_url_rgx='^https?://'
	local apt_repo_type_rgx='^(deb|deb-src)$'
	local apt_repo_key_path_rgx='^(/usr/share/keyrings/(debian|ubuntu)-archive-keyring\.gpg|/etc/apt/keyrings/[^/]+\.asc)$'
	local plat_dist_ver_name
	local apt_this_repo_sut
	declare -F plat::dist_ver_name >/dev/null
	[[ $apt_repo_url =~ $apt_repo_url_rgx ]]
	[[ $apt_repo_type =~ $apt_repo_type_rgx ]]
	plat::dist_ver_name plat_dist_ver_name
	local apt_repo_sut_rgx="^(stable$|${plat_dist_ver_name})"
	(( ${#apt_repo_sut_list[@]} ))
	for apt_this_repo_sut in "${apt_repo_sut_list[@]}"
	do
		[[ $apt_this_repo_sut =~ $apt_repo_sut_rgx ]]
	done
	(( ${#apt_repo_comp_list[@]} ))
	[[ $apt_repo_key_path =~ $apt_repo_key_path_rgx ]]
	local IFS=' '
	IFS='' read -r -d $'\x1c' apt_repo_file <<-EOF
		Types: $apt_repo_type
		URIs: $apt_repo_url
		Suites: ${apt_repo_sut_list[*]}
		Components: ${apt_repo_comp_list[*]}
		Signed-By: $apt_repo_key_path
	$(printf '\x1c')
	EOF
}
```


### Ubuntu 26 :

```bash
apt purge snapd lxd-installer ubuntu-pro-client landscape-common motd-news-config apport apport-symptoms python3-apport python3-problem-report sos
apt autoremove --purge
```

Check `/etc/apt/sources.list.d/ubuntu.sources` :

```text
Types: deb
URIs: https://archive.ubuntu.com/ubuntu/
Suites: resolute resolute-updates
Components: main universe restricted multiverse
Signed-By: /usr/share/keyrings/ubuntu-archive-keyring.gpg

Types: deb
URIs: https://security.ubuntu.com/ubuntu/
Suites: resolute-security
Components: main universe restricted multiverse
Signed-By: /usr/share/keyrings/ubuntu-archive-keyring.gpg
```

### Debian 13 :

```bash
rm -f /etc/apt/sources.list
dpkg-query --show --showformat='${Status}\n' ca-certificates
apt install ca-certificates
```

Check `/etc/apt/sources.list.d/debian.sources` :

```text
Types: deb
URIs: https://deb.debian.org/debian/
Suites: trixie trixie-updates trixie-backports
Components: main
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg

Types: deb
URIs: https://security.debian.org/debian-security/
Suites: trixie-security
Components: main
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg
```

```bash
apt update
```














































apt_packages_files_path_list=$(apt-get indextargets --format '$(FILENAME)' 'Created-By: Packages')
apt_packages_files_present=1
for this_packages_file_path in "$apt_packages_files_path_list[@]"
do
    [[ -s $this_packages_file_path ]] || {
        apt_packages_files_present=0
        break
    }
done
(( apt_packages_files_present ))
rm --recursive --force /var/cache/apt/archives/partial/*



Create `ensure-packages-installed.sh` :

```bash
#!/usr/bin/bash
set -Eeuo pipefail
shopt -s inherit_errexit
script_error_trap() {
    local script_exit_code=$1 script_line_number=$2 script_bash_command=$3
    printf 'Error : Line %s : %s [ %s ]\n' $script_line_number "$script_bash_command" $script_exit_code >&2
}
trap 'script_error_trap $? $LINENO "$BASH_COMMAND"' ERR
(( $# >= 1 ))
for this_package_name in "$@"
do
    [[ $(dpkg-query --show --showformat='${db:Status-Status}' $this_package_name 2>/dev/null || true) == 'installed' ]] || DEBIAN_FRONTEND=noninteractive apt-get --quiet --yes -o Dpkg::Use-Pty=0 -o Acquire::Retries=0 -o Acquire::http::Timeout=30 -o Acquire::https::Timeout=30 install $this_package_name
done
```

Create `ensure-packages-absent.sh` :

```bash
#!/usr/bin/bash
set -Eeuo pipefail
shopt -s inherit_errexit
script_error_trap() {
    local script_exit_code=$1 script_line_number=$2 script_bash_command=$3
    printf 'Error : Line %s : %s [ %s ]\n' $script_line_number "$script_bash_command" $script_exit_code >&2
}
trap 'script_error_trap $? $LINENO "$BASH_COMMAND"' ERR
(( $# >= 1 ))
for this_package_name in "$@"
do
    if dpkg-query --show $this_package_name &>/dev/null
    then
        DEBIAN_FRONTEND=noninteractive apt-get --quiet --yes -o Dpkg::Use-Pty=0 purge $this_package_name
    fi
done
DEBIAN_FRONTEND=noninteractive apt-get --quiet --yes -o Dpkg::Use-Pty=0 autopurge
```

Create `check-package-availability.sh` : 

```bash
#!/usr/bin/bash
set -Eeuo pipefail
shopt -s inherit_errexit
script_error_trap() {
    local script_exit_code=$1 script_line_number=$2 script_bash_command=$3
    printf 'Error : Line %s : %s [ %s ]\n' $script_line_number "$script_bash_command" $script_exit_code >&2
}
trap 'script_error_trap $? $LINENO "$BASH_COMMAND"' ERR
(( $# == 1 || $# == 2 ))
package_name=$1
available_packages=$(apt-cache pkgnames)
readarray -t available_packages_list < <(printf '%s' "$available_packages")
package_available=0
for this_package_name in "${available_packages_list[@]}"
do
    [[ $this_package_name == "$package_name" ]] && {
        package_available=1
        break
    }
done
(( package_available ))
if (( $# == 2 ))
then
    package_min_version=$2
    package_query=$(apt-cache policy "$package_name")
    readarray -t package_query_list < <(printf '%s' "$package_query")
    package_version_available=0
    for this_package_query in "${package_query_list[@]}"
    do
        read -r this_query_key this_query_value < <(printf '%s\n' "$this_package_query")
        [[ $this_query_key == 'Candidate:' ]] && {
            [[ -n $this_query_value && $this_query_value != '(none)' ]] && {
                if dpkg --compare-versions "$this_query_value" ge $package_min_version
                then
                    package_version_available=1
                fi
            }
            break
        }
    done
    (( package_version_available ))
fi
```

---










declare -F plat::dist_name >/dev/null
plat::dist_name plat_dist_name





declare -r  APT_REPO_UBNT_URL='https://archive.ubuntu.com/ubuntu'
declare -r  APT_REPO_UBNT_SEC_URL='https://security.ubuntu.com/ubuntu'





physical ubuntu : 

	'main'
	'universe'
	'restricted'
	'multiverse'

virtual machine ubuntu :

main

physical debian : 

'main'
'contrib'
'non-free'
'non-free-firmware'

virtual machine debian :

main






declare -r -a APT_REPO_UBNT_COMP_LIST=(
	'main'
	'universe'
	'restricted'
	'multiverse'
)




declare -r  APT_DEBN_REPO_URL='https://deb.debian.org/debian'
declare -r  APT_DEBN_SEC_REPO_URL='https://security.debian.org/debian-security'












ca-certificates





