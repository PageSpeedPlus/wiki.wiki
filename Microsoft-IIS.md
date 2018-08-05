- https://www.saotn.org/speed-up-wordpress-with-gzip-compression/

## Hinzufügen von Servervariablen mit IIS Manager

Im Bereich URL Rewrite Ihrer Website im IIS Manager können Sie zusätzliche Servervariablen über View Server Variables.... unter Manage Server Variables im Bereich Actions und durch Klicken auf Add.... konfigurieren. Füllen Sie HTTP_ACCEPT_ENCODING aus und klicken Sie auf OK, dasselbe gilt für HTTP_X_ORIGINAL_ACCEPT_ENCODING.

Sie müssen dafür ein Administrator sein oder Ihren Hosting-Provider um Unterstützung bitten.


### IIS Manager Erlaubte Server-Variablen

Bitte entschuldigen Sie den Mangel an mehr Screenshots und deren Qualität, Sie können ähnliche Screenshots in meinem Drupal-Optimierungsbeitrag finden. Sie benötigen diese Servervariablen für URL-Rewrite, um später entsprechende URL-Rewriting-Regeln einzurichten.

## Text/html MIME-Type für .gz-Dateien konfigurieren

Wenn Sie Gzip-komprimierte index.html.gz-Dateien über den Browser zur Verfügung stellen wollen, ohne Müll anzuzeigen, müssen Sie einen MIME-Type für die Dateiendung .gz konfigurieren. Der gewünschte MIME-Typ ist text/html, da ein Browser den Inhalt entpacken und anzeigen muss.

Öffnen Sie die Datei `web.config` und fügen Sie sie zum Knoten `system.webServer` hinzu:

```xml
<staticContent>
  <remove fileExtension=".gz" />
  <mimeMap fileExtension=".gz" mimeType="text/html; charset=UTF-8" />
</staticContent>
```

Im Knoten staticContent können Sie alle MIME-Typen definieren. Allerdings ist das Ändern anderer MIME-Typen für diesen Beitrag nicht relevant, und deshalb habe ich das ausgelassen. Dadurch wird der IIS so konfiguriert, dass er .gz-Dateien mit einem MIME-Typ text/html ausgibt, andernfalls kann der Browser den Inhalt nicht anzeigen.