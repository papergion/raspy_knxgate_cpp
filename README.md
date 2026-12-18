# RASPY_KNXGATE_CPP

Codice sorgente in C/C++ dei programmi per **Raspberry Pi** dedicati alla scheda hardware **raspy_knxgate** (interfacciamento bus **KNX** e **Vimar By-me Plus**).

> 📦 **Cerchi i binari già compilati e i manuali PDF?** Li trovi nel repository principale: **[papergion/raspy_knxgate_exe](https://github.com)**

---

## 🤖 Assistente AI per Codice e Hardware

Hai bisogno di aiuto per comprendere il funzionamento dei moduli sorgente, la compilazione tramite `Makefile` o l'interfacciamento hardware? 
Puoi fare domande direttamente all'assistente AI addestrato sui sorgenti e sui manuali del progetto:

👉 **[Apri l'Assistente AI (Gemini Notebook)](https://notebook.google.com/notebook/8f03fdfa-4133-4961-a319-6980f991143d)**

---

## 🛠️ Struttura dei Sorgenti

* **Core & Gateway:** `knxgate_y.c`, `knxgate_x.c`, `knxsystem.c`, `knxconfig`
* **Integrazioni & Protocolli:** 
  * `knx_mqtt.c` / `knx_mqtt_disc.c`: Integrazione MQTT con supporto Auto-Discovery (Home Assistant / Domoticz).
  * `knx_hue.c` (cartelle `hue_evolution` / `hue_original`): Emulazione bridge Philips Hue per controllo vocale diretto (es. Alexa).
  * `knxtcp.c`: Comunicazione su socket TCP.
* **Diagnostica & Manutenzione:** `knxdiscover.c` (scansione bus), `knxmonitor.c` (sniffing traffico), `knxlog.c` (log eventi), `knxfirmware.c` (gestione firmware).

---

## ⚙️ Compilazione

Il repository include un `Makefile` pronto per la compilazione su Raspberry Pi. Consulta `readme1.txt` o chiedi all'**[Assistente AI](https://notebook.google.com/notebook/8f03fdfa-4133-4961-a319-6980f991143d)** per i dettagli sulle dipendenze e sui comandi di build.
