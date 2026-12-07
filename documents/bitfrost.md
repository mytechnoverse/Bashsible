

npx -y @maximhq/bifrost

====================================


apt install libatomic1 libstdc++6

https://nodejs.org/dist/v26.14.0/node-v26.14.0-linux-x64.tar.xz


export HTTPS_PROXY='http://proxy_username:proxy_password@proxy_ip:proxy_port'

```bash
#!/usr/bin/bash
set -Eeuf -o pipefail
(( $# == 1 ))
nodejs_url=$1






http_proxy_ip=''

password_regex='^[A-Za-z0-9]+$'
ipv4_regex='^[0-9]{1,3}(\.[0-9]{1,3}){3}$'
http_proxy_ip=''
while [[ -z $http_proxy_ip ]]
do
	IFS=. read -r -p "Enter HTTP Proxy IP Address : " http_proxy_ip || {
		printf '\n' >&2
		exit 1
	}
	printf '\n' >&2
	[[ -n $http_proxy_ip ]] || continue
	[[ $http_proxy_ip != *' '* && $http_proxy_password != *$'\t'* ]] || {
		http_proxy_ip=''
		continue
	}
	[[ $http_proxy_ip =~ $ipv4_regex ]] || {
		http_proxy_ip=''
		continue
	}
	readarray -t ipv4_octets_list < <(printf '%s\n' $http_proxy_ip)
	for this_ipv4_octet in "${ipv4_octets_list[@]}"
	do
		(( this_ipv4_octet >= 0 )) && (( this_ipv4_octet <= 255 ))
	done
done
http_proxy_password=''
while [[ -z $http_proxy_password ]]
do
	IFS= read -r -s -p "Enter HTTP Proxy Password : " http_proxy_password || {
		printf '\n' >&2
		exit 1
	}
	printf '\n' >&2
	[[ -n $http_proxy_password ]] || continue
	[[ $http_proxy_password =~ $password_regex ]] || {
		http_proxy_password=''
		continue
	}
done









mkdir /var/tmp/bifrost
mkdir /var/tmp/bifrost/build
mkdir /var/tmp/bifrost/downloads
mkdir /var/tmp/bifrost/src
mkdir /var/tmp/bifrost/src/DEBIAN
mkdir /var/tmp/bifrost/src/usr/lib/bifrost/nodejs-runtime
mkdir /var/tmp/bifrost/src/usr/lib/bifrost/nodejs-app
mkdir /var/tmp/bifrost/src/usr/lib/systemd/system
mkdir /var/tmp/bifrost/src/var/lib/bifrost


```













proxy_ip
proxy_username











unset HTTPS_PROXY
rm --recursive --force /var/tmp/bifrost



curl --location --output /var/tmp/bifrost/downloads/nodejs.tar.xz --url $nodejs_url
tar --extract --strip-components=1 --file /var/tmp/bifrost/downloads/nodejs.tar.xz --directory=/var/tmp/bifrost/src/usr/lib/bifrost/nodejs-runtime

chmod 755 /var/tmp/usr/lib/bifrost/nodejs-runtime/bin/npm
chmod 755 /var/tmp/usr/lib/bifrost/nodejs-runtime/bin/node
ldd /var/tmp/bifrost/src/usr/lib/bifrost/nodejs-runtime/bin/node 1>/dev/null


jq --null-input --arg name bifrost --arg version 1.6.3 '{name: $name, version: $version, private: true}' > /var/tmp/bifrost/src/usr/lib/bifrost/nodejs-app/package.json











/var/tmp/usr/lib/bifrost/nodejs-runtime/bin/npm --prefix /var/tmp/bifrost/src/usr/lib/bifrost/nodejs-app install --omit=dev --no-audit --no-fund --save-exact @maximhq/bifrost

dpkg-deb --root-owner-group --compression=zstd --compression-level=3 --build /var/tmp/bifrost/src bifrost/build










supplying PostgreSQL password using systemd-creds ....




/usr/lib/bifrost/config.json


bifrost/src/DEBIAN/control :

Package: bifrost
Version: 1.6.3
Architecture: amd64
Maintainer: Bashsible <noreply@bashsible.com>
Description: Bifrost AI Gateway [ Node JS 26.14.0 ]





bifrost/usr/lib/systemd/system/bifrost.service :

[Unit]
Description=Bifrost AI Gateway
After=network-online.target
Wants=network-online.target

[Service]
Type=exec
User=bifrost
Group=bifrost
SyslogLevel=info
StandardOutput=journal
StandardError=journal
Restart=on-failure
RestartSec=5s
Environment="NODE_ENV=production"
ExecStart=/usr/lib/bifrost/nodejs-runtime/bin/node /usr/lib/bifrost/nodejs-app/node_modules/@maximhq/bifrost/dist/index.js -app-dir /var/lib/bifrost

[Install]
WantedBy=multi-user.target





-host 0.0.0.0 -port 8080 ???



# Environment=NODE_ENV=production





groupadd --system bifrost
useradd --system --gid bifrost --no-create-home --shell /usr/sbin/nologin bifrost




/usr/lib/bifrost/config.json :












systemctl daemon-reload
systemctl enable bifrost.service
systemctl start bifrost.service





