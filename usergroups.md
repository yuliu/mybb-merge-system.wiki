User groups in Discuz!, as we can see, are user groups in MyBB integrated with user titles. Meaning that a non-system user group in Discuz! itself has a (de)promotion mechanism when certain criteria are met. E.x., when a user has got enough credits or posts for a higher group, s/he will be promoted/upgraded into that higher group, automatically.

To deal the conflict of managing user groups and titles, users of Discuz! converter should pay attention to the using of `usergroups` module and the settings of `$groups` array in the converter's main `.php` file.

For example, only group settings and permissions are converted, no user will be set as member of any of these converted group but MyBB's predefined groups, if you set all your user groups in Discuz! in `$groups`, as follows. Discuz! X2.5 Release 20171001 comes with 20 predefined user groups:
```
1 => MYBB_ADMINS, // Administrators
2 => MYBB_SMODS, // Super Moderators
3 => MYBB_MODS, // Mods
4 => MYBB_BANNED, // Discuz!: Banned from posting
5 => MYBB_BANNED, // Discuz!: Banned from viewing forums
6 => MYBB_BANNED, // Discuz!: Banned from visiting whole site
7 => MYBB_GUESTS, // Guests
8 => MYBB_AWAITING, // Awaiting Activation
////////// Discuz! normal user groups starts here ///////////
9 => MYBB_REGISTERED, // Registered, Discuz!: any user in this group usually has a negative credit (like post number), so some permissions are denied
10 => MYBB_REGISTERED, // Registered
11 => MYBB_REGISTERED, // Registered
12 => MYBB_REGISTERED, // Registered
13 => MYBB_REGISTERED, // Registered
14 => MYBB_REGISTERED, // Registered
15 => MYBB_REGISTERED, // Registered
16 => MYBB_MODS, // Mods
17 => MYBB_SMODS, // Super Moderators
18 => MYBB_ADMINS, // Administrators
19 => MYBB_MODS, // Mods
20 => MYBB_REGISTERED, // Registered
```
Some of the groups (16-20) are `special` groups that exist for a "censorship" or "3rd party login" purpose.

Applies to:\
Discuz! X2.5\
MyBB 1820/1821