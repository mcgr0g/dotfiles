# macOS: старый rclone bisync через LaunchAgent

Это конфигурация старой реплики `~/Documents/kee` ↔ `dropbox:Apps/KeeWeb`. Если она уже установлена, ничего не переустанавливай для миграции. Новая схема с KeePassXC описана в [unix.md](unix.md) и не меняет этот LaunchAgent.

## Подготовка

```bash
mkdir -p ~/.local/bin ~/Library/LaunchAgents ~/Library/Logs/rclone
```

## Скрипт

```bash
cat > ~/.local/bin/rclone-keepass << 'EOF'
#!/bin/bash
set -euo pipefail

RCLONE="/opt/homebrew/bin/rclone"  # Apple Silicon
REMOTE="dropbox:Apps/KeeWeb"
LOCAL="$HOME/Documents/kee"
LOG="$HOME/Library/Logs/rclone/bisync-keepass.log"

mkdir -p "$(dirname "$LOG")"

if ! ping -c 1 -W 2 1.1.1.1 &>/dev/null; then
  echo "$(date): Network unavailable. Skipping." >> "$LOG"
  exit 0
fi

exec "$RCLONE" bisync "$REMOTE" "$LOCAL" \
  --log-file="$LOG" \
  --log-level INFO \
  --force \
  --compare size,modtime,checksum
EOF
chmod +x ~/.local/bin/rclone-keepass
```

## LaunchAgent `com.ronnie.rclone.keepass`

В примере пути для пользователя `ronnie`; при установке под другим пользователем замени `/Users/ronnie` на его абсолютный домашний путь.

```bash
cat > ~/Library/LaunchAgents/com.ronnie.rclone.keepass.plist << 'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.ronnie.rclone.keepass</string>
    <key>ProgramArguments</key>
    <array>
        <string>/bin/zsh</string>
        <string>/Users/ronnie/.local/bin/rclone-keepass</string>
    </array>
    <key>StartInterval</key>
    <integer>1800</integer>
    <key>EnvironmentVariables</key>
    <dict>
        <key>HOME</key>
        <string>/Users/ronnie</string>
        <key>PATH</key>
        <string>/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin</string>
    </dict>
    <key>StandardOutPath</key>
    <string>/Users/ronnie/Library/Logs/rclone/keepass-stdout.log</string>
    <key>StandardErrorPath</key>
    <string>/Users/ronnie/Library/Logs/rclone/keepass-stderr.log</string>
    <key>RunAtLoad</key>
    <false/>
</dict>
</plist>
EOF
```

Исходные команды установки и ручного запуска, не для проверки действующей реплики:

```bash
launchctl load ~/Library/LaunchAgents/com.ronnie.rclone.keepass.plist
launchctl list | grep keepass
launchctl start com.ronnie.rclone.keepass
```

Проверить уже загруженное задание без запуска:

```sh
launchctl print "gui/$(id -u)/com.ronnie.rclone.keepass"
```

Старый `bisync` передаёт целые файлы: он не может попросить клиент на телефоне слить записи в KDBX.
