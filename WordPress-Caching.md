## FastCGI Caching

## WP-Rocket

* [Rocket-Nginx](https://github.com/maximejobin/rocket-nginx)
* [WP-Rocket-Cli](https://github.com/GeekPress/wp-rocket-cli)

### WP-Rocket Nginx Konfiguration

Um das Skript verwenden zu können, müssen Sie es in Ihre aktuelle Konfiguration aufnehmen.  Wenn Ihre WordPress-Website noch nicht für den Betrieb mit Nginx konfiguriert ist, können Sie die Dokumentation[Nginx-Konfiguration für WordPress](https://github.com/maximejobin/rocket-nginx/wiki/Nginx-configuration-for-WordPress) überprüfen.

Nur eine Instanz von Rocket-Nginx wird für alle Ihre WordPress Webseiten mit WP-Rocket benötigt. Sie können jedoch beliebig viele Konfigurationsdateien erzeugen.

Sie können ein Verzeichnis `rocket-nginx` in Ihrem Nginx-Konfigurationsverzeichnis erstellen. Wenn Sie Ubuntu verwenden, sollte Ihre Nginx-Konfiguration (nginx.conf) in: `/etc/nginx/`.

```bash
cd /etc/nginx
git clone https://github.com/maximejobin/rocket-nginx.git
cd rocket-nginx
cp rocket-nginx.ini.disabled rocket-nginx.ini
php rocket-parser.php
```

Dadurch wird die Konfiguration `default.conf` erzeugt, die für alle Websites eingebunden werden kann.  Wenn Sie die Standardkonfiguration ändern müssen, können Sie die Ini-Datei bearbeiten und einen weiteren Abschnitt am Ende der Datei hinzufügen.

Dann müssen Sie in Ihrer Konfigurationsdatei[include](https://nginx.org/en/docs/ngx_core_module.html#include) die Konfiguration einbinden. Wenn Ihre Website-Konfigurationen in `/etc/nginx/sites-available` sind, müssen Sie Ihre 

Konfiguration ändern:

```nginx-conf
server {
  ...
  
  # WP-Rocket-Nginx Konfiguration
  include rocket-nginx/default.conf;
  
  ...
}
```

Dann teste die Konfiguration und lade Nginx neu falls keine Fehler gefunden werden.

```bash
nginx -t && systemctl reload nginx
```

### WP-Rocket-Cli

Dieses Repository enthält den Befehl [WP-CLI](https://github.com/wp-cli/wp-cli) für das Plugin[WP Rocket](http://wp-rocket.me). Nach der Installation dieses Plugins haben Sie Zugriff auf den Befehl `wp rocket`.

#### Installation

Wenn Sie WP-CLI v0.23.0 oder höher verwenden, können Sie dieses Paket mit:

```bash
wp package install geekpress/wp-rocket-cli
```

#### Kommandos:

```bash
# Set WP_CACHE to true.
wp rocket activate

# Set WP_CACHE to false.
wp rocket deactivate

# Cache komplett leeren 
wp rocket clean

# Cache bestimmer Post oder Seiten leeren
wp rocket clean --post_id=<post_id> --permalink=<permalink> --lang=<lang> --blog_id=<blog_id>

# Preload Cache
wp rocket preload

# Generiere .htaccess, advanced-cache.php oder die WP Rocket Konfigdatei neu.
wp rocket regenerate --file=<file>
```


***


## WP Super Cache

* [WP-Super-Cache-Cli](https://github.com/wp-cli/wp-super-cache-cli)

### WP Super Cache Nginx Konfiguration

### WP-Super-Cache-Cli

Dieses Repository enthält ein [WP-CLI-Plugin](https://github.com/wp-cli/wp-cli) für das[WP Super Cache Wordpress-Plugin](https://wordpress.org/plugins/wp-super-cache/).  Nach der Installation dieses Plugins hat ein Wordpress-Administrator Zugriff auf den Befehl `wp super-cache`.

#### Installation

```bash
wp package install git@github.com:wp-cli/wp-super-cache-cli.git
```

#### Kommandos

See 'wp help super-cache <command>' for more information on a specific command.

```bash
# Cache deaktivieren
wp super-cache disable

# Cache aktivieren
wp super-cache enable

# Cache komplett leeren 
wp super-cache flush

# Cache bestimmer Post oder Seiten leeren
wp super-cache flush [--post_id=<post-id>] [--permalink=<permalink>]

# Preload Cache
wp super-cache preload [--status] [--cancel]

# WP Super Cache Status
wp super-cache status     
```


***
