# UniFi Network Controller (Podman/Portainer + Traefik)

Ersetzt eine lokal installierte UniFi Network App (z.B. die macOS-App) durch einen Container-Stack auf einem Linux-Host mit Podman und Portainer.

In den Beispielen stehen Platzhalter, die du durch deine Werte ersetzt:

| Platzhalter | Bedeutung |
|---|---|
| `unifi.example.com` | Hostname der GUI (Env-Variable `UNIFI_HOST`) |
| `192.168.1.10` | LAN-IP des Container-Hosts (Inform-Adresse für die Geräte) |
| `/opt/traefik/dynamic` | Verzeichnis für die Dynamic Config von Traefik (File-Provider) |

| Komponente | Image | Hinweis |
|---|---|---|
| Controller | `lscr.io/linuxserver/unifi-network-application:10.6.109` | GUI über Traefik: `https://unifi.example.com` |
| Datenbank | `mongo:8.0` | Major-Version fest gepinnt. MongoDB ≥ 5.0 braucht AVX: `grep -o avx /proc/cpuinfo`. Ohne AVX `mongo:4.4` nehmen. |

## Netzwerk

- `unifi-internal` (`internal: true`): Nur UniFi und Mongo hängen darin. Mongo hat keine Host-Ports und keinen Internetzugang.
- `traefik_default` (extern): Nur der UniFi-Container. Darüber laufen die GUI und der Internetzugang (Firmware usw.).
- Direkt am Host veröffentlicht, weil die Geräte den Controller per IP ansprechen:

| Port | Zweck |
|---|---|
| 8080/tcp | Device Inform (**Pflicht**) |
| 3478/udp | STUN (**Pflicht**) |
| 10001/udp | AP Discovery |
| 6789/tcp | Mobile Speedtest (optional) |
| 5514/udp | Remote Syslog (optional) |

Port 8443 (GUI) wird nicht veröffentlicht, die GUI ist nur über Traefik erreichbar.

## 1. Vorbereitung auf dem Host

```bash
sudo mkdir -p /opt/unifi/config /opt/unifi/mongo-db
sudo cp init-mongo.sh /opt/unifi/init-mongo.sh
sudo chmod 755 /opt/unifi/init-mongo.sh
```

Falls SELinux aktiv ist (`getenforce` → `Enforcing`): an die Bind-Mounts in der Compose-Datei `:Z` anhängen (beim Skript `:ro,Z`).

## 2. Traefik: ServersTransport anlegen

UniFi liefert auf 8443 ein selbstsigniertes Zertifikat. Traefik muss dem Backend deshalb ohne Zertifikatsprüfung vertrauen.

- `traefik/unifi-transport.yml` in das Verzeichnis für die Dynamic Config von Traefik kopieren (im Beispiel `/opt/traefik/dynamic/`):
  ```bash
  sudo cp traefik/unifi-transport.yml /opt/traefik/dynamic/unifi-transport.yml
  ```
  Steht in der statischen Traefik-Konfiguration beim File-Provider `watch: true`, lädt Traefik die Datei sofort. Sonst einmal `podman restart traefik`.
- **Falls kein File-Provider konfiguriert ist:** Entweder einen einrichten oder global in der statischen Traefik-Konfiguration `--serverstransport.insecureskipverify=true` setzen. Im zweiten Fall das Label `…serverstransport=unifi-insecure@file` aus der `docker-compose.yml` entfernen.

## 3. Stack in Portainer deployen

1. *Stacks → Add stack*, Name z.B. `unifi`.
2. Den Inhalt von `docker-compose.yml` in den Web-Editor kopieren.
3. Unter *Environment variables* die Werte aus `stack.env.example` setzen, mit **eigenen Passwörtern**.
4. *Deploy the stack*.
5. Logs prüfen:
   - `unifi-db`: `Successfully added user`.
   - `unifi-network-application`: Der Start dauert 1–2 Minuten.
6. `https://unifi.example.com` öffnen. Der Setup-Wizard erscheint. **Noch nicht durchklicken!**

> Das Init-Skript läuft nur beim allerersten Start mit leerem `/opt/unifi/mongo-db`. Wenn etwas schiefgeht: Stack löschen, `/opt/unifi/mongo-db/*` leeren und neu deployen.

## 4. Migration von der Mac-App

1. **Mac-App:** *Settings → System → Advanced → Inform Host* → **Override** aktivieren, `192.168.1.10` eintragen und speichern.
   Damit bekommen die Geräte die neue Inform-Adresse. Bis Schritt 4 tauchen sie kurz als „offline“ auf, das ist normal.
2. **Mac-App:** *Settings → System → Backups* → **Download Backup** (`.unf`). Wähle „Settings only“ oder eine Variante mit Historie.
3. Die Mac-App beenden und den Autostart deaktivieren, damit nicht zwei Controller laufen.
4. **Neuer Controller:** Im Setup-Wizard *„Restore from a previous backup“* wählen und die `.unf` hochladen. Danach startet der Controller neu.
5. Mit den bisherigen Zugangsdaten anmelden und prüfen, ob die Geräte nach ein paar Minuten **Online** sind.
6. Hängt ein Gerät, per SSH auf das Gerät gehen (Zugangsdaten unter *Settings → System → Advanced → Device Authentication*):
   ```bash
   set-inform http://192.168.1.10:8080/inform
   ```
7. Im neuen Controller prüfen, ob der Inform Host Override auf `192.168.1.10` steht. Er kommt mit dem Backup mit.
   In Network 10.x liegt die Option unter *UniFi Devices → Device Updates and Settings → Device Settings → Device SSH Settings → Inform Host Override*. Ubiquiti verschiebt sie oft, im Zweifel in den Einstellungen nach „Inform“ suchen.

## Verifikation

```bash
curl -I  https://unifi.example.com                 # 200/302, gültiges LE-Zertifikat
curl     http://192.168.1.10:8080/inform          # Antwort statt "connection refused"
podman exec unifi-db mongosh --quiet --eval "db.adminCommand('ping')"
```

## Backup und Updates

- Gesichert werden muss nur `/opt/unifi/` (vorher den Stack stoppen oder zusätzlich die Auto-Backups unter `/opt/unifi/config/data/backup/autobackup` nutzen).
- **Controller-Update:** Den Image-Tag in der Compose-Datei hochsetzen und den Stack neu deployen. Updates immer nur vorwärts, nie downgraden.
- **Mongo:** Bleibt auf `8.0`. **Nie** auf `latest` stellen, denn MongoDB unterstützt keine automatischen Sprünge zwischen Major-Versionen.
