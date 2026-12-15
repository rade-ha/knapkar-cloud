# Uptime Kuma monitoring - HA,MTK,Telegram

1\. Nasazení Uptime Kuma na Oracle VM (Docker + Caddy + Cloudflare)

* **DNS (Cloudflare):** Přidali jsme záznam typu **`A`** pro subdoménu **`status`** nasměrovaný na veřejnou IP adresu vašeho nového Oracle VM (s aktivní Cloudflare Proxy), protože hlavní doména `knapkar.cloud` míří na váš starý web.
*   **Reverzní proxy (`/root/ha-metrics/Caddyfile`):** Přidali jsme směrování HTTPS provozu na interní port `3001` kontejneru (v prohlížeči se tedy přistupuje čistě přes **`https://knapkar.cloud`** bez zadávání portu `:3001`):text

    ```
    status.knapkar.cloud {
        reverse_proxy uptime-kuma:3001
    }
    ```

    Při použití kódu buďte obezřetní.
*   **Docker Compose (`/root/ha-metrics/docker-compose.yml`):** Nejprve jsme opravili odsazení o **2 mezery** pod sekcí `services:` a poté aktualizovali image z verze `:1` na aktuální **`louislam/uptime-kuma:2`**:yaml

    ```
      uptime-kuma:
        image: louislam/uptime-kuma:2
        container_name: uptime-kuma
        restart: unless-stopped
        volumes:
          - ./uptime-kuma-data:/app/data
    ```

    Při použití kódu buďte obezřetní.
*   **Příkazy spuštěné na serveru (stažení v2 a restart proxy):**&#x62;ash

    ```
    docker compose pull uptime-kuma
    docker compose up -d uptime-kuma
    docker compose restart caddy
    ```

    Při použití kódu buďte obezřetní.
* **První přihlášení:** Na adrese `https://knapkar.cloud` jste vytvořil administrátorský účet.

***

2\. Nastavení hlídání obou Home Assistantů (Push monitory)Protože máte oba Home Assistanty (Doma i Chata) schované za **Cloudflare Zero-Trust tunely** bez veřejně otevřených portů, zvolili jsme metodu **`Push` monitoru (Heartbeat)**:

1. **V Uptime Kuma (`+ Add New Monitor`):**
   * **Monitor Type:** `Push`
   * **Friendly Name:** `Home Assistant - Doma` (a druhý monitor `Home Assistant - Chata`)
   * **Heartbeat Interval:** `60` sekund
   * **Retries:** `2`
   * Po uložení jsme zkopírovali unikátní **Push URL** začínající celou subdoménou `https://knapkar.cloud...`.
2.  **V každém Home Assistantovi (`configuration.yaml` + úplný restart HA):**&#x79;aml

    ```
    rest_command:
      uptime_kuma_heartbeat:
        url: "https://knapkar.cloud"
        method: GET
    ```

    Při použití kódu buďte obezřetní.
3. **Automatizace v Home Assistantovi (spouštění každou 1 minutu):**
   * **Trigger (Spouštěč):** `Time pattern` -> v poli **Minutes** zadáno **`/1`**.
   * **Action (Akce):** `RESTful Command: uptime_kuma_heartbeat` (`rest_command.uptime_kuma_heartbeat`).

***

3\. Nastavení upozornění (Notifikace při výpadku)Probrali jsme tři možnosti odesílání zpráv při výpadku:

1. **Telegram (doporučená a nejspolehlivější varianta):**
   * V Telegramu napsat oficiálnímu botovi **`@BotFather`** příkaz `/newbot`, zadat název bota (např. `Home Monitoring`) a uživatelské jméno končící na `bot` (např. `knapkar_ha_status_bot`) a zkopírovat **API Token**.
   * Otevřít chat se svým novým botem, kliknout na **Start** a poslat mu zprávu (např. `ahoj`).
   * V **Uptime Kuma -> Settings -> Notifications -> Setup Notification -> Telegram** vložit **Bot Token**, kliknout na **Auto Get** pro automatické načtení **Chat ID**, zapnout **Default enabled** a **Apply to all existing monitors**, otestovat přes **Test** a uložit.
2. **WhatsApp (přes komunitní bránu CallMeBot):**
   * Uložit číslo `+34 644 71 81 99`, poslat mu na WhatsApp zprávu `I allow callmebot to send me messages` a získaný `apikey` vložit v Uptime Kuma do typu notifikace **CallMeBot (WhatsApp)** spolu s telefonním číslem (`+420...`).
3. **E-mail (SMTP):**
   * Nastavení přes **Email (SMTP)** (např. `smtp.seznam.cz` na portu `465` s `SSL/TLS`).



Mikrotik Monitoring



1\. Příprava v Uptime Kuma (`https://knapkar.cloud`)

1. V levém horním rohu klikněte na **+ Add New Monitor**.
2. **Monitor Type:** Vyberte **`Push`**.
3. **Friendly Name:** Zadejte např. `MikroTik - Doma` (nebo `MikroTik - Chata`).
4. **Heartbeat Interval:** Ponechte `60` sekund a **Retries:** nastavte na `2`.
5. Klikněte na **Save** a zkopírujte vygenerovanou **Push URL** (začíná **`https://knapkar.cloud...`**).

***

2\. Nastavení v MikroTiku přes webové rozhraní (WebFig)

1. Přihlaste se do webového rozhraní routeru (**WebFig**).
2. V levém bočním menu klikněte na **System** -> **Scheduler**.
3. Nahoře klikněte na tlačítko **Add New** (v WinBoxu je to ikona **`+`**).
4. Vyplňte formulář přesně takto:
   * **Enabled:** Zaškrtnuto (`✓`)
   * **Name:** `uptime-kuma-push`
   * **Start Date:** Ponechte výchozí hodnotu (dnešní datum)
   * **Start Time:** Napište **`startup`** _(zajistí automatické spuštění po každém restartu routeru)_
   * **Interval:** Napište **`00:01:00`** _(spouštění každou 1 minutu)_
   * **Policy:** Ponechte výchozí zaškrtnutí (hlavně `read`, `write`, `policy`, `test`)
   * **On Event:** Do velkého textového pole vložte **jednu z následujících dvou variant** (nezapomeňte vložit svůj unikátní kód z Uptime Kuma):

Varianta A: Základní hlídání dostupnosti (jen „jsem online“)routeros

```
/tool fetch url="https://knapkar.cloud" keep-result=no
```

Při použití kódu buďte obezřetní.Varianta B: Pokročilé hlídání (posílá i reálný ping na `1.1.1.1` do grafu odezvy)routeros

```
:local pingTime [/ping 1.1.1.1 count=1 as-value]
:local rtt ($pingTime->"time")
/tool fetch url=("https://knapkar.cloud" . $rtt) keep-result=no
```

Při použití kódu buďte obezřetní.

5. Klikněte nahoře (nebo dole) na **OK** (případně **Apply** -> **OK**).

***

3\. Rychlá alternativa přes Terminál v MikroTiku (1 příkaz)Pokud byste chtěl totéž naklikat jedním příkazem přes tlačítko **Terminal** v pravém horním rohu WebFigu:routeros

```
/system scheduler add name="uptime-kuma-push" interval=1m start-time=startup on-event="/tool fetch url=\"https://knapkar.cloud\" keep-result=no"
```

Při použití kódu buďte obezřetní.

***

4\. Na co si dát pozor & Jak ověřit funkčnost

* **Kontrola běhu ve WebFigu:** V sekci **System -> Scheduler** u řádku `uptime-kuma-push` uvidíte sloupec **Run Count** – každou minutu by se toto číslo mělo zvýšit o `1`.
* **Parametr `keep-result=no`:** Zabraňuje ukládání odpovědí serveru do vnitřní Flash paměti MikroTiku (bez něj by se paměť routeru postupně zaplnila).
* **SSL certifikáty:** Na **RouterOS 7** funguje HTTPS přes Cloudflare bez nutnosti nahrávat jakékoli certifikáty. Pokud byste měl starší RouterOS 6 a číslo `Run Count` rostlo, ale monitor v Uptime Kuma nezelenal, otestujte příkaz `/tool fetch ...` přímo v terminálu MikroTiku, kde se vypíše případná chyba.

