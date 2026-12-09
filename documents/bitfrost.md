

npx -y @maximhq/bifrost

====================================

if systemd not installed : apt-get install --no-install-recommends systemd


```bash
#!/usr/bin/bash
set -Eeuf -o pipefail
shopt -s inherit_errexit
command -v curl >/dev/null
command -v jq >/dev/null
command -v systemd-creds >/dev/null








nodejs_ver=''
nodejs_pkg_name='bifrost'
nodejs_pkg_ver=''
nodejs_mod_name='@maximhq/bifrost'

nodejs_api_url='https://nodejs.org/dist/index.json'
nodejs_api_res=$(curl --ipv4 --http2 --tlsv1.3 --silent --show-error --fail-with-body --connect-timeout 3 --location --url $nodejs_api_url --compressed)
nodejs_last_lts_ver=$(jq --raw-output 'first( .[] | select( .lts != false ) | .version )' < <(printf '%s' "$nodejs_api_res"))
[[ -n $nodejs_last_lts_ver ]]
nodejs_tar_url="https://nodejs.org/dist/${nodejs_last_lts_ver}/node-${nodejs_last_lts_ver}-linux-x64.tar.xz"

dir_mode='755'
script_mode='755'
file_mode='644'

tmp_pref='/var/tmp'
[[ -d $tmp_pref ]] || mkdir $tmp_pref
nodejs_pkg_tmp_pref="${tmp_pref}/${nodejs_pkg_name}"
mkdir $nodejs_pkg_tmp_pref
nodejs_tar_path="${nodejs_pkg_tmp_pref}/nodejs.tar.xz"

curl --ipv4 --http2 --tlsv1.3 --silent --show-error --fail-with-body --connect-timeout 3 --location --url $nodejs_tar_url --output $nodejs_tar_path


nodejs_pkg_src_pref="${nodejs_pkg_tmp_pref}/src"
mkdir $nodejs_pkg_src_pref
nodejs_pkg_src_deb_pref="${nodejs_pkg_src_pref}/DEBIAN"
mkdir $nodejs_pkg_src_deb_pref
nodejs_pkg_src_deb_control_path="${nodejs_pkg_src_deb_pref}/control"
touch $nodejs_pkg_src_deb_control_path
nodejs_pkg_src_deb_postinst_path="${nodejs_pkg_src_deb_pref}/postinst"
touch $nodejs_pkg_src_deb_postinst_path
nodejs_pkg_src_conf_pref="${nodejs_pkg_src_pref}/etc/${nodejs_pkg_name}"
mkdir -p $nodejs_pkg_src_conf_pref
nodejs_pkg_src_conf_path="${nodejs_pkg_src_conf_pref}/${nodejs_pkg_name}.json"
touch $nodejs_pkg_src_conf_path
nodejs_pkg_src_sysd_env_path="${nodejs_pkg_src_conf_pref}/${nodejs_pkg_name}-env.conf"
touch $nodejs_pkg_src_sysd_env_path

read -r -d $'\x1c' nodejs_pkg_src_sysd_env <<-EOF
	APP_HOST=127.0.0.1
	APP_PORT=3000
	PROXY_URL=http://127.0.0.1:8080
	PG_HOST=127.0.0.1
	PG_PORT=5432
	PG_DATABASE=$nodejs_pkg_name
$(printf '\x1c')
EOF

nodejs_pkg_src_scri_pref="${nodejs_pkg_src_pref}/usr/lib/${nodejs_pkg_name}/scripts"
mkdir $nodejs_pkg_src_scri_pref

nodejs_pkg_src_scri_svc_wrap_path="${nodejs_pkg_src_scri_pref}/systemd-service-wrapper"
touch $nodejs_pkg_src_scri_svc_wrap_path
chmod 755 $nodejs_pkg_src_scri_svc_wrap_path
read -r -d $'\x1c' nodejs_pkg_src_scri_svc_wrap <<-'EOF'
	#!/usr/bin/bash
	set -Eeuf -o pipefail
	shopt -s inherit_errexit
	(( $# >= 2 ))
	sysd_svc_cred_name=$1
	shift
	declare -p CREDENTIALS_DIRECTORY &>/dev/null
	[[ -n $CREDENTIALS_DIRECTORY ]]
	[[ -d $CREDENTIALS_DIRECTORY ]]
	sysd_svc_cred_runt_path="${CREDENTIALS_DIRECTORY%/}/${sysd_svc_cred_name}"
	[[ -r $sysd_svc_cred_runt_path ]]
	while IFS='=' read -r sysd_svc_env_var_name sysd_svc_env_var_val
	do
		export "$sysd_svc_env_var_name=$sysd_svc_env_var_val"
	done < $sysd_svc_cred_runt_path
	exec "$@"
$(printf '\x1c')
EOF
printf '%s\n' "$nodejs_pkg_src_scri_svc_wrap" > $nodejs_pkg_src_scri_svc_wrap_path






update-${nodejs_pkg_name}-creds :




read -r -d $'\x1c' nodejs_pkg_src_scri_set_cred <<-'OUTER_EOF'
	#!/usr/bin/bash
	set -Eeuf -o pipefail
	shopt -s inherit_errexit
	cred_regex='^[A-Za-z0-9]+$'
	proxy_usr=''
	while true
	do
		IFS= read -r -p "Enter HTTP Proxy User Name : " proxy_usr
		if [[ -n $proxy_usr ]] && [[ $proxy_usr =~ $cred_regex ]]
		then
			break
		fi
	done
	proxy_pass=''
	while true
	do
		IFS= read -r -s -p "Enter HTTP Proxy Password : " proxy_pass
		printf '\n' >&2
		if [[ -n $proxy_pass ]] && [[ $proxy_pass =~ $cred_regex ]]
		then
			break
		fi
	done
	postgre_usr=''
	while true
	do
		IFS= read -r -p "Enter PostgreSQL User Name : " postgre_usr
		if [[ -n $postgre_usr ]] && [[ $postgre_usr =~ $cred_regex ]]
		then
			break
		fi
	done
	postgre_pass=''
	while true
	do
		IFS= read -r -s -p "Enter PostgreSQL Password : " postgre_pass
		printf '\n' >&2
		if [[ -n $postgre_pass ]] && [[ $postgre_pass =~ $cred_regex ]]
		then
			break
		fi
	done
	read -r -d $'\x1c' nodejs_pkg_cred <<-EOF
		PROXY_USERNAME=$http_proxy_usr
		PROXY_PASSWORD=$http_proxy_pass
		PG_USER=$postgre_usr
		PG_PASSWORD=$postgre_pass
		$(printf '\x1c')
	EOF
$(printf '\x1c')
OUTER_EOF





















nodejs_pkg_src_sysd_cred_path="${nodejs_pkg_src_conf_pref}/${nodejs_pkg_name}.cred"







/usr/bin link












nodejs_pkg_src_runt_pref="${nodejs_pkg_src_pref}/usr/lib/${nodejs_pkg_name}/nodejs-runtime"
mkdir -p $nodejs_pkg_src_runt_pref

tar --extract --strip-components=1 --file $nodejs_tar_path --directory=$nodejs_pkg_src_runt_pref

nodejs_pkg_src_runt_npm_path="${nodejs_pkg_src_runt_pref}/bin/npm"
chmod $script_mode $nodejs_pkg_src_runt_npm_path





nodejs_mod_info=$(command $nodejs_pkg_src_runt_npm_path install --loglevel=error --no-progress --dry-run --json $nodejs_mod_name)
nodejs_mod_ver=$(jq --raw-output --arg nodejs_mod_name $nodejs_mod_name '.added[] | select(.name == $nodejs_mod_name) | .version' < <(printf '%s\n' "$nodejs_mod_info"))
[[ -n $nodejs_mod_ver ]]
nodejs_pkg_ver=$nodejs_mod_ver

nodejs_pkg_src_runt_node_path="${nodejs_pkg_src_runt_pref}/bin/node"
chmod $script_mode $nodejs_pkg_src_runt_node_path
ldd $nodejs_pkg_src_runt_node_path 1>/dev/null


nodejs_ver=$(node --version)




nodejs_pkg_src_root_pref="${nodejs_pkg_src_pref}/usr/lib/${nodejs_pkg_name}/nodejs-app"
mkdir $nodejs_pkg_src_root_pref


nodejs_pkg_src_root_manifest_path="${nodejs_pkg_src_root_pref}/package.json"
touch $nodejs_pkg_src_root_manifest_path
jq --null-input --raw-output --arg nodejs_pkg_name $nodejs_pkg_name --arg nodejs_pkg_ver $nodejs_pkg_ver '{name: $nodejs_pkg_name, version: $nodejs_pkg_ver, private: true}' > $nodejs_pkg_src_root_manifest_path

command $nodejs_pkg_src_runt_npm_path --prefix $nodejs_pkg_src_root_pref install --loglevel=error --no-progress --omit=dev --save-exact $nodejs_mod_name

nodejs_pkg_src_sysd_svc_pref="${nodejs_pkg_src_pref}/usr/lib/systemd/system"
mkdir -p $nodejs_pkg_src_sysd_svc_pref
nodejs_pkg_src_sysd_svc_path="${nodejs_pkg_src_sysd_svc_pref}/${nodejs_pkg_name}.service"
touch $nodejs_pkg_src_sysd_svc_path

nodejs_pkg_build_pref="${nodejs_pkg_tmp_pref}/build"
mkdir $nodejs_pkg_build_pref

dpkg-deb --root-owner-group --compression=zstd --compression-level=3 --build $nodejs_pkg_src_pref $nodejs_pkg_build_pref






systemd-creds encrypt --with-key=host --name=bifrost - /etc/bifrost/bifrost.cred < <(printf '%s\n' "$nodejs_pkg_cred")





PG_USER
PG_PASSWORD
PROXY_USERNAME
PROXY_PASSWORD


























printf '%s' $http_proxy_url | systemd-creds encrypt --with-key=host --name=bifrost-http-proxy - /etc/bifrost/bifrost-db.cred


[Service]
LoadCredentialEncrypted=proxy:/etc/credstore.encrypted/proxy
ExecStart=/usr/local/bin/with-proxy /usr/bin/myapp
ProtectProc=invisible
ProcSubset=pid
NoNewPrivileges=yes







file :
/etc/bifrost/bifrost-db.cred

service :
[Service]
LoadCredentialEncrypted=database-password:/etc/bifrost/bifrost-db.cred

app :
$CREDENTIALS_DIRECTORY/db-password


# exit trap
rm --recursive --force /var/tmp/bifrost

```















SetCredentialEncrypted=




/etc/bifrost/config.json :





supplying PostgreSQL password using systemd-creds ....


bifrost/src/DEBIAN/control :

Package: bifrost
Version: 1.6.3
Architecture: amd64
Maintainer: Bifrost <noreply@bifrost.com>
Description: Bifrost AI Gateway [ Node JS 26.14.0 ]
Depends: libatomic1, libstdc++6

bifrost/src/DEBIAN/postinst :




bifrost/usr/lib/systemd/system/bifrost.service :

[Unit]
Description=Bifrost AI Gateway
After=network-online.target
Wants=network-online.target

[Service]
Type=exec
User=bifrost
Group=bifrost
StandardOutput=journal
StandardError=journal
Restart=on-failure
RestartSec=5s
ExecStart=/usr/lib/bifrost/nodejs-runtime/bin/node /usr/lib/bifrost/nodejs-app/node_modules/@maximhq/bifrost/dist/index.js -app-dir /etc/bifrost

[Install]
WantedBy=multi-user.target






http_proxy_url="http://${http_proxy_ip}:${http_proxy_port}"


inside the bifrost-env.conf :







inside postinst :

groupadd --system _bifrost
useradd --system --gid bifrost --no-create-home --shell /usr/sbin/nologin _bifrost
systemctl daemon-reload


/usr/lib/bifrost/config.json :













systemctl enable bifrost.service
systemctl start bifrost.service








bifrost config.json :

{
	"config_store": {
		"enabled": true,
		"type": "postgres",
		"config": {
			"host": "env.PG_HOST",
			"port": "env.PG_PORT",
			"user": "env.PG_USER",
			"password": "env.PG_PASSWORD",
			"db_name": "env.PG_DATABASE"
		}
	},
	"proxy_config": {
		"enabled": true,
		"type": "http",
		"url": "env.PROXY_URL",
		"username": "env.PROXY_USERNAME",
		"password": "env.PROXY_PASSWORD"
	}
}














Use a seperate proxy username and password per service
use domain whitelist per user

HTTP Proxy Whitelist per service name or user name :

sysd_svc_name=''
sysd_svc_unit="${sysd_svc_name}.service"
sysd_svc_load_state=$(systemctl show --property=LoadState --value $sysd_svc_unit)
[[ $sysd_svc_load_state != 'not-found' ]]
[[ $sysd_svc_load_state == 'loaded' ]]
sysd_svc_slice_path=$(systemctl show --property=Slice --value $sysd_svc_unit)
srch_str=$sysd_svc_slice_path
srch_char='/'
srch_char_count=$(( ${#sysd_svc_slice_path} - ${#sysd_svc_slice_path//"$srch_char"/} ))
sysd_svc_slice_path_levels=$(( srch_char_count + 1 ))


#!/usr/sbin/nft -f

table inet proxy_guard {
    chain output {
        type filter hook output priority filter; policy accept;
        ip daddr http_proxy_ip tcp dport http_proxy_port meta skuid alw_local_uname accept
        ip daddr http_proxy_ip tcp dport http_proxy_port socket cgroupv2 level alw_local_sysd_svc_slice_path_levels alw_local_sysd_svc_slice_path accept
        ip daddr http_proxy_ip tcp dport http_proxy_port counter drop
    }
}




black list prompts :

if [[ -z $http_proxy_ip ]] || [[ $http_proxy_ip == *' '* ]] || [[ $http_proxy_ip == *$'\t'* ]]
then
	continue
fi

ip port prompts :

http_proxy_ip=''
ipv4_regex='^[0-9]{1,3}(\.[0-9]{1,3}){3}$'
while true
do
	IFS= read -r -p "Enter HTTP Proxy IP Address : " http_proxy_ip || {
		printf '\n' >&2
		false
	}
	[[ -n $http_proxy_ip ]] || continue
	[[ $http_proxy_ip =~ $ipv4_regex ]] || continue
	IFS=. read -r -a ipv4_octets_list < <(printf '%s\n' $http_proxy_ip)
	for this_ipv4_octet in "${ipv4_octets_list[@]}"
	do
		if (( this_ipv4_octet < 0 )) || (( this_ipv4_octet > 255 ))
		then
			continue 2
		fi
	done
	break
done
http_proxy_port=''
port_regex='^[0-9]{1,5}$'
while true
do
	IFS= read -r -p "Enter HTTP Proxy Port Number : " http_proxy_port || {
		printf '\n' >&2
		false
	}
	[[ -n $http_proxy_port ]] || continue
	[[ $http_proxy_port =~ $port_regex ]] || continue
	if (( 10#$http_proxy_port == 0 )) || (( 10#$http_proxy_port > 65535 ))
	then
		continue
	fi
	break
done

systemd credentials key regenerate :

sysd_creds_enc_key_path='/var/lib/systemd/credential.secret'
[[ -f $sysd_creds_enc_key_path ]] || rm --force $sysd_creds_enc_key_path
systemd-creds setup



