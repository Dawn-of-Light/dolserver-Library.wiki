# Properties.LOSMGR_CLEANUP_ENTRIES Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.LOSMGR_CLEANUP_ENTRIES"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("world", "losmgr_cleanup_entries", "Number of Entries cleaned from Line of Sight (LoS) Manager each Cleanup ticks, if you need to go above 10 000 entries consider using a shorter cleanup frequency.", 
	1000)]
public static int LOSMGR_CLEANUP_ENTRIES
```

**VB**<br />
``` VB
<ServerPropertyAttribute("world", "losmgr_cleanup_entries", "Number of Entries cleaned from Line of Sight (LoS) Manager each Cleanup ticks, if you need to go above 10 000 entries consider using a shorter cleanup frequency.", 
	1000)>
Public Shared LOSMGR_CLEANUP_ENTRIES As Integer
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"world", L"losmgr_cleanup_entries", L"Number of Entries cleaned from Line of Sight (LoS) Manager each Cleanup ticks, if you need to go above 10 000 entries consider using a shorter cleanup frequency.", 
	1000)]
static int LOSMGR_CLEANUP_ENTRIES
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("world", "losmgr_cleanup_entries", "Number of Entries cleaned from Line of Sight (LoS) Manager each Cleanup ticks, if you need to go above 10 000 entries consider using a shorter cleanup frequency.", 
	1000)>]
static val mutable LOSMGR_CLEANUP_ENTRIES: int
```


#### Field Value
Type: Int32

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />