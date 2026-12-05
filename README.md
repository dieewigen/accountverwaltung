-# Accountverwaltung

Account- und Loginsystem (PHP 8.4 + Apache) mit zwei MariaDB-Datenbanken und Cron-Jobs, betrieben über Docker Compose.

## Struktur

| Ordner      | Inhalt                                                      |
|-------------|-------------------------------------------------------------|
| `html/`     | Webanwendung (Document Root im Container)                   |
| `docker/`   | `Dockerfile`, `docker-compose.yaml`, Entrypoint, Crontab, Env-Samples |
| `cron/`     | Cron-Skripte (`lscron.sh`, `lscron.php`)                    |
| `database/` | SQL-Schemata und Updates                                    |

## Voraussetzungen

- Docker mit Docker Compose

## Konfiguration

Alle `.env`-Dateien enthalten geheime Werte, sind in `.gitignore` eingetragen und werden nie eingecheckt. Als Vorlage dienen ausschließlich die Samples, dort sind alle Variablen dokumentiert.

| Sample                          | Lokale Kopie (nicht versioniert) | Zweck                                    |
|---------------------------------|----------------------------------|------------------------------------------|
| `docker/.env.sample`            | `docker/.env`                    | Variablen für die MariaDB-Container      |
| `docker/.web.env.sample`        | `docker/.web.env`                | `ENV_*`-Variablen für den Web-Container  |
| `html/inc/env.inc.sample.php`   | `html/inc/env.inc.php`           | Defaults; leere `ENV_*`-Werte greifen hierauf zurück |

```bash
cp docker/.env.sample docker/.env
cp docker/.web.env.sample docker/.web.env
cp html/inc/env.inc.sample.php html/inc/env.inc.php
```

Danach die Werte in `docker/.env` und `docker/.web.env` eintragen (siehe Kommentare in den Samples).

Die Datenbank-Hosts in `docker/.web.env` (`ENV_DB_LOGINSYSTEM_HOST`, `ENV_DB_LOGGING_HOST`) sind die Service-Namen aus `docker-compose.yaml` (`mariadb`, `mariadb-logging`), da die Container im gleichen Docker-Netzwerk laufen.

## Spielserver-Datenbanken (xde, sde, rde)

Die Datenbanken der Spielserver gehören nicht zu diesem Setup. Sie werden über ein separates Docker-Compose-Script im Repository **de_2.0** erzeugt. Die Variablen `ENV_DATABASEKEY_XDE_*`, `ENV_DATABASEKEY_SDE_*` und `ENV_DATABASEKEY_RDE_*` in `docker/.web.env` müssen auf die dort erzeugten Container zeigen.

Beide Compose-Projekte müssen dasselbe externe Netzwerk `app-network` verwenden, damit sich die Container gegenseitig erreichen.

## Setup

1. Gemeinsames Netzwerk anlegen, falls es nicht schon bei der Serveranlage geschehen (einmalig):

   ```bash
   docker network create app-network
   ```

2. Spielserver-Datenbanken starten, siehe Compose-Script im Repository `de_2.0`.

3. Konfigurationsdateien anlegen (siehe oben).

4. Accountverwaltung bauen und starten:

   ```bash
   cd docker
   docker compose up -d --build
   ```

Die Anwendung ist anschließend unter <http://localhost:9080> erreichbar.

## Öffentlicher Zugriff (Reverse Proxy / SSL)

> **Hinweis:** Ein Loadbalancer bzw. Reverse Proxy für den öffentlichen Zugriff mit SSL-Terminierung ist **nicht** Teil dieses Setups und muss separat eingerichtet werden. Der Web-Container spricht nur unverschlüsseltes HTTP.

Bei öffentlichem Betrieb muss ein Loadbalancer bzw. Reverse Proxy mit SSL Terminierung eingerichtet werden auf `http://localhost:9080`.

z.B. Apache 2

```
<VirtualHost *:443>
    ServerName login.die-ewigen.com
    ProxyPreserveHost On
    ProxyPass / http://localhost:9080/
    ProxyPassReverse / http://localhost:9080/
    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/ssl-cert-snakeoil.pem
    SSLCertificateKeyFile /etc/ssl/private/ssl-cert-snakeoil.key
</VirtualHost>
```

## Neuen Server integrieren

Ein Spielserver besteht aus einem Eintrag in `html/inc/serverdata.inc.php`, einem DB-Zugang in `html/inc/env.inc.php` und den passenden Variablen in `docker/.web.env`. Der Server selbst und seine Datenbank kommen aus dem Repository `de_2.0` und müssen im Netzwerk `app-network` erreichbar sein. Auf dem Spielserver muss `rpc.php` erreichbar sein und denselben `ENV_RPC_AUTHCODE` verwenden.

Zwei Schlüssel müssen zusammenpassen:

- `<KEY>` (z. B. `RDE`): Schlüssel in `$sv_server_defaults`, bestimmt die Variablen `ENV_SERVER_<KEY>_*`.
- `databasekey` (z. B. `rde`): Schlüssel in `env_databaseKey`, bestimmt die Variablen `ENV_DATABASEKEY_<KEY>_*`.

### Beispiel: RDE

**1. Server definieren** in `html/inc/serverdata.inc.php`, Array `$sv_server_defaults`:

```php
'RDE'=>[
	'tag'=>'RDE',
	'name'=>'Centaurus A',
	'container'=>0,            // 0=DE, 1=SE, 2=Andalur, 3=Ablyon
	'containerbg'=>0,
	'containercolor'=>'#3399FF',
	'wt'=>'1',
	'kt'=>'4',
	'description'=>'beschreibungrde',
	'host'=>'rde.die-ewigen.com',
	'url'=>'/',
	'paytype'=>1,              // 0/1=kostenlos (ohne/mit Credittransfer), 2=Bezahlserver
	'gametyp'=>1,              // 1=DE, 2=SE, 3=ALU, 4=ABL, 5=AND
	'language'=>1,             // 1=de, 2=en
	'cooperation'=>'0,1,2',    // Cooperations, in denen der Server aktiv ist
	'conditions'=>'.',         // 1. Wert: Mindestplatz globale Rangliste, 2. Wert: Betatester
	'newplayers'=>0,           // 0=nein, 1=ja
	'databasekey'=>'rde',      // Schlüssel für env_databaseKey
],
```

**2. DB-Zugang registrieren** in `html/inc/env.inc.php` (und im Sample `html/inc/env.inc.sample.php`):

```php
$GLOBALS['env_databaseKey']['rde']['host']=env_cfg('ENV_DATABASEKEY_RDE_HOST','');
$GLOBALS['env_databaseKey']['rde']['database']=env_cfg('ENV_DATABASEKEY_RDE_DATABASE','');
$GLOBALS['env_databaseKey']['rde']['user']=env_cfg('ENV_DATABASEKEY_RDE_USER','');
$GLOBALS['env_databaseKey']['rde']['password']=env_cfg('ENV_DATABASEKEY_RDE_PASSWORD','');
```

**3. Variablen setzen** in `docker/.web.env` (Vorlage: `docker/.web.env.sample`):

```
ENV_DATABASEKEY_RDE_HOST=
ENV_DATABASEKEY_RDE_DATABASE=
ENV_DATABASEKEY_RDE_USER=
ENV_DATABASEKEY_RDE_PASSWORD=
```

Die Werte stammen aus dem `de_2.0`-Compose. Der Host ist der Container-Name der RDE-Datenbank im Netzwerk `app-network`. Defaults aus `serverdata.inc.php` lassen sich optional überschreiben, z. B. `ENV_SERVER_RDE_NEWPLAYERS=1`. Ein leerer Wert nimmt den Default.

**4. Neu starten**, damit `.web.env` geladen wird (`html/` ist per Volume eingebunden, PHP-Änderungen sind sofort aktiv):

```bash
cd docker
docker compose up -d
```

Anschließend sollte der Server in der Serverliste erscheinen. Zum Prüfen einen Account anlegen und sich einloggen.

### Eigenen Server hinzufügen

Dieselben Schritte mit eigenem Schlüssel, z. B. `NEU` / `neu`:

1. Block `'NEU'=>[... 'databasekey'=>'neu' ...]` in `$sv_server_defaults` ergänzen.
2. Vier Zeilen `$GLOBALS['env_databaseKey']['neu'][...]` mit `ENV_DATABASEKEY_NEU_*` in `env.inc.php` und `env.inc.sample.php` ergänzen.
3. `ENV_DATABASEKEY_NEU_*` im `docker/.web.env.sample` ergänzen und die Werte in `docker/.web.env` setzen.
4. Container neu starten.

Die auskommentierten Alt-Server weiter unten in `serverdata.inc.php` nutzen noch das alte Schema mit `database` statt `databasekey` und taugen nicht als Vorlage.

## Services

| Service            | Container               | Port                | Beschreibung                  |
|--------------------|-------------------------|---------------------|-------------------------------|
| `web`              | `login_php_app`         | `9080`              | PHP 8.4 + Apache + Cron       |
| `mariadb`          | `login_database_server` | `127.0.0.1:3308`    | Login-System-Datenbank        |
| `mariadb-logging`  | `loggin_database_server`| `127.0.0.1:3307`    | Logging-Datenbank             |

Persistente Daten liegen in den Volumes `mariadb_data` und `mariadb_logging_data`. Der Web-Container bindet `html/` und `cron/` per Volume ein, Code-Änderungen sind also sofort aktiv.

## Datenbank initialisieren

Die Schemata liegen in `database/` (`accountverwaltung.sql`, `de_supporttool.sql`, `de_supporttoolcompare.sql`) sowie Änderungen in `database/updates/`. Beispiel zum Einspielen (Werte aus `docker/.env`):

```bash
docker exec -i login_database_server sh -c 'mariadb -u"$MARIADB_USER" -p"$MARIADB_PASSWORD" "$MARIADB_DATABASE"' < database/accountverwaltung.sql
```

Welche Datei in welche Datenbank gehört, richtet sich nach dem jeweiligen Inhalt. Updates aus `database/updates/` anschließend in Dateinamen-Reihenfolge einspielen.

## Cron

Im Web-Container läuft Cron (`docker/crontab`):

- stündlich: `cron/lscron.sh`, Log in `/var/log/cron_login.log`
- wöchentlich (Montag 0 Uhr): Aufräumen von `/var/log/de`

Der Entrypoint schreibt die Container-Umgebung nach `/etc/container.env`, damit die Cron-Jobs dieselben Variablen sehen.

## Betrieb

```bash
cd docker
docker compose logs -f web      # Logs ansehen
docker compose restart web      # Web-Container neu starten
docker compose up -d --build    # Container neu bauen und starten, aktualisiert mariadb-Image und php-Image, Datenbank bleibt erhalten
docker compose down             # Datenbank und Webserver stoppen, Daten bleiben erhalten
docker exec -it login_php_app bash  # Shell im Web-Container öffnen
docker exec -it login_database_server mariadb -u root -p<DB_ROOT_PASSWORD> <DB_NAME>  # MySQL/MariaDB-Shell im DB-Container öffnen

#docker compose down -v          # Datenbank und Webserver stoppen, Daten löschen (wipe)
```
