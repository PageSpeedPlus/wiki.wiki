## WP-Cli Kommandos

* wp admin	
* wp cache
* wp cap	
* wp cli
* wp comment	
* wp config
* wp core	
* wp cron	
* wp db
* wp dist-archive	
* wp embed	
* wp eval	
* wp eval-file
* wp export
* wp find	
* wp help
* wp import
* wp language
* wp media
* wp menu	
* wp network	
* wp option	
* [wp package](#wp-package)
  * [wp package browse](#wp-package-browse)
  * [wp package install](#wp-package-install)
  * [wp package list](#wp-package-list)
  * [wp package path](#wp-package-path)
  * [wp package uninstall](#wp-package-uninstall)
  * [wp package update](#wp-package-update)
* wp plugin	
* wp post	
* wp post-type	
* wp profile	
* wp rewrite	
* wp role	
* wp scaffold	
* wp search-replace	
* wp server
* wp shell	
* wp sidebar	
* wp site	
* wp super-admin	
* wp taxonomy	
* wp term	
* wp theme	
* wp transient	
* wp user	
* wp widget	

### wp package

* [developer.wordpress.org](https://developer.wordpress.org/cli/commands/package/)

Pakete müssen ein gültiges Composer-Paket sein und können als:

* Paketname aus dem Paketindex von WP-CLI. 
* Git-URL, auf die der aktuelle Shell-Benutzer zugreifen kann.
* Pfad zu einem Verzeichnis auf dem lokalen Rechner.
* Lokale oder entfernte.zip-Datei.

Pakete werden standardmäßig in `~/.wp-cli/packages/` installiert. Verwenden Sie die Umgebungsvariable `WP_CLI_PACKAGES_DIR`, um einen eigenen Pfad anzugeben.

Bei der Installation eines lokalen Verzeichnisses registriert WP-CLI lediglich einen Verweis auf das Verzeichnis. Wenn Sie das Verzeichnis verschieben oder löschen, bricht die Referenz von WP-CLI ab.

Bei der Installation einer `.zip`-Datei extrahiert WP-CLI das Paket nach `~/.wp-cli/packages/local/&lt;package-name&gt;`.

```bash
wp package browse    # Durchsucht WP-CLI-Pakete, die zur Installation verfügbar sind.

wp package install   # Installiert ein WP-CLI-Paket.

wp package list	     # Listet installierte WP-CLI-Pakete auf.

wp package path	     # Ruft den Pfad zu einem installierten WP-CLI-Paket oder dem Paketverzeichnis ab.

wp package uninstall # Deinstalliert ein WP-CLI-Paket.

wp package update    # Aktualisiert alle installierten WP-CLI-Pakete auf die neueste Version.
```
#### wp package browse

Durchsucht WP-CLI-Pakete, die zur Installation verfügbar sind.

#### wp package install

Installiert ein WP-CLI-Paket.

```bash
# Installieren Sie die neueste Entwicklungsversion aus dem Paketindex.
wp package install geekpress/wp-rocket-cli

# Installieren Sie die neueste stabile Version.
wp package install wp-cli/server-command:@stable

# Installieren Sie ein Paket, das unter einer Git-URL gehostet wird.
wp package install git@github.com:wp-cli/wp-super-cache-cli.git

# Installieren Sie ein Paket in einer.zip-Datei.
wp package install google-sitemap-generator-cli.zip
```

#### wp package list

Listet installierte WP-CLI-Pakete auf.

#### wp package path

Ruft den Pfad zu einem installierten WP-CLI-Paket oder dem Paketverzeichnis ab.

#### wp package uninstall

Deinstalliert ein WP-CLI-Paket.

#### wp package update

Aktualisiert alle installierten WP-CLI-Pakete auf die neueste Version.