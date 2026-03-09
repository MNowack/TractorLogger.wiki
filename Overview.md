Here's an overview of the general idea of the project:

```mermaid
graph TD;
    Ctrl("**Controller/Logger**");
    Cli("Client (Mobile Device)");
    SD[("Storage (SD-Card)")];
    WS("Controller-embedded WebServer");
    style WS stroke-dasharray: 10 10;

    subgraph "Sensors"
    IO1(["Pressure-sensors"]);
    IO2(["RPM-sensors"]);
    IO3(["Thermo-sensors (TC K-type)"]);
    end
    
    subgraph "In/Out"
    IO4(["Digital IN"]);
    IO5(["Digital OUT"]);
    end

    IO1-->|"ADC"|Ctrl;
    IO2-->|"PCNT (Pulse Counter)"|Ctrl;
    IO3<-->|"I2C/SPI"|Ctrl;
    IO4-->|"IO"|Ctrl;
    IO5---|"IO"|Ctrl;

    subgraph "Controller"
    Ctrl<-->SD;
    Ctrl<-.->WS;
    end

    Ctrl<--->|"WiFi/BT/Cellular/'ESP-NOW'"|Cli;
```