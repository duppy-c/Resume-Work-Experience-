# Command List: Mac Mini Home File Server, Session 3

**Date:** Wednesday, December 30, 2026 (America/New_York)

Commands are in the order they were run. "Server, over SSH" means a PowerShell window on the Dell that is logged in to the Mac mini. The usual ssh login was used after each restart.

## 1. 21:12

**Where:** Server, over SSH

```bash
sudo mount /mnt/seagate && findmnt /mnt/seagate
```

- **What it does:** Opens the Seagate using the startup list.
- **Result:** Opened read-only

## 2. 21:13

**Where:** Server, over SSH

```bash
sudo journalctl -k -b --no-pager | grep -iE 'usb [12]-|xhci|over-current|enumerate' | grep -v SerialNumber
```

- **What it does:** Shows the USB messages since startup.
- **Result:** Seagate never appeared at startup. No errors

## 3. Between 21:13 and 21:15

**Where:** Server, over SSH

```bash
sudo reboot
```

- **What it does:** Normal restart, to bring the problem back.
- **Result:** Seagate went missing

## 4. 21:17

**Where:** Server, over SSH

```bash
sudo sh -c 'lsusb | grep Seagate || echo MISSING; cd /sys/bus/pci/drivers/xhci_hcd && echo 0000:00:14.0 > unbind; sleep 3; echo 0000:00:14.0 > bind; sleep 15; lsusb | grep Seagate || echo STILL MISSING'
```

- **What it does:** Resets the USB controller and looks for the Seagate before and after.
- **Result:** Did not help

## 5. Between 21:17 and 21:20

**Where:** Server, over SSH

```bash
sudo poweroff
```

- **What it does:** Turns the server all the way off.
- **Result:** Seagate light came on when it was turned back on

## 6. 21:27

**Where:** Server, over SSH

```bash
echo pci | sudo tee /sys/kernel/reboot/type && sudo reboot
```

- **What it does:** Restarts once with a hard power cycle.
- **Result:** Server came back. Fix kept

## 7. 21:32

**Where:** Server, over SSH

```bash
sudo mkdir -p /etc/default/grub.d && echo 'GRUB_CMDLINE_LINUX_DEFAULT="$GRUB_CMDLINE_LINUX_DEFAULT reboot=pci"' | sudo tee /etc/default/grub.d/99-reboot-pci.cfg && sudo update-grub
```

- **What it does:** Makes the hard power cycle permanent.
- **Result:** Saved, finished with done

## 8. 21:44

**Where:** Server, over SSH

```bash
echo pci | sudo tee /sys/kernel/reboot/type && sudo timedatectl set-timezone America/New_York && date
```

- **What it does:** Covers the next restart and sets the clock to Eastern.
- **Result:** Clock shows EST

## 9. 22:46 to 22:47

**Where:** Server, over SSH

```bash
export GIT_TERMINAL_PROMPT=0
while read -r dir repos; do
  mkdir -p ~/GitHub-Repos/$dir
  for r in $repos; do
    t=~/GitHub-Repos/$dir/${r#*/}
    [ -d "$t" ] || git clone --quiet --depth 1 https://github.com/$r.git "$t" </dev/null && echo "OK $r" || echo "FAILED $r"
  done
done <<'LIST'
00-devins-own duppy-c/AI-Build duppy-c/Kandies-public-evidence duppy-c/Resume-Work-Experience-
01-llm-home-server ollama/ollama open-webui/open-webui langchain-ai/langchain ggml-org/llama.cpp run-llama/llama_index
02-self-hosting immich-app/immich syncthing/syncthing caddyserver/caddy dani-garcia/vaultwarden pi-hole/pi-hole jellyfin/jellyfin portainer/portainer
03-raspberry-pi louislam/uptime-kuma home-assistant/core raspberrypi/documentation raspberrypi/rpi-imager
04-kandies-android supabase/supabase lysine-dev/okhttp android/architecture-samples lysine-dev/retrofit android/compose-samples coil-kt/coil androidx/media
05-music-production LMMS/lmms librosa/librosa spotify/pedalboard spotify/basic-pitch Ardour/ardour aubio/aubio
06-cybersecurity aquasecurity/trivy OWASP/CheatSheetSeries gitleaks/gitleaks osquery/osquery semgrep/semgrep wazuh/wazuh zaproxy/zaproxy nmap/nmap SigmaHQ/sigma PyCQA/bandit OISF/suricata
07-marketing-web TryGhost/Ghost plausible/analytics matomo-org/matomo
LIST
find ~/GitHub-Repos -mindepth 2 -maxdepth 2 -type d | wc -l; du -sh ~/GitHub-Repos; df -h /
```

- **What it does:** Downloads 46 repositories into GitHub-Repos, sorted by category, then shows the count and space.
- **Result:** 46 downloaded, 7.5 GB, 202 GB free

## Done by clicking (not a command)

- **22:14, TP-Link router:** reserved 192.168.XXX.XXX for yougotserved.

## Given but not run

```bash
lsusb | grep Seagate || echo MISSING; findmnt /mnt/seagate || echo NOT OPEN
```

- **What it does:** checks for the Seagate after the full power off.
- **Result:** skipped by choice at 21:25.

## Undo command, if ever needed

Not run. This removes the hard power cycle setting.

```bash
sudo rm /etc/default/grub.d/99-reboot-pci.cfg && sudo update-grub
```
