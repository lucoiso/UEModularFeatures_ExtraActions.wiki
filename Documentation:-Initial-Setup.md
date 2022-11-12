## Installation (Github)
Clone this repository or download the .zip file in the latest version from [Release page](https://github.com/lucoiso/UEModularFeatures_ExtraActions/releases) and drop the files inside the 'Plugins/' folder of your project folder.
Note that if your project doesn't have a 'Plugins' folder, you can create one.

## Installation (Unreal Marketplace)
Download and install the plugin directly from [Unreal Marketplace](https://unrealengine.com/marketplace/en-US/product/modular-game-features-extra-actions).

## Ability Binding
To bind a ability input, add the **AbilityInputBinding** interface to your **pawn or controller class** and implement the **SetupAbilityInputBinding** and **RemoveAbilityInputBinding** functions that comes with the interface. The plugin will call these functions to bind the abilities to the selected class.

_Please note that functions that come by interfaces doesn't have a body, you will need to create them._  

## Add/Remove Framework Receiver
Classes that can receive the framework need to send themselves as Game Framework Component Receiver and when they are ready to receive the framework, send the Game ActorReadyGame Framework Component Extension Event. This is necessary to enable the target actor to receive the Modular Features like Abilities, Components, etc.

Via C++ you can manage this by adding this calls: 

Add Receiver (Your target needs to be registered as a receiver):  
```UGameFrameworkComponentManager::AddGameFrameworkComponentReceiver(this);```

Remove Receiver (Call this when you want to remove a target as a receiver):  
```UGameFrameworkComponentManager::RemoveGameFrameworkComponentReceiver(this);```

Send Extension Event (Call this when the target is ready to receive the modular framework):  
```UGameFrameworkComponentManager::SendGameFrameworkComponentExtensionEvent(this, UGameFrameworkComponentManager::NAME_GameActorReady);```
