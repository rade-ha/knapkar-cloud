# Cloudflare policies - grafana,influx,status + API calls

1\. Co se změnilo od posledního sumáře

* **Na Oracle VM (Grafana, InfluxDB, Uptime Kuma):** Žádné zásahy do kontejnerů ani kódu na serveru neproběhly — běžící verze zůstaly beze změny (InfluxDB v2.10.1, Grafana OSS, Uptime Kuma v2, Caddy). _(Volitelně pouze vypnutí anonymního přístupu `GF_AUTH_ANONYMOUS_ENABLED=false` v `docker-compose.yml` u Grafany)._
* **Hlavní změna proběhla v Cloudflare Zero Trust Access:** Všechna tři webová rozhraní (`grafana`, `status`, `influx`) jsme zamkli za přihlášení e-mailem a spuštěného **Cloudflare WARP klienta**, a zároveň jsme vytvořili výjimky pro automatické API požadavky z Home Assistantů a MikroTiků.

***

2\. Přehled pravidel v Cloudflare Zero Trust AccessA. Příprava (Device Posture)

* V **Cloudflare Zero Trust -> Settings -> WARP Client -> Device posture** jsme aktivovali kontrolu **WARP** (detekce spuštěného Cloudflare WARP klienta přihlášeného do vaší organizace).
* U přihlašovacích politik pro weby jsme přepnuli akci z `Bypass` na **`Allow`**, čímž se odemkl výběr pro `Emails` a `WARP`.

B. Výsledná tabulka 5 aplikací (`Access -> Applications -> Self-hosted`)

| #     | Název aplikace | Subdomain | Domain          | Path           | Politika (Action -> Pravidlo)          | Účel                                              |
| ----- | -------------- | --------- | --------------- | -------------- | -------------------------------------- | ------------------------------------------------- |
| **1** | **Grafana**    | `grafana` | `knapkar.cloud` | _(prázdné)_    | **Allow** -> Email + **Require: WARP** | Přístup ke grafům jen se spuštěným WARP klientem  |
| **2** | **Status Web** | `status`  | `knapkar.cloud` | _(prázdné)_    | **Allow** -> Email + **Require: WARP** | Web Uptime Kuma jen se spuštěným WARP klientem    |
| **3** | **Status API** | `status`  | `knapkar.cloud` | `api/push/*`   | **Bypass** -> **Everyone**             | Průchod heartbeat signálů z HA a MikroTiku        |
| **4** | **Influx Web** | `influx`  | `knapkar.cloud` | _(prázdné)_    | **Allow** -> Email + **Require: WARP** | Web InfluxDB jen se spuštěným WARP klientem       |
| **5** | **Influx API** | `influx`  | `knapkar.cloud` | `api/v2/write` | **Bypass** -> **Everyone**             | Průchod zápisu teplot z HA (chráněno API tokenem) |

***

3\. Důležité technické detaily a ověření (co jsme vyřešili)

* **Zápis cesty (`Path`) v Cloudflare Access:** Zadává se bez úvodního lomítka (Cloudflare ho doplňuje samo), a u InfluxDB se osvědčilo zadat konkrétní cestu **`api/v2/write`** (bez koncové hvězdičky).
* **Ověřovací `curl` test z terminálu:**
  * Test hlavní adresy `curl -I -X POST "https://influx.knapkar.cloud"` vrátil **`HTTP/2 302`** (správně přesměrováno na přihlašovací stránku `cloudflareaccess.com`).
  * Test API cesty `curl -I -X POST "https://knapkar.cloud"` vrátil **`HTTP/2 401`** s hlavičkami `via: 1.1 Caddy` a `x-influxdb-version: v2.10.1` (potvrzení, že Cloudflare i Caddy požadavek propustily až do InfluxDB).
* **Obnovení toku dat z Home Assistanta:** Po úpravě výjimky v Cloudflare bylo třeba v Home Assistantovi provést **Reload** integrace InfluxDB (**Settings -> Devices & services -> InfluxDB -> ⋮ -> Reload**), aby se obnovilo odesílání po předchozím blokování.
