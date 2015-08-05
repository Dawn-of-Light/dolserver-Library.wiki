# IPacketLib.SendCustomTrainerWindow Method 
 

\[Missing <summary> documentation for "M:DOL.GS.PacketHandler.IPacketLib.SendCustomTrainerWindow(System.Int32,System.Collections.Generic.List{System.Tuple{DOL.GS.Specialization,System.Collections.Generic.List{System.Tuple{DOL.GS.Skill,System.Byte}}}})"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
void SendCustomTrainerWindow(
	int type,
	List<Tuple<Specialization, List<Tuple<Skill, byte>>>> tree
)
```

**VB**<br />
``` VB
Sub SendCustomTrainerWindow ( 
	type As Integer,
	tree As List(Of Tuple(Of Specialization, List(Of Tuple(Of Skill, Byte))))
)
```

**C++**<br />
``` C++
void SendCustomTrainerWindow(
	int type, 
	List<Tuple<Specialization^, List<Tuple<Skill^, unsigned char>^>^>^>^ tree
)
```

**F#**<br />
``` F#
abstract SendCustomTrainerWindow : 
        type : int * 
        tree : List<Tuple<Specialization, List<Tuple<Skill, byte>>>> -> unit 

```


#### Parameters
&nbsp;<dl><dt>type</dt><dd>Type: System.Int32<br />\[Missing <param name="type"/> documentation for "M:DOL.GS.PacketHandler.IPacketLib.SendCustomTrainerWindow(System.Int32,System.Collections.Generic.List{System.Tuple{DOL.GS.Specialization,System.Collections.Generic.List{System.Tuple{DOL.GS.Skill,System.Byte}}}})"\]</dd><dt>tree</dt><dd>Type: System.Collections.Generic.List(Tuple(<a href="T_DOL_GS_Specialization">Specialization</a>, List(Tuple(<a href="T_DOL_GS_Skill">Skill</a>, Byte))))<br />\[Missing <param name="tree"/> documentation for "M:DOL.GS.PacketHandler.IPacketLib.SendCustomTrainerWindow(System.Int32,System.Collections.Generic.List{System.Tuple{DOL.GS.Specialization,System.Collections.Generic.List{System.Tuple{DOL.GS.Skill,System.Byte}}}})"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_GS_PacketHandler_IPacketLib">IPacketLib Interface</a><br /><a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler Namespace</a><br />