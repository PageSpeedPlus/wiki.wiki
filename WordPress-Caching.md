# WordPress Caching

* [FastCGI Caching](#wordpress-fastcgi-caching)
* [WP Rocket](#wp-rocket)
* [WP Super Cache](#wp-super-cache)
* [Cache Enabler](#cache-enabler)
* [W3 Total Cache](#w3-total-cache)

## WordPress FastCGI Caching

### Verwenden von Ramdisk (tmpfs) für zwischengespeicherten Inhalt

Dieser Schritt ist optional. Sie müssen Nginx einen Ordner `fastcgi_cache` Inhalt geben. Ich werde empfehlen, `/var/run` auf Ubuntu zu verwenden, da es als tmpfs (im RAM) gemountet ist. Wenn Sie nicht genügend RAM haben, können Sie jeden anderen Ort auswählen.

Wenn Sie mit RAM arbeiten, überprüfen Sie die Größe des Ordners `/var/run`. Es ist in der Regel 20% Ihrer gesamten RAM-Größe.

Um dies zu überprüfen, führen Sie den Befehl `df -h /var/run` aus. Sie sehen die Ausgabe wie folgt:

```bash
Filesystem      Size  Used Avail Use% Mounted on
tmpfs           6.3G  364K  6.3G   1% /run
```

Es sieht so aus, als hätten wir mehr als 6 GB zur Verfügung! Unser Server hat übrigens 32 GB RAM, also sind 6,3 GB fast 20%

### Nginx Config

Egal wie Sie WordPress verwenden, d. H. Single oder Multisite (mit Unterverzeichnis/Subdomain/Domain-Mapping) `fastcgi_cache` ähnliche Konfiguration wird ähnlich bleiben.

Nehmen Sie nun Änderungen an `/etc/nginx/sites-available/example.com` vor, so dass es wie folgt aussieht:

```nginx
#move next 4 lines to /etc/nginx/nginx.conf if you want to use fastcgi_cache across many sites 
fastcgi_cache_path /var/run/nginx-cache levels=1:2 keys_zone=WORDPRESS:100m inactive=60m;
fastcgi_cache_key "$scheme$request_method$host$request_uri";
fastcgi_cache_use_stale error timeout invalid_header http_500;
fastcgi_ignore_headers Cache-Control Expires Set-Cookie;
server {
	server_name example.com www.example.com;

	access_log   /var/log/nginx/example.com.access.log;
	error_log    /var/log/nginx/example.com.error.log;

	root /var/www/example.com/htdocs;
	index index.php;

	set $skip_cache 0;

	# POST requests and urls with a query string should always go to PHP
	if ($request_method = POST) {
		set $skip_cache 1;
	}   
	if ($query_string != "") {
		set $skip_cache 1;
	}   

	# Don't cache uris containing the following segments
	if ($request_uri ~* "/wp-admin/|/xmlrpc.php|wp-.*.php|/feed/|index.php|sitemap(_index)?.xml") {
		set $skip_cache 1;
	}   

	# Don't use the cache for logged in users or recent commenters
	if ($http_cookie ~* "comment_author|wordpress_[a-f0-9]+|wp-postpass|wordpress_no_cache|wordpress_logged_in") {
		set $skip_cache 1;
	}

	location / {
		try_files $uri $uri/ /index.php?$args;
	}    

	location ~ \.php$ {
		try_files $uri =404; 
		include fastcgi_params;
		fastcgi_pass 127.0.0.1:9000;

		fastcgi_cache_bypass $skip_cache;
	        fastcgi_no_cache $skip_cache;

		fastcgi_cache WORDPRESS;
		fastcgi_cache_valid  60m;
	}

	location ~ /purge(/.*) {
	    fastcgi_cache_purge WORDPRESS "$scheme$request_method$host$1";
	}	

	location ~* ^.+\.(ogg|ogv|svg|svgz|eot|otf|woff|mp4|ttf|rss|atom|jpg|jpeg|gif|png|ico|zip|tgz|gz|rar|bz2|doc|xls|exe|ppt|tar|mid|midi|wav|bmp|rtf)$ {
		access_log off;	log_not_found off; expires max;
	}

	location = /robots.txt { access_log off; log_not_found off; }
	location ~ /\. { deny  all; access_log off; log_not_found off; }
}
```

Die Zeile `fastcgi_cache_use_stale` macht das Caching auf der Nginx-Seite einzigartig. Diese Zeile weist Nginx an, die alte (veraltete) zwischengespeicherte Version der Seite zu verwenden, wenn PHP abstürzt. Dies ist mit WordPress Caching Plugins nicht möglich.

### Testen Sie Ihre Nginx-Konfiguration

Testen Sie Ihre Nginx-Konfiguration immer und laden Sie sie dann erneut. Alle Änderungen an Nginx config müssen mit folgenden Befehlen ausgeführt werden:

```bash
nginx -t && service nginx reload
```

***

### WooCommerce Window Shopping Caching Technik

Dieser Artikel beschreibt eine sehr aggressive ganzseitige Caching-Techniken für Woo-Commerce-Stores.

Wir verwenden diese Technik seit langer Zeit und haben sogar darüber auf dem WordCamp Mumbai 2016 gesprochen. Folien unten:

[Scaling WooCommerce - WordCamp Mumbai 2016](https://www.slideshare.net/rtcamp/scaling-woocommerce-wordcamp-mumbai-2016)

#### Nginx-Konfiguration

Unten ist fast vollständige Nginx-Konfiguration. Da es viele verschiedene Möglichkeiten gibt, die Nginx-Konfiguration zu schreiben, mag Ihnen Folgendes seltsam erscheinen.

```nginx
# WPSINGLE BASIC NGINX CONFIGURATION
server {

	server_name example.com www.example.com;

	access_log   /var/log/nginx/example.com.access.log rt_cache;
	error_log    /var/log/nginx/example.com.error.log ;

	root /var/www/example.com/htdocs;
	index index.php index.htm index.html;

	fastcgi_cache_use_stale error timeout invalid_header http_500;

	set $skip_cache 0;

	# POST requests and urls with a query string should always go to PHP
	if ($request_method = POST) {
		set $skip_cache 1;
	}   
	if ($query_string != "") {
		set $skip_cache 1;
	}   

	if ( $cookie_woocommerce_items_in_cart = "1" ){
		 set $skip_cache 1;
	}

	# Don't cache uris containing the following segments
	if ($request_uri ~* "(/shop.*|/cart.*|/my-account.*|/checkout.*|/addons.*|/wp-admin/|/xmlrpc.php|wp-.*.php|index.php") {
		set $skip_cache 1;
	}   

	# Don't use the cache for logged in users or recent commenters
	if ($http_cookie ~* "comment_author|wordpress_[a-f0-9]+|wp-postpass|wordpress_no_cache|wordpress_logged_in") {
		set $skip_cache 1;
	}
	location / {
		try_files $uri $uri/ /index.php?$args;
	}   

	
 
	location ~ \.php$ {
	 	set $rt_session "";
	 	
		if ($http_cookie ~* "wp_woocommerce_session_[^=]*=([^%]+)%7C") {
               		set $rt_session wp_woocommerce_session_$1;
       		}	
	
		if ($skip_cache = 0 ) {
			more_clear_headers "Set-Cookie*";
			set $rt_session "";
		}
		
	        fastcgi_cache_key "$scheme$request_method$host$request_uri$rt_session";

		try_files $uri =404;
		include fastcgi_params;
		fastcgi_pass php;

		fastcgi_cache_bypass $skip_cache;
	        fastcgi_no_cache $skip_cache;

		fastcgi_cache WORDPRESS;
		fastcgi_cache_valid  60m;
	}

	include /etc/nginx/common/wpcommon.conf;
	include /etc/nginx/common/locations.conf;

}
```

#### Wie es funktioniert?

##### Cache Produktseiten

Die folgende Zeile hat keine /products.*-Seite. Dies weist Nginx an, standardmäßig alle Produktseiten zwischenzuspeichern. Stellen Sie sicher, dass Ihre Store-URL nicht von Nginx Cache BYPASS ist.

Schnell ladende Produktseiten verbessern die Skalierbarkeit eines Shops und auch die Konvertierung.

```nginx
# Don't cache uris containing the following segments
if ($request_uri ~* "(/shop.*|/cart.*|/my-account.*|/checkout.*|/addons.*|/wp-admin/|/xmlrpc.php|wp-.*.php|index.php") {
    set $skip_cache 1;
}
```

##### Stoppen Sie das Caching, sobald ein Besucher etwas zum Warenkorb hinzufügt

WooCommerce verwendet einen Cookie woocommerce_items_in_cart, um zu verfolgen, ob etwas zum Warenkorb hinzugefügt wurde. Es ist standardmäßig 0 (Null). Der Wert ändert sich auf "1" (eins), sobald ein Besucher das erste Produkt in den Warenkorb legt. Der Wert bleibt "1", auch wenn ein Benutzer mehr Artikel zum Warenkorb hinzufügt. Der Cookie wird als Binärflag verwendet.

```nginx
if ( $cookie_woocommerce_items_in_cart = "1" ){
     set $skip_cache 1;
}
```

Das obige Code-Snippet beginnt, den Cache zu überspringen, sobald das erste Element zum Warenkorb hinzugefügt wird.

##### Verhindern Sie einzigartige WooCommerce-Session für "Schaufensterbummler"

WooCommerce legt standardmäßig einen Sitzungscookie für jeden neuen Besucher fest.

Wenn ein Cookie-Header im FastCgi-Cache von Nginx zwischengespeichert wird, wird dieser Cookie an alle Besucher gesendet, die "Session-Konflikt" oder "Cart-Konflikt" erstellen.

In einfachen Worten, er kümmert sich nicht um Cookies, Gegenstände, die von einem Besucher hinzugefügt wurden, könnten in einem anderen Besucher-Einkaufswagen erscheinen.

Also müssen wir Cookies für "Schaufensterkäufer" verhindern.

`more_clear_headers `ist ein NGINX-Modul, das den `Set-Cookie` Header von der PHP / WordPress-HTTP-Antwort vor dem Upstream löscht.

```nginx
if ($skip_cache = 0 ) {
    more_clear_headers "Set-Cookie*";
    set $rt_session "";
}
```

##### Verfolgen Sie WooCommerce-Sessions für "echte Käufer"

Die dritte Zeile im obigen Codeblock hat eine Variable `$rt_session`. Dies ist eine benutzerdefinierte NGINX-Variable, die den gleichen Wert hat, wenn zwischengespeicherte Seiten bedient werden sollen.

Derselbe Wert ist akzeptabel, da alle zwischengespeicherten Seiten gleich aussehen. Die benutzerdefinierte Variable wird innerhalb von NGINX fastcgi-cache key in der Zeile verwendet:

`fastcgi_cache_key "$scheme$request_method$host$request_uri$rt_session";`

Die benutzerdefinierte Variable `$rt_session` wird weiterhin verwendet, um für jede Einkaufssitzung einen eindeutigen Wert festzulegen. Dies ist erforderlich, da verschiedene Benutzer unterschiedliche Einkaufswageninhalte haben können. Sie dürfen also den Cache des anderen nicht sehen.

Dies geschieht durch folgende Zeilen:

```nginx
if ($http_cookie ~* "wp_woocommerce_session_[^=]*=([^%]+)%7C") {
        set $rt_session wp_woocommerce_session_$1;
}
```

Oben setzen Sie `$rt_session` im Wesentlichen auf `wp_woocommerce_session_` id.

Diese Variable wird bei jeder Anfrage gesetzt, aber die Zeilenmenge $ rt_session ""; Im vorherigen Schritt stellen wir sicher, dass wir keinen eindeutigen Cache-Schlüssel für "Schaufensterkäufer" haben. Dies vermeidet eine Cache-Fragmentierung.

#### Anmerkungen

Diese Technik könnte einige WooCommerce Addons zerstören, die von Anfang an von wp_woocommerce_session abhängig sind. In Wirklichkeit habe ich noch kein einziges Addon gesehen. Aber wir haben kaum ein Dutzend WooCommerce-Addons getestet.

Links:

* [WooCommerce Window Shopping Caching Technique](https://easyengine.io/tutorials/wordpress/woocommerce-window-shopping-caching-technique/)
* [Scaling WooCommerce - WordCamp Mumbai 2016](https://www.slideshare.net/rtcamp/scaling-woocommerce-wordcamp-mumbai-2016)


***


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

### Cache Enabler Apache Konfiguration

```apache-conf
# BEGIN Cache Enabler
<IfModule mod_rewrite.c>
RewriteEngine On
RewriteBase /

# set blog sub path
SetEnvIf Request_URI "^(.*)$" SUB_PATH=/wp-content/cache/cache-enabler/

# set Cache Enabler path
SetEnvIf Request_URI "^(.*)$" CE_PATH=$1
SetEnvIf Request_URI "^(/)index.php$" CE_PATH=$1

<IfModule mod_mime.c>
# webp HTML file
RewriteCond %{ENV:CE_PATH} /$
RewriteCond %{ENV:CE_PATH} !^/wp-admin/.*
RewriteCond %{REQUEST_METHOD} !=POST
RewriteCond %{QUERY_STRING} =""
RewriteCond %{HTTP_COOKIE} !(wp-postpass|wordpress_logged_in|comment_author)_
RewriteCond %{HTTP:Accept-Encoding} gzip
RewriteCond %{HTTP:Accept} image/webp
RewriteCond %{DOCUMENT_ROOT}%{ENV:SUB_PATH}%{HTTP_HOST}%{ENV:CE_PATH}index-webp.html.gz -f
RewriteRule ^(.*) %{ENV:SUB_PATH}%{HTTP_HOST}%{ENV:CE_PATH}index-webp.html.gz [L]

# gzip HTML file
RewriteCond %{ENV:CE_PATH} /$
RewriteCond %{ENV:CE_PATH} !^/wp-admin/.*
RewriteCond %{REQUEST_METHOD} !=POST
RewriteCond %{QUERY_STRING} =""
RewriteCond %{HTTP_COOKIE} !(wp-postpass|wordpress_logged_in|comment_author)_
RewriteCond %{HTTP:Accept-Encoding} gzip
RewriteCond %{DOCUMENT_ROOT}%{ENV:SUB_PATH}%{HTTP_HOST}%{ENV:CE_PATH}index.html.gz -f
RewriteRule ^(.*) %{ENV:SUB_PATH}%{HTTP_HOST}%{ENV:CE_PATH}index.html.gz [L]

AddType text/html .gz
AddEncoding gzip .gz
</IfModule>

# webp HTML file
RewriteCond %{ENV:CE_PATH} /$
RewriteCond %{ENV:CE_PATH} !^/wp-admin/.*
RewriteCond %{REQUEST_METHOD} !=POST
RewriteCond %{QUERY_STRING} =""
RewriteCond %{HTTP_COOKIE} !(wp-postpass|wordpress_logged_in|comment_author)_
RewriteCond %{HTTP:Accept} image/webp
RewriteCond %{DOCUMENT_ROOT}%{ENV:SUB_PATH}%{HTTP_HOST}%{ENV:CE_PATH}index-webp.html -f
RewriteRule ^(.*) %{ENV:SUB_PATH}%{HTTP_HOST}%{ENV:CE_PATH}index-webp.html [L]

# default HTML file
RewriteCond %{ENV:CE_PATH} /$
RewriteCond %{ENV:CE_PATH} !^/wp-admin/.*
RewriteCond %{REQUEST_METHOD} !=POST
RewriteCond %{QUERY_STRING} =""
RewriteCond %{HTTP_COOKIE} !(wp-postpass|wordpress_logged_in|comment_author)_
RewriteCond %{DOCUMENT_ROOT}%{ENV:SUB_PATH}%{HTTP_HOST}%{ENV:CE_PATH}index.html -f
RewriteRule ^(.*) %{ENV:SUB_PATH}%{HTTP_HOST}%{ENV:CE_PATH}index.html [L]

# wp override
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule . /index.php [END]
</IfModule>
# END Cache Enabler
```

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

## W3 Total Cache