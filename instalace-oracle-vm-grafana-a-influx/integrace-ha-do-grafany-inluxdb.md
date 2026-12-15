# Integrace HA do Grafany,InluxDB

1\. Propojení prvního Home Assistanta a ověření toku dat

*   **Tokeny v InfluxDB:** Zjistili jsme, že InfluxDB v2 z bezpečnostních důvodů nezobrazuje již vytvořené tokeny, a proto jsme vygenerovali nový platný token pomocí příkazu:bash

    ```
    docker exec -it influxdb influx auth create --org myhome --all-access
    ```

    Při použití kódu buďte obezřetní.
* **Propojení Grafany a HA:** Token jsme úspěšně otestovali v Grafaně (_Save & test_ zezelenalo), opravili konfiguraci v `configuration.yaml` a ověřili v **Data Exploreru** v InfluxDB, že data ze senzorů (`°C`, `%`) skutečně přicházejí.

***

2\. Oddělení dat pro druhý Home Assistant (`ha_chata`)

* **Nový datový kontejner (Bucket):** Vytvořili jsme samostatný bucket **`ha_chata`** (a vlastní přístupový token), aby se data z chaty nemíchala s daty z prvního HA (`homeassistant`), i když obsahují více různých senzorů.
* **Nastavení druhého HA:** Nakonfigurovali jsme odesílání dat z chaty na `influx.knapkar.cloud` (port `443`, SSL) s tagem `source: HA_chata` a atributem `friendly_name`.

***

3\. Vytvoření a úprava grafů v Grafaně (Flux dotazy)

* **Oprava zobrazení:** Vyřešili jsme prázdnou plochu panelu přepnutím vizualizace na **Time series** a doplněním přesného názvu Zigbee entity s příponou `_temperature` (`0x983268fffe9debb8_temperature`).
*   **Finální Flux dotaz pro srovnání teplot ze dvou konkrétních senzorů (s čitelnými názvy v legendě):**&#x66;lux

    ```
    from(bucket: "ha_chata")
      |> range(start: v.timeRangeStart, stop: v.timeRangeStop)
      |> filter(fn: (r) => r["entity_id"] == "0x983268fffe9debb8_temperature" or r["entity_id"] == "druhy_senzor_temperature")
      |> filter(fn: (r) => r["_field"] == "value")
      |> aggregateWindow(every: v.windowPeriod, fn: mean, createEmpty: false)
      |> keep(columns: ["_time", "_value", "friendly_name"])
    ```

    Při použití kódu buďte obezřetní.
* _(Navíc jsme si ukázali, jak pomocí regulárního výrazu `=~ /^0x983268fffe9debb8/` zobrazit všechny veličiny z jednoho fyzického čidla najednou.)_

***

4\. Vyřešení varování v Home Assistantovi (Migrace InfluxDB do GUI)

* **Co se stalo:** Novější verze Home Assistanta automaticky přesunula přihlašovací údaje pro InfluxDB z YAML do grafického rozhraní (**Nastavení -> Zařízení a služby -> InfluxDB**) a zobrazila upozornění v nabídce _Oprava (Repairs)_.
*   **Úprava `configuration.yaml`:** Odstranili jsme zastaralé přihlašovací řádky (`host`, `port`, `token`, `organization`, `bucket`, `ssl`, `api_version`) a v YAML souboru ponechali už jen definici štítků a filtr senzorů:yaml

    ```
    influxdb:
      tags:
        source: HA_chata
      tags_attributes:
        - friendly_name
      default_measurement: units
      include:
        entities:
          - sensor.0x983268fffe9debb8_temperature
          - sensor.druhy_senzor_temperature
    ```

    Při použití kódu buďte obezřetní.
