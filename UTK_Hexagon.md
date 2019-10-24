* This class is used only to store information about a playable zone on the map. It's called hexagon because of the first approach to this zones, but can actually have any form.


* Main Properties:

       - Type: UTK_Hexagon

     <br/><br/>
     **HexagonName**

       - Type: FString
       - Default: "DefaultHexagonName"
       - EditAnywhere

     Name of the playable zone (combat, puzzle, ambush, etc)
     <br/>
     WARNING: each zone must have a different name if we want to have metrics registered correctly.

     <br/><br/>
     **CameraPointsOnHexagon**

       - Type: TArray<UTK_TargetCameraPoint*>
       - EditAnywhere
       - Instanced: this allows us to select the class on editor's array automatically, instead of creating it on world outliner and then selecting it manually.

     This array will be initialized on editor by adding new [PropertyPoints](https://github.com/gamedevmaster/gamedevmaster-g21819/wiki/UTK_TargetCameraPoint).

     <br/><br/>
     **Metrics**

       - Type: FTK_HexagonMetrics

     Inner metrics to use on [metrics](https://github.com/gamedevmaster/gamedevmaster-g21819/wiki/Statistics).


<br/><br/>

* Metrics:

       - Type: FTK_HexagonMetrics

     <br/><br/>
     **TotalTime**

       - Type: float
       - Default: 0.0f

     Time tikis stay on this playable zone (must be controlled by triggers at start and end of the zone).

     <br/><br/>
     **TotalTikiDeaths**

       - Type: uint32
       - Default: 0

     Time tikis die on this playable zone.

<br/><br/>
