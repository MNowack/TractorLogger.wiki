Here's an overview of the general idea of the project:

```mermaid
graph TD;
    Ctrl("**Controller/Logger**");
    Cli("Client (Mobile Device)");
    SD[("Storage (SD-Card)")]
    WS("Controller-embedded WebServer");

    subgraph Sensors
    IO1(["Pressure Sensors"]);
    IO2(["Pulse Counters (RPM)"]);
    IO3(["K-type Thermo-sensors"]);
    end
    subgraph In/Out
    IO4(["Digital IN"]);
    IO5(["Digital OUT"]);
    end

    IO1-->Ctrl;
    IO2-->Ctrl;
    IO3-->Ctrl;
    IO4-->Ctrl;
    IO5---Ctrl;

    subgraph Controller
    Ctrl<-->SD;
    Ctrl<-->WS;
    end

    Ctrl--->|"WiFi/BT/Cellular/'ESP-NOW'"|Cli;
    style WS stroke-dasharray: 10 10;
```