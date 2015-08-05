# MobCommandHandler.addloot(*MobXLootType*, *LootTemplateType*) Method 
 

\[Missing <summary> documentation for "M:DOL.GS.Commands.MobCommandHandler.addloot``2(DOL.GS.GameClient,DOL.GS.GameNPC,System.String[])"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_Commands">DOL.GS.Commands</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
private void addloot<MobXLootType, LootTemplateType>(
	GameClient client,
	GameNPC targetMob,
	string[] args
)
where MobXLootType : MobXLootTemplate
where LootTemplateType : LootTemplate

```

**VB**<br />
``` VB
Private Sub addloot(Of MobXLootType As MobXLootTemplate, LootTemplateType As LootTemplate) ( 
	client As GameClient,
	targetMob As GameNPC,
	args As String()
)
```

**C++**<br />
``` C++
private:
generic<typename MobXLootType, typename LootTemplateType>
where MobXLootType : MobXLootTemplate
where LootTemplateType : LootTemplate
void addloot(
	GameClient^ client, 
	GameNPC^ targetMob, 
	array<String^>^ args
)
```

**F#**<br />
``` F#
private member addloot : 
        client : GameClient * 
        targetMob : GameNPC * 
        args : string[] -> unit  when 'MobXLootType : MobXLootTemplate when 'LootTemplateType : LootTemplate

```


#### Parameters
&nbsp;<dl><dt>client</dt><dd>Type: <a href="T_DOL_GS_GameClient">DOL.GS.GameClient</a><br />\[Missing <param name="client"/> documentation for "M:DOL.GS.Commands.MobCommandHandler.addloot``2(DOL.GS.GameClient,DOL.GS.GameNPC,System.String[])"\]</dd><dt>targetMob</dt><dd>Type: <a href="T_DOL_GS_GameNPC">DOL.GS.GameNPC</a><br />\[Missing <param name="targetMob"/> documentation for "M:DOL.GS.Commands.MobCommandHandler.addloot``2(DOL.GS.GameClient,DOL.GS.GameNPC,System.String[])"\]</dd><dt>args</dt><dd>Type: System.String[]<br />\[Missing <param name="args"/> documentation for "M:DOL.GS.Commands.MobCommandHandler.addloot``2(DOL.GS.GameClient,DOL.GS.GameNPC,System.String[])"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>MobXLootType</dt><dd>\[Missing <typeparam name="MobXLootType"/> documentation for "M:DOL.GS.Commands.MobCommandHandler.addloot``2(DOL.GS.GameClient,DOL.GS.GameNPC,System.String[])"\]</dd><dt>LootTemplateType</dt><dd>\[Missing <typeparam name="LootTemplateType"/> documentation for "M:DOL.GS.Commands.MobCommandHandler.addloot``2(DOL.GS.GameClient,DOL.GS.GameNPC,System.String[])"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_GS_Commands_MobCommandHandler">MobCommandHandler Class</a><br /><a href="N_DOL_GS_Commands">DOL.GS.Commands Namespace</a><br />