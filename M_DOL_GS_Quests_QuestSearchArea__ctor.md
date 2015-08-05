# QuestSearchArea Constructor (DataQuest, Int32, String, UInt16, Int32, Int32, Int32, Int32)
 

Initializes a new instance of the <a href="T_DOL_GS_Quests_QuestSearchArea">QuestSearchArea</a> class

**Namespace:**&nbsp;<a href="N_DOL_GS_Quests">DOL.GS.Quests</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public QuestSearchArea(
	DataQuest dataQuest,
	int validStep,
	string text,
	ushort regionId,
	int x,
	int y,
	int radius = 150,
	int searchSeconds = 5
)
```

**VB**<br />
``` VB
Public Sub New ( 
	dataQuest As DataQuest,
	validStep As Integer,
	text As String,
	regionId As UShort,
	x As Integer,
	y As Integer,
	Optional radius As Integer = 150,
	Optional searchSeconds As Integer = 5
)
```

**C++**<br />
``` C++
public:
QuestSearchArea(
	DataQuest^ dataQuest, 
	int validStep, 
	String^ text, 
	unsigned short regionId, 
	int x, 
	int y, 
	int radius = 150, 
	int searchSeconds = 5
)
```

**F#**<br />
``` F#
new : 
        dataQuest : DataQuest * 
        validStep : int * 
        text : string * 
        regionId : uint16 * 
        x : int * 
        y : int * 
        ?radius : int * 
        ?searchSeconds : int 
(* Defaults:
        let _radius = defaultArg radius 150
        let _searchSeconds = defaultArg searchSeconds 5
*)
-> QuestSearchArea
```


#### Parameters
&nbsp;<dl><dt>dataQuest</dt><dd>Type: <a href="T_DOL_GS_Quests_DataQuest">DOL.GS.Quests.DataQuest</a><br />\[Missing <param name="dataQuest"/> documentation for "M:DOL.GS.Quests.QuestSearchArea.#ctor(DOL.GS.Quests.DataQuest,System.Int32,System.String,System.UInt16,System.Int32,System.Int32,System.Int32,System.Int32)"\]</dd><dt>validStep</dt><dd>Type: System.Int32<br />\[Missing <param name="validStep"/> documentation for "M:DOL.GS.Quests.QuestSearchArea.#ctor(DOL.GS.Quests.DataQuest,System.Int32,System.String,System.UInt16,System.Int32,System.Int32,System.Int32,System.Int32)"\]</dd><dt>text</dt><dd>Type: System.String<br />\[Missing <param name="text"/> documentation for "M:DOL.GS.Quests.QuestSearchArea.#ctor(DOL.GS.Quests.DataQuest,System.Int32,System.String,System.UInt16,System.Int32,System.Int32,System.Int32,System.Int32)"\]</dd><dt>regionId</dt><dd>Type: System.UInt16<br />\[Missing <param name="regionId"/> documentation for "M:DOL.GS.Quests.QuestSearchArea.#ctor(DOL.GS.Quests.DataQuest,System.Int32,System.String,System.UInt16,System.Int32,System.Int32,System.Int32,System.Int32)"\]</dd><dt>x</dt><dd>Type: System.Int32<br />\[Missing <param name="x"/> documentation for "M:DOL.GS.Quests.QuestSearchArea.#ctor(DOL.GS.Quests.DataQuest,System.Int32,System.String,System.UInt16,System.Int32,System.Int32,System.Int32,System.Int32)"\]</dd><dt>y</dt><dd>Type: System.Int32<br />\[Missing <param name="y"/> documentation for "M:DOL.GS.Quests.QuestSearchArea.#ctor(DOL.GS.Quests.DataQuest,System.Int32,System.String,System.UInt16,System.Int32,System.Int32,System.Int32,System.Int32)"\]</dd><dt>radius (Optional)</dt><dd>Type: System.Int32<br />\[Missing <param name="radius"/> documentation for "M:DOL.GS.Quests.QuestSearchArea.#ctor(DOL.GS.Quests.DataQuest,System.Int32,System.String,System.UInt16,System.Int32,System.Int32,System.Int32,System.Int32)"\]</dd><dt>searchSeconds (Optional)</dt><dd>Type: System.Int32<br />\[Missing <param name="searchSeconds"/> documentation for "M:DOL.GS.Quests.QuestSearchArea.#ctor(DOL.GS.Quests.DataQuest,System.Int32,System.String,System.UInt16,System.Int32,System.Int32,System.Int32,System.Int32)"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_GS_Quests_QuestSearchArea">QuestSearchArea Class</a><br /><a href="Overload_DOL_GS_Quests_QuestSearchArea__ctor">QuestSearchArea Overload</a><br /><a href="N_DOL_GS_Quests">DOL.GS.Quests Namespace</a><br />