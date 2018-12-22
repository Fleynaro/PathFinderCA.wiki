## Welcome to the PathFinderCA plugin wiki!
Here some useful functions represented to start using this plugin

## How to use
Init the plugin in your gamemode beginning
> **PF_Init**(thread = 1); //set the amount of threads. For example, set to 2                                

Create a path. _For example, new path = PF_Create("BOT_OnPathFound", 1.2, 1200, "iii", botid, value1, value2)_
> **PF_Create**(callback[], Float: cellSize = 1.5, path_size = 2000, params[] = "", {Float,_}:...); //it returns path id

Set the world id to the path
> **PF_SetWorld**(path, world);

Set the start pos to the path
**PF_SetStart**(path, Float:startX, Float:startY, Float:startZ);

Set the final pos to the path
> **PF_SetFinalAsPoint**(path, Float:endX, Float:endY, Float:endZ);

Calculate the path to find a route in the callback
> **PF_Find**(id)


Your callback will be called when a route is found
> public **BOT_OnPathFound**(code, Float:nodesX[], Float:nodesY[], Float:nodesZ[], nodesSize, _botid, value1, value2_)


## Example code
> new	path = PF_Create("BOT_OnPathFound", 1.2, 3000, "iii", botid, value1, value2);
> 	PF_SetStart(path, bx, by, bz);                                                                             
> 	PF_SetFinal(path, px, py, pz);                                                                             
> 	PF_Find(path); //start searching                                                                             
> 	
> 	
> 	
> 	public BOT_OnPathFound(code, Float:nodesX[], Float:nodesY[], Float:nodesZ[], nodesSize, 	botid, value1, value2)                                                                             
> 	{                                                                             
>     for ( new i; i < nodesSize; i ++ ) {                                                                             
> 			nodesZ[i] += 0.3;                                                                             
> 			Log("pos = %f,%f,%f", nodesX[i], nodesY[i], nodesZ[i]); //getting coords                                                                             
> 		}                                                                             
> 		return 1;                                                                             
> 	}                                                                             