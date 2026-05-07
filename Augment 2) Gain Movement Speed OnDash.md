The player character gains 20% movement speed upon dashing. The player character gains this boost to their movement speed upon the end of the dash - that is to say it should trigger when the dash animation fully ends. The movement speed increase should last for 3 seconds.

```mermaid
stateDiagram-v2
    direction LR

    state "Normal Speed" as Normal
    state "Speed Boost Active (+20%)" as Boosted

    [*] --> Normal
    
    Normal --> Boosted: Dash Initiated
    
    note right of Boosted
        TRIGGER CONDITION:
        Dash Animation Starts
        
        EFFECT:
        Movement Speed +20%
        Duration: 3 seconds
    end note
    
    Boosted --> Normal: 3 Seconds Elapsed

``````
