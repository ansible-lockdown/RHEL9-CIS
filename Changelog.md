# Changes to RHEL9CIS

## CIS Benchmark 3.0.0
## December 2026 - QA fixes

- 1.6.x: FIPS hosts keep FIPS as the base policy, CIS subpolicies added
- 1.6.1: crypto policy reapplied when its policy files changed since it was set
- 1.6.x: crypto policy applied whenever a subpolicy file changes
- 1.6.x: crypto policy read on every tagged run
- 1.6.x: applied CIS subpolicies kept on tag-filtered runs, dropped when their rule is disabled
- 1.1.1.11: warning only when filesystem modules need review
- 1.5.9, 1.5.10, 5.1.11, 5.1.12, 5.4.2.1, 6.2.4.5 - 6.2.4.7: discovery runs on every tagged run
- 5.2.12: sugroup members set in /etc/gshadow
- 5.2.12: gshadow write hidden from diff output
- 5.1.5 - 5.1.7: subpolicy reapplied on FIPS hosts when missing from the policy
- 1.6.x: crypto-policies packages installed on every tagged run
- post: initrd rebuild check skipped on tag-filtered runs that change no sysctl setting
- 3.1.2: wireless modules unloaded only with disruption_high, reboot flagged otherwise
- 5.2.12: rhel9cis_sugroup_members allow-list
- 5.3.2.1: new authselect profiles link nsswitch.conf to the base profile
- 5.3.2.1: rhel9cis_authselect_relink_nsswitch relinks an existing profile
- 5.4.1.1 - 5.4.1.3, 5.4.1.5: stricter login.defs and INACTIVE values kept
- 5.4.2.2: uid 0 accounts and / or /root homes warned, not moved
- 7.1.12: subuid and subgid ranges excluded, audit mount list used
- handlers: services restarted or reloaded only when running, systemd_service module
- audit output fetch and copy fixed, failures warned
- pre and post audits skipped in check mode
- compliance facts carry audit details only when an audit ran
- README: SSSD group merging known issue
- ci: aws-actions/configure-aws-credentials 6.3.3
- ci: PR pipelines triggered by pull_request, not pull_request_target; fork and Dependabot PRs skipped
- ci: first-interaction welcome job removed
- ci: PR pipelines merged into lockdown_workflow.yml
- ci: each run publishes its result as a pipeline badge
- ci: test instance destroyed unless debug is enabled
- ci: aws-actions/configure-aws-credentials 6.3.2
- ci: actions/checkout 7.0.1, aws-actions/configure-aws-credentials 6.3.1
- ci: add-to-project action pinned to v2.0.1
- README: pipeline badges read the published results
- README rendered from the common template
- dependabot updates raised against the benchmark line
- audit binary syver v0.22.0
- rhel9cis_chrony_user: user chronyd runs as, passed to the audit
- 2.3.3: OPTIONS keeps one -u rhel9cis_chrony_user, chronyd restarted
- crypto policy module names NO-SSHWEAKCIPHERS and NO-SSHWEAKMACS
- 1.1.1.x, 3.1.2, 3.2.x: in-use modules set reboot required
- module unload failures reported unless the module is in use or builtin
- 1.1.1.6: overlayfs lines replaced
- 1.1.2.1.2 - 1.1.2.1.4: tmpfs /tmp from fstab gets the mount options
- mount option handlers keep the fstab source, type, dump and passno
- /tmp remount and tmp.mount reload errors reported
- 1.8.6: Enable=true commented out in the xdmcp section only
- 2.1.8, 2.1.14, 2.1.17: automation tag removed
- 4.1.5, 4.1.6: rules written as permanent, firewalld reloaded
- 4.1.x: ssh allowed when firewalld is not running
- 5.1.x: sshd settings set in the global section, Match blocks untouched
- 5.3.x: authselect custom profile edits skipped in check mode until the profile exists
- 5.4.2.1: extra UID 0 accounts locked with the user module
- 5.4.2.1: UID 0 discovery returns the accounts without failing
- 5.4.2.2: non-root GID 0 users moved to their own group, not removed
- 5.4.2.3: tagged audit
- 6.2.3.10: privileged command rules kept on tag-filtered runs
- 6.2.3.36, 6.3.3, 7.2.8: package-dependent tasks skipped in check mode until the package is installed
- 6.2.4.2 - 6.2.4.4: hidden audit log files included
- 7.1.11: world-writable and sticky-bit finds use the benchmark mount filter and exclusions
- 7.1.11: paths removed during the run skipped
- 7.2.9: skipped without interactive users
- auditd immutable state read from the kernel
- 60-disable_ipv6.conf: interfaces sorted, VLAN names written with /
- journald SystemKeepFree 500M, RuntimeKeepFree 50M
- UID_MIN and UID_MAX fall back to defaults when unset
- UID_MIN and UID_MAX discovered before the pre-remediation audit
- discovered UID_MIN and UID_MAX passed to the audit
- Restart rsyslog handler skipped in check mode without rsyslog
- initrd sysctl compare uses sha256sum
- discovery tasks report command errors
- 1.1.2.1.x: masked tmp.mount not taken as managing /tmp
- 5.2.6: every NOPASSWD tag on a line converted, empty exclude list handled
- 5.4.2.6: stricter root umask kept
- 5.4.3.3: stricter login.defs UMASK kept
- 6.1.3.1: log file owner and group set per file class
- 6.1.3.1: service account logs limited to accounts without a login shell
- 6.2.3.x: reboot flagged when the audit rules become immutable during the run
- molecule: verify tasks added, audit results compared
- pre-commit: ansible-lint v26.11.1
- 1.1.2.1.1: tmp.mount unmasked when /tmp is not mounted
- 1.2.1.3: rhel9cis_enable_repogpg can be set in inventory
- 1.3.1.2: selinux=0 and enforcing=0 removed from boot entries and /etc/kernel/cmdline
- 1.5.1 - 1.5.7: slash form of conflicting sysctl entries commented out
- 1.5.7: rhel9cis_ptrace_scope added
- 1.6.6: skipped when the crypto policy is not managed by the role
- 1.6.1: FUTURE policy kept when rhel9cis_crypto_policy is DEFAULT
- 1.8.1 - 1.8.3: other dconf profile databases kept, rhel9cis_dconf_db_name used throughout
- 2.3.2: chronyd restarted when chrony.conf changes
- 2.4.1.1: crond unmasked and started
- 3.3.x: conflicting sysctl entries commented out, running values reloaded when different
- 4.1.8: default zone drop kept
- 5.1.8: existing allow lists kept when rhel9cis_sshd_allowusers is not set
- 5.2.4, 5.2.5: other options on the same Defaults line kept
- 5.2.6: excluded users kept in user lists and continued lines
- 5.2.10: compliant and fractional timeouts kept
- 5.3.3.1.1, 5.3.3.1.2: every active faillock.conf entry set
- 5.3.3.1.3: root_unlock_time below 60 commented out
- 5.3.3.2.1 - 5.3.3.2.3, 5.3.3.2.5: old pwquality values removed without disruption_high
- 5.3.3.2.3: all complexity options removed in one run
- 5.3.3.x: authselect profile edits skipped when the custom profile does not exist
- 5.4.1.6: only accounts with a password expired
- 5.4.2.3: GID 0 groups with root in the name reported
- 5.4.3.2: TMOUT in other files commented out
- 6.1.1.3, 6.1.1.4, 6.1.2.7: settings after a blank line commented out on the first run
- 6.1.2.3: permissive modes tightened in place, stricter modes kept
- 6.1.2.14: logrotate global settings edited, not the last stanza
- 6.1.3.1: service account log groups checked
- 6.2.1.2, 6.2.1.3: every boot entry checked, no leading space in GRUB_CMDLINE_LINUX
- 6.2.3.36: reboot flagged when immutable rules are out of date
- 6.2.4.1 - 6.2.4.4: default audit log path used when auditd.conf is absent
- 7.1.11, 7.1.12: container image storage excluded
- 7.1.12: only the missing owner or group set
- 7.2.8: home modes set for users outside the UID range
- audit_only runs without run_audit

## November 2026 - QA fixes

- audit binary syver v0.20.0
- audit content in syver.yml - AUDIT_FILE syver.yml, syver_template tag
- audit_bin_verify_signature: optional gpg check of the signed syver checksums
- authselect select keeps features enabled on the current profile
- authselect handlers flushed after 5.3.x
- initrd rebuilt when its sysctl files differ, with rhel9cis_disruption_high
- rhel9cis_logfile_perms_exclude: log files left out of 6.1.3.1
- 2.1.18: nginx-plus removed with nginx (addresses https://github.com/ansible-lockdown/RHEL9-CIS/issues/483) - Thank you @JoannaSeen
- 1.4.2: every file in /boot/grub2 set root:root 0600, no files created (addresses https://github.com/ansible-lockdown/RHEL9-CIS/issues/479) - Thank you @rajsshah86
- 2.1.1: autofs masked when the package is absent
- 5.1.x: sshd settings placed before Include and Match
- 1.6.x, 5.1.5-5.1.7: crypto policy applied when the module is missing from the current policy
- 5.4.2.7: system accounts selected by UID below UID_MIN or 65534, playbook user excluded
- 5.4.2.7, 5.4.2.8: account names matched exactly
- interactive users exclude /usr/bin/false and match whole account names
- 5.4.1.x, 5.4.2.x, 7.2.2: user module never creates a home directory
- 5.4.1.1: PASS_MAX_DAYS discovery min and max order
- 5.4.1.5: existing user list follows rhel9cis_inactivelock.lock_days
- 5.4.2.2: removed accounts dropped from the captured user lists
- 5.3.3.1.3: even_deny_root and root_unlock_time removed in one run
- 5.4.3.1: nologin lines in /etc/shells commented out
- 5.4.3.4: compliant symbolic umask values left unchanged
- 6.1.3.1: log files rotated away or symlinked do not fail the run
- Grub2cfg handler failures no longer hidden
- bridge passes rhel9cis_mta_postfix_installed
- 1.2.2.1: package metadata refreshed before updating
- 7.2.8: ACLs skip home directories that do not exist
- 7.2.9: dot file owner matched by exact home path
- 3.1.2: wireless discovery expands /sys/class/net
- prelim cronie install gated on the 2.4.1.x rules
- rhel9cis_passwd_ocredit defaults to -1
- playbook user lock check matches the exact username
- lock and password asserts skipped for users in rhel9cis_sudoers_exclude_nopasswd_list
- check_mode false on read-only discovery tasks
- audit summary reports not run in check mode
- route flush handlers no longer write /etc/sysctl.conf
- IPv6 route flush skipped when ipv6.disable=1
- auditd rules reloaded whenever they are not immutable
- auditd immutable rules change requests a reboot
- 98_auditd_exception.rules excludes only the listed users
- set -o pipefail on all shell tasks
- bridge passes rhel9cis_default_zone, rhel9cis_dotperm_ansiblemanaged, rhel9cis_os_gpg_key_pubkey_name, rhel9cis_logfile_perms_exclude
- 1.7.1: warning checks the same motd files and OS ID or NAME as the audit
- 3.1.1: grubby runs when any boot entry lacks ipv6.disable=1
- 5.2.6: NOPASSWD exclusion matches whole names, indented lines and escaped characters
- 5.4.2.2: GID 0 account names matched exactly
- 5.4.2.7: accounts set to nologin dropped from the interactive user list
- 6.1.3.1: symlinked log files followed, /var/log/README kept at 0644
- sysctl post tasks and initrd rebuild tagged patch
- ipv4 route flush handler failures no longer ignored
- 5.1.x crypto policy template registers renamed
- molecule localhost and wsl run the audit
- rhel9cis_playbook_user passed to the audit
- community.crypto removed from requirements and meta
- stig and disa galaxy tags removed
- 7.2.4 - 7.2.6: unused pwck -r pipe removed
- README collections list re-rendered without community.crypto
- 5.1.x: rhel9cis_sshd_config_file passed to the audit
- rhel9cis_sshd_config_file comment names sshd_config, not ssh_config
- sshd config file touch idempotent

## Based on CIS Benchmark v3.0.0
## Initial

- benchmark_version v3.0.0 - 352 controls
- audit binary switched from goss to syver v0.13.0
- prelim_goss_available renamed prelim_audit_bin_available
- README audit section describes syver
- 119 controls renumbered to the v3.0.0 IDs
- 31 controls retired - nis, xinetd, sshd crypto policy, nftables, journald-only and journal-upload
- 86 controls added
- GDM lock controls merged into 1.8.3, 1.8.4 and 1.8.5
- 1.8.1 GDM removal moved to 2.1.20
- 1.5.x split into per-parameter sysctl and coredump controls
- 3.3.x split into 3.3.1.x (IPv4) and 3.3.2.x (IPv6) per-parameter controls
- section 4 firewalld only, 4.1.1 to 4.1.11
- section 6 re-filed - 6.1 logging, 6.2 auditd, 6.3 AIDE
- 6.2.3.x audit rules split per v3.0.0 control with their own keys
- journald and rsyslog configured together
- rhel9cis_syslog removed
- nftables variables and tasks removed
- NetworkManager install and variables removed
- 3.2.1 to 3.2.4 moved to level 1
- 4.1.5 manual, 6.2.3.36 automated
- 5.3.x authselect features enabled on the active profile
- PAM argument removal no longer corrupts the module field
- rsyslog TLS forwarding added - rhel9cis_remote_log_tls
- rhel9cis_aide_scan defaults to timer
- aidecheck service and timer templates added
- 99_auditd.rules created 0640
- 6.1.2.3 $FileCreateMode placed before the rules
- boot type facts set before the pre-remediation audit
- new variables rhel9cis_cockpit_server, rhel9cis_cockpit_mask, rhel9cis_firewalld_target, rhel9cis_loopback_firewall_zone, rhel9cis_firewalld_log_denied, rhel9cis_logrotate_maxage, rhel9cis_aide_report_url_syslog_facility
- rule toggles regenerated in v3.0.0 order
- vars/is_container.yml rebuilt on v3.0.0 IDs
- snmp_services unit corrected to snmpd.service
- bridge template emits 10 remediation gate variables for the audit
- company name MindPoint Group - A Quantum Sky Company
- injected top-level facts replaced with ansible_facts lookups
- README rendered from the canonical template
- 1.1.1.11 fs_with_cves.sh combines both v3.0.0 audit scripts - all kernels, nested modules, loaded vs loadable, dependencies of mounted filesystems
- NIST800-53R5 tags aligned to the v3.0.0 benchmark references and CIS WorkBench
- NIST800-53R5 tags added to every control
- CCI tags added from the v3.0.0 benchmark references
- tmp.mount enabled and unmasked when rhel9cis_tmp_svc is true
- unreachable Systemd restart tmp.mount handler removed
- rhel9cis_tmp_svc defaults to auto - /tmp method discovered from tmp.mount
- 1.4.2 EFI fstab check tolerates no /boot/efi entry
- 1.4.1 and 1.4.2 disabled in containers
- 5.4.2.5 root PATH falls back to a root login shell when sudo is refused
- auditd handlers skipped in containers
- molecule platform set by MOLECULE_DOCKER_PLATFORM
- #468 1.5.9 skipped when /etc/systemd/coredump.conf is absent, matching 1.5.10
- 5.4.2.6 root .bash_profile and .bashrc mode u-x,go-wx
- 1.2.1.1 GPG key commands unquoted, key check now fails on a missing key
- 1.3.1.6 tagged level2
- pre and post audit runs fail on a run_audit.sh error
- warn_control_id moved from blocks to the warning_facts imports
- 1.4.2-1.4.4 vars moved onto the consuming tasks
- 5.1.17 MaxAuthTries regexp matches its siblings
- 5.2.6 NOPASSWD removal works with an empty exclude list
- 5.2.10 timestamp_timeout discovery skips commented lines
- unused registers removed - discovered_audit_rules_updated, discovered_sugroup, prelim_interactive_uids
- stale v1/v2 control IDs in comments, auditd task name and molecule wsl toggles updated
- molecule root password hash uses a fixed salt
- molecule README updated for v3.0.0, split defaults and syver

## CIS Benchmark 2.0.0
## November 2026 - public issue fixes

- 1.4.2: every file in /boot/grub2 set root:root 0600, no files created (addresses https://github.com/ansible-lockdown/RHEL9-CIS/issues/479) - Thank you @rajsshah86
- 2.1.18: nginx-plus removed with nginx (addresses https://github.com/ansible-lockdown/RHEL9-CIS/issues/483) - Thank you @JoannaSeen
- 5.4.3.3: weak umask tightened in /etc/bashrc and /etc/profile.d (addresses https://github.com/ansible-lockdown/RHEL9-CIS/issues/481) - Thank you @muhammadnourmanhadi
- 5.4.3.3: login.defs UMASK set by lineinfile, comments left unchanged
- 5.4.3.3: stricter and compliant symbolic umask values left unchanged
- auditd immutable rules change requests a reboot
- auditd rules reloaded whenever they are not immutable
- route flush handlers no longer write /etc/sysctl.conf
- ipv4 route flush handler failures no longer ignored
- IPv6 route flush skipped when ipv6.disable=1
- Grub2cfg handler failures no longer hidden
- 98_auditd_exception.rules excludes only the listed users
- playbook user lock check matches the exact username
- lock and password asserts skipped for users in rhel9cis_sudoers_exclude_nopasswd_list
- interactive users exclude /usr/bin/false and match whole account names
- check_mode false on read-only discovery tasks
- audit summary reports not run in check mode
- audit run fails on a run_audit.sh error
- unused, duplicate and orphan registers removed
- tasks/check_prereqs.yml removed, never imported
- initrd rebuilt when its sysctl files differ, with rhel9cis_disruption_high
- sysctl post tasks and initrd rebuild tagged patch
- crypto policy module check uses rhel9cis_additional_crypto_policy_module
- rhel9cis_passwd_ocredit defaults to -1
- pwcomplexity template pragma no longer rendered
- snmp service name snmpd.service
- relative symbolic modes on the compliance facts directory and file
- bridge passes rhel9cis_sudoers_exclude_nopasswd_list
- bridge passes rhel9cis_mta_postfix_installed
- 1.1.2.x: partition missing warnings fire
- 1.6.x, 5.1.4 - 5.1.6: crypto policy applied when the module is missing from the current policy
- 2.1.1: autofs masked when the package is absent
- 3.1.1: grubby runs when any boot entry lacks ipv6.disable=1
- 3.1.2: wireless discovery expands /sys/class/net
- 3.1.2: wireless modules set un-loadable, deny listed and unloaded
- 3.2.1 - 3.2.4: modules set to /bin/false
- 4.3.4: loopback drop rules not re-added once counters move
- 5.1.x: sshd settings placed before Include and Match
- 5.2.4: NOPASSWD exclusion matches whole names
- 5.3.3.1.3: even_deny_root and root_unlock_time removed in one run
- 5.4.1.x, 5.4.2.x, 7.2.2: user module never creates a home directory
- 5.4.1.1: PASS_MAX_DAYS discovery min and max order
- 5.4.1.5: existing user list follows rhel9cis_inactivelock.lock_days
- 5.4.2.2: GID 0 account names matched exactly
- 5.4.2.2: removed accounts dropped from the captured user lists
- 5.4.2.7: system accounts selected by UID below UID_MIN or 65534, playbook user excluded
- 5.4.2.7, 5.4.2.8: account names matched exactly
- 5.4.2.7: accounts set to nologin dropped from the interactive user list
- 5.4.3.1: nologin lines in /etc/shells commented out
- 6.2.1.2: journal file modes set in tmpfiles override and on existing journals
- 6.2.1.4: rsyslog started when it is the logging system
- 6.2.2.1.3: systemd-journal-upload started
- 6.2.2.1.3: skipped when systemd-journal-remote is neither installed nor installed by 6.2.2.1.1
- 1.2.2.1: package metadata refreshed before updating
- workflow actions pinned to release tags, actions.lock and dependabot for github-actions
- 6.2.4.1: symlinked log files followed, README kept at 0664 or stricter
- 6.3.1.1: audit package checks use the real package names
- 6.3.3.21: augenrules check accepts rc 1
- 6.3.4.2 - 6.3.4.4: every audit log file covered, log_group set
- 7.2.4 - 7.2.6: unused pwck -r pipe removed
- 7.2.6: warning reads the registered result
- 7.2.7: duplicate group names read from the group database
- 7.2.8: ACLs skip home directories that do not exist
- 7.2.9: dot file owner matched by exact home path

## Based on CIS Benchmark v2.0.0
## Oct2026 - public issue fixes

- company name MindPoint Group - A Quantum Sky Company
- #468 1.5.3 skipped when /etc/systemd/coredump.conf is absent, matching 1.5.4 thanks to @matagyula
- #468 journald.conf.d created when any of 6.2.1.3, 6.2.2.2, 6.2.2.3 or 6.2.2.4 is enabled thanks to @matagyula
- auditd stop and start handlers skipped in containers
- augenrules reload handler guarded when 6.3.3.x did not run
- privileged commands discovery - pipefail no longer joined to the loop, excluded mounts applied
- 99_auditd.rules mode u-x,g-wx,o-rwx
- 3.2.1-3.2.4 modprobe loops use per-item regexp and line
- prelim_interactive_users initialised empty
- remount_tmp busy warning keyed on msg
- tmp.mount enabled and unmasked on remount
- unreachable Systemd restart tmp.mount handler removed
- failed_when state checks use a list, not a string
- 6.3.4.5 loop defaults to an empty list
- ansible_interfaces, ansible_env and ansible_local moved to ansible_facts
- boot type detected before the pre-remediation audit, so the audit receives rhel9cis_legacy_boot
- 5.4.2.6 root .bash_profile mode u-x,go-wx, matching the rootfiles tmpfiles 0644 reset at boot

## Sept2026 - public issue fixes

- #431 container discovery no longer errors when ansible_facts.virtualization_type is undefined thanks to @bbaassssiiee
- #464 aide tasks 6.1.1/6.1.2/6.1.3 now gated on rhel9cis_config_aide before the registered stat is read thanks to @BFG73 and @rajsshah86
- #465 NO-WEAKMAC.pmod uses the CIS documented wildcard mac = -*-64* thanks to @oppie81
- #466 NO-SSHWEAKCIPHERS.pmod emits the cbc exclusions before -CHACHA20-POLY1305 thanks to @oppie81
- #467 reviewed and no change needed - NO-SHA1 alone already clears hash@rpm from CURRENT.pol and 1.6.3 passes, thanks to @oppie81
- 7.1.13 find -perm moved inside the parens so the SUID/SGID search runs at all
- 1.2.1.3 block gained the patch tag, so --tags patch reaches the repo_gpgcheck remediation
- 1.2.1.3 repo file regexp corrected from =s*0 to =\s*0
- 1.6.6, 1.6.7 retagged manual and 5.3.2.1 retagged automated to match v2.0.0
- 1.6.1 and 6.3.4.4 titles aligned to the v2.0.0 benchmark wording
- 5.1.15 defaults comment corrected from 5.2.15
- bridge template emits rhel9cis_enable_repogpg and rhel9cis_rhel_default_repo so the audit can follow the 1.2.1.3 gate
- 5.3.2.1 authselect select now runs only when the live profile or its features differ, so it no longer reports changed and leaves a backup dir on every run
- 6.2.1.1, 6.2.1.2 and 7.1.13 gained the patch tag - all three write but were tagged audit only, so --tags patch skipped them
- rhel9cis_nft_tables_saveruleset now defaults true - without it the reboot the role triggers leaves the host with no nftables rules
- nftables ruleset captured with nft -s so packet counters cannot drift the saved file
- 5.3.3.2.7 - Corrected the file and value for the control thanks to @defnotyujine

## Aug2026 - QA pass

- handlers updated
- nftables readdressed
- optional nftables ruleset persistence added - rhel9cis_nft_tables_saveruleset (default false)
  writes the live ruleset to /etc/nftables/cis.nft and includes it from /etc/sysconfig/nftables.conf
- audit goss file renamed
- several typos and lint
- 7.2.8 updated so only interactive users home dirs are changed
- #457 fixed nginx service nae thansk to @jayTeeG78
- audit and defaults tidy up now default/main/{filename}.yml
- bracket notation updated
- tmp handler updates - taken from 2 different feedback loops
  - RHEL9-CIS #459 (@Thulium-Drake)
  - RHEL10-CIS #112 (@rajsshah86)
- 5.2.4 password assert in tasks/main.yml now carries level2 tags - it was tags: always
  so a level1-server run still executed a level2 assertion
  - RHEL10-CIS #105 (@mindrb)
- crypto policy now applied when only rhel9cis_crypto_policy changes - 1.6.1 is a debug
  task so it never reported changed and never notified its handlers
  - RHEL10-CIS #111 (@priteau)
- prelim sshd_config.d/50-redhat.conf check tagged for rule_5.1.10/rule_5.1.11 - level
  scoped runs selected the consumer without the producer and failed on an undefined register
- README updates and updated contributing and contributors

## July 2026 — QA pass: cross-repo alignment, variable rename, and lint fixes

- Fixed template typo in templates/etc/systemd/system/tmp.mount.j2: YOUR CHANGED -> YOUR CHANGES
- Renamed rhel9cis_rule_enable_repogpg to rhel9cis_enable_repogpg in defaults/main.yml,
  vars/RedHat.yml, vars/AlmaLinux.yml, vars/OracleLinux.yml, and tasks/section_1/cis_1.2.1.x.yml
  (_rule_ prefix is reserved for X.Y.Z control toggles only)
- Added copyright_year: '2026' to defaults/main.yml
- Fixed prelim.yml level tags: level1_server/level1_workstation -> level1-server/level1-workstation
- Corrected rhel9cis_legacy_boot from true to false to match remediation default
- Corrected rhel9cis_set_boot_pass from true to false to match remediation default
- Renamed rhel9cis_rule_enable_repogpg to rhel9cis_enable_repogpg in vars/CIS.yml
- Added CONTRIBUTING.md with DCO signing and PR workflow guidelines
- Thanks to @xdkreij issue #450 ability to change location for files to run e.g.1.1.1.9
- Thanks to @thuliumdrake issue #451 newer aide changes now cause config issues fix.
- Thanks to @ChrisW-TX issue #452 enable multiline warning banner in the template
- Updated location that goss is taken from goss-org moved to krameff
- thanks to @defnotyujine
  - tmp mount handler changed to import_tasks
- bumped actions/checkout version
- updated workflows

## June 2026 — QA pass: service defaults, version, and hygiene fixes

- Behavior change: rhel9cis_nfs_server, rhel9cis_rpc_server, and rhel9cis_nis_server now
  default to false (were true, contradicting *_mask: true -- services configured to run
  and be masked simultaneously; mask wins at OS level making server: true a dead path)
- Updated min_ansible_version from 2.10.1 to 2.16.1 in meta/main.yml and vars/main.yml
- Removed export_badges_public.yml and update_galaxy.yml from .github/workflows/
  (public-mirror-only workflows do not belong in this private repo)
- Fixed LICENSE copyright casing: Mindpoint -> MindPoint
- Rebranded README Twitter badge to X (x.com/AnsibleLockdown)
- Added qa_report.md, prompt.md, test_inv to .gitignore
- section 2.1 packages and service moved from hard coded to vars/main.yml to enable ore agnostic OS setups
- tmp mount addresses and aligned with other repos
- 5.2.4 logic in tasks/main.ylm updated and defaults/main.yml comments
- pipefail and shell args added
- ansible dot notation changed to e.g. ansible_facts['packages']

## April 2026

- bootloader password logic improved thanks to skullbringer on discord community
- 7.1.12 and 7.1.13 fixed thanks to @bubaimondalsch #440
- 4.3 tags updated
- 2.1.x - improve logic for mask/disable/stop thanks to @numericillustration #434

## March 2026 — workspace alignment

- Common files aligned to std
- workflows updates
- titles updates
- levels aligned
- auditd improvement
- grammar, lint
- vars naming
- Linting: converted ~75 single-item when: conditions from list to inline format
- Linting: added blank line after --- YAML document marker in 10 files
- Linting: fixed register: key order in 8 tasks (now appears after changed_when/failed_when)
- Linting: fixed spelling typo sddr → saddr in cis_4.3.x.yml
- Defaults: added justification comments for service client and bluetooth variables

## Based on CIS v2.0.0

# Feb26 2
#430 thanks to @numericillustration - 5.4.2.5 missing echo

# Feb26 1
- QA Fixes
- .j2 Branding Update
- Added rhel9cis_uses_root variable definition for 5.4.2.5 root PATH integrity task
- fixed spelling and grammar across defaults/main.yml, Changelog.md, README.md, tasks/main.yml, and vars/main.yml
- Fixed incorrect product reference in vars/main.yml comment (ubtu24cis -> rhel9cis)
- Fixed broken Changelog link in README.md (case mismatch)
- Added var-naming[read-only] to ansible-lint skip list for molecule files
- Bootloader password logic updated with salt and hash options
- Added passlib dependency documentation for bootloader password hash
- Updated company title
- Tidied up comments and variables for bootloader password
- Removed scheduled tasks
- Fixed typo thanks to Eugene @Frequentis
- Unused variable audit: wired up all unused variables, removed legacy references
- Updated chrony template to use rhel9cis_chrony_server_makestep, rtcsync, and minsources variables instead of hardcoded values
- Wired up rhel9cis_authselect_custom_profile_create toggle in authselect profile creation task
- Fixed task 5.3.3.2.7/5.3.3.2.8 mislabeling: separated password quality enforce and root enforce into correct tasks
- Wired up audit_capture_files_dir in audit_only workflow for file capture to control node
- Clarified rhel9cis_root_unlock_time documentation for commented-out alternative usage
- Removed legacy rhel9cis_rule_1_1_10 from molecule converge files and is_container.yml
- Fixed wrong variable name rhel9cis_unowned_group to rhel9cis_ungrouped_group in tasks/section_7/cis_7.1.x.yml
- Added rhel9cis_install_network_manager toggle to 3.1.2 wireless interfaces task

## 2.0.4 - Based on CIS v2.0.0

addressed issue #419, thank you @aaronk1
addressed issue #418 thank you @bbaassssiiee
Added better sysctl logic to disable IPv6
Added option to disable IPv6 via sysctl (original method) or via the kernel
pre-commit updates
public issue #410 thanks to @kpi-nourman
public issue #413 thanks to @bbaassssiiee
Public issues incorporated
Workflow updates
Pre-commit updates
README latest versions
Audit improvements and max-concurrent option added
Benchmark version variable in audit template
fixed typo thanks to @fragglexarmy #393
fixed typo thanks to @trumbaut #397 & #399
updated auditd template to be 2.19 compliant
PR345 thanks to thulium-drake boot password hash - if used needs passlib module
tidy up tags on tasks/main.yml

## 2.0.3 - Based on CIS v2.0.0

- Thank you @fragglexarmy
  - addressed Public issue 387
- Addressed Public issue 382 to improve regex logic on 5.4.2.4
- Improvement on crypto policy managed controls with var logic
- Thanks to @polski-g
  - addressed issue 384
- update command to shell module on tasks
- Thanks to @numericillustration
  - Public PR 380
  - systemd_service rolled back to systemd for < ansible 2.14
- Thanks to @bgro and @Kodebach
  - Public PR 371
  - updated to user sudo check 5.2.4
- Thanks to @DianaMariaDDM
  - Public PR 367
  - updated several typos
- Thanks to @polski-g
  - Public PR 364
  - gdm section 1.8 improvements
- Thanks to @chrispipo
  - Public PR 350
  - change insert before for rsyslog setting
- Thanks to @thesmilinglord
  - public issue 377
  - change 1.3 from include task to import for tagging
- Thanks to @Fredouye
  - public issue 372
  - allow password with different locale

## 2.0.2 - Based on CIS v2.0.0

- Update to audit_only to allow fetching results
- resolved false warning for fetch audit
- fix root user check
- Improved documentation and variable compilation for crypto policies
- Addresses #318 - Thank you @kodebach & @bgro
  - Improved logic for 5.2.4 to exclude rhel9cis_sudoers_exclude_nopasswd_list in pre-check tasks/main.yml

## 2.0.1 - Based on CIS v2.0.0

- Thanks to @polski-g several issues and improvements added
- Improved testing for 50-redhat.conf for ssh
- 5.1.x regexp improvements
- Improved root password check
- egrep command changed to grep -E

## 2.0.0 - Based on CIS v2.0.0

- #322, #325 - thanks to @mindrb
- #320 - thanks to @anup-ad

## 1.1.6 - Based on CIS v1.0.0

- #190 - thanks to @ipruteanu-sie
  - addressed requirements in PR with alternate method
- #191 - thanks to @numericillustration
  - Addressed authselect for pam
- #193 thanks to brakkio86

## 1.1.5 - Based on CIS v1.0.0

- added new interactive user discoveries
  - updated controls 6.2.10-6.2.14
- audit
  - steps moved to prelim
  - update to copy and archive logic and variables
- removed vars not used
- updated quotes used in mode tasks
- pre-commit update
- issues addressed
  - #190 thanks to @ipruteanu-sie
    - aligned logic for user shadow suite params (aligned with other repos)
    - new variables to force changes to existing users added 5.6.1.1 - 5.6.1.2
  - #198 thanks to @brakkio86

## 1.1.4 - Based on CIS v1.0.0

- 1.2.1 new option for a new system to import gpg key for 1.2.1 to pass redhat only
- thanks to @ipruteanu-sie
  - #156
  - #165
  - #180
  - #181
  - #183
  - #184

## 1.1.3 - Based on CIS v1.0.0

- updated goss binary to 0.4.4
- moved majority of audit variables to vars/audit.yml
- new function to enable audit_only using remediation
- removed some dupes in audit config

## 1.1.2 - Based on CIS v1.0.0

- updated audit binary versions - aligned with rhel9-cis-audit
- lint updates
- .secrets updated
- file mode quoted
- updated 5.6.5 thanks to feedback from S!ghs on discord community

## 1.1.1 - Based on CIS v1.0.0

- thanks to @agbrowne
  - [#90](https://github.com/ansible-lockdown/RHEL9-CIS/issues/90)

- thanks to @mnasiadka
  - [#54](https://github.com/ansible-lockdown/RHEL9-CIS/pull/54)

## 1.1.0

- new workflow configuration
  - Allowing devel and main configs
  - IaC code found in alternate repo for easier mgmt
- Added pre-commit config - Does not have to be used but can improve things
  - .pre-commit-config.yaml
  - .secrets.baseline
  - gitleaks and secrets detection

- updated to logic in 5.6.5
- lint updates to 6.1.x
- readme updates
- audit control updates and variable name changes
  - ability to run audit on arm64(e.g. pi or M1/2) too thanks to @lucab85 #77
- tidy up README adopted PR #78 thanks to @lucab85
- moved Makefile requirements to .config/
- removed .ansible.cfg and local.yml

## 1.0.10

- [#72](https://github.com/ansible-lockdown/RHEL9-CIS/issues/72)
  - Only run check when playbook user not a superuser
- fix for 5.5.3 thanks to @nrg-fv

## 1.0.9

fixed assert for user password set

thanks to @byjunks
[#66](https://github.com/ansible-lockdown/RHEL9-CIS/issues/66)

## 1.0.8

rule_1.10 improvements allowing for module checking (useful for AD)

## 1.0.7

lint and yaml updates
improvements to 6.1.10, 6.1.11, 6.1.13, 6.1.14
4.1.3.6 updated on process discovery

## 1.0.6

updated yamllint as galaxy doesn't honour local settings
removed empty lines in files

## 1.0.5

updated yamllint
removed empty lines after lint
initial molecule added
galaxy workflow updated

## 1.0.4

#40 tmp systemd file variable naming update
#41 5.3.7 logic and rewrite - tidy up prelim for sugroup work - audit updated

## 1.0.3

Update to auditd components improve idempotency and tidy up
Added a warning to check diff if any changes to template file (if template file exists) else its new.
workflow update to remove the urandom update
skip 5.6.6 root password check
variable naming
OracleLinux support added
#38 journald restart amendment thanks to @bdwyertech

## 1.0.2

thanks to @smatterchew
#30 ability to change sshd config file to use dropin file instead.

thanks to @I-am-MoS
#34 create user.cfg if not present

Aligned benchmark audit version with remediate release

## 1.0.1

Control 6_2_16 new variable added thanks to @dulin_gnet on rhel8
Will not follow symlink in home directories and amend permissions.

- rhel_09_6_2_16_home_follow_symlink: false

## Initial CIS v1.0.0 - released Dec 2022

### Official CIS release

Jan-2023 release

- updated ansible minimum to 2.10
- Lint file updates and improvements
- auditd now shows diff after initial template added
- many control rewritten
- Many controls moved ID references
- Audit updates aligned
- Command warn arg removed
- Ansible 2.14 now supported
- makefile added (hopefully help some)
- fqcn added to all controls
- some controls rewritten using module rather than shell
- typo fixes from rhel_08 inheritance
- workflow update for 5.6.6 to set random root password to allow for testing
- incorporates issues
  - #23
  - #24
- New option to add faillock for users without authselect - defaults/main 5.4.2

## 0.5

- audit path updated and output file name

### Taken from RHEL8-CIS issues and PRs

- #209 5.6.5 rewrite umask settings
- #220 tidy up and align variables
- #226 Thanks to Thulium-Drake
  -Extended the auditd config required value for auditd space left percentage (not part of CIS Benchmark but required for auditd to run correctly in some cases)

- #227 thanks to OscarElits
  - chrony files now RH expected locations
- #228 Thanks to benbulll
  - audit binary copy var missing

## 0.4

- Added assertion that ansible_user has password set for rule 5.3.4
- RockyLinux now supported - release since initial branches
- gpg check updates
- audit out dir now /opt
- lint updates and improvements
- workflow updates and improvements moved to rocky image
- selinux regexp improvements
- warning summary now at end of play
- advanced auditd options to exclude users in POST section
- Issues fixed thanks to fgierlinger
  - [#21](https://github.com/ansible-lockdown/RHEL9-CIS/issues/21)
  - [#22](https://github.com/ansible-lockdown/RHEL9-CIS/issues/22)

## 0.3

- update to auditd template
  - uses facts and template new variable
    - update_audit_template (default false)
- sysctl template updates and idempotency improvements
- container discovery usage improvements
- 3.4.1.5 discovery improvement
- 5.6.1.4 discovery improvement
- logrotate process logrotate.timer
- tidy up become:
- logic improvements

## 0.2

- not all controls work with rhel8 releases any longer
  - selinux disabled 1.6.1.4
  - logrotate - 4.3.x
- updated to rhel8cis v2.0 benchmark requirements
- removed iptables firewall controls (not valid on rhel9)
- added more to logrotate 4.3.x - sure to logrotate now a separate package
- grub path now standard to /boot/grub2/grub.cfg
- 1.6.1.4 from rh8 removed as selinux.cfg doesnt disable selinux any longer
- workflow update
- removed doc update

## 0.1

- change to include statements
- prelim and package facts discovery
- commands module removed and moved to shell
  - added

```yml
args:
    warn: false
```

- update boolean values to true/false
- 3.4.2 improved checks for package presence
- changed to assert for OS/release and ansible version

## Initial

- based on RHEL8 currently as RH or CIS not GA
- Changes to systctl, auditd, aide cron changes to utilise templates - see issue #1
- Collection statement added to meta/main.yml using only community-general
- aide crontab moved to template due to module change
