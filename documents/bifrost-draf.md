
mong_users_json=$(mongosh 'mongodb://127.0.0.1:27017/?connectTimeoutMS=5000' --norc --quiet --file list-mongodb-users.js)
jq --exit-status 'arrays' >/dev/null <<< "$mong_users_json"
mong_users_out=$(jq --raw-output '.[]' <<< "$mong_users_json")
mapfile -t mong_users_list <<< "$mong_users_out"

grep --quiet --fixed-strings '[always]' /sys/kernel/mm/transparent_hugepage/enabled && echo true
grep --quiet --fixed-strings '[defer+madvise]' /sys/kernel/mm/transparent_hugepage/defrag && echo true
(( $(< /sys/kernel/mm/transparent_hugepage/khugepaged/max_ptes_none) )) || echo true

(( $(sysctl --value vm.swappiness) - 1 )) || echo true
(( $(sysctl --value vm.overcommit_memory) - 1 )) || echo true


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



