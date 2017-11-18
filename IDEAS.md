### Refactoring:

* ~~`dropkin_abort()` should emit a syslog message.~~ Done!
* ~~Consider copying structures like `DROPKIN_inode_t` instead of doing noisy (and potentially unsafe) pointer extraction.~~ Done
* ~~Allow limited read access to deprivileged (MLS and ISO_ID) processes on directories and some system executables.~~ Done. Filesystem is readable by default.

### Extensions:

* ~~Introduce an XATTR prefix (`"security.DROPKIN"`) for files.~~ Done!
* ~~Introduce per-process secure-flags, other than PLEDGE.~~ Done!
  * ~~A "no-root" flag, that causes the process to die, if successfully doing `setuid(0)` or `setgid(0)`.~~ Done!
  * ~~A "no-mount" flag, that denies `mount`, `unmount`, etc.~~
  * A "no-kill" flag, that restrict sending signals to other processes.
  * ~~Some "device-protection" flags, that deny access to block devices, character devices, etc.~~ Done.
  * ~~A network protection flag, that prevents the network configuration from being altered.~~ Done. Preliminary.
* A "Type Enforcement" implementation (if we don't already have something like this).
  * Add a `te_id` field to `DROPKIN_inode_t` and a `te_caps` (array) field to `DROPKIN_credx_t`

