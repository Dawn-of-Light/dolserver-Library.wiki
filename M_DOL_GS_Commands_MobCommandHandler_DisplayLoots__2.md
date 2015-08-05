# MobCommandHandler.DisplayLoots(*MobDropTemplateType*, *LootTemplateType*) Method 
 

\[Missing <summary> documentation for "M:DOL.GS.Commands.MobCommandHandler.DisplayLoots``2(System.Collections.Generic.List{System.String},DOL.GS.GameNPC)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_Commands">DOL.GS.Commands</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
private static void DisplayLoots<MobDropTemplateType, LootTemplateType>(
	List<string> text,
	GameNPC mob
)
where MobDropTemplateType : MobXLootTemplate
where LootTemplateType : LootTemplate

```

**VB**<br />
``` VB
Private Shared Sub DisplayLoots(Of MobDropTemplateType As MobXLootTemplate, LootTemplateType As LootTemplate) ( 
	text As List(Of String),
	mob As GameNPC
)
```

**C++**<br />
``` C++
private:
generic<typename MobDropTemplateType, typename LootTemplateType>
where MobDropTemplateType : MobXLootTemplate
where LootTemplateType : LootTemplate
static void DisplayLoots(
	List<String^>^ text, 
	GameNPC^ mob
)
```

**F#**<br />
``` F#
private static member DisplayLoots : 
        text : List<string> * 
        mob : GameNPC -> unit  when 'MobDropTemplateType : MobXLootTemplate when 'LootTemplateType : LootTemplate

```


#### Parameters
&nbsp;<dl><dt>text</dt><dd>Type: System.Collections.Generic.List(String)<br />\[Missing <param name="text"/> documentation for "M:DOL.GS.Commands.MobCommandHandler.DisplayLoots``2(System.Collections.Generic.List{System.String},DOL.GS.GameNPC)"\]</dd><dt>mob</dt><dd>Type: <a href="T_DOL_GS_GameNPC">DOL.GS.GameNPC</a><br />\[Missing <param name="mob"/> documentation for "M:DOL.GS.Commands.MobCommandHandler.DisplayLoots``2(System.Collections.Generic.List{System.String},DOL.GS.GameNPC)"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>MobDropTemplateType</dt><dd>\[Missing <typeparam name="MobDropTemplateType"/> documentation for "M:DOL.GS.Commands.MobCommandHandler.DisplayLoots``2(System.Collections.Generic.List{System.String},DOL.GS.GameNPC)"\]</dd><dt>LootTemplateType</dt><dd>\[Missing <typeparam name="LootTemplateType"/> documentation for "M:DOL.GS.Commands.MobCommandHandler.DisplayLoots``2(System.Collections.Generic.List{System.String},DOL.GS.GameNPC)"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_GS_Commands_MobCommandHandler">MobCommandHandler Class</a><br /><a href="N_DOL_GS_Commands">DOL.GS.Commands Namespace</a><br />