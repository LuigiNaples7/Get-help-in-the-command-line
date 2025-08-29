# Get-help-in-the-command-line
As a security analyst, we won’t have all the answers all the time. Linux is that you can get help right through the command line. We’ll use the man and whatis commands to get information on other commands and how they work. Also use the apropos command to search the manual page for a command with a specified string.  

Scenario
In this scenario, I have to find more information about commands that I need to use. I also need to discover which command to use to perform a certain task.

Here’s how I’ll do this task: First, I’ll explore a few commands I can use in the shell to learn more about other commands. Next, I’ll find an option I need to add to a command. Third, I’ll use a command to get a brief description of commands so you can identify their differences. Finally, I’ll identify the command I need to perform a task.

Task 1. Learn more about commands
In this task, you need to explore a few commands you can use in the shell to learn more about the functionality of other commands.

First, imagine you can’t quite remember what the cat command does and want a quick reminder.
Run the whatis command to get a short description of cat.

analyst@2d2cb4427e9c:~$ whatis cat
cat (1)              - concatenate files and print on the standard ou...
analyst@2d2cb4427e9c:~$ 

Next, imagine that you want more details about cat and all of its options.

Use the man command to get more details about cat.
The man command returns a general description of cat and information about each of its options:

analyst@2d2cb4427e9c:~$ man cat
CAT(1)                       User Commands                      CAT(1)

NAME
       cat - concatenate files and print on the standard output

SYNOPSIS
       cat [OPTION]... [FILE]...

DESCRIPTION
       Concatenate FILE(s) to standard output.

       With no FILE, or when FILE is -, read standard input.

       -A, --show-all
              equivalent to -vET

       -b, --number-nonblank
              number nonempty output lines, overrides -n

       -e     equivalent to -vE

       -E, --show-ends
              display $ at end of each line

       -n, --number
              number all output lines

       -s, --squeeze-blank
              suppress repeated empty output lines

       -t     equivalent to -vT

       -T, --show-tabs
              display TAB characters as ^I

       -u     (ignored)

       -v, --show-nonprinting
              use ^ and M- notation, except for LFD and TAB

       --help display this help and exit

       --version
              output version information and exit

EXAMPLES
       cat f - g
              Output  f's contents, then standard input, then g's con-
              tents.

       cat    Copy standard input to standard output.

AUTHOR
       Written by Torbjorn Granlund and Richard M. Stallman.

REPORTING BUGS
       GNU coreutils online help:  <https://www.gnu.org/software/core-
       utils/>
       Report   any   translation   bugs  to  <https://translationpro-
       ject.org/team/>

COPYRIGHT
       Copyright (C) 2020  Free  Software  Foundation,  Inc.   License
       GPLv3+:   GNU  GPL  version  3  or  later  <https://gnu.org/li-
       censes/gpl.html>.
       This is free software: you are free to change and  redistribute
       it.  There is NO WARRANTY, to the extent permitted by law.

SEE ALSO
       tac(1)

       Full documentation <https://www.gnu.org/software/coreutils/cat>
       or available locally via: info '(coreutils) cat invocation'

GNU coreutils 8.32          September 2020                      CAT(1)

Press Q to exit this manual page.
Now, imagine you’ve remembered there’s a command that prints just the first part of a file, but you can’t remember the exact command. The apropos command is useful in these instances. You can use keywords with apropos to find a command.

Use apropos to find a command that returns the first part of a file:

analyst@2d2cb4427e9c:~$ apropos -a first part file
head (1)             - output the first part of files

Task 2. Explore the useradd command
In this task, imagine that you want to set the expiration date for a temporary user account. You know that you need to use the useradd command for this, but you’re not quite sure how to complete the task. You realize it might involve adding an option to the command.

Use the most appropriate Linux command to get help on the useradd command and learn more about all of its options.

analyst@2d2cb4427e9c:~$ man useradd
USERADD(8)            System Management Commands            USERADD(8)

NAME
       useradd - create a new user or update default new user
       information

SYNOPSIS
       useradd [options] LOGIN

       useradd -D

       useradd -D [options]

DESCRIPTION
       useradd is a low level utility for adding users. On Debian,
       administrators should usually use adduser(8) instead.

       When invoked without the -D option, the useradd command creates
       a new user account using the values specified on the command
       line plus the default values from the system. Depending on
       command line options, the useradd command will update system
       files and may also create the new user's home directory and
       copy initial files.

       By default, a group will also be created for the new user (see
       -g, -N, -U, and USERGROUPS_ENAB).

OPTIONS
       The options which apply to the useradd command are:

       --badname
           Allow names that do not conform to standards.

       -b, --base-dir BASE_DIR
           The default base directory for the system if -d HOME_DIR is
           not specified.  BASE_DIR is concatenated with the account
           name to define the home directory. If the -m option is not
           used, BASE_DIR must exist.

           If this option is not specified, useradd will use the base
           directory specified by the HOME variable in
           /etc/default/useradd, or /home by default.

       -c, --comment COMMENT
           Any text string. It is generally a short description of the
           login, and is currently used as the field for the user's
           full name.

       -d, --home-dir HOME_DIR
           The new user will be created using HOME_DIR as the value
           for the user's login directory. The default is to append
           the LOGIN name to BASE_DIR and use that as the login
           directory name. The directory HOME_DIR does not have to
           exist but will not be created if it is missing.

       -D, --defaults
           See below, the subsection "Changing the default values".

       -e, --expiredate EXPIRE_DATE
           The date on which the user account will be disabled. The
           date is specified in the format YYYY-MM-DD.

           If not specified, useradd will use the default expiry date
           specified by the EXPIRE variable in /etc/default/useradd,
           or an empty string (no expiry) by default.

       -f, --inactive INACTIVE
           The number of days after a password expires until the
           account is permanently disabled. A value of 0 disables the
           account as soon as the password has expired, and a value of
           -1 disables the feature.

           If not specified, useradd will use the default inactivity
           period specified by the INACTIVE variable in
           /etc/default/useradd, or -1 by default.

       -g, --gid GROUP
           The group name or number of the user's initial login group.
           The group name must exist. A group number must refer to an
           already existing group.

           If not specified, the behavior of useradd will depend on
           the USERGROUPS_ENAB variable in /etc/login.defs. If this
           variable is set to yes (or -U/--user-group is specified on
           the command line), a group will be created for the user,
           with the same name as her loginname. If the variable is set
           to no (or -N/--no-user-group is specified on the command
           line), useradd will set the primary group of the new user
           to the value specified by the GROUP variable in
           /etc/default/useradd, or 100 by default.

       -G, --groups GROUP1[,GROUP2,...[,GROUPN]]]
           A list of supplementary groups which the user is also a
           member of. Each group is separated from the next by a
           comma, with no intervening whitespace. The groups are
           subject to the same restrictions as the group given with
           the -g option. The default is for the user to belong only
           to the initial group.

       -h, --help
           Display help message and exit.

       -k, --skel SKEL_DIR
           The skeleton directory, which contains files and
           directories to be copied in the user's home directory, when
           the home directory is created by useradd.

           This option is only valid if the -m (or --create-home)
           option is specified.

           If this option is not set, the skeleton directory is
           defined by the SKEL variable in /etc/default/useradd or, by
           default, /etc/skel.

           If possible, the ACLs and extended attributes are copied.

       -K, --key KEY=VALUE
           Overrides /etc/login.defs defaults (UID_MIN, UID_MAX,
           UMASK, PASS_MAX_DAYS and others).

           Example: -K PASS_MAX_DAYS=-1 can be used when creating
           system account to turn off password aging, even though
           system account has no password at all. Multiple -K options
           can be specified, e.g.: -K UID_MIN=100  -K UID_MAX=499

       -l, --no-log-init
           Do not add the user to the lastlog and faillog databases.

           By default, the user's entries in the lastlog and faillog
           databases are reset to avoid reusing the entry from a
           previously deleted user.

           For the compatibility with previous Debian's useradd, the
           -O option is also supported.

       -m, --create-home
           Create the user's home directory if it does not exist. The
           files and directories contained in the skeleton directory
           (which can be defined with the -k option) will be copied to
           the home directory.

           By default, if this option is not specified and CREATE_HOME
           is not enabled, no home directories are created.

       -M, --no-create-home
           Do no create the user's home directory, even if the system
           wide setting from /etc/login.defs (CREATE_HOME) is set to
           yes.

       -N, --no-user-group
           Do not create a group with the same name as the user, but
           add the user to the group specified by the -g option or by
           the GROUP variable in /etc/default/useradd.

           The default behavior (if the -g, -N, and -U options are not
           specified) is defined by the USERGROUPS_ENAB variable in
           /etc/login.defs.

       -o, --non-unique
           Allow the creation of a user account with a duplicate
           (non-unique) UID.

           This option is only valid in combination with the -u
           option.

       -p, --password PASSWORD
           The encrypted password, as returned by crypt(3). The
           default is to disable the password.

           Note: This option is not recommended because the password
           (or encrypted password) will be visible by users listing
           the processes.

           You should make sure the password respects the system's
           password policy.

       -r, --system
           Create a system account.

           System users will be created with no aging information in
           /etc/shadow, and their numeric identifiers are chosen in
           the SYS_UID_MIN-SYS_UID_MAX range, defined in
           /etc/login.defs, instead of UID_MIN-UID_MAX (and their GID
           counterparts for the creation of groups).

           Note that useradd will not create a home directory for such
           a user, regardless of the default setting in
           /etc/login.defs (CREATE_HOME). You have to specify the -m
           options if you want a home directory for a system account
           to be created.

       -R, --root CHROOT_DIR
           Apply changes in the CHROOT_DIR directory and use the
           configuration files from the CHROOT_DIR directory.

       -P, --prefix PREFIX_DIR
           Apply changes in the PREFIX_DIR directory and use the
           configuration files from the PREFIX_DIR directory. This
           option does not chroot and is intended for preparing a
           cross-compilation target. Some limitations: NIS and LDAP
           users/groups are not verified. PAM authentication is using
           the host files. No SELINUX support.

       -s, --shell SHELL
           The name of the user's login shell. The default is to leave
           this field blank, which causes the system to select the
           default login shell specified by the SHELL variable in
           /etc/default/useradd, or an empty string by default.

       -u, --uid UID
           The numerical value of the user's ID. This value must be
           unique, unless the -o option is used. The value must be
           non-negative. The default is to use the smallest ID value
           greater than or equal to UID_MIN and greater than every
           other user.

           See also the -r option and the UID_MAX description.

       -U, --user-group
           Create a group with the same name as the user, and add the
           user to this group.

           The default behavior (if the -g, -N, and -U options are not
           specified) is defined by the USERGROUPS_ENAB variable in
           /etc/login.defs.

       -Z, --selinux-user SEUSER
           The SELinux user for the user's login. The default is to
           leave this field blank, which causes the system to select
           the default SELinux user.

   Changing the default values
       When invoked with only the -D option, useradd will display the
       current default values. When invoked with -D plus other
       options, useradd will update the default values for the
       specified options. Valid default-changing options are:

       -b, --base-dir BASE_DIR
           The path prefix for a new user's home directory. The user's
           name will be affixed to the end of BASE_DIR to form the new
           user's home directory name, if the -d option is not used
           when creating a new account.

           This option sets the HOME variable in /etc/default/useradd.

       -e, --expiredate EXPIRE_DATE
           The date on which the user account is disabled.

           This option sets the EXPIRE variable in
           /etc/default/useradd.

       -f, --inactive INACTIVE
           The number of days after a password has expired before the
           account will be disabled.

           This option sets the INACTIVE variable in
           /etc/default/useradd.

       -g, --gid GROUP
           The group name or ID for a new user's initial group (when
           the -N/--no-user-group is used or when the USERGROUPS_ENAB
           variable is set to no in /etc/login.defs). The named group
           must exist, and a numerical group ID must have an existing
           entry.

           This option sets the GROUP variable in
           /etc/default/useradd.

       -s, --shell SHELL
           The name of a new user's login shell.

           This option sets the SHELL variable in
           /etc/default/useradd.

NOTES
       The system administrator is responsible for placing the default
       user files in the /etc/skel/ directory (or any other skeleton
       directory specified in /etc/default/useradd or on the command
       line).

CAVEATS
       You may not add a user to a NIS or LDAP group. This must be
       performed on the corresponding server.

       Similarly, if the username already exists in an external user
       database such as NIS or LDAP, useradd will deny the user
       account creation request.

       It is usually recommended to only use usernames that begin with
       a lower case letter or an underscore, followed by lower case
       letters, digits, underscores, or dashes. They can end with a
       dollar sign. In regular expression terms: [a-z_][a-z0-9_-]*[$]?

       On Debian, the only constraints are that usernames must neither
       start with a dash ('-') nor plus ('+') nor tilde ('~') nor
       contain a colon (':'), a comma (','), or a whitespace (space: '
       ', end of line: '\n', tabulation: '\t', etc.). Note that using
       a slash ('/') may break the default algorithm for the
       definition of the user's home directory.

       Usernames may only be up to 32 characters long.

CONFIGURATION
       The following configuration variables in /etc/login.defs change
       the behavior of this tool:

       CREATE_HOME (boolean)
           Indicate if a home directory should be created by default
           for new users.

           This setting does not apply to system users, and can be
           overridden on the command line.

       GID_MAX (number), GID_MIN (number)
           Range of group IDs used for the creation of regular groups
           by useradd, groupadd, or newusers.

           The default value for GID_MIN (resp.  GID_MAX) is 1000
           (resp. 60000).

       HOME_MODE (number)
           The mode for new home directories. If not specified, the
           UMASK is used to create the mode.

           useradd and newusers use this to set the mode of the home
           directory they create.

       LASTLOG_UID_MAX (number)
           Highest user ID number for which the lastlog entries should
           be updated. As higher user IDs are usually tracked by
           remote user identity and authentication services there is
           no need to create a huge sparse lastlog file for them.

           No LASTLOG_UID_MAX option present in the configuration
           means that there is no user ID limit for writing lastlog
           entries.

       MAIL_DIR (string)
           The mail spool directory. This is needed to manipulate the
           mailbox when its corresponding user account is modified or
           deleted. If not specified, a compile-time default is used.

       MAIL_FILE (string)
           Defines the location of the users mail spool files
           relatively to their home directory.

       The MAIL_DIR and MAIL_FILE variables are used by useradd,
       usermod, and userdel to create, move, or delete the user's mail
       spool.

       MAX_MEMBERS_PER_GROUP (number)
           Maximum members per group entry. When the maximum is
           reached, a new group entry (line) is started in /etc/group
           (with the same name, same password, and same GID).

           The default value is 0, meaning that there are no limits in
           the number of members in a group.

           This feature (split group) permits to limit the length of
           lines in the group file. This is useful to make sure that
           lines for NIS groups are not larger than 1024 characters.

           If you need to enforce such limit, you can use 25.

           Note: split groups may not be supported by all tools (even
           in the Shadow toolsuite). You should not use this variable
           unless you really need it.

       PASS_MAX_DAYS (number)
           The maximum number of days a password may be used. If the
           password is older than this, a password change will be
           forced. If not specified, -1 will be assumed (which
           disables the restriction).

       PASS_MIN_DAYS (number)
           The minimum number of days allowed between password
           changes. Any password changes attempted sooner than this
           will be rejected. If not specified, -1 will be assumed
           (which disables the restriction).

       PASS_WARN_AGE (number)
           The number of days warning given before a password expires.
           A zero means warning is given only upon the day of
           expiration, a negative value means no warning is given. If
           not specified, no warning will be provided.

       SUB_GID_MIN (number), SUB_GID_MAX (number), SUB_GID_COUNT
       (number)
           If /etc/subuid exists, the commands useradd and newusers
           (unless the user already have subordinate group IDs)
           allocate SUB_GID_COUNT unused group IDs from the range
           SUB_GID_MIN to SUB_GID_MAX for each new user.

           The default values for SUB_GID_MIN, SUB_GID_MAX,
           SUB_GID_COUNT are respectively 100000, 600100000 and 65536.

       SUB_UID_MIN (number), SUB_UID_MAX (number), SUB_UID_COUNT
       (number)
           If /etc/subuid exists, the commands useradd and newusers
           (unless the user already have subordinate user IDs)
           allocate SUB_UID_COUNT unused user IDs from the range
           SUB_UID_MIN to SUB_UID_MAX for each new user.

           The default values for SUB_UID_MIN, SUB_UID_MAX,
           SUB_UID_COUNT are respectively 100000, 600100000 and 65536.

       SYS_GID_MAX (number), SYS_GID_MIN (number)
           Range of group IDs used for the creation of system groups
           by useradd, groupadd, or newusers.

           The default value for SYS_GID_MIN (resp.  SYS_GID_MAX) is
           101 (resp.  GID_MIN-1).

       SYS_UID_MAX (number), SYS_UID_MIN (number)
           Range of user IDs used for the creation of system users by
           useradd or newusers.

           The default value for SYS_UID_MIN (resp.  SYS_UID_MAX) is
           101 (resp.  UID_MIN-1).

       UID_MAX (number), UID_MIN (number)
           Range of user IDs used for the creation of regular users by
           useradd or newusers.

           The default value for UID_MIN (resp.  UID_MAX) is 1000
           (resp. 60000).

       UMASK (number)
           The file mode creation mask is initialized to this value.
           If not specified, the mask will be initialized to 022.

           useradd and newusers use this mask to set the mode of the
           home directory they create if HOME_MODE is not set.

           It is also used by pam_umask as the default umask value.

       USERGROUPS_ENAB (boolean)
           If set to yes, userdel will remove the user's group if it
           contains no more members, and useradd will create by
           default a group with the name of the user.

FILES
       /etc/passwd
           User account information.

       /etc/shadow
           Secure user account information.

       /etc/group
           Group account information.

       /etc/gshadow
           Secure group account information.

       /etc/default/useradd
           Default values for account creation.

       /etc/skel/
           Directory containing default files.

       /etc/subgid
           Per user subordinate group IDs.

       /etc/subuid
           Per user subordinate user IDs.

       /etc/login.defs
           Shadow password suite configuration.

EXIT VALUES
       The useradd command exits with the following values:

       0
           success

       1
           can't update password file

       2
           invalid command syntax

       3
           invalid argument to option

       4
           UID already in use (and no -o)

       6
           specified group doesn't exist

       9
           username already in use

       10
           can't update group file

       12
           can't create home directory

       14
           can't update SELinux user mapping

SEE ALSO
       chfn(1), chsh(1), passwd(1), crypt(3), groupadd(8),
       groupdel(8), groupmod(8), login.defs(5), newusers(8),
       subgid(5), subuid(5), userdel(8), usermod(8).

shadow-utils 4.8.1            04/18/2025                    USERADD(8)

ask 3. Explore the rm and rmdir commands
In this task, you need to determine the difference between the rm and rmdir commands.

Imagine that you’ve used these commands before, but you can’t remember how they’re different.

Use the most appropriate Linux command to quickly remind yourself what each command does.
Note: This task will require entering two commands, one with rm and one with rmdir .

The command man rm opens the manual (man page) for the rm command. It displays detailed documentation about what the command does, its available options, and examples of how to use it. This allows the user to review how rm works, including how to remove files, directories, or recursively delete entire directory structures.

analyst@2d2cb4427e9c:~$ man rm
RM(1)                        User Commands                       RM(1)

NAME
       rm - remove files or directories

SYNOPSIS
       rm [OPTION]... [FILE]...

DESCRIPTION
       This  manual  page documents the GNU version of rm.  rm removes
       each specified file.  By default, it does not  remove  directo-
       ries.

       If  the -I or --interactive=once option is given, and there are
       more than three files or the -r, -R, or --recursive are  given,
       then rm prompts the user for whether to proceed with the entire
       operation.  If the response is not affirmative, the entire com-
       mand is aborted.

       Otherwise,  if a file is unwritable, standard input is a termi-
       nal, and the -f or --force option is not given, or  the  -i  or
       --interactive=always  option  is given, rm prompts the user for
       whether to remove the file.  If the response  is  not  affirma-
       tive, the file is skipped.

OPTIONS
       Remove (unlink) the FILE(s).

       -f, --force
              ignore nonexistent files and arguments, never prompt

       -i     prompt before every removal

       -I     prompt  once  before  removing more than three files, or
              when removing recursively; less intrusive than -i, while
              still giving protection against most mistakes

       --interactive[=WHEN]
              prompt  according  to  WHEN: never, once (-I), or always
              (-i); without WHEN, prompt always

       --one-file-system
              when removing a hierarchy recursively, skip  any  direc-
              tory that is on a file system different from that of the
              corresponding command line argument

       --no-preserve-root
              do not treat '/' specially

       --preserve-root[=all]
              do not remove '/' (default); with 'all', reject any com-
              mand line argument on a separate device from its parent

       -r, -R, --recursive
              remove directories and their contents recursively

       -d, --dir
              remove empty directories

       -v, --verbose
              explain what is being done

       --help display this help and exit

       --version
              output version information and exit

       By  default,  rm does not remove directories.  Use the --recur-
       sive (-r or -R) option to remove each  listed  directory,  too,
       along with all of its contents.

       To  remove  a  file  whose  name starts with a '-', for example
       '-foo', use one of these commands:

              rm -- -foo

              rm ./-foo

       Note that if you use rm to remove a file, it might be  possible
       to  recover  some  of  its contents, given sufficient expertise
       and/or time.  For greater assurance that the contents are truly
       unrecoverable, consider using shred.

AUTHOR
       Written  by  Paul  Rubin, David MacKenzie, Richard M. Stallman,
       and Jim Meyering.

REPORTING BUGS
       GNU coreutils online help:  <https://www.gnu.org/software/core-
       utils/>
       Report   any   translation   bugs  to  <https://translationpro-
       ject.org/team/>

COPYRIGHT
       Copyright (C) 2020  Free  Software  Foundation,  Inc.   License
       GPLv3+:   GNU  GPL  version  3  or  later  <https://gnu.org/li-
       censes/gpl.html>.
       This is free software: you are free to change and  redistribute
       it.  There is NO WARRANTY, to the extent permitted by law.

SEE ALSO
       unlink(1), unlink(2), chattr(1), shred(1)

       Full documentation <https://www.gnu.org/software/coreutils/rm>
       or available locally via: info '(coreutils) rm invocation'

GNU coreutils 8.32          September 2020                       RM(1)

analyst@2d2cb4427e9c:~$ man rmdir
RMDIR(1)                     User Commands                    RMDIR(1)

NAME
       rmdir - remove empty directories

SYNOPSIS
       rmdir [OPTION]... DIRECTORY...

DESCRIPTION
       Remove the DIRECTORY(ies), if they are empty.

       --ignore-fail-on-non-empty

              ignore each failure that is solely because a directory

              is non-empty

       -p, --parents
              remove  DIRECTORY  and  its  ancestors;  e.g., 'rmdir -p
              a/b/c' is similar to 'rmdir a/b/c a/b a'

       -v, --verbose
              output a diagnostic for every directory processed

       --help display this help and exit

       --version
              output version information and exit

AUTHOR
       Written by David MacKenzie.

REPORTING BUGS
       GNU coreutils online help:  <https://www.gnu.org/software/core-
       utils/>
       Report   any   translation   bugs  to  <https://translationpro-
       ject.org/team/>

COPYRIGHT
       Copyright (C) 2020  Free  Software  Foundation,  Inc.   License
       GPLv3+:   GNU  GPL  version  3  or  later  <https://gnu.org/li-
       censes/gpl.html>.
       This is free software: you are free to change and  redistribute
       it.  There is NO WARRANTY, to the extent permitted by law.

SEE ALSO
       rmdir(2)

       Full      documentation     <https://www.gnu.org/software/core-
       utils/rmdir>
       or available locally via: info '(coreutils) rmdir invocation'

GNU coreutils 8.32          September 2020                    RMDIR(1)

analyst@2d2cb4427e9c:~$  whatis rm
rm (1)               - remove files or directories
analyst@2d2cb4427e9c:~$ whatis rmdir
rmdir (1)            - remove empty directories
rmdir (2)            - delete a directory

rm → se usa para eliminar archivos (y con opciones como -r también directorios y su contenido).

rmdir → se usa para eliminar directorios vacíos únicamente.

Task 4. Determine which command to use
In this task, imagine that you need to create a new group but you can’t remember what command to use. You need to identify a command that will do this by searching for it through keywords. In this case, use the keywords create new group.

analyst@5d968ba49366:~$ man -k create new group
__clone2 (2)         - create a child process
_newselect (2)       - synchronous I/O multiplexing
addgnupghome (8)     - Create .gnupg home directories
addgroup (8)         - add a user or group to the system
addseverity (3)      - introduce new severity classes
adduser (8)          - add a user or group to the system
adduser.conf (5)     - configuration file for adduser(8) and addgroup...
ar (1)               - create, modify, and extract from archives
argz_create (3)      - functions to handle an argz list
argz_create_sep (3)  - functions to handle an argz list
authnone_create (3)  - library routines for remote procedure calls
rpc_clnt_auth (3t)   - library routines for client side remote proced...
authunix_create (3)  - library routines for remote procedure calls
rpc_soc (3t)         - "library routines for remote procedure calls"
authunix_create_default (3) - library routines for remote procedure c...
c_rehash (1ssl)      - Create symbolic links to files named by the ha...
catman (8)           - create or update the pre-formatted manual pages
cgroup_namespaces (7) - overview of Linux cgroup namespaces
cgroups (7)          - Linux control groups
chgpasswd (8)        - update group passwords in batch mode
chgrp (1)            - change group ownership
chown (1)            - change file owner and group
clnt_create (3)      - library routines for remote procedure calls
rpc_clnt_create (3t) - "library routines for dealing with creation an...
clnt_pcreateerror (3) - library routines for remote procedure calls
clnt_spcreateerror (3) - library routines for remote procedure calls
clntraw_create (3)   - library routines for remote procedure calls
clnttcp_create (3)   - library routines for remote procedure calls
clntudp_bufcreate (3) - library routines for remote procedure calls
clntudp_create (3)   - library routines for remote procedure calls
clone (2)            - create a child process
clone2 (2)           - create a child process
clone3 (2)           - create a child process
cpgr (8)             - copy with locking the given file to the passwo...
cppw (8)             - copy with locking the given file to the passwo...
creat (2)            - open and possibly create a file
create_module (2)    - create a loadable module entry
crl2pkcs7 (1ssl)     - Create a PKCS#7 structure from a CRL and certi...
dbus-run-session (1) - start a process as a new D-Bus session
debconf-set-selections (1) - insert new values into the debconf database
delgroup (8)         - remove a user or group from the system
deluser (8)          - remove a user or group from the system
deluser.conf (5)     - configuration file for deluser(8) and delgroup...
dpkg-scanpackages (1) - create Packages index files
dpkg-scansources (1) - create Sources index files
endgrent (3)         - get group file entry
endnetgrent (3)      - handle network group entries
epoll_create (2)     - open an epoll file descriptor
epoll_create1 (2)    - open an epoll file descriptor
eventfd (2)          - create a file descriptor for event notification
eventfd (3)          - create a file descriptor for event notification
eventfd2 (2)         - create a file descriptor for event notification
eventfd_read (3)     - create a file descriptor for event notification
eventfd_write (3)    - create a file descriptor for event notification
exit_group (2)       - exit all threads in a process
fanotify_init (2)    - create and initialize fanotify group
fgetgrent (3)        - get group file entry
fgetgrent_r (3)      - get group file entry reentrantly
fork (2)             - create a child process
freelocale (3)       - create, modify, and free a locale object
getegid (2)          - get group identity
getegid32 (2)        - get group identity
getgid (2)           - get group identity
getgid32 (2)         - get group identity
getgrent (3)         - get group file entry
getgrent_r (3)       - get group file entry reentrantly
getgrgid (3)         - get group file entry
getgrgid_r (3)       - get group file entry
getgrnam (3)         - get group file entry
getgrnam_r (3)       - get group file entry
getgrouplist (3)     - get list of groups to which a user belongs
getgroups (2)        - get/set list of supplementary group IDs
getgroups32 (2)      - get/set list of supplementary group IDs
getnetgrent (3)      - handle network group entries
getnetgrent_r (3)    - handle network group entries
getpgid (2)          - set/get process group
getpgrp (2)          - set/get process group
getpt (3)            - open a new pseudoterminal master
getresgid (2)        - get real, effective and saved user/group IDs
getresgid32 (2)      - get real, effective and saved user/group IDs
getresuid (2)        - get real, effective and saved user/group IDs
getresuid32 (2)      - get real, effective and saved user/group IDs
gmake (1)            - GNU make utility to maintain groups of programs
gpasswd (1)          - administer /etc/group and /etc/gshadow
group (5)            - user group file
group.conf (5)       - configuration file for the pam_group module
group_member (3)     - test whether a process is in a group
groupadd (8)         - create a new group
groupdel (8)         - delete a group
groupmems (8)        - administer members of a user's primary group
groupmod (8)         - modify a group definition on the system
groups (1)           - print the groups a user is in
grpck (8)            - verify integrity of group files
grpconv (8)          - convert to and from shadow passwords and groups
grpunconv (8)        - convert to and from shadow passwords and groups
gshadow (5)          - shadowed group file
hcreate (3)          - hash table management
hcreate_r (3)        - hash table management
i386 (8)             - change reported architecture in new program en...
iconvconfig (8)      - create iconv module configuration cache
id (1)               - print real and effective user and group IDs
initgroups (3)       - initialize the supplementary group access list
innetgr (3)          - handle network group entries
installkernel (8)    - install a new kernel image
io_setup (2)         - create an asynchronous I/O context
ioctl_userfaultfd (2) - create a file descriptor for handling page fa...
kexec_file_load (2)  - load a new kernel for later execution
kexec_load (2)       - load a new kernel for later execution
killpg (3)           - send signal to a process group
libnss_systemd.so.2 (8) - UNIX user and group name resolution for use...
link (1)             - call the link function to create a link to a file
link (2)             - make a new name for a file
linkat (2)           - make a new name for a file
linux32 (1)          - change reported architecture in new program en...
linux64 (1)          - change reported architecture in new program en...
make (1)             - GNU make utility to maintain groups of programs
mandb (8)            - create or update the manual page index caches
memfd_create (2)     - create an anonymous file
mkdir (2)            - create a directory
mkdirat (2)          - create a directory
mkdtemp (3)          - create a unique temporary directory
mke2fs (8)           - create an ext2/ext3/ext4 filesystem
mkfs.ext2 (8)        - create an ext2/ext3/ext4 filesystem
mkfs.ext3 (8)        - create an ext2/ext3/ext4 filesystem
mkfs.ext4 (8)        - create an ext2/ext3/ext4 filesystem
mkhomedir_helper (8) - Helper binary that creates home directories
mklost+found (8)     - create a lost+found directory on a mounted Lin...
mknod (2)            - create a special or ordinary file
mknodat (2)          - create a special or ordinary file
mkostemp (3)         - create a unique temporary file
mkostemps (3)        - create a unique temporary file
mkstemp (3)          - create a unique temporary file
mkstemps (3)         - create a unique temporary file
mktemp (1)           - create a temporary file or directory
newfstatat (2)       - get file status
newgrp (1)           - log in to a new group
newlocale (3)        - create, modify, and free a locale object
newusers (8)         - update and create new users in batch
nseq (1ssl)          - create or examine a Netscape certificate sequence
nss-systemd (8)      - UNIX user and group name resolution for user/g...
open (2)             - open and possibly create a file
openat (2)           - open and possibly create a file
openat2 (2)          - open and possibly create a file (extended)
openssl-c_rehash (1ssl) - Create symbolic links to files named by the...
openssl-crl2pkcs7 (1ssl) - Create a PKCS#7 structure from a CRL and c...
openssl-nseq (1ssl)  - create or examine a Netscape certificate sequence
openssl-rehash (1ssl) - Create symbolic links to files named by the h...
pam_group (8)        - PAM module for group access
pam_mkhomedir (8)    - PAM module to create users home directory
pam_namespace_helper (8) - Helper binary that creates home directories
pam_wheel (8)        - Only permit root access to members of group wheel
pipe (2)             - create pipe
pipe2 (2)            - create pipe
pthread_create (3)   - create a new thread
pthread_getattr_np (3) - get attributes of created thread
putgrent (3)         - write a group database entry to a file
pwconv (8)           - convert to and from shadow passwords and groups
pwunconv (8)         - convert to and from shadow passwords and groups
rehash (1ssl)        - Create symbolic links to files named by the ha...
remap_file_pages (2) - create a nonlinear file mapping
resizepart (8)       - tell the kernel about the new size of a partition
rpc_gss_seccreate (3t) - "create a security context using the RPCSEC_...
rpc_svc_create (3t)  - library routines for the creation of server ha...
runuser (1)          - run a command with substitute user and group ID
setarch (1)          - change reported architecture in new program en...
setarch (8)          - change reported architecture in new program en...
setegid (2)          - set effective user or group ID
seteuid (2)          - set effective user or group ID
setfsgid (2)         - set group identity used for filesystem checks
setfsgid32 (2)       - set group identity used for filesystem checks
setgid (2)           - set group identity
setgid32 (2)         - set group identity
setgrent (3)         - get group file entry
setgroups (2)        - get/set list of supplementary group IDs
setgroups32 (2)      - get/set list of supplementary group IDs
setnetgrent (3)      - handle network group entries
setpgid (2)          - set/get process group
setpgrp (2)          - set/get process group
setregid (2)         - set real and/or effective user or group ID
setregid32 (2)       - set real and/or effective user or group ID
setresgid (2)        - set real, effective and saved user or group ID
setresgid32 (2)      - set real, effective and saved user or group ID
setresuid (2)        - set real, effective and saved user or group ID
setresuid32 (2)      - set real, effective and saved user or group ID
setreuid (2)         - set real and/or effective user or group ID
setreuid32 (2)       - set real and/or effective user or group ID
setsid (1)           - run a program in a new session
setsid (2)           - creates a session and sets the process group ID
sg (1)               - execute command as different group ID
shm_open (3)         - create/open or unlink POSIX shared memory objects
shm_unlink (3)       - create/open or unlink POSIX shared memory objects
signalfd (2)         - create a file descriptor for accepting signals
signalfd4 (2)        - create a file descriptor for accepting signals
sln (8)              - create symbolic links
socket (2)           - create an endpoint for communication
socketpair (2)       - create a pair of connected sockets
spu_create (2)       - create a new spu context
streamzip (1)        - create a zip file from stdin
su (1)               - run a command with substitute user and group ID
svcfd_create (3)     - library routines for remote procedure calls
svcraw_create (3)    - library routines for remote procedure calls
svctcp_create (3)    - library routines for remote procedure calls
svcudp_bufcreate (3) - library routines for remote procedure calls
svcudp_create (3)    - library routines for remote procedure calls
symlink (2)          - make a new name for a file
symlinkat (2)        - make a new name for a file
systemd-cgls (1)     - Recursively show control group contents
systemd-cgtop (1)    - Show top control groups by their resource usage
systemd-sysusers (8) - Allocate system users and groups
systemd-sysusers.service (8) - Allocate system users and groups
systemd-tmpfiles (8) - Creates, deletes and cleans up volatile and te...
systemd-tmpfiles-clean.service (8) - Creates, deletes and cleans up v...
systemd-tmpfiles-clean.timer (8) - Creates, deletes and cleans up vol...
systemd-tmpfiles-setup-dev.service (8) - Creates, deletes and cleans ...
systemd-tmpfiles-setup.service (8) - Creates, deletes and cleans up v...
sysusers.d (5)       - Declarative allocation of system users and groups
tcgetpgrp (3)        - get and set terminal foreground process group
tcsetpgrp (3)        - get and set terminal foreground process group
tempfile (1)         - create a temporary file in a safe manner
tempnam (3)          - create a name for a temporary file
timer_create (2)     - create a POSIX per-process timer
timerfd_create (2)   - timers that notify via file descriptors
tmpfile (3)          - create a temporary file
tmpnam (3)           - create a name for a temporary file
tmpnam_r (3)         - create a name for a temporary file
unshare (1)          - run program in new namespaces
update-info-dir (8)  - update or create index file from all installed...
update-passwd (8)    - safely update /etc/passwd, /etc/shadow and /et...
useradd (8)          - create a new user or update default new user i...
userfaultfd (2)      - create a file descriptor for handling page fau...
vfork (2)            - create a child process and block parent
vigr (8)             - edit the password, group, shadow-password or s...
vipw (8)             - edit the password, group, shadow-password or s...
wc (1)               - print newline, word, and byte counts for each ...
x86_64 (8)           - change reported architecture in new program en...
x86_64-linux-gnu-ar (1) - create, modify, and extract from archives
xdrmem_create (3)    - library routines for external data representation
xdrrec_create (3)    - library routines for external data representation
xdrstdio_create (3)  - library routines for external data representation
znew (1)             - recompress .Z files to .gz files

analyst@5d968ba49366:~$ apropos -a create new group
groupadd (8)         - create a new group

In this activity, I used the command apropos -a "create new group" to search the manual pages by keywords. The output showed that the correct command to create a new group is groupadd.

now have practical experience in using basic Linux Bash shell commands to:

get a short description of a command,
display the man pages for a command, and
find commands based on keywords about their function.
