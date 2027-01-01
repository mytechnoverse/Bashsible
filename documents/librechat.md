
### YQ GO :

```bash
yq_last_bin_url='https://github.com/mikefarah/yq/releases/latest/download/yq_linux_amd64'
curl --ipv4 --http2 --tlsv1.3 --silent --show-error --fail-with-body --connect-timeout 3 --location --compressed --url $yq_last_bin_url --output yq-go
cp yq-go /usr/local/bin/
chmod 755 /usr/local/bin/yq-go
yq-go --version
```

### MongDB :

Create `/usr/local/bin/enable-transparent-huge-page` :

```bash
#!/bin/sh
set -euf -o pipefail
echo always > /sys/kernel/mm/transparent_hugepage/enabled
echo defer+madvise > /sys/kernel/mm/transparent_hugepage/defrag
echo 0 > /sys/kernel/mm/transparent_hugepage/khugepaged/max_ptes_none
```

```bash
chmod 755 /usr/local/bin/enable-transparent-huge-page
```

Create `/etc/systemd/system/transparent-huge-page.service` :

```ini
[Unit]
Description=Enable Transparent Huge Page
DefaultDependencies=no
After=sysinit.target local-fs.target
Before=mongod.service

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/local/bin/enable-transparent-huge-page

[Install]
WantedBy=basic.target
```

```bash
systemctl daemon-reload
systemctl is-active --quiet transparent-huge-page.service || systemctl start transparent-huge-page.service
systemctl status transparent-huge-page.service
systemctl is-enabled --quiet transparent-huge-page.service || systemctl enable transparent-huge-page.service
```

Create `/etc/sysctl.d/60-transparent-huge-page.conf` :

```ini
vm.swappiness=1
vm.overcommit_memory=1
```

```bash
sysctl --system >/dev/null
```

```bash
curl https://pgp.mongodb.com/server-9.asc -o mongodb-9.asc
cp mongodb-9.asc /etc/apt/keyrings/
```

Create `/etc/apt/sources.list.d/mongodb-9.sources` :

```text
Types: deb
URIs: https://repo.mongodb.org/apt/ubuntu
Suites: resolute/mongodb-org/9.0
Components: multiverse
Signed-By: /etc/apt/keyrings/mongodb-9.asc
```

```bash
apt update
apt install mongodb-org
mongod --version
```

```bash
env mong_unix_sckt_swch='false' yq-go --inplace '.net.unixDomainSocket.enabled = env(mong_unix_sckt_swch)' /etc/mongod.conf
env mong_auth_swch='enabled' yq-go --inplace '.security.authorization = strenv(mong_auth_swch)' /etc/mongod.conf
env mong_auth_mode='SCRAM-SHA-256' yq-go --inplace '.setParameter.authenticationMechanisms = strenv(mong_auth_mode)' /etc/mongod.conf
yq-go --inplace 'del(.systemLog)' /etc/mongod.conf
env mong_prof_swch='off' yq-go --inplace '.operationProfiling.mode = strenv(mong_prof_swch)' /etc/mongod.conf
env mong_log_slow_qury_pcnt=0 yq-go --inplace '.operationProfiling.slowOpSampleRate = env(mong_log_slow_qury_pcnt)' /etc/mongod.conf
env mong_log_slow_qury_trsh_msec=2147483647 yq-go --inplace '.operationProfiling.slowOpInProgressThresholdMs = env(mong_log_slow_qury_trsh_msec)' /etc/mongod.conf
```

```bash
systemctl restart mongod
systemctl status mongod
journalctl -u mongod
systemctl is-enabled --quiet mongod || systemctl enable mongod
```

Create `create-mongodb-admin-user.js` :

```js
"use strict" ;
const mong_admn_user_name = "mongo" ;
const mong_admn_db_name = "admin" ;
const mong_admn_user_pass = process.env[ "mong_admn_user_pass" ] ;
if ( !mong_admn_user_pass ) { exit( 1 ) }
const mong_admn_db_obj = db.getSiblingDB( mong_admn_db_name );
const mong_cret_admn_user_cmd_obj = {
	createUser: mong_admn_user_name ,
	pwd: mong_admn_user_pass ,
	digestPassword: true ,
	mechanisms: [ "SCRAM-SHA-256" ] ,
	roles: [
		{
			role: "root" ,
			db: mong_admn_db_name
		}
	] ,
	writeConcern: {
		w: 1 ,
		j: true
	} ,
	authenticationRestrictions: [
		{
			clientSource: [ "127.0.0.1/32" ]
		}
	]
} ;
const mong_cret_admn_user_res = mong_admn_db_obj.runCommand( mong_cret_admn_user_cmd_obj ) ;
if ( mong_cret_admn_user_res.ok !== 1 ) { exit( 1 ) }
```

```bash
export mong_admn_user_pass='mongo'
mongosh 'mongodb://127.0.0.1:27017/?connectTimeoutMS=5000&serverSelectionTimeoutMS=5000' --norc --quiet --file create-mongodb-admin-user.js
```

Create `create-mongodb-user.js` :

```js
"use strict" ;
const mong_admn_user_name = "mongo" ;
const mong_admn_db_name = "admin" ;
const mong_admn_user_pass = process.env[ "mong_admn_user_pass" ] ;
if ( !mong_admn_user_pass ) { exit( 1 ) }
const mong_db_name = process.env[ "mong_db_name" ] ;
if ( !mong_db_name ) { exit( 1 ) }
const mong_user_name = process.env[ "mong_user_name" ] ;
if ( !mong_user_name ) { exit( 1 ) }
const mong_user_pass = process.env[ "mong_user_pass" ] ;
if ( !mong_user_pass ) { exit( 1 ) }
const mong_admn_db_obj = db.getSiblingDB( mong_admn_db_name );
const mong_admn_user_auth_obj = {
	user: mong_admn_user_name ,
	pwd: mong_admn_user_pass ,
	mechanism: "SCRAM-SHA-256"
} ;
const mong_auth_res = mong_admn_db_obj.auth( mong_admn_user_auth_obj );
if ( mong_auth_res.ok !== 1 ) { exit( 1 ) } ;
const mong_db_obj = mong_admn_db_obj.getSiblingDB( mong_db_name ) ;
const mong_cret_db_cmd_obj = {
	createUser: mong_user_name ,
	pwd: mong_user_pass ,
	digestPassword: true ,
	mechanisms: [ "SCRAM-SHA-256" ] ,
	roles: [
		{
			role: "readWrite" ,
			db: mong_db_name
		}
	] ,
	writeConcern: {
		w: 1 ,
		j: true
	} ,
	authenticationRestrictions: [
		{
			clientSource: [ "127.0.0.1/32" ]
		}
	]
} ;
const mong_cret_db_res = mong_db_obj.runCommand( mong_cret_db_cmd_obj ) ;
if ( mong_cret_db_res.ok !== 1 ) { exit( 1 ) }
```

```bash
export mong_admn_user_pass='mongo'
export mong_db_name='librechat'
export mong_user_name='librechat'
export mong_user_pass='librechat'
mongosh 'mongodb://127.0.0.1:27017/?connectTimeoutMS=5000&serverSelectionTimeoutMS=5000' --norc --quiet --file create-mongodb-user.js
```

Create `list-mongodb-users.js` :

```js
"use strict" ;
const mong_admn_user_name = "mongo";
const mong_admn_db_name = "admin";
const mong_admn_user_pass = process.env[ "mong_admn_user_pass" ] ;
if ( !mong_admn_user_pass ) { exit( 1 ) }
const mong_admn_db_obj = db.getSiblingDB( mong_admn_db_name );
const mong_admn_user_auth_obj = {
	user: mong_admn_user_name ,
	pwd: mong_admn_user_pass ,
	mechanism: "SCRAM-SHA-256"
} ;
const mong_auth_res = mong_admn_db_obj.auth( mong_admn_user_auth_obj );
if ( mong_auth_res.ok !== 1 ) { exit( 1 ) }
const mong_users_info_cmd_obj = {
	usersInfo: {
		forAllDBs: true
	} ,
	showCredentials: false
} ;
const mong_users_info_res = mong_admn_db_obj.runCommand( mong_users_info_cmd_obj );
if ( mong_users_info_res.ok !== 1 ) { exit( 1 ) }
const mong_users_list = mong_users_info_res.users.map( mong_user_obj => mong_user_obj.user ).sort() ;
print( JSON.stringify( mong_users_list ) );
```

```bash
export mong_admn_user_pass='mongo'
mongosh 'mongodb://127.0.0.1:27017/?connectTimeoutMS=5000&serverSelectionTimeoutMS=5000' --norc --quiet --file list-mongodb-users.js | jq
```













https://nodejs.org/dist/v26.15.1/node-v26.15.1-linux-x64.tar.xz
