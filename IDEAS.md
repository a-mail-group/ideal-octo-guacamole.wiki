### Refactoring:

* `dropkin_abort()` should emit a syslog message.
* Consider copying structures like `DROPKIN_inode_t` instead of doing noisy (and potentially unsafe) pointer extraction.
* Allow limited read access to deprivileged (MLS and ISO_ID) processes on directories.