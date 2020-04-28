LeagueBot provide a C# Api that can be used in Lua scripts. (`Binaries/Patterns/`)

# Bot Api

| Function | Return Type | Description |
| :--- | :--- | :--- |
| `log` | `void` |  `(string message)` Log **message** in the console |
| `wait` | `void` |  `(int duration)` Wait (**duration** is in milliseconds) |
| `executePattern` | `void` |  `(string patternName)` Execute pattern **pattern name** |
| `waitUntilProcessBounds` | `void` |  `(string processName,int width,int height)` Pause bot until process rect bounds is width * heigth |
| `isProcessOpen` | `bool` |  `(string processName)` Return state of the process |
| `centerProcess` | `void` |  `(string processName)` Center process windows relatively to screen size |
| `bringProcessToFront` | `void` |  `(string processName)` Bring process window to front |
| `waitProcessOpen` | `void` |  `(string processName)` Pause bot until the process open |
| `centerProcess` | `void` |  `(string processName)` Center process windows relatively to screen size |
| `inputWords` | `void` |  `(string words)` Press *words* keyboard keys |


# Client Api 

| Function | Return Type | Description |
| :--- | :--- | :--- |
| `waitForImage` | `void` |  `(string image)` Wait util the **image** is displayed on screen (**image** must exists in `/Binaries/Images/`) |
| `leftClickImage` | `void` |  `(string image)` Right click the first **image** founded on screen (**image** must exists in `/Binaries/Images/`) |
| `waitForText2` | `void` |  `(string text)` Wait until **text** is displayed on screen  |
| `textExists` | `void` |  `(string text)` Return true if **text** is displayed on screen  |

# Game Api 

| Function | Return Type | Description |
| :--- | :--- | :--- |
| `getHealthPercent` | `int` |  Return your player health percentage |
| `getManaPercent` | `int` |  Return your player mana percentage |
| `talk` | `void` |  `(string message)` Talk in ally chat channel |
| `castSpell` | `void` |  `(int indice,int x,int y)` Cast a spell at position (**x**,**y**). **indice** range is 1 (Q) to 4 (Ultimate)   |
| `playerAlive` | `void` | Return true if your player is alive.  |
| `toggleCamera` | `void` | Toggle camera mode (locked / free).  |