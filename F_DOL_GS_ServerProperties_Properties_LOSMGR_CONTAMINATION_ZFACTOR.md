# Properties.LOSMGR_CONTAMINATION_ZFACTOR Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.LOSMGR_CONTAMINATION_ZFACTOR"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("world", "losmgr_contamination_zfactor", "Line of Sight (LoS) Manager Contamination will use this to lower or raise the Z checks when updating LoS checks. 0 = Z must be exact, 1 = Z range is radius.", 
	0,5)]
public static double LOSMGR_CONTAMINATION_ZFACTOR
```

**VB**<br />
``` VB
<ServerPropertyAttribute("world", "losmgr_contamination_zfactor", "Line of Sight (LoS) Manager Contamination will use this to lower or raise the Z checks when updating LoS checks. 0 = Z must be exact, 1 = Z range is radius.", 
	0,5)>
Public Shared LOSMGR_CONTAMINATION_ZFACTOR As Double
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"world", L"losmgr_contamination_zfactor", L"Line of Sight (LoS) Manager Contamination will use this to lower or raise the Z checks when updating LoS checks. 0 = Z must be exact, 1 = Z range is radius.", 
	0,5)]
static double LOSMGR_CONTAMINATION_ZFACTOR
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("world", "losmgr_contamination_zfactor", "Line of Sight (LoS) Manager Contamination will use this to lower or raise the Z checks when updating LoS checks. 0 = Z must be exact, 1 = Z range is radius.", 
	0,5)>]
static val mutable LOSMGR_CONTAMINATION_ZFACTOR: float
```


#### Field Value
Type: Double

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />