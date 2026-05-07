Inputs pressed by the character's player are transferred from the native unity "non-ECS" scene to the ECS subscene.

```mermaid
mindmap
    root((Input System))
        Non-ECS Scene
            Inputs
            Player 1
            Player 2
                Player Input Manager
                    PlayerID
        ECS Subscene
            Settings
                InputSettingsBaker
            Player 1
                Input Consumer 1
                Input Consumer 2
            Input Consumer 3



```
