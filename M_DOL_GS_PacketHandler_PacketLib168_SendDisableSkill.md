# PacketLib168.SendDisableSkill Method 
 

\[Missing <summary> documentation for "M:DOL.GS.PacketHandler.PacketLib168.SendDisableSkill(System.Collections.Generic.ICollection{System.Tuple{DOL.GS.Skill,System.Int32}})"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual void SendDisableSkill(
	ICollection<Tuple<Skill, int>> skills
)
```

**VB**<br />
``` VB
Public Overridable Sub SendDisableSkill ( 
	skills As ICollection(Of Tuple(Of Skill, Integer))
)
```

**C++**<br />
``` C++
public:
virtual void SendDisableSkill(
	ICollection<Tuple<Skill^, int>^>^ skills
)
```

**F#**<br />
``` F#
abstract SendDisableSkill : 
        skills : ICollection<Tuple<Skill, int>> -> unit 
override SendDisableSkill : 
        skills : ICollection<Tuple<Skill, int>> -> unit 
```


#### Parameters
&nbsp;<dl><dt>skills</dt><dd>Type: System.Collections.Generic.ICollection(Tuple(<a href="T_DOL_GS_Skill">Skill</a>, Int32))<br />\[Missing <param name="skills"/> documentation for "M:DOL.GS.PacketHandler.PacketLib168.SendDisableSkill(System.Collections.Generic.ICollection{System.Tuple{DOL.GS.Skill,System.Int32}})"\]</dd></dl>

#### Implements
<a href="M_DOL_GS_PacketHandler_IPacketLib_SendDisableSkill">IPacketLib.SendDisableSkill(ICollection(Tuple(Skill, Int32)))</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_PacketHandler_PacketLib168">PacketLib168 Class</a><br /><a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler Namespace</a><br />