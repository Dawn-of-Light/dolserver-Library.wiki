# PacketLib170.SendWarmapDetailUpdate Method 
 

\[Missing <summary> documentation for "M:DOL.GS.PacketHandler.PacketLib170.SendWarmapDetailUpdate(System.Collections.Generic.List{System.Collections.Generic.List{System.Byte}},System.Collections.Generic.List{System.Collections.Generic.List{System.Byte}})"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public override void SendWarmapDetailUpdate(
	List<List<byte>> fights,
	List<List<byte>> groups
)
```

**VB**<br />
``` VB
Public Overrides Sub SendWarmapDetailUpdate ( 
	fights As List(Of List(Of Byte)),
	groups As List(Of List(Of Byte))
)
```

**C++**<br />
``` C++
public:
virtual void SendWarmapDetailUpdate(
	List<List<unsigned char>^>^ fights, 
	List<List<unsigned char>^>^ groups
) override
```

**F#**<br />
``` F#
abstract SendWarmapDetailUpdate : 
        fights : List<List<byte>> * 
        groups : List<List<byte>> -> unit 
override SendWarmapDetailUpdate : 
        fights : List<List<byte>> * 
        groups : List<List<byte>> -> unit 
```


#### Parameters
&nbsp;<dl><dt>fights</dt><dd>Type: System.Collections.Generic.List(List(Byte))<br />\[Missing <param name="fights"/> documentation for "M:DOL.GS.PacketHandler.PacketLib170.SendWarmapDetailUpdate(System.Collections.Generic.List{System.Collections.Generic.List{System.Byte}},System.Collections.Generic.List{System.Collections.Generic.List{System.Byte}})"\]</dd><dt>groups</dt><dd>Type: System.Collections.Generic.List(List(Byte))<br />\[Missing <param name="groups"/> documentation for "M:DOL.GS.PacketHandler.PacketLib170.SendWarmapDetailUpdate(System.Collections.Generic.List{System.Collections.Generic.List{System.Byte}},System.Collections.Generic.List{System.Collections.Generic.List{System.Byte}})"\]</dd></dl>

#### Implements
<a href="M_DOL_GS_PacketHandler_IPacketLib_SendWarmapDetailUpdate">IPacketLib.SendWarmapDetailUpdate(List(List(Byte)), List(List(Byte)))</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_PacketHandler_PacketLib170">PacketLib170 Class</a><br /><a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler Namespace</a><br />