Welcome to the linux-audit wiki!

Examples of watchers to be done on the elk platform

- System Fails to Provide Data - A watch which alerts if a system, which has previously sent data, fails to send events.

This is important to predict if auditing on our prod env have been disabled and can signify a potential intruder stopping audit logs and hiding user activity

- Unexpected Account Activity - A watch which aims detect and to alert all new logins to our prod environments. Useful to know who is accessing production environment.

- New Process Started - A watch which aims to detect if a process is started on a prod server for the first time.

- Unacceptable commands - A watch to determin and raise an alarm when one of our unacceptable commands are used in the production environment. e.g (rm, mkfs.ext4, > /dev/sda, wget)

- Port Scan - A watch which aims to detect and alert if a server established a high number of connections to a destination