# PacketLib168.SendCheckLOS Method (GameObject, GameObject, CheckLOSResponse)
 

**Note: This API is now obsolete.**

\[Missing <summary> documentation for "M:DOL.GS.PacketHandler.PacketLib168.SendCheckLOS(DOL.GS.GameObject,DOL.GS.GameObject,DOL.GS.PacketHandler.CheckLOSResponse)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Shouldn't be used in favor of new LoS Check Manager")]
public virtual void SendCheckLOS(
	GameObject Checker,
	GameObject Target,
	CheckLOSResponse callback
)
```

**VB**<br />
``` VB
<ObsoleteAttribute("Shouldn't be used in favor of new LoS Check Manager")>
Public Overridable Sub SendCheckLOS ( 
	Checker As GameObject,
	Target As GameObject,
	callback As CheckLOSResponse
)
```

**C++**<br />
``` C++
public:
[ObsoleteAttribute(L"Shouldn't be used in favor of new LoS Check Manager")]
virtual void SendCheckLOS(
	GameObject^ Checker, 
	GameObject^ Target, 
	CheckLOSResponse^ callback
)
```

**F#**<br />
``` F#
[<ObsoleteAttribute("Shouldn't be used in favor of new LoS Check Manager")>]
abstract SendCheckLOS : 
        Checker : GameObject * 
        Target : GameObject * 
        callback : CheckLOSResponse -> unit 
[<ObsoleteAttribute("Shouldn't be used in favor of new LoS Check Manager")>]
override SendCheckLOS : 
        Checker : GameObject * 
        Target : GameObject * 
        callback : CheckLOSResponse -> unit 
```


#### Parameters
&nbsp;<dl><dt>Checker</dt><dd>Type: <a href="T_DOL_GS_GameObject">DOL.GS.GameObject</a><br />\[Missing <param name="Checker"/> documentation for "M:DOL.GS.PacketHandler.PacketLib168.SendCheckLOS(DOL.GS.GameObject,DOL.GS.GameObject,DOL.GS.PacketHandler.CheckLOSResponse)"\]</dd><dt>Target</dt><dd>Type: <a href="T_DOL_GS_GameObject">DOL.GS.GameObject</a><br />\[Missing <param name="Target"/> documentation for "M:DOL.GS.PacketHandler.PacketLib168.SendCheckLOS(DOL.GS.GameObject,DOL.GS.GameObject,DOL.GS.PacketHandler.CheckLOSResponse)"\]</dd><dt>callback</dt><dd>Type: <a href="T_DOL_GS_PacketHandler_CheckLOSResponse">DOL.GS.PacketHandler.CheckLOSResponse</a><br />\[Missing <param name="callback"/> documentation for "M:DOL.GS.PacketHandler.PacketLib168.SendCheckLOS(DOL.GS.GameObject,DOL.GS.GameObject,DOL.GS.PacketHandler.CheckLOSResponse)"\]</dd></dl>

#### Implements
<a href="M_DOL_GS_PacketHandler_IPacketLib_SendCheckLOS_1">IPacketLib.SendCheckLOS(GameObject, GameObject, CheckLOSResponse)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_PacketHandler_PacketLib168">PacketLib168 Class</a><br /><a href="Overload_DOL_GS_PacketHandler_PacketLib168_SendCheckLOS">SendCheckLOS Overload</a><br /><a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler Namespace</a><br />