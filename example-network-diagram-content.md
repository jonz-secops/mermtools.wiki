# network diagrams
mermaid code diagrams
---------------------

### example network diagrams

physical diagram

```text-x-sh
graph LR
    dia(DIA Circuit)
    mpls(MPLS Connection)
    firewall(Perimeter Firewall)
    dmz[DMZ]
    reverseProxy(Reverse Proxy Server)
    switch1(Core Switch 1)
    switch2(Core Switch 2)
    accessSwitch1(Access Switch 1)
    accessSwitch2(Acczess Switch 2)
    wirelessAP1(Wireless AP 1)
    wirelessAP2(Wireless AP 2)
    internalNet(Internal Network)
    webServer(Web Server)
    appServer(App Server)

    dia -->|GE0/0 > GE1/0| firewall
    mpls -->|GE0/1 > GE1/1| firewall
    firewall -->|GE2/0 > GE1/2| switch1
    firewall -->|GE2/1 > GE1/3| switch2
    firewall -->|GE3/0 > GE0/0| dmz
    dmz -->|GE0/1 > GE1/0| reverseProxy
    reverseProxy -.->|GE2/0 > GE0/0| webServer
    reverseProxy -.->|GE2/1 > GE0/1| appServer
    switch1 -->|GE2/0 > GE2/1| switch2
    switch1 -->|GE3/0 > GE1/0| accessSwitch1
    switch2 -->|GE3/1 > GE1/1| accessSwitch2
    accessSwitch1 -->|GE2/0 > GE0/0| wirelessAP1
    accessSwitch2 -->|GE2/1 > GE0/1| wirelessAP2
    switch1 -->|GE4/0 > GE1/0| internalNet
    switch2 -->|GE4/1 > GE1/1| internalNet

    classDef external fill:#f9f,stroke:#333,stroke-width:4px;
    classDef internal fill:#bbf,stroke:#333,stroke-width:4px;
    classDef networkDevice fill:#ff9,stroke:#333,stroke-width:4px;
    classDef server fill:#fb9,stroke:#333,stroke-width:4px;

    class dia,mpls external;
    class firewall,dmz,reverseProxy networkDevice;
    class switch1,switch2,accessSwitch1,accessSwitch2 networkDevice;
    class wirelessAP1,wirelessAP2 networkDevice;
    class webServer,appServer server;
    class internalNet internal;
```

logical diagram

v1

```text-x-sh
graph TD
    subgraph DIA_MPLS
        dia(DIA Circuit)
        mpls(MPLS Connection)
    end

    subgraph FIREWALL
        firewall(Perimeter Firewall)
    end

    subgraph CORE
        switch1(Core Switch 1) -.- switch2(Core Switch 2)
    end

    subgraph DMZ
        dmz[DMZ]
        reverseProxy(Reverse Proxy Server)
        webServer(Web Server)
        appServer(App Server)
    end

    subgraph INTERNAL
        internalNet(Internal Network)
    end

    subgraph ACCESS
        accessSwitch1(Access Switch 1)
        accessSwitch2(Access Switch 2)
        wirelessAP1(Wireless AP 1)
        wirelessAP2(Wireless AP 2)
    end

    DIA_MPLS --> FIREWALL
    FIREWALL --> CORE
    CORE --> DMZ
    CORE --> INTERNAL
    INTERNAL -.-> ACCESS
    DMZ -.-> reverseProxy
    reverseProxy -.-> webServer
    reverseProxy -.-> appServer
    accessSwitch1 --> wirelessAP1
    accessSwitch2 --> wirelessAP2

    classDef external fill:#f9f,stroke:#333,stroke-width:4px,color:#333;
    classDef internal fill:#bbf,stroke:#333,stroke-width:4px,color:#333;
    classDef networkDevice fill:#ff9,stroke:#333,stroke-width:4px,color:#333;
    classDef server fill:#fb9,stroke:#333,stroke-width:4px,color:#333;

    class dia,mpls external;
    class firewall networkDevice;
    class switch1,switch2 networkDevice;
    class dmz,accessSwitch1,accessSwitch2 networkDevice;
    class wirelessAP1,wirelessAP2 networkDevice;
    class webServer,appServer server;
    class internalNet internal;
```

v2

```text-x-sh
graph TD
    subgraph DIA_MPLS
        dia(DIA Circuit)
        mpls(MPLS Connection)
    end

    subgraph FIREWALL
        firewall(Perimeter Firewall)
    end

    subgraph CORE
        switch1(Core Switch 1) -.- switch2(Core Switch 2)
    end

    subgraph DMZ
        dmz[DMZ Network Device]
        reverseProxy(Reverse Proxy Server)
        forwardProxy(Forward Proxy Server)
        webServer(Web Server)
        appServer(App Server)
        
        dmz --> reverseProxy
        reverseProxy --> webServer
        reverseProxy --> appServer
        dmz --> forwardProxy
    end

    subgraph INTERNAL
        internalNet(Internal Network)
    end

    subgraph ACCESS
        accessSwitch1(Access Switch 1)
        accessSwitch2(Access Switch 2)
        wirelessAP1(Wireless AP 1)
        wirelessAP2(Wireless AP 2)
    end

    DIA_MPLS --> FIREWALL
    FIREWALL --> CORE
    CORE --> DMZ
    CORE --> INTERNAL
    INTERNAL -.-> ACCESS

    classDef external fill:#f9f,stroke:#333,stroke-width:4px,color:#333;
    classDef internal fill:#bbf,stroke:#333,stroke-width:4px,color:#333;
    classDef networkDevice fill:#ff9,stroke:#333,stroke-width:4px,color:#333;
    classDef server fill:#fb9,stroke:#333,stroke-width:4px,color:#333;

    class dia,mpls external;
    class firewall networkDevice;
    class switch1,switch2 networkDevice;
    class dmz,forwardProxy networkDevice;
    class reverseProxy,accessSwitch1,accessSwitch2 networkDevice;
    class wirelessAP1,wirelessAP2 networkDevice;
    class webServer,appServer server;
    class internalNet internal;
```

### alternative formats

For incorporating detailed information such as hostnames, IP addresses, descriptions, or comments into your Mermaid diagrams, using a **Class Diagram** or an **Entity Relationship Diagram (ERD)** could be more suitable. These types of diagrams allow for more comprehensive detailing of each component's attributes, making them ideal for situations where you need to include additional specifics beyond what a simple graph can convey.

### Class Diagram

A **Class Diagram** in Mermaid allows you to define classes (representing network devices or services in your case) along with their attributes (like hostnames, IP addresses, etc.). However, Mermaid's Class Diagram syntax is primarily designed for representing the structure of object-oriented models, so while it can be used for network diagrams, it might require a bit of creative adaptation.

```text-x-markdown
classDiagram
    class L3-CORE1 {
        +Hostname: core1.example.com
        +IP: 192.168.1.1
        +Description: Main Core Switch
    }
    class L3-CORE2 {
        +Hostname: core2.example.com
        +IP: 192.168.1.2
        +Description: Secondary Core Switch
    }
    class Firewall {
        +Hostname: fw.example.com
        +IP: 192.168.0.1
        +Description: Perimeter Firewall
    }
    Firewall "1" -- "2" L3-CORE1 : Connects to
    Firewall "1" -- "2" L3-CORE2 : Connects to
```

### Entity Relationship Diagram (ERD)

An **Entity Relationship Diagram (ERD)** focuses on showing the relationships between data or entities. Although traditionally used for database design, it can be repurposed to show network components and their relationships, with the ability to add properties (such as IP addresses and descriptions) to each entity.

```text-x-markdown
erDiagram
    L3-CORE1 {
        string Hostname "core1.example.com"
        string IP "192.168.1.1"
        string Description "Main Core Switch"
    }
    L3-CORE2 {
        string Hostname "core2.example.com"
        string IP "192.168.1.2"
        string Description "Secondary Core Switch"
    }
    Firewall {
        string Hostname "fw.example.com"
        string IP "192.168.0.1"
        string Description "Perimeter Firewall"
    }
    Firewall ||--o{ L3-CORE1 : "Connects to"
    Firewall ||--o{ L3-CORE2 : "Connects to"
```

//-end-//