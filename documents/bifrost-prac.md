
### VLLM Options :

```bash
--served-model-name local-primary --max-num-seqs 8 --max-model-len 16384
```

### PostgreSQL :

```bash
runuser -u postgres -- psql --no-align --tuples-only
```

```pgsql
CREATE ROLE "bifrost" LOGIN PASSWORD 'bifrost';
\du+
CREATE DATABASE "bifrost-conf" OWNER bifrost TEMPLATE template0 ENCODING 'UTF8' LOCALE 'C.UTF-8';
CREATE DATABASE "bifrost-log" OWNER bifrost TEMPLATE template0 ENCODING 'UTF8' LOCALE 'C.UTF-8';
\l+
```

### Bifrost :

```bash
useradd --system --user-group --no-create-home --home-dir /nonexistent --shell /usr/sbin/nologin bifrost
bfrt_api_url='https://getbifrost.ai/latest-release'
bfrt_vers=$(curl --ipv4 --http2 --tlsv1.3 --silent --show-error --fail-with-body --connect-timeout 3 --location --compressed --url $bfrt_api_url | jq --raw-output '.name')
bfrt_bin_url="https://downloads.getmaxim.ai/bifrost/${bfrt_vers}/linux/amd64/bifrost-http"
curl --ipv4 --http2 --tlsv1.3 --silent --show-error --fail-with-body --connect-timeout 3 --location --compressed --url $bfrt_bin_url --output bifrost
cp bifrost /usr/local/bin/
chmod 755 /usr/local/bin/bifrost
mkdir /etc/bifrost
chown root:bifrost /etc/bifrost
chmod 750 /etc/bifrost
bfrt_prcg_url='https://getbifrost.ai/datasheet'
bfrt_prcg_file=$(curl --ipv4 --http2 --tlsv1.3 --silent --show-error --fail-with-body --connect-timeout 3 --location --compressed --url $bfrt_prcg_url)
printf '%s\n' "$bfrt_prcg_file" > pricing.json
cp pricing.json /etc/bifrost
chown root:bifrost /etc/bifrost/pricing.json
chmod 640 /etc/bifrost/pricing.json
bfrt_mdl_parm_url='https://getbifrost.ai/datasheet/model-parameters'
bfrt_mdl_parm_file=$(curl --ipv4 --http2 --tlsv1.3 --silent --show-error --fail-with-body --connect-timeout 3 --location --compressed --url $bfrt_mdl_parm_url)
printf '%s\n' "$bfrt_mdl_parm_file" > model-parameters.json
cp model-parameters.json /etc/bifrost
chown root:bifrost /etc/bifrost/model-parameters.json
chmod 640 /etc/bifrost/model-parameters.json
bfrt_mcp_lib_url='https://getbifrost.ai/mcp-library'
bfrt_mcp_lib_file=$(curl --ipv4 --http2 --tlsv1.3 --silent --show-error --fail-with-body --connect-timeout 3 --location --compressed --url $bfrt_mcp_lib_url)
printf '%s\n' "$bfrt_mcp_lib_url" > mcp-library.json
cp mcp-library.json /etc/bifrost
chown root:bifrost /etc/bifrost/mcp-library.json
chmod 640 /etc/bifrost/mcp-library.json
bfrt_open_api_url='https://getbifrost.ai/openapi-oss.json'
bfrt_open_api_file=$(curl --ipv4 --http2 --tlsv1.3 --silent --show-error --fail-with-body --connect-timeout 3 --location --compressed --url $bfrt_open_api_url)
printf '%s\n' "$bfrt_open_api_url" > openapi.json
cp openapi.json /etc/bifrost
chown root:bifrost /etc/bifrost/openapi.json
chmod 640 /etc/bifrost/openapi.json
```

Create `/etc/bifrost/bifrost.env` :

```ini
BFRT_IP='127.0.0.1'
BFRT_PORT='3000'
BFRT_LOG_LVL='info'
BFRT_LOG_MODE='json'
BFRT_URL='https://bifrost.internal'
BFRT_ADMN_USER='bifrost'
BFRT_ADMN_PASS=''
BFRT_ENC_KEY=''
BFRT_DB_USER='bifrost'
BFRT_DB_PASS='bifrost'
BFRT_CONF_DB_NAME='bifrost-conf'
BFRT_LOG_DB_NAME='bifrost-log'
BFRT_VLLM_API_KEY=''
BFRT_VLLM_URL='https://vllm.internal'
BFRT_OPAI_API_KEY=''
BFRT_PRXY_URL='http://proxy.internal:8080'
BFRT_PRXY_USER='user2'
BFRT_PRXY_PASS='123'
```

```bash
chmod 600 /etc/bifrost/bifrost.env
```

Create `/etc/bifrost/config.json` :

```json
{
	"$schema": "https://www.getbifrost.ai/schema",
	"encryption_key": "env.BFRT_ENC_KEY",
	"governance": {
		"auth_config": {
			"is_enabled": true ,
			"admin_username": "env.BFRT_ADMN_USER",
			"admin_password": "env.BFRT_ADMN_PASS"
		}
	} ,
	"client": {
		"bifrost_url": "env.BFRT_URL" ,
		"allowed_origins": [ "https://bifrost.internal" ] ,
		"drop_excess_requests": true ,
		"enforce_auth_on_inference": true ,
		"bifrost_mcp_allow_writes": false ,
		"max_request_body_size_mb": 100
	},
	"config_store": {
		"enabled": true,
		"type": "postgres",
		"config": {
			"host": "127.0.0.1",
			"port": "5432",
			"user": "env.BFRT_DB_USER",
			"password": "env.BFRT_DB_PASS",
			"db_name": "env.BFRT_CONF_DB_NAME",
			"ssl_mode": "disable"
		}
	},
	"logs_store": {
		"enabled": true,
		"type": "postgres",
		"config": {
			"host": "127.0.0.1",
			"port": "5432",
			"user": "env.BFRT_DB_USER",
			"password": "env.BFRT_DB_PASS",
			"db_name": "env.BFRT_LOG_DB_NAME",
			"ssl_mode": "disable"
		}
	},
	"framework": {
		"pricing": {
			"pricing_url": "file:///etc/bifrost/pricing.json" ,
			"model_parameters_url": "file:///etc/bifrost/model-parameters.json" ,
			"mcp_library_url": "file:///etc/bifrost/mcp-library.json" ,
			"openapi_url": "file:///etc/bifrost/openapi.json" ,
			"pricing_sync_interval": 86400 ,
			"mcp_library_sync_interval": 86400
		}
	},
	"providers": {
		"openai": {
			"keys": [
				{
					"name": "openai-main",
					"value": "env.BFRT_OPAI_API_KEY",
					"models": [ "gpt-6.2-sol" , "gpt-6.3-astra" ] ,
					"weight": 1.0
				}
			],
            "network_config": {
                "stream_idle_timeout_in_seconds": 600 ,
                "default_request_timeout_in_seconds": 600 ,
                "max_retries": 0
            },
			"concurrency_and_buffer_size": {
				"concurrency": 20 ,
				"buffer_size": 30
			},
			"proxy_config": {
				"type": "http",
				"url": "env.BFRT_PRXY_URL" ,
				"username": "env.BFRT_PRXY_USER",
				"password": "env.BFRT_PRXY_PASS"
			}
		},
		"vllm": {
			"keys": [
				{
					"name": "vllm-main",
					"value": "env.BFRT_VLLM_API_KEY",
					"models": ["*"],
					"weight": 1.0,
					"vllm_key_config": {
						"url": "env.BFRT_VLLM_URL",
						"model_name": "local-primary"
					}
				}
			],
			"network_config": {
				"stream_idle_timeout_in_seconds": 600 ,
				"default_request_timeout_in_seconds": 600 ,
				"max_retries": 0 ,
				"allow_private_network": true
			},
			"concurrency_and_buffer_size": {
				"concurrency": 8 ,
				"buffer_size": 12
			}
		}
	}
}
```

```bash
chown root:bifrost /etc/bifrost/config.json
chmod 640 /etc/bifrost/config.json 
```

Create `/etc/systemd/system/bifrost.service` :

```ini
[Unit]
Description=Bifrost LLM gateway
Wants=network-online.target
After=network-online.target postgresql.service

[Service]
Type=exec
User=bifrost
Group=bifrost
EnvironmentFile=/etc/bifrost/bifrost.env
ExecStart=/usr/local/bin/bifrost -app-dir /etc/bifrost -host $BFRT_IP -port $BFRT_PORT -log-level $BFRT_LOG_LVL -log-style $BFRT_LOG_MODE
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload
systemctl enable --now bifrost
systemctl status bifrost
curl http://127.0.0.1:3000/health
journalctl -u bifrost -f
```

### TLS :

```bash
cp internal.root.ca.crt /usr/local/share/ca-certificates/
chmod 644 /usr/local/share/ca-certificates/internal.root.ca.crt
update-ca-certificates
```

### Nginx :

```nginx
map $http_upgrade $connection_upgrade {
	default upgrade;
	'' "";
}
upstream bifrost_backend {
	server 127.0.0.1:3000;
	keepalive 32;
}
server {
	listen 80;
	server_name bifrost.internal;
	return 301 https://$host$request_uri;
}
server {
	listen 443 ssl;
	http2 on;
	server_name bifrost.internal;
	ssl_certificate     /etc/nginx/certs/bifrost.crt;
	ssl_certificate_key /etc/nginx/certs/bifrost.key;
	ssl_protocols       TLSv1.2 TLSv1.3;
	client_max_body_size 100m;
	location / {
		proxy_pass http://bifrost_backend;
		proxy_http_version 1.1;
		proxy_set_header Host $http_host;
		proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
		proxy_set_header X-Forwarded-Proto $scheme;
		proxy_set_header Upgrade $http_upgrade;
		proxy_set_header Connection $connection_upgrade;
		proxy_buffering off;
		proxy_request_buffering off;
		proxy_connect_timeout 10s;
		proxy_send_timeout 900s;
		proxy_read_timeout 900s;
	}
}
```

#### notes :

```bash
BFRT_ENC_KEY=$(openssl rand -base64 32)
bfrt::is_pass() {
	(( $# == 1 ))
	local -n bfrt_pass_ref=$1
	[[ -n $bfrt_pass_ref ]]
	local bfrt_pass_len=${#bfrt_pass_ref}
	if (( bfrt_pass_len >= 12 )) && [[ $bfrt_pass_ref =~ [[:digit:]] ]] && [[ $bfrt_pass_ref =~ [[:upper:]] ]] && [[ $bfrt_pass_ref =~ [[:lower:]] ]] && [[ $bfrt_pass_ref =~ [[:punct:]] ]]
	else
		false
	fi
}
```