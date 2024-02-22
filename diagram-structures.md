physical diagrams
![physical v1_mermaid-export](https://github.com/jonz-secops/mermtools/assets/51973302/8b73a71b-6a56-4aef-8f54-b2618cebecf4)


logical diagrams
![logical v2_mermaid-export](https://github.com/jonz-secops/mermtools/assets/51973302/ce64e133-0df9-4223-bbcb-4934356c372d)


asset management diagrams

classdiagram
[mermaid live](https://mermaid.live/edit#pako:eNqNkl1vwiAUhv8KOberTaHVttzqli2ZmZl3S28IPU6SAg2lUWf878OPGbfMzXPDy-F8PMDZgrQ1AgfZiK6bKPHuhK4MCXbwkOd0MH55vadke_Tu7e7Rdt4IjZxI65DGuBa6bTCWVl9EPc04oSWL6aiIaUwvTibYSadar6zhZCqUIeNQh8xXysvlMW73CwT7A4LdBMGuQcxRWlMLt_mH5EE5XImmuUKyWN2AkVx_ixk6pdGjOzf6xnDuXgGtgAwGQbAgzp_EA74xKH1HvL0ph_3MgQg0Oi1UHabicMsK_BI1VsCDrHEh-sZXUJldCBW9t_ONkcC96zGCvq2Fx9McAV-IpgterJW3bnqatP0SQSvMm7X6KzFsgW9hDTwr4rykrMySMi-TJC0j2ABnyShmtMiyrGBZEPlwF8HHoUASF2mR5mmSD4uMJdmQ7T4BiZ_TfA)

```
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

erDiagram
[mermaid live](https://mermaid.live/edit#pako:eNqVkl1vwiAUhv9Kc64rKaD9utUtWzIzM--W3pD2qCQFGopRV_3vQ51blvkxuTvkeckDvB2UpkLIAe1IirkVqtCBXy-8N3x9e6BBd5z3q3VW6nnwZFqnhcKg8FmLlOBaqKZGUhpVwB_8eeJBmjFC45RQQs8gI2xLKxsnjfbsWEgdDP3JwXQlXbk4BXa_zNhtM3afGbtpNsXS6ErYzRW9R2lxJer6ut5sdY9b9I9Xm6CVCh3ab4NLYtttr2e6nx_OfXpotMbStYEzp9gFnp3jIQSFVglZ-SYdLl6AW6DCAvZ0LecLt-d2HhRLZ6YbXULu7BJDWDaVcPhVPshnom79LlbSGTs-dvNQ0RAaod-NUaegHyHvYA15PCBJRvkgzfpJMuBZCBvIacYJo2k_jqKUR1GS7kL4OMQjkvKUJzzqUxZT5pO7T5H96Kk)

```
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