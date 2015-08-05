# ConsolePacketLib.SendDisableSkill Method 
 

\[Missing <summary> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendDisableSkill(System.Collections.Generic.ICollection{System.Tuple{DOL.GS.Skill,System.Int32}})"\]

**Namespace:**&nbsp;<a href="N_DOLGameServerConsole">DOLGameServerConsole</a><br />**Assembly:**&nbsp;DOLServer (in DOLServer.exe) Version: 1.9.7.18698

## Syntax

**C#**<br />
``` C#
public void SendDisableSkill(
	ICollection<Tuple<Skill, int>> skills
)
```

**VB**<br />
``` VB
Public Sub SendDisableSkill ( 
	skills As ICollection(Of Tuple(Of Skill, Integer))
)
```

**C++**<br />
``` C++
public:
virtual void SendDisableSkill(
	ICollection<Tuple<Skill^, int>^>^ skills
) sealed
```

**F#**<br />
``` F#
abstract SendDisableSkill : 
        skills : ICollection<Tuple<Skill, int>> -> unit 
override SendDisableSkill : 
        skills : ICollection<Tuple<Skill, int>> -> unit 
```


#### Parameters
&nbsp;<dl><dt>skills</dt><dd>Type: System.Collections.Generic.ICollection(Tuple(<a href="T_DOL_GS_Skill">Skill</a>, Int32))<br />\[Missing <param name="skills"/> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendDisableSkill(System.Collections.Generic.ICollection{System.Tuple{DOL.GS.Skill,System.Int32}})"\]</dd></dl>

#### Implements
<a href="M_DOL_GS_PacketHandler_IPacketLib_SendDisableSkill">IPacketLib.SendDisableSkill(ICollection(Tuple(Skill, Int32)))</a><br />

## See Also


#### Reference
<a href="T_DOLGameServerConsole_ConsolePacketLib">ConsolePacketLib Class</a><br /><a href="N_DOLGameServerConsole">DOLGameServerConsole Namespace</a><br />