## WP-Cli Kommandos

### wp package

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
# Install the latest development version from the package index.
wp package install wp-cli/server-command

# Install the latest stable version.
wp package install wp-cli/server-command:@stable

# Install a package hosted at a git URL.
wp package install git@github.com:runcommand/hook.git

# Install a package in a .zip file.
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