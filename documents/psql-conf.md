



sudo apt update
sudo apt install post nodejs npm

CREATE ROLE bifrost LOGIN PASSWORD 'bifrost';
CREATE DATABASE bifrost-config OWNER bifrost TEMPLATE template0 ENCODING 'UTF8' LOCALE 'C.UTF-8';
CREATE DATABASE bifrost-log OWNER bifrost TEMPLATE template0 ENCODING 'UTF8' LOCALE 'C.UTF-8';

useradd --system --home-dir /var/lib/bifrost --create-home --shell /usr/sbin/nologin bifrost
sudo -u bifrost npm install --prefix /var/lib/bifrost/app @maximhq/bifrost@<VERSION>

/var/lib/bifrost/config.json :

{
	"$schema": "https://www.getbifrost.ai/schema",
	"config_store": {
		"enabled": true,
		"type": "postgres",
		"config": {
			"host": "127.0.0.1",
			"port": "5432",
			"user": "bifrost",
			"password": "env.PG_PASSWORD",
			"db_name": "bifrost-config",
			"ssl_mode": "disable"
		}
	},
	"logs_store": {
		"enabled": true,
		"type": "postgres",
		"config": {
			"host": "127.0.0.1",
			"port": "5432",
			"user": "bifrost",
			"password": "env.PG_PASSWORD",
			"db_name": "bifrost-log",
			"ssl_mode": "disable"
		}
	}
}

sudo install -m 600 -o root -g root /dev/null /etc/bifrost.env

sudoedit /etc/bifrost.env :

PG_PASSWORD=bifrost

sudo -u bash -c 'set -a; . /etc/bifrost.env; set +a; cd /var/lib/bifrost && app/node_modules/.bin/bifrost -app-dir /var/lib/bifrost -port 3000 -host 127.0.0.1'

/etc/systemd/system/bifrost.service :

[Unit]
Description=Bifrost AI Gateway
After=network-online.target postgresql.service
Wants=network-online.target

[Service]
User=bifrost
Group=bifrost
WorkingDirectory=/var/lib/bifrost
EnvironmentFile=/etc/bifrost.env
Environment=HOME=/var/lib/bifrost
ExecStart=/var/lib/bifrost/app/node_modules/.bin/bifrost -app-dir /var/lib/bifrost -port 8080 -host 127.0.0.1
Restart=on-failure
RestartSec=3

NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
ReadWritePaths=/var/lib/bifrost
CapabilityBoundingSet=
RestrictAddressFamilies=AF_INET AF_INET6 AF_UNIX

[Install]
WantedBy=multi-user.target


sudo systemctl daemon-reload
sudo systemctl enable --now bifrost
journalctl -u bifrost -f
curl -s http://127.0.0.1:8080/health








































nginx proxy_buffering off

OPENAI_API_KEY=sk

ls /var/lib/bifrost/app/node_modules/.bin/



