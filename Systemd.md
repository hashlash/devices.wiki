https://systemd.io/
https://github.com/systemd/systemd

Paths

- /etc/systemd/system/<unit>.service
- /etc/systemd/system/<unit>.service.d/ -> drop in (shown in `systemctl status`)
- /lib/systemd/system/<unit>.service (see [Linux FHS](https://uapi-group.org/specifications/specs/linux_file_system_hierarchy))

Commands

- sudo systemctl status
- sudo journalctl -u <unit>