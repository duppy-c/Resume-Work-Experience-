# Backup Record: Pi 3 SD Card Image on the File Server

**Date:** Friday, January 1, 2027 (America/New_York)
**Result:** Done. The server copy is identical to the original on the Dell.

| Item | Detail |
|---|---|
| File | harold-pi-2027-01-01.img |
| Size | 15,485,370,368 bytes |
| Copy 1 | Dell, in C:\Users\USERNAME |
| Copy 2 | Mac mini file server, in the home folder under pi-backups, on the internal drive |
| SHA256 | 382B3E6AEA368C63EE6553A5C16A22E6B243AB6D15382A90EE0E5FD858B53FEB |
| Copied | Over SSH, finished by 19:34 |
| Checked | Result seen at 19:45: OK |
| Privacy | Folder and file open only to my account. Not in the shared folder |

## Still Open

- The image has not been restored to a card as a test, so restoring is not proven yet.
- The server's internal drive is not encrypted. Anyone who takes the Mac mini could read the file.

## To Get It Back

Run in: Dell, PowerShell

```powershell
scp USERNAME@192.168.XXX.XXX:pi-backups/harold-pi-2027-01-01.img "$HOME\harold-pi-restore.img"
```

This saves it under a new name, so it does not replace the Dell's original. Compare its SHA256 with the one above before writing it to a card.
