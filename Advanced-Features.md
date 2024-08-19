# Advanced Features
The `RegisterWorldSubsystem` is not just a simple actor registry; it comes packed with advanced features that enhance its flexibility and power. This section will delve into some of the more sophisticated functionalities of the system, including trace functions, event handling, and customization options for the debugging widget.

# Trace Functions
The trace functions in `RegisterWorldSubsystem` allow developers to query registered actors based on their spatial relationship within the game world. These functions are particularly useful for implementing gameplay mechanics that depend on the location of actors relative to the player or other objects.

### TraceRegisteredActorsInRadius
This function allows you to find all registered actors within a specified radius of a point in the game world. It's useful for creating proximity-based interactions, such as triggering events when the player enters a certain area.

* Usage Example:
```
FVector Location = PlayerCharacter->GetActorLocation();
float Radius = 500.0f;
TArray<AActor*> ActorsInRadius = RegisterSystem->TraceRegisteredActorsInRadius(Location, Radius, ECC_Pawn, true);
```

![image](https://github.com/user-attachments/assets/d0e66df0-d438-4a80-8e69-d5cb377ab1e5)

In this example, all registered actors within 500 units of the player’s location are retrieved. The `true` parameter enables the drawing of debug spheres for visualization.

### TraceRegisteredActorsAlongLine
This function performs a line trace (raycast) between two points in the world and returns the registered actors that intersect the trace. It’s commonly used for mechanics like shooting or targeting.

* Usage Example:
```
FVector StartLocation = PlayerCharacter->GetActorLocation();
FVector EndLocation = StartLocation + PlayerCharacter->GetActorForwardVector() * 1000.0f;
TArray<AActor*> HitActors = RegisterSystem->TraceRegisteredActorsAlongLine(StartLocation, EndLocation, ECC_Visibility, true);
```

![image](https://github.com/user-attachments/assets/58f6e403-5868-454d-8329-706caed342ba)


### TraceRegisteredActorsInBox
This function checks for registered actors within a specified box area in the game world. It’s particularly useful for detecting actors within a specific volume or area, such as rooms or zones.

* Usage Example:
```
FVector Center = FVector(0.0f, 0.0f, 0.0f);
FVector Extent = FVector(200.0f, 200.0f, 200.0f);
TArray<AActor*> ActorsInBox = RegisterSystem->TraceRegisteredActorsInBox(Center, Extent, ECC_WorldStatic, true);
```

![image](https://github.com/user-attachments/assets/b987ec9f-85f8-44cd-a47e-0158e3924078)

This example retrieves all registered actors within a 200x200x200 box centered at the origin of the world.

# Event Handling
The `RegisterWorldSubsystem` includes built-in event handling, allowing your game to respond dynamically to changes in actor registration. This is critical for creating reactive gameplay systems that can adapt to the state of the game world.
# Actor Registration Events
The system defines an enumeration, `EActorRegistrationEventType`, which includes three types of events:
* **Registered**: Fired when an actor is registered with the system.
* **Unregistered**: Fired when an actor is removed from the system.
* **Updated**: Fired when an actor's registration information is modified.

# Broadcasting Events
When an event occurs, the system automatically broadcasts it, allowing any listeners to respond accordingly. For example, you could trigger certain gameplay logic when a specific actor is registered.

* Usage Example:
```
void MyGameMode::OnActorRegistered(AActor* Actor)
{
    // Check if the actor is of a specific type or has a specific tag
    if (Actor->ActorHasTag(FGameplayTag::RequestGameplayTag(FName("SpecialNPC"))))
    {
        // Trigger an event or execute logic
        HandleSpecialNPCRegistration(Actor);
    }
}
```

# Handling Events in Blueprint
The event system can also be leveraged within Blueprints, allowing designers to create dynamic and interactive gameplay elements without needing to write C++ code.

### Blueprint Example:
In Blueprint, bind to the OnActorRegistered, OnActorUnregistered, or OnActorUpdated events to trigger Blueprint logic when these events occur.
![image](https://github.com/user-attachments/assets/c32d7ece-8933-4e5a-aed1-989a906c3ccb)

### Debug Widget Customization
The `RegisterSystemDebugWidget` is designed to be highly customizable, enabling you to tailor the debugging experience to your specific needs. This widget is invaluable for monitoring the state of your actor registry during development.

**Customizing Appearance**
You can customize the font size, color, and update interval directly within the widget’s properties. This makes it easy to adjust the widget to match your game’s UI style or to focus on different aspects of the debugging information.

### Customization Example:
```
DebugWidget->DebugTextFontSize = 12;
DebugWidget->DebugTextColor = FLinearColor::Yellow;
DebugWidget->UpdateInterval = 0.5f; // Update every half second
```

### Extending the Debug Widget
The widget can be extended to include additional information or functionality as needed. For example, you could add buttons to manually trigger specific events or to filter the displayed actors based on certain criteria.

* Extension Example:
```
UFUNCTION(BlueprintCallable, Category = "Debug")
void FilterActorsByTag(FGameplayTag Tag)
{
    TArray<FActorRegistrationDebugInfo> FilteredActors;
    for (const FActorRegistrationDebugInfo& Info : AllActors)
    {
        if (Info.TagIDs.Contains(Tag))
        {
            FilteredActors.Add(Info);
        }
    }
    // Update the widget to display only filtered actors
    UpdateActorList(FilteredActors);
}
```

By understanding and utilizing these advanced features, you can unlock the full potential of the `RegisterWorldSubsystem`. Whether you’re building intricate gameplay mechanics, implementing real-time actor tracking, or simply fine-tuning your game’s debugging tools, these capabilities provide the flexibility and power needed to create sophisticated and dynamic game systems.


# Important!
When using `DebugWidget `with `Blueprint`, you must add a `ScrollBox` to the Canvas Panel and name the ScrollBox element **`ActorListScrollBox`**. Otherwise, the Widget will give a Compile Error.