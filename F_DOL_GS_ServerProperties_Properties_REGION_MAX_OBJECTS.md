# Properties.REGION_MAX_OBJECTS Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.REGION_MAX_OBJECTS"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("server", "region_max_objects", "Set the maximum number of objects allowed in a region.  Smaller numbers offer better performance.  This can't be changed while the server is running. (256 - 65535)", 
	30000)]
public static ushort REGION_MAX_OBJECTS
```

**VB**<br />
``` VB
<ServerPropertyAttribute("server", "region_max_objects", "Set the maximum number of objects allowed in a region.  Smaller numbers offer better performance.  This can't be changed while the server is running. (256 - 65535)", 
	30000)>
Public Shared REGION_MAX_OBJECTS As UShort
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"server", L"region_max_objects", L"Set the maximum number of objects allowed in a region.  Smaller numbers offer better performance.  This can't be changed while the server is running. (256 - 65535)", 
	30000)]
static unsigned short REGION_MAX_OBJECTS
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("server", "region_max_objects", "Set the maximum number of objects allowed in a region.  Smaller numbers offer better performance.  This can't be changed while the server is running. (256 - 65535)", 
	30000)>]
static val mutable REGION_MAX_OBJECTS: uint16
```


#### Field Value
Type: UInt16

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />