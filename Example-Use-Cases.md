# Example Use Cases
The `RegisterWorldSubsystem` is a versatile tool that can be applied to a wide range of gameplay scenarios. This section will walk you through several example use cases that showcase how to leverage the system for effective and dynamic game mechanics.

## 1. Door System: Opening and Closing Doors
### Scenario:
In many games, players interact with doors to open or close them. This system can manage doors by registering them with a unique identifier, allowing the game to track and control which doors are open or closed.

### Implementation Steps:

* **Register the Door:** Each door actor in the game is registered with a unique `NameID`, such as `"MainDoor"` or `"SideEntrance"`.
* **Player Interaction:** When the player approaches a door and presses the interaction button, the game checks if the door is registered and toggles its state.
* **Query and Control**: Use the `RegisterWorldSubsystem` to find the door by its `NameID` and change its state.

### Code Example:
```
void AMyCharacter::InteractWithDoor()
{
    FName DoorName = FName("MainDoor");
    AMyDoor* Door = Cast<AMyDoor>(RegisterSystem->GetRegisteredActorByName(DoorName));

    if (Door)
    {
        Door->ToggleDoor(); // Open or close the door
    }
}
```

### Showcase Potential:
* Display how doors are registered and how they respond to player interactions.
* Demonstrate the ability to control multiple doors dynamically based on player input.

## 2. Key and Door Interaction: Using Keys to Unlock Doors
### Scenario:
In puzzle or adventure games, players often need to collect keys to unlock specific doors. This use case shows how to manage keys and doors using the `RegisterWorldSubsystem`.

### Implementation Steps:
* **Register Keys and Doors:** Register both keys and doors using `TagIDs`. For instance, keys can be tagged with "`Key`" and doors with "`LockedDoor`".
* **Player Collects Key:** When the player collects a key, the system registers that key as collected.
* **Unlock Door:** The player can unlock a door if they have the corresponding key in their inventory.

### Code Example:
```
void AMyCharacter::UseKeyOnDoor()
{
    FGameplayTag KeyTag = FGameplayTag::RequestGameplayTag(FName("GoldenKey"));
    if (PlayerHasKey(KeyTag))
    {
        FName DoorName = FName("LockedDoor");
        AMyDoor* Door = Cast<AMyDoor>(RegisterSystem->GetRegisteredActorByName(DoorName));

        if (Door)
        {
            Door->UnlockAndOpen(); // Unlock and open the door
        }
    }
}
```

### Showcase Potential:
* Illustrate how keys are collected and used to unlock doors.
* Show the flexibility of the system in handling multiple keys and doors.

## 3. Quest Tracking: Managing Objectives and Progress
### Scenario:
In RPGs or adventure games, players complete quests by interacting with specific objects or reaching certain locations. This example shows how to track quest items and objectives using the `RegisterWorldSubsystem`.

### Implementation Steps:

* **Register Quest Items:** Register quest-related items or locations with specific `TagIDs`, such as "`QuestItem`" or "`ObjectiveLocation`".
* **Player Interaction:** As the player interacts with these items or reaches locations, the game updates the quest progress.
* **Quest Completion:** Once all objectives are met, the quest is marked as complete.
```
void AMyCharacter::CollectQuestItem()
{
    FGameplayTag QuestItemTag = FGameplayTag::RequestGameplayTag(FName("QuestItem"));
    AActor* QuestItem = RegisterSystem->GetRegisteredActorByTag(QuestItemTag);

    if (QuestItem)
    {
        Inventory->AddItem(QuestItem); // Add to inventory
        RegisterSystem->UnregisterActor(QuestItem); // Remove from system
        CheckQuestProgress(); // Update quest status
    }
}
```
### Showcase Potential:
* Demonstrate how quest items are tracked and how the system updates the quest progress.
* Highlight the ease of integrating quest objectives with the registration system.

## 4. Zone-Based Interactions: Triggering Events in Specific Areas
### Scenario:
Many games have zones that trigger events when the player enters them, such as spawning enemies or activating traps. This example shows how to use the system’s trace functions to detect players entering or leaving specific zones.

### Implementation Steps:
* **Define Zones:** Define areas or volumes in the game world that represent zones (e.g., trigger volumes).
* **Zone Registration:** Register these zones using `IntIDs` or `TagIDs` for easy querying.
* **Player Interaction:** When a player enters a zone, trigger the appropriate event (e.g., spawn enemies, play a cutscene).

### Code Example:
```
void AMyCharacter::EnterInteractionZone(FVector ZoneCenter, float ZoneRadius)
{
    TArray<AActor*> ActorsInZone = RegisterSystem->TraceRegisteredActorsInRadius(ZoneCenter, ZoneRadius, ECC_Pawn, false);

    for (AActor* Actor : ActorsInZone)
    {
        AMyEnemy* Enemy = Cast<AMyEnemy>(Actor);
        if (Enemy)
        {
            Enemy->Activate(); // Activate enemy when player enters zone
        }
    }
}
```
### Showcase Potential:
* Show how zones are used to create dynamic gameplay events.
* Demonstrate real-time interaction between players and the game environment.

## 5. Dynamic Environmental Objects: Interacting with the Game World
### Scenario:
In many games, environmental objects such as levers, switches, or pressure plates can be interacted with to affect the game world. This use case demonstrates how to register and manage these objects.

### Implementation Steps:

Register Environmental Objects: Register interactive objects like levers or switches with a `NameID` or `TagID`.
Player Interaction: When the player interacts with these objects, the system triggers the corresponding game event (e.g., opening a gate, disabling a trap).
Complex Chains: Combine multiple objects to create complex interactions, such as a series of switches that must be activated in a specific order.
### Code Example:
```
void AMyCharacter::InteractWithLever()
{
    FName LeverName = FName("MainGateLever");
    AMyLever* Lever = Cast<AMyLever>(RegisterSystem->GetRegisteredActorByName(LeverName));

    if (Lever)
    {
        Lever->PullLever(); // Pull the lever to trigger an event
        RegisterSystem->TriggerLinkedEvent(Lever); // Trigger any linked events
    }
}
```
### Showcase Potential:
* Illustrate the interaction between players and environmental objects.
* Show how these interactions can affect the game world dynamically.
