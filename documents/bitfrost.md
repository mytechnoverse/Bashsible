

npx -y @maximhq/bifrost

====================================


```bash
#!/usr/bin/bash
set -Eeuf -o pipefail
shopt -s inherit_errexit
command -v curl >/dev/null
command -v jq >/dev/null
http_proxy_ip=''
ipv4_regex='^[0-9]{1,3}(\.[0-9]{1,3}){3}$'
while true
do
	IFS= read -r -p "Enter HTTP Proxy IP Address : " http_proxy_ip || {
		printf '\n' >&2
		false
	}
	if [[ -z $http_proxy_ip ]] || [[ $http_proxy_ip == *' '* ]] || [[ $http_proxy_ip == *$'\t'* ]]
	then
		continue
	fi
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
	if [[ -z $http_proxy_port ]] || [[ $http_proxy_port == *' '* ]] || [[ $http_proxy_port == *$'\t'* ]]
	then
		continue
	fi
	[[ $http_proxy_port =~ $port_regex ]] || continue
	if (( 10#$http_proxy_port == 0 )) || (( 10#$http_proxy_port > 65535 ))
	then
		continue
	fi
	break
done
http_proxy_username=''
credential_regex='^[A-Za-z0-9]+$'
while true
do
	IFS= read -r -p "Enter HTTP Proxy User Name : " http_proxy_username || {
		printf '\n' >&2
		false
	}
	if [[ -z $http_proxy_username ]] || [[ $http_proxy_username == *' '* ]] || [[ $http_proxy_username == *$'\t'* ]]
	then
		continue
	fi
	[[ $http_proxy_username =~ $credential_regex ]] || continue
	break
done
http_proxy_password=''
while true
do
	IFS= read -r -s -p "Enter HTTP Proxy Password : " http_proxy_password || {
		printf '\n' >&2
		false
	}
	printf '\n' >&2
	if [[ -z $http_proxy_password ]] || [[ $http_proxy_password == *' '* ]] || [[ $http_proxy_password == *$'\t'* ]]
	then
		continue
	fi
	[[ $http_proxy_password =~ $credential_regex ]] || continue
	break
done
HTTPS_PROXY="http://${http_proxy_username}:${http_proxy_password}@${http_proxy_ip}:${http_proxy_port}"
export HTTPS_PROXY

nodejs_ver=''
nodejs_pkg_name='bifrost'
nodejs_pkg_ver=''
nodejs_mod_name='@maximhq/bifrost'

nodejs_api_url='https://nodejs.org/dist/index.json'
nodejs_api_res=$(curl --ipv4 --http2 --tlsv1.3 --silent --show-error --fail-with-body --connect-timeout 3 --location --url $nodejs_api_url --compressed)
nodejs_last_lts_ver=$(jq --raw-output 'first( .[] | select( .lts != false ) | .version )' < <(printf '%s' "$nodejs_api_res"))
[[ -n $nodejs_last_lts_ver ]]
nodejs_tar_url="https://nodejs.org/dist/${nodejs_last_lts_ver}/node-${nodejs_last_lts_ver}-linux-x64.tar.xz"





PS LEAK !!!!!! supply the proxy using the process substitution method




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
nodejs_pkg_src_runt_pref="${nodejs_pkg_src_pref}/usr/lib/nodejs-runtime"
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




nodejs_pkg_src_root_pref="${nodejs_pkg_src_pref}/usr/lib/nodejs-app"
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


# exit trap
rm --recursive --force /var/tmp/bifrost

```












 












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






inside the bifrost-env.conf :

NODE_ENV=production
-host 0.0.0.0 -port 8080 ???


inside postinst :

groupadd --system bifrost
useradd --system --gid bifrost --no-create-home --shell /usr/sbin/nologin bifrost
systemctl daemon-reload


/usr/lib/bifrost/config.json :













systemctl enable bifrost.service
systemctl start bifrost.service





