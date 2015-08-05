# Properties.PVE_SPELL_CONHITPERCENT Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.PVE_SPELL_CONHITPERCENT"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("rates", "pve_spell_conhitpercent", "The percent per con (1 = OJ, 2 = red ...) subtracted to hitchance for spells in PVE  Must be >= 0.  0 is none, 5 is 5% per level, etc.  Default is 10%", 
	10)]
public static uint PVE_SPELL_CONHITPERCENT
```

**VB**<br />
``` VB
<ServerPropertyAttribute("rates", "pve_spell_conhitpercent", "The percent per con (1 = OJ, 2 = red ...) subtracted to hitchance for spells in PVE  Must be >= 0.  0 is none, 5 is 5% per level, etc.  Default is 10%", 
	10)>
Public Shared PVE_SPELL_CONHITPERCENT As UInteger
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"rates", L"pve_spell_conhitpercent", L"The percent per con (1 = OJ, 2 = red ...) subtracted to hitchance for spells in PVE  Must be >= 0.  0 is none, 5 is 5% per level, etc.  Default is 10%", 
	10)]
static unsigned int PVE_SPELL_CONHITPERCENT
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("rates", "pve_spell_conhitpercent", "The percent per con (1 = OJ, 2 = red ...) subtracted to hitchance for spells in PVE  Must be >= 0.  0 is none, 5 is 5% per level, etc.  Default is 10%", 
	10)>]
static val mutable PVE_SPELL_CONHITPERCENT: uint32
```


#### Field Value
Type: UInt32

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />