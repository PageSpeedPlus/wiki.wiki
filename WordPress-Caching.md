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

### WP Super Cache Microsoft IIS Konfiguration

- https://www.saotn.org/speed-up-wordpress-with-gzip-compression/

WP-Super-Cache `web.config` URL Regeln neu schreiben
Fast alles ist jetzt an seinem Platz, du bist fast fertig. Wenn alles gut gelaufen ist, werden statische HTML- und gezippte HTML-Dateien im Verzeichnis `wp-content/cache/supercache/[domain]/` erstellt. Alles, was Sie jetzt noch konfigurieren müssen, ist, Anfragen in diese Dateien umzuschreiben.

Unten habe ich alle meine WP-Super-Cache-Rewrite-Regeln hinzugefügt. Einige sind vielleicht spezifisch für meine Umgebung, verwenden Sie sie mit Sorgfalt und testen Sie immer zuerst neue Einstellungen in einer Entwicklungsumgebung! Vergessen Sie nicht, dass ein winziger Fehler oder eine doppelte Zeile einen HTTP 500-Fehler verursacht. Hinweis: Meine Umgebung ist eine WordPress Multisite. Sie müssen die Regeln an Ihre WordPress Umgebung anpassen, z.B. wenn Ihre "WordPress Adresse (URL)" unterschiedlich ist.

```xml
  <rule name="WP_Super_Cache_HTTPS_mobile_gzip" stopProcessing="true">
    <match url="^(.*)" ignoreCase="true" />
    <conditions logicalGrouping="MatchAll">
      <add input="{URL}" pattern="^(.*)$" />
      <add input="{URL}" pattern="^/wp-admin/.*" negate="true" />
      <add input="{REQUEST_METHOD}" pattern="POST" negate="true" />
      <add input="{QUERY_STRING}" pattern=".*=.*" negate="true" />
      <add input="{HTTP_COOKIE}" pattern="^.*(comment_author|wordpress_logged_in|wp-postpass)_.*$" negate="true" />
      <add input="{HTTP_X_WAP_PROFILE}" pattern="^[a-z0-9\&quot;]+" />
      <add input="{HTTP_PROFILE}" pattern="^[a-z0-9\&quot;]+" />
      <add input="{HTTP_USER_AGENT}" pattern="^.*(2.0\ MMP|240x320|400X240|AvantGo|BlackBerry|Blazer|Cellphone|Danger|DoCoMo|Elaine/3.0|EudoraWeb|Googlebot-Mobile|hiptop|IEMobile|KYOCERA/WX310K|LG/U990|MIDP-2.|MMEF20|MOT-V|NetFront|Newt|Nintendo\ Wii|Nitro|Nokia|Opera\ Mini|Palm|PlayStation\ Portable|portalmmm|Proxinet|ProxiNet|SHARP-TQ-GX10|SHG-i900|Small|SonyEricsson|Symbian\ OS|SymbianOS|TS21i-10|UP.Browser|UP.Link|webOS|Windows\ CE|WinWAP|YahooSeeker/M1A1-R2D2|iPhone|iPod|Android|BlackBerry9530|LG-TU915\ Obigo|LGE\ VX|webOS|Nokia5800|w3c\ |w3c-|acs-|alav|alca|amoi|audi|avan|benq|bird|blac|blaz|brew|cell|cldc|cmd-|dang|doco|eric|hipt|htc_|inno|ipaq|ipod|jigs|kddi|keji|leno|lg-c|lg-d|lg-g|lge-|lg/u|maui|maxo|midp|mits|mmef|mobi|mot-|moto|mwbp|nec-|newt|noki|palm|pana|pant|phil|play|port|prox|qwap|sage|sams|sany|sch-|sec-|send|seri|sgh-|shar|sie-|siem|smal|smar|sony|sph-|symb|t-mo|teli|tim-|tosh|tsm-|upg1|upsi|vk-v|voda|wap-|wapa|wapi|wapp|wapr|webc|winw|winw|xda\ |xda-).*" />
      <add input="{HTTP_ACCEPT_ENCODING}" pattern="gzip" />
      <add input="{HTTPS}" pattern="on" />
      <add input="{DOCUMENT_ROOT}/wp-content/cache/supercache/{SERVER_NAME}/{R:1}/index-https-mobile.html.gz" matchType="IsFile" />
    </conditions>
      
      <serverVariables>
        <set name="HTTP_X_ORIGINAL_ACCEPT_ENCODING" value="{HTTP_ACCEPT_ENCODING}" />
        <set name="HTTP_ACCEPT_ENCODING" value=""/>
      </serverVariables>
    
    <action type="Rewrite" url="/wp-content/cache/supercache/{SERVER_NAME}/{R:1}/index-https-mobile.html.gz" />
  </rule>

  <!-- SSL in WordPress: How To Move Your WordPress Site to HTTPS? The Definitive Guide -->
  <!-- https://www.saotn.org/ssl-wordpress-move-wordpress-site-https-definitive-guide/ -->
  <rule name="WP_Super_Cache_HTTPS_mobile" stopProcessing="true">
    <match url="^(.*)" ignoreCase="true" />
    <conditions logicalGrouping="MatchAll">
      <add input="{URL}" pattern="^(.*)$" />
      <add input="{URL}" pattern="^/wp-admin/.*" negate="true" />
      <add input="{REQUEST_METHOD}" pattern="POST" negate="true" />
      <add input="{QUERY_STRING}" pattern=".*=.*" negate="true" />
      <add input="{HTTP_COOKIE}" pattern="^.*(comment_author_|wordpress_logged_in|wp-postpass_).*$" negate="true" />
      <add input="{HTTP_X_WAP_PROFILE}" pattern="^[a-z0-9\&quot;]+" />
      <add input="{HTTP_PROFILE}" pattern="^[a-z0-9\&quot;]+" />
      <add input="{HTTP_USER_AGENT}" pattern="^.*(2.0\ MMP|240x320|400X240|AvantGo|BlackBerry|Blazer|Cellphone|Danger|DoCoMo|Elaine/3.0|EudoraWeb|Googlebot-Mobile|hiptop|IEMobile|KYOCERA/WX310K|LG/U990|MIDP-2.|MMEF20|MOT-V|NetFront|Newt|Nintendo\ Wii|Nitro|Nokia|Opera\ Mini|Palm|PlayStation\ Portable|portalmmm|Proxinet|ProxiNet|SHARP-TQ-GX10|SHG-i900|Small|SonyEricsson|Symbian\ OS|SymbianOS|TS21i-10|UP.Browser|UP.Link|webOS|Windows\ CE|WinWAP|YahooSeeker/M1A1-R2D2|iPhone|iPod|Android|BlackBerry9530|LG-TU915\ Obigo|LGE\ VX|webOS|Nokia5800|w3c\ |w3c-|acs-|alav|alca|amoi|audi|avan|benq|bird|blac|blaz|brew|cell|cldc|cmd-|dang|doco|eric|hipt|htc_|inno|ipaq|ipod|jigs|kddi|keji|leno|lg-c|lg-d|lg-g|lge-|lg/u|maui|maxo|midp|mits|mmef|mobi|mot-|moto|mwbp|nec-|newt|noki|palm|pana|pant|phil|play|port|prox|qwap|sage|sams|sany|sch-|sec-|send|seri|sgh-|shar|sie-|siem|smal|smar|sony|sph-|symb|t-mo|teli|tim-|tosh|tsm-|upg1|upsi|vk-v|voda|wap-|wapa|wapi|wapp|wapr|webc|winw|winw|xda\ |xda-).*" />
      <add input="{HTTP_ACCEPT_ENCODING}" pattern="gzip" negate="true" />
      <add input="{HTTPS}" pattern="on" />
      <add input="{DOCUMENT_ROOT}/wp-content/cache/supercache/{SERVER_NAME}/{R:1}/index-https-mobile.html" matchType="IsFile" />
    </conditions>
    <action type="Rewrite" url="/wp-content/cache/supercache/{SERVER_NAME}/{R:1}/index-https-mobile.html" />
  </rule>

  <rule name="WP_Super_Cache_HTTPS_gzip" stopProcessing="true">
    <match url="^(.*)" ignoreCase="true" />
    <conditions logicalGrouping="MatchAll">
      <add input="{URL}" pattern="^(.*)$" />
      <add input="{URL}" pattern="^/wp-admin/.*" negate="true" />
      <add input="{REQUEST_METHOD}" pattern="POST" negate="true" />
      <add input="{QUERY_STRING}" pattern=".*=.*" negate="true" />
      <add input="{HTTP_COOKIE}" pattern="^.*(comment_author_|wordpress_logged_in|wp-postpass_).*$" negate="true" />
      <add input="{HTTP_ACCEPT_ENCODING}" pattern="gzip" />
      <add input="{HTTPS}" pattern="on" />
      <add input="{DOCUMENT_ROOT}/wp-content/cache/supercache/{SERVER_NAME}/{R:1}/index-https.html.gz" matchType="IsFile" />
    </conditions>
      
      <serverVariables>
        <set name="HTTP_X_ORIGINAL_ACCEPT_ENCODING" value="{HTTP_ACCEPT_ENCODING}" />
        <set name="HTTP_ACCEPT_ENCODING" value=""/>
      </serverVariables>
    
    <action type="Rewrite" url="/wp-content/cache/supercache/{SERVER_NAME}/{R:1}/index-https.html.gz" />
  </rule>

  <rule name="WP_Super_Cache_HTTPS" stopProcessing="true">
    <match url="^(.*)" ignoreCase="true" />
    <conditions logicalGrouping="MatchAll">
      <add input="{URL}" pattern="^(.*)$" />
      <add input="{URL}" pattern="^/wp-admin/.*" negate="true" />
      <add input="{REQUEST_METHOD}" pattern="POST" negate="true" />
      <add input="{QUERY_STRING}" pattern=".*=.*" negate="true" />
      <add input="{HTTP_COOKIE}" pattern="^.*(comment_author_|wordpress_logged_in|wp-postpass_).*$" negate="true" />
      <add input="{HTTP_ACCEPT_ENCODING}" pattern="gzip" negate="true" />
      <add input="{HTTPS}" pattern="on" />
      <add input="{DOCUMENT_ROOT}/wp-content/cache/supercache/{SERVER_NAME}/{R:1}/index-https.html" matchType="IsFile" />
    </conditions>
    <action type="Rewrite" url="/wp-content/cache/supercache/{SERVER_NAME}/{R:1}/index-https.html" />
  </rule>

  <!-- rewrite everything else to WP-Super-Cache's index.html cache file -->
  <rule name="WP_Super_Cache_HTTP" stopProcessing="true">
    <match url="^(.*)" ignoreCase="true" />
    <conditions logicalGrouping="MatchAll">
      <add input="{URL}" pattern="^(.*)$" />
      <add input="{URL}" pattern="^/wp-admin/.*" negate="true" />
      <add input="{REQUEST_METHOD}" pattern="POST" negate="true" />
      <add input="{QUERY_STRING}" pattern=".*=.*" negate="true" />
      <add input="{HTTP_COOKIE}" pattern="^.*(comment_author_|wordpress_logged_in|wp-postpass_).*$" negate="true" />
      <add input="{HTTPS}" pattern="on" negate="true" />
      <add input="{DOCUMENT_ROOT}/wp-content/cache/supercache/{SERVER_NAME}/{R:1}/index.html" matchType="IsFile" />
    </conditions>
    <action type="Rewrite" url="/wp-content/cache/supercache/{SERVER_NAME}/{R:1}/index.html" />
  </rule>
```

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


## Cache Enabler

### Cache Enabler Microsoft IIS Konfiguration

- https://www.saotn.org/speed-up-wordpress-with-gzip-compression/

Ich habe fünf URL-Rewrite-Regeln für die Verwendung mit Cache Enabler erstellt, damit Sie die Regeln auswählen können, die am besten zu Ihrer Website passen. Die fünf Rewrite-Regeln sind:

* Accelerated Mobile Pages (AMP) über HTTPS / SSL mit gzip (Handy-Nutzer werden es lieben!)
* HTTPS / SSL mit gzip (gzip komprimiertes HTML)
* HTTPS / SSL ohne gzip (statisches HTML)
* HTTP mit gzip (gzip komprimiertes HTML)
* HTTP ohne gzip (statisches HTML)

Hier sind ohne weiteres die 5 URL-Rewrite-Regeln für den Cache Enabler in `web.config`:

```webconfig
<!-- Add above WordPress' default URL Rewrite rule -->
<rule name="Saotn.org_Cache_Enabler_HTTPS_AMP_gzip" stopProcessing="true">
  <match url="^(.*)" ignoreCase="false" />
  <conditions logicalGrouping="MatchAll">
    <add input="{URL}" pattern="^(.*)$" />
    <add input="{URL}" pattern="^/wp-admin/.*" negate="true" />
    <add input="{URL}" pattern="^.*/amp/.*$" negate="false" />
    <add input="{REQUEST_METHOD}" pattern="^POST$" negate="true" />
    <add input="{QUERY_STRING}" pattern=".*=.*" negate="true" />
    <add input="{HTTP_COOKIE}" pattern="(wp-postpass|wordpress_logged_in|comment_author)_" negate="true" />
    <add input="{HTTP_ACCEPT_ENCODING}" pattern="gzip" />
    <add input="{HTTPS}" pattern="on" ignoreCase="true" negate="false" />
    <add input="{DOCUMENT_ROOT}/wp-content/cache/cache-enabler/{SERVER_NAME}/{R:1}/index.html" matchType="IsFile" />
  </conditions>         
  <serverVariables>
    <set name="HTTP_X_ORIGINAL_ACCEPT_ENCODING" value="{HTTP_ACCEPT_ENCODING}" />
    <set name="HTTP_ACCEPT_ENCODING" value="" />
  </serverVariables>
  <action type="Rewrite" url="/wp-content/cache/cache-enabler/{SERVER_NAME}/{R:1}/index.html.gz" />
</rule>

<rule name="Saotn.org_Cache_Enabler_HTTPS_gzip" stopProcessing="true">
  <match url="^(.*)" ignoreCase="false" />
  <conditions logicalGrouping="MatchAll">
    <add input="{URL}" pattern="^(.*)$" />
    <add input="{URL}" pattern="^/wp-admin/.*" negate="true" />
    <add input="{REQUEST_METHOD}" pattern="^POST$" negate="true" />
    <add input="{QUERY_STRING}" pattern=".*=.*" negate="true" />
    <add input="{HTTP_COOKIE}" pattern="(wp-postpass|wordpress_logged_in|comment_author)_" negate="true" />
    <add input="{HTTP_ACCEPT_ENCODING}" pattern="gzip" />
    <add input="{HTTPS}" pattern="on" ignoreCase="true" negate="false" />
    <add input="{DOCUMENT_ROOT}/wp-content/cache/cache-enabler/{SERVER_NAME}/{R:1}/index.html.gz" matchType="IsFile" />
  </conditions>
  <serverVariables>
    <set name="HTTP_X_ORIGINAL_ACCEPT_ENCODING" value="{HTTP_ACCEPT_ENCODING}" />
    <set name="HTTP_ACCEPT_ENCODING" value="" />
  </serverVariables>
  <action type="Rewrite" url="/wp-content/cache/cache-enabler/{SERVER_NAME}/{R:1}/index.html.gz" />
</rule>

<rule name="Saotn.org_Cache_Enabler_HTTPS_html" stopProcessing="true">
  <match url="^(.*)" ignoreCase="false" />
  <conditions logicalGrouping="MatchAll">
    <add input="{URL}" pattern="^(.*)$" />
    <add input="{URL}" pattern="^/wp-admin/.*" negate="true" />
    <add input="{REQUEST_METHOD}" pattern="^POST$" negate="true" />
    <add input="{QUERY_STRING}" pattern=".*=.*" negate="true" />
    <add input="{HTTP_COOKIE}" pattern="(wp-postpass|wordpress_logged_in|comment_author)_" negate="true" />
    <add input="{HTTP_ACCEPT_ENCODING}" pattern="gzip" negate="true" />
    <add input="{HTTPS}" pattern="on" ignoreCase="true" negate="false" />
    <add input="{DOCUMENT_ROOT}/wp-content/cache/cache-enabler/{SERVER_NAME}/{R:1}/index.html" matchType="IsFile" />
  </conditions>
  <action type="Rewrite" url="/wp-content/cache/cache-enabler/{SERVER_NAME}/{R:1}/index.html" />
</rule>

<rule name="Saotn.org_Cache_Enabler_HTTP_gzip" stopProcessing="true">
  <match url="^(.*)" ignoreCase="false" />
  <conditions logicalGrouping="MatchAll">
    <add input="{URL}" pattern="^(.*)$" />
    <add input="{URL}" pattern="^/wp-admin/.*" negate="true" />
    <add input="{REQUEST_METHOD}" pattern="^POST$" negate="true" />
    <add input="{QUERY_STRING}" pattern=".*=.*" negate="true" />
    <add input="{HTTP_COOKIE}" pattern="(wp-postpass|wordpress_logged_in|comment_author)_" negate="true" />
    <add input="{HTTP_ACCEPT_ENCODING}" pattern="gzip" />
    <add input="{HTTPS}" pattern="on" ignoreCase="true" negate="true" />
    <add input="{DOCUMENT_ROOT}/wp-content/cache/cache-enabler/{SERVER_NAME}/{R:1}/index.html.gz" matchType="IsFile" />
  </conditions>
  <serverVariables>
    <set name="HTTP_X_ORIGINAL_ACCEPT_ENCODING" value="{HTTP_ACCEPT_ENCODING}" />
    <set name="HTTP_ACCEPT_ENCODING" value="" />
  </serverVariables>
  <action type="Rewrite" url="/wp-content/cache/cache-enabler/{SERVER_NAME}/{R:1}/index.html.gz" />
</rule>

<rule name="Saotn.org_Cache_Enabler_HTTP_html" stopProcessing="true">
  <match url="^(.*)" ignoreCase="false" />
  <conditions logicalGrouping="MatchAll">
    <add input="{URL}" pattern="^(.*)$" />
    <add input="{URL}" pattern="^/wp-admin/.*" negate="true" />
    <add input="{REQUEST_METHOD}" pattern="^POST$" negate="true" />
    <add input="{QUERY_STRING}" pattern=".*=.*" negate="true" />
    <add input="{HTTP_COOKIE}" pattern="(wp-postpass|wordpress_logged_in|comment_author)_" negate="true" />
    <add input="{HTTP_ACCEPT_ENCODING}" pattern="gzip" negate="true" />
    <add input="{HTTPS}" pattern="on" ignoreCase="true" negate="true" />
    <add input="{DOCUMENT_ROOT}/wp-content/cache/cache-enabler/{SERVER_NAME}/{R:1}/index.html" matchType="IsFile" />
  </conditions>
  <action type="Rewrite" url="/wp-content/cache/cache-enabler/{SERVER_NAME}/{R:1}/index.html" />
</rule>

<!-- Add beneath WordPress' default rewrite rule, beneath "\</rules\>" -->
<outboundRules rewriteBeforeCache="false">

<rule name="RestoreAcceptEncoding" preCondition="NeedsRestoringAcceptEncoding">
  <match serverVariable="HTTP_ACCEPT_ENCODING" pattern="^(.*)" />
  <action type="Rewrite" value="{HTTP_X_ORIGINAL_ACCEPT_ENCODING}" />
</rule>

<rule name="SetContentEncodingheaderGzip" preCondition="IsGZ" stopProcessing="true">
  <match serverVariable="RESPONSE_Content_Encoding" pattern=".*" />
  <conditions>
    <add input="{REQUEST_URI}" pattern="\.gz$" />
  </conditions>
  <action type="Rewrite" value="gzip" />                  
</rule>

<preConditions>
  <preCondition name="IsGZ">
    <add input="{PATH_INFO}" pattern="\.gz$" />
  </preCondition>
  <preCondition name="NeedsRestoringAcceptEncoding">
    <add input="{HTTP_X_ORIGINAL_ACCEPT_ENCODING}" pattern=".+" />
  </preCondition>
</preConditions>

</outboundRules>
```