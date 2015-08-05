# Properties.ANON_MODIFIER Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.ANON_MODIFIER"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("server", "anon_modifier", "Various modifying options for anon, 0 = default, 1 = /who shows player but as ANON, -1 = disabled", 
	0)]
public static int ANON_MODIFIER
```

**VB**<br />
``` VB
<ServerPropertyAttribute("server", "anon_modifier", "Various modifying options for anon, 0 = default, 1 = /who shows player but as ANON, -1 = disabled", 
	0)>
Public Shared ANON_MODIFIER As Integer
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"server", L"anon_modifier", L"Various modifying options for anon, 0 = default, 1 = /who shows player but as ANON, -1 = disabled", 
	0)]
static int ANON_MODIFIER
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("server", "anon_modifier", "Various modifying options for anon, 0 = default, 1 = /who shows player but as ANON, -1 = disabled", 
	0)>]
static val mutable ANON_MODIFIER: int
```


#### Field Value
Type: Int32

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />