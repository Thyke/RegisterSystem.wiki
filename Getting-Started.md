# Setup and Initialization
To begin using the RegisterWorldSubsystem, you'll need to properly set up and initialize the system within your Unreal Engine project. This section will guide you through the initial steps required to integrate the subsystem and start registering and managing actors.

# Step 1: Subsystem Initialization
The RegisterWorldSubsystem is designed to work as a game subsystem, which means it will automatically be initialized and available for use once your game starts. However, you may need to ensure that it is correctly configured within your game mode or other critical classes.

## Accessing the Subsystem:

![image](https://github.com/user-attachments/assets/652b03ff-28cb-4e3f-8fd9-876d87b4593c)

```
URegisterWorldSubsystem* RegisterSystem = GetWorld()->GetSubsystem<URegisterWorldSubsystem>();
```
This line of code retrieves the instance of the RegisterWorldSubsystem for the current game world, making it ready for actor registration and management.

# Step 2: Configuring Debug Widget (Optional)
The RegisterSystemDebugWidget provides a user interface for monitoring the registered actors. Setting this up is optional but highly recommended for debugging and development purposes.

* Creating the Debug Widget:
```
URegisterSystemDebugWidget* DebugWidget = CreateWidget<URegisterSystemDebugWidget>(GetWorld(), DebugWidgetClass);
DebugWidget->AddToViewport();
```

![image](https://github.com/user-attachments/assets/2a85bc64-ead0-4a3e-9d5a-70d7f62fd0d4)


You can add this widget to your game’s viewport to visualize the registered actors and their associated IDs.



# Step 3: Registering Your First Actor
With the subsystem initialized, you can now start registering actors. This process involves creating a FActorRegistrationInfo structure and providing the necessary identifiers.

* Example of Registering an Actor:
```
FActorRegistrationInfo RegistrationInfo;
RegistrationInfo.Actor = MyActor;
RegistrationInfo.NameID = FName("MyFirstActor");
RegistrationInfo.IntID = 1001;
RegistrationInfo.TagID = FGameplayTag::RequestGameplayTag(FName("Interactive"));

RegisterSystem->RegisterActor(RegistrationInfo);
```

In this example, an actor is registered with a `NameID`, `IntID`, and `TagID`. This actor can now be queried, updated, or removed using these identifiers.

# Step 4: Querying Registered Actors
Once an actor is registered, you can query the subsystem to retrieve it based on the identifiers provided.
* Query by NameID:
```
AActor* RetrievedActor = RegisterSystem->GetRegisteredActorByName(FName("MyFirstActor"));
```

* Query by IntID:
```
AActor* RetrievedActor = RegisterSystem->GetRegisteredActorByID(1001);
```

* Query by TagID:
```
TArray<AActor*> TaggedActors = RegisterSystem->GetRegisteredActorsByTag(FGameplayTag::RequestGameplayTag(FName("Interactive")));
```

![image](https://github.com/user-attachments/assets/8127a599-84c2-44ea-9ee4-5a94fe7a7734)

# Step 5: Updating Actor Information
If you need to update an actor’s registration details, such as changing its `NameID`, `IntID`, or `TagID`, you can do so using the UpdateActorRegistrationInfo function.

* Updating an Actor:
```
FActorRegistrationInfo NewInfo;
NewInfo.Actor = MyActor;
NewInfo.NameID = FName("UpdatedActorName");
NewInfo.IntID = 1002;
NewInfo.TagID = FGameplayTag::RequestGameplayTag(FName("InteractiveUpdated"));

RegisterSystem->UpdateActorRegistrationInfo(OldInfo, NewInfo);
```

![image](https://github.com/user-attachments/assets/becc492a-2c06-4f36-8e77-51298fb9710f)

This function updates the actor's registration in the subsystem, replacing the old identifiers with the new ones.

# Step 6: Unregistering an Actor
When an actor is no longer needed or is being removed from the game, it’s important to unregister it from the subsystem to maintain a clean and efficient registry.

* Unregistering an Actor:
```
RegisterSystem->UnregisterActor(RegistrationInfo);
```

![image](https://github.com/user-attachments/assets/d3fdc4c2-0583-44ec-810f-abefcbd23a3c)

This will remove the actor from the system and free up any resources associated with its identifiers.

## Basic Usage
The `RegisterWorldSubsystem` can be used in a variety of ways depending on your game's needs. 
Here are a few basic usage scenarios:

* Dynamic Actor Management:
Use the subsystem to dynamically manage actors in a complex game world, such as handling door states, tracking NPCs, or managing collectable items.

* Event-Driven Interactions:
Register event-driven actors that respond to player interactions, such as opening a door when the player has the right key or activating an enemy when the player enters a certain zone.

* Real-Time Debugging:
Utilize the RegisterSystemDebugWidget to monitor actor states and interactions in real-time, helping to identify issues and optimize gameplay mechanics.

# Blueprint Integration
For teams that work heavily with Blueprints, the RegisterWorldSubsystem offers full Blueprint integration, allowing non-programmers to leverage its features directly within the Unreal Engine editor.

# Registering an Actor in Blueprint:
You can expose the registration function in Blueprint by marking it as BlueprintCallable. This allows designers to register actors directly from Blueprint scripts.
## Debugging in Blueprint:
The RegisterSystemDebugWidget can also be managed entirely through Blueprints, making it easy to integrate into your UI system without writing any C++ code.
By following these steps and examples, you can quickly get started with the RegisterWorldSubsystem and begin managing your actors in a more structured and efficient way. Whether you're working in C++ or Blueprint, the subsystem is designed to be flexible and easy to use, making it a valuable tool for any Unreal Engine project.