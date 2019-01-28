## Player Controllers
### AMyPlayerController
* Set Camera_Overview upon `BeginPlay`.
* Maintain `ActiveCharacter`.
* Get and set `ActiveCharacter`. Function `SetActiveCharacter` is called from class `AE2EECharacter`.
* Setup events for keyboard input "Z" and "Q", for camera zooming on characters ( not work tables ).
### BP_MyPlayerController ( extends AMyPlayerController )
* Setup events for keyboard input "Tab", for **toggling inventory**.