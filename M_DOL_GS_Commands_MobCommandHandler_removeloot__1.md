# MobCommandHandler.removeloot(*LootTemplateType*) Method 
 

\[Missing <summary> documentation for "M:DOL.GS.Commands.MobCommandHandler.removeloot``1(DOL.GS.GameClient,DOL.GS.GameNPC,System.String[])"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_Commands">DOL.GS.Commands</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
private void removeloot<LootTemplateType>(
	GameClient client,
	GameNPC targetMob,
	string[] args
)
where LootTemplateType : LootTemplate

```

**VB**<br />
``` VB
Private Sub removeloot(Of LootTemplateType As LootTemplate) ( 
	client As GameClient,
	targetMob As GameNPC,
	args As String()
)
```

**C++**<br />
``` C++
private:
generic<typename LootTemplateType>
where LootTemplateType : LootTemplate
void removeloot(
	GameClient^ client, 
	GameNPC^ targetMob, 
	array<String^>^ args
)
```

**F#**<br />
``` F#
private member removeloot : 
        client : GameClient * 
        targetMob : GameNPC * 
        args : string[] -> unit  when 'LootTemplateType : LootTemplate

```


#### Parameters
&nbsp;<dl><dt>client</dt><dd>Type: <a href="T_DOL_GS_GameClient">DOL.GS.GameClient</a><br />\[Missing <param name="client"/> documentation for "M:DOL.GS.Commands.MobCommandHandler.removeloot``1(DOL.GS.GameClient,DOL.GS.GameNPC,System.String[])"\]</dd><dt>targetMob</dt><dd>Type: <a href="T_DOL_GS_GameNPC">DOL.GS.GameNPC</a><br />\[Missing <param name="targetMob"/> documentation for "M:DOL.GS.Commands.MobCommandHandler.removeloot``1(DOL.GS.GameClient,DOL.GS.GameNPC,System.String[])"\]</dd><dt>args</dt><dd>Type: System.String[]<br />\[Missing <param name="args"/> documentation for "M:DOL.GS.Commands.MobCommandHandler.removeloot``1(DOL.GS.GameClient,DOL.GS.GameNPC,System.String[])"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>LootTemplateType</dt><dd>\[Missing <typeparam name="LootTemplateType"/> documentation for "M:DOL.GS.Commands.MobCommandHandler.removeloot``1(DOL.GS.GameClient,DOL.GS.GameNPC,System.String[])"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_GS_Commands_MobCommandHandler">MobCommandHandler Class</a><br /><a href="N_DOL_GS_Commands">DOL.GS.Commands Namespace</a><br />