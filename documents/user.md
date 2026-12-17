

```bash
dpkg-query --show --showformat='${Status}\n' sudo
apt install sudo
dpkg-query --show --showformat='${Status}\n' whois
apt install whois
```

---

### Debian 13 :

```bash
su --login root
usermod --lock root
```

---

Create `/etc/security/limits.d/10-single-session.conf` :

```text
@ssh_users - maxlogins 1
```

```bash
getent group ssh_users >/dev/null || groupadd ssh_users
getent group ssh_users
```

```bash
mkpasswd -m yescrypt
useradd --create-home --shell /usr/bin/bash --user-group new_username
echo 'new_username:password_hash' | chpasswd --encrypted
groups new_username
usermod --append --groups sudo new_username
usermod --append --groups ssh_users new_username
```

```bash
sudo --login
```











Create `/usr/local/lib/user.bash` :

```bash
user::is_user_pass() {
	local -n user_name_ref=$1
	local -n user_pass_ref=$2
	command -v mkpasswd >/dev/null
	local user_entr_line
	user_entr_line=$(getent shadow $user_name_ref)
	local user_pass_dgst
	IFS=: read -r _ user_pass_dgst _ <<< $user_entr_line
	[[ -n $user_pass_dgst ]]
	local user_lock_rgx='^[!*]'
	[[ $user_pass_dgst =~ $user_lock_rgx ]] && return 1
	local user_pass_salt=${user_pass_dgst%\$*}
	local user_pass_expc_dgst
	user_pass_expc_dgst=$(printf '%s\n' "$user_pass_ref" | mkpasswd --stdin --salt="$user_pass_salt")
	[[ $user_pass_expc_dgst == $user_pass_dgst ]]
}
```






