If you'd like to automate the restore process, you can use the following arguments:

**--skip-ee-install** will skip the EasyEngine [re-]install and take you straight to restoring your sites.

**--skip-backup** will skip backing up your current sites locally [so make sure you have nothing to lose].

**--delete-existing** will delete any current website if the same site is to be restored from backup, [so make sure you have nothing to lose, especially when using this option together with --skip-backup].

**--enable-php=y/n** will automatically enable PHP [or NOT enable it] on newly restored NON wordpress sites without asking

**--activate_le=y/o/n** will automatically try to enable [or skip enabling] LetsEncrypt on newly restored sites.

&nbsp;&nbsp;&nbsp;1] **y** will automatically try to enable it, run the DNS checks, and:
- silently activate LE and proceed on success
- prompt you to check your DNS settings on failure

&nbsp;&nbsp;&nbsp;2] **o** will automatically try to enable it, run the DNS checks, and:
- silently activate LE and proceed on succcess
- silently fail and skip activating LE on failure

&nbsp;&nbsp;&nbsp;2] **n** will automatically skip enabling LE