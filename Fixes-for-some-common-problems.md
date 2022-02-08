This page contains some of the fixes for common problems which may be caused when using envycontrol

<h3>GDM doesn't run rootless</h3>

This problem is mainly caused due to KMS for nvidia not being enabled.
To enable it:

Note : This fix only applies to systems which use grub as it's bootloader

1. Open /etc/default/grub with a text editor by running `sudo <editor> /etc/default/grub`(sudo privileges are important for this command)
2. Edit the line `GRUB_CMDLINE_LINUX=""` and add `nvidia-drm.modeset=1` to the empty quotation marks(there might be many lines of similar text, add it to the one which has empty quotation marks. It isn't recommend to edit the ones which already have text) You can also directly append this line `GRUB_CMDLINE_LINUX="nvidia-drm.modeset=1"` to the file.
3. Run `grub-mkconfig -o /boot/grub/grub.cfg` to rebuild grub's config file
4. Reboot. After rebooting, the problem shouldn't be present