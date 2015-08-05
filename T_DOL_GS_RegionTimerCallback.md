# RegionTimerCallback Delegate
 

\[Missing <summary> documentation for "T:DOL.GS.RegionTimerCallback"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public delegate int RegionTimerCallback(
	RegionTimer callingTimer
)
```

**VB**<br />
``` VB
Public Delegate Function RegionTimerCallback ( 
	callingTimer As RegionTimer
) As Integer
```

**C++**<br />
``` C++
public delegate int RegionTimerCallback(
	RegionTimer^ callingTimer
)
```

**F#**<br />
``` F#
type RegionTimerCallback = 
    delegate of 
        callingTimer : RegionTimer -> int
```


#### Parameters
&nbsp;<dl><dt>callingTimer</dt><dd>Type: <a href="T_DOL_GS_RegionTimer">DOL.GS.RegionTimer</a><br /></dd></dl>

#### Return Value
Type: Int32

## See Also


#### Reference
<a href="N_DOL_GS">DOL.GS Namespace</a><br />