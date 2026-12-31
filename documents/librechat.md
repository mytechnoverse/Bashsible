
```bash
curl --output yq-go --url https://github.com/mikefarah/yq/releases/latest/download/yq_linux_amd64
cp yq-go /usr/local/bin/
chmod 755 /usr/local/bin/yq-go
yq-go --version
```

Create `/etc/systemd/system/mongodb-thp.service` :

```ini
[Unit]
Description=Enable Transparent Huge Page for MongoDB
DefaultDependencies=no
After=sysinit.target local-fs.target
Before=mongod.service

[Service]
Type=oneshot
ExecStart=/bin/sh -c 'cd /sys/kernel/mm/transparent_hugepage && echo always > enabled && echo defer+madvise > defrag && echo 0 > khugepaged/max_ptes_none'

[Install]
WantedBy=basic.target
```

```bash
systemctl daemon-reload
systemctl start mongodb-thp.service
systemctl status mongodb-thp.service
systemctl enable mongodb-thp.service
```

Create `/etc/sysctl.d/60-mongodb-thp.conf` :

```ini
vm.swappiness=1
vm.overcommit_memory=1
```

```bash
sysctl --system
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
yq-go --inplace 'del(.systemLog.destination)' /etc/mongod.conf
env mong_cash_gby='1.0' yq-go --inplace '.storage.wiredTiger.engineConfig.cacheSizeGB = env(mong_cash_gby)' /etc/mongod.conf
env mong_auth_swch='enabled' yq-go --inplace '.security.authorization = strenv(mong_auth_swch)' /etc/mongod.conf
mkdir /etc/systemd/system/mongod.service.d/
```

Create `/etc/systemd/system/mongod.service.d/override.conf` :

```ini
[Service]
StandardOutput=journal
StandardError=journal
```

```bash
systemctl daemon-reload
systemctl restart mongod
systemctl status mongod
journalctl -u mongod
systemctl is-enabled --quiet mongod || systemctl enable mongod
```

Create `create-mongodb-admin-user.js` :

```js
const mong_admn_user_name = "mongo" ;
const mong_admn_db_name = "admin" ;
const mong_admn_user_pass = process.env[ "mong_admn_user_pass" ] ;
const mong_admn_db_obj = db.getSiblingDB( mong_admn_db_name );
const mong_cret_admn_user_cmd_obj = {
	createUser: mong_admn_user_name ,
	pwd: mong_admn_user_pass ,
	mechanisms: [ "SCRAM-SHA-256" ] ,
	digestPassword: true ,
	roles: [
		{
			role: "root" ,
			db: mong_admn_db_name
		}
	]
} ;
const mong_cret_admn_user_res = mong_admn_db_obj.runCommand( mong_cret_admn_user_cmd_obj ) ;
if ( mong_cret_admn_user_res.ok !== 1 ) { exit( 1 ) }
```

```bash
export mong_admn_user_pass='mongo'
mongosh 'mongodb://127.0.0.1:27017/?connectTimeoutMS=5000' --norc --quiet --file create-mongodb-admin-user.js
```

Create `create-mongodb-user.js` :

```js
const mong_admn_user_name = "mongo" ;
const mong_admn_db_name = "admin" ;
const mong_admn_user_pass = process.env[ "mong_admn_user_pass" ] ;
const mong_db_name = process.env[ "mong_db_name" ] ;
const mong_user_name = process.env[ "mong_user_name" ] ;
const mong_user_pass = process.env[ "mong_user_pass" ] ;
const mong_admn_db_obj = db.getSiblingDB( mong_admn_db_name );
const mong_admn_user_auth_obj = {
	user: mong_admn_user_name ,
	pwd: mong_admn_user_pass ,
	mechanism: "SCRAM-SHA-256"
} ;
const mong_auth_res = mong_admn_db_obj.auth( mong_admn_user_auth_obj );
if ( mong_auth_res !== 1 ) { exit( 1 ) } ;
const mong_db_obj = mong_admn_db_obj.getSiblingDB( mong_db_name ) ;
const mong_cret_db_cmd_obj = {
	createUser: mong_user_name ,
	pwd: mong_user_pass ,
	mechanisms: [ "SCRAM-SHA-256" ] ,
	roles: [
		{
			role: "readWrite" ,
			db: mong_db_name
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
mongosh 'mongodb://127.0.0.1:27017/?connectTimeoutMS=5000' --norc --quiet --file create-mongodb-user.js
```

Create `list-mongodb-users.js` :

```js
const mong_admn_user_name = "mongo";
const mong_admn_db_name = "admin";
const mong_admn_user_pass = process.env[ "mong_admn_user_pass" ] ;
const mong_admn_db_obj = db.getSiblingDB( mong_admn_db_name );
const mong_admn_user_auth_obj = {
	user: mong_admn_user_name,
	pwd: mong_admn_user_pass,
	mechanism: "SCRAM-SHA-256"
} ;
const mong_auth_res = mong_admn_db_obj.auth( mong_admn_user_auth_obj );
if ( mong_auth_res !== 1 ) { exit( 1 ) }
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
mongosh 'mongodb://127.0.0.1:27017/?connectTimeoutMS=5000' --norc --quiet --file list-mongodb-users.js | jq
```

https://nodejs.org/dist/v26.15.1/node-v26.15.1-linux-x64.tar.xz
