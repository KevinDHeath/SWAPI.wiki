# LoadStarships Method


Loads the collection of star-ship resources.



## Definition
**Namespace:** <a href="N_SWAPI_Data">SWAPI.Data</a>  
**Assembly:** SWAPI.Data (in SWAPI.Data.dll) Version: 1.0.0

**C#**
``` C#
public static ICollection<Starship> LoadStarships(
	string path = ""
)
```



#### Parameters
<dl><dt>  <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a>  (Optional)</dt><dd>Optional path to the file location.</dd></dl>

#### Return Value
<a href="https://learn.microsoft.com/dotnet/api/system.collections.generic.icollection-1" target="_blank" rel="noopener noreferrer">ICollection</a>(<a href="T_SWAPI_Data_Models_Starship">Starship</a>)  
A empty list is returned if the data file could not be located.

## See Also


#### Reference
<a href="T_SWAPI_Data_Factory">Factory Class</a>  
<a href="N_SWAPI_Data">SWAPI.Data Namespace</a>  
