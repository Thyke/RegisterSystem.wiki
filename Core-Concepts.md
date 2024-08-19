# RegisterWorldSubsystem
The RegisterWorldSubsystem is the core component of this system, responsible for managing the registration, querying, and removal of actors within the game world. This subsystem allows developers to uniquely identify and interact with actors using a variety of identifiers, such as `NameID`, `IntID`, and `TagID`. It provides a centralized location for storing and managing these actors, making it easier to build complex gameplay mechanics and manage dynamic game worlds.

## Key Responsibilities:
* Actor Registration: Register actors with unique identifiers for easy retrieval and management.
* Querying Actors: Query registered actors using identifiers or spatial information, such as location or radius.
* Actor Management: Update or remove actors from the system as needed, ensuring the game world remains organized and efficient.

## Actor Registration
The core of the `RegisterWorldSubsystem` is its ability to register actors using different identifiers. This allows for versatile and flexible actor management, making it easy to track and interact with specific actors during gameplay.

### Identifiers:
* NameID: A `FName` identifier, typically used for unique, human-readable names (e.g., "MainDoor", "EnemyBoss").
* IntID: A `int32` identifier, useful for numerical indexing or categorization (e.g., 101, 202).
* TagID: A `FGameplayTag`, enabling powerful, tag-based querying for actors with similar roles or characteristics (e.g., "Enemy", "Collectible").

### Registration Process:
To register an actor, you typically provide the actor itself along with one or more of these identifiers. The actor is then stored in the subsystem's internal maps, which can later be queried to retrieve the actor based on the provided identifiers.

![image](https://github.com/user-attachments/assets/a0495979-45af-4acc-83e6-21c5e9916a3e)


```
FActorRegistrationInfo RegistrationInfo;
RegistrationInfo.Actor = MyActor;
RegistrationInfo.NameID = FName("MainDoor");
RegistrationInfo.IntID = 101;
RegistrationInfo.TagID = FGameplayTag::RequestGameplayTag(FName("Door"));

// Register the actor
RegisterWorldSubsystem->RegisterActor(RegistrationInfo);
```


### ID Management
The RegisterWorldSubsystem supports multiple types of identifiers, allowing you to register and query actors in various ways depending on the gameplay requirements.

### NameID:
* Human-readable identifiers useful for individual objects, such as specific doors or interactive objects.
* Example: `"MainDoor"`, `"BossRoomEntrance"`.
### IntID:
* Numerical identifiers that can be used for categorization or indexing, such as levels or types of enemies.
* Example: `101` for Level 1 objects, `202` for Level 2 objects.
### TagID:
* Gameplay tags that enable grouping and querying of actors based on their characteristics or roles.
* Example: `"Enemy"`, `"Collectible"`, `"Interactive"`.

Each of these identifiers can be used independently or in combination to register and query actors. This flexibility allows for fine-grained control over how actors are managed in the game world.

### Debugging
Debugging is an integral part of developing and maintaining complex game systems. The RegisterWorldSubsystem comes with built-in debugging capabilities, including a customizable UI widget `(RegisterSystemDebugWidget)` that allows you to monitor registered actors in real-time.

### RegisterSystemDebugWidget:
A user interface element that displays detailed information about all registered actors.
Includes features to view NameIDs, IntIDs, and TagIDs associated with each actor.
Can be integrated into your game's HUD or used as a standalone tool during development.
### Debugging Functionality:
* Real-Time Updates: The widget updates at a configurable interval, allowing you to monitor changes in the actor registry as they happen.
* Customizable Display: Font size, color, and update intervals can be adjusted to fit your needs.
* Blueprint Integration: Debugging information can also be accessed and manipulated through Blueprints, making it accessible to all team members.


By leveraging these debugging tools, you can quickly identify and resolve issues related to actor management, ensuring your game runs smoothly and efficiently.