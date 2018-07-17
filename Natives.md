List of natives.
Return to [Home](https://github.com/Dayrion/SDV/wiki).

## <a name="CreateDynamicVehicle"> CreateDynamicVehicle
```pawn
CreateDynamicVehicle(modelid, Float:x, Float:y, Float:z, Float:rotation, color1, color2, respawn_delay, addsiren=0, virtualworld = 0, interior = 0, Float: streamdis = V_STREAM_DIS);
```
</a>

**Returns:**
  * 1 on success
  * 0 on fail (invalid vehicle model passed)

**Description:**
See [CreateVehicle](http://wiki.sa-mp.com/wiki/CreateVehicle)

***

## <a name="DestroyDynamicVehicle"> DestroyDynamicVehicle
```pawn
DestroyDynamicVehicle(vehicleid);
```
</a>

**Returns:**
  * 1 on success
  * 0 on fail (invalid vehicle id passed)

**Description:**
See [DestroyVehicle](http://wiki.sa-mp.com/wiki/DestroyVehicle)

***

## <a name="SetStreamDistance"> SetStreamDistance
```pawn
SetStreamDistance(Float:streamdistance);
```
</a>

**Returns:**
  * Always returns 1

**Description:**
Set the stream distance. The global vehicles stream distance for the removal when there is 1999 vehicle created.

***
