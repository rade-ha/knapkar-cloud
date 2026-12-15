# Instalace

1\. Server a síť (Oracle Cloud + Cloudflare)

* **Virtuální stroj (VM):** Vytvořen bezplatný **Always Free Ampere ARM** server (`VM.Standard.A1.Flex`, Ubuntu, `linux/arm64`) s výchozím \~47 GB bootovacím diskem.
* **Veřejná IP a síť:** Přidělena bezplatná **Ephemeral Public IPv4** adresa k primárnímu VNIC rozhraní a povoleny porty **80** a **443** v Oracle Security Listu.
* **SSH přístup:** Nastaveno přihlášení pomocí privátního `.key` souboru přes mobilního klienta **JuiceSSH**.
* **DNS a SSL (Cloudflare):** Subdomény `grafana.knapkar.cloud` a `influx.knapkar.cloud` nasměrovány na veřejnou IP serveru přes Cloudflare Proxy (oranžový mráček) s platným SSL certifikátem.

***

2\. Příkazy spuštěné na Oracle VM (Ubuntu)A. Otevření portů 80 a 443 v lokálním firewallu Ubuntu (`iptables`)bash

```
sudo iptables -I INPUT 6 -m state --state NEW -p tcp --dport 80 -j ACCEPT
sudo iptables -I INPUT 6 -m state --state NEW -p tcp --dport 443 -j ACCEPT
sudo netfilter-persistent save
```

Při použití kódu buďte obezřetní.B. Instalace Dockeru a Docker Composebash

```
apt update && apt install -y docker.io docker-compose-v2
```

Při použití kódu buďte obezřetní.C. Vytvoření pracovní složky a oprava oprávnění pro Grafanubash

```
mkdir -p ~/ha-metrics && cd ~/ha-metrics
chown -R 472:472 ~/ha-metrics/grafana-data
```

Při použití kódu buďte obezřetní.D. Spuštění a restart kontejnerůbash

```
docker compose up -d
docker compose restart grafana
```

Při použití kódu buďte obezřetní.

***

3\. Konfigurační soubory ve složce `~/ha-metricsCaddyfile` (Reverzní proxy na portu 80 / 443)text

```
grafana.knapkar.cloud {
    reverse_proxy grafana:3000
}

influx.knapkar.cloud {
    reverse_proxy influxdb:8086
}
```

Při použití kódu buďte obezřetní.`docker-compose.yml` (InfluxDB 2 + Grafana OSS + Caddy)_(Poznámka: V reálném souboru máte svá vlastní hesla a token.)_&#x79;aml

```
services:
  influxdb:
    image: influxdb:2
    container_name: influxdb
    restart: unless-stopped
    volumes:
      - ./influxdb-data:/var/lib/influxdb2
      - ./influxdb-config:/etc/influxdb2
    environment:
      - DOCKER_INFLUXDB_INIT_MODE=setup
      - DOCKER_INFLUXDB_INIT_USERNAME=admin
      - DOCKER_INFLUXDB_INIT_PASSWORD=ZmenteTotoSilneHeslo123!
      - DOCKER_INFLUXDB_INIT_ORG=myhome
      - DOCKER_INFLUXDB_INIT_BUCKET=homeassistant
      - DOCKER_INFLUXDB_INIT_ADMIN_TOKEN=MujTajnyToken12345

  grafana:
    image: grafana/grafana-oss:latest
    container_name: grafana
    restart: unless-stopped
    volumes:
      - ./grafana-data:/var/lib/grafana
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=ZmenteHesloDoGrafany123!
      - GF_SECURITY_ALLOW_EMBEDDING=true
      - GF_AUTH_ANONYMOUS_ENABLED=true
      - GF_AUTH_ANONYMOUS_ORG_ROLE=Viewer

  caddy:
    image: caddy:latest
    container_name: caddy
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - ./caddy-data:/data
      - ./caddy-config:/config
```

Při použití kódu buďte obezřetní.

***

4\. Co zbývá udělat příště (Propojení HA -> InfluxDB -> Grafana -> Web)Krok A: Přidat do Home Assistanta (`configuration.yaml`) a restartovat HAyaml

```
influxdb:
  api_version: 2
  ssl: true
  host: influx.knapkar.cloud
  port: 443
  token: MujTajnyToken12345
  organization: myhome
  bucket: homeassistant
  tags:
    source: HA
  tags_attributes:
    - friendly_name
  default_measurement: units
  include:
    entities:
      - sensor.teplota_obyvak
      - sensor.teplota_venku
```

Při použití kódu buďte obezřetní.Krok B: Propojit zdroj dat v Grafaně (`https://knapkar.cloud`)

* **Connections -> Data sources -> Add data source -> InfluxDB**
* **Query Language:** `Flux`
* **URL:** `http://influxdb:8086`
* **Organization:** `myhome`
* **Token:** `MujTajnyToken12345`
* **Default Bucket:** `homeassistant`

Krok C: Základní Flux dotaz pro vykreslení teploty v grafuflux

```
from(bucket: "homeassistant")
  |> range(start: v.timeRangeStart, stop: v.timeRangeStop)
  |> filter(fn: (r) => r["_field"] == "value")
  |> aggregateWindow(every: v.windowPeriod, fn: mean, createEmpty: false)
```

Při použití kódu buďte obezřetní.Krok D: Vložení grafu na váš web

* U jakéhokoli panelu nebo dashboardu v Grafaně kliknout na **Share -> Embed** a zkopírovat HTML `<iframe>` kód.

Až se k tomu příště vrátíte, stačí dát vědět – můžeme rovnou upravit **Flux dotazy** na míru vašim senzorům nebo nastavit **vzhled grafů pro vložení na web**.
