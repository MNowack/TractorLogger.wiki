Here's an overview of the general idea of the project:

```mermaid
graph TD;
    Ctrl("**Controller/Logger**");
    Cli("Client (Mobile Device)");
    SD[("Storage (SD-Card)")]
    WS("Controller-embedded WebServer");

    S1([Sensor-1])-->Ctrl;
    S2([Sensor-2])-->Ctrl;
    S3([Sensor-3])-->Ctrl;
    Sn([Sensor-n])-->Ctrl;
    Ctrl<-->SD;
    Ctrl<-->WS;
    Ctrl--->|"WiFi/BT/Cellular/'ESP-NOW'"|Cli;
    style WS stroke-dasharray: 10 10;
```