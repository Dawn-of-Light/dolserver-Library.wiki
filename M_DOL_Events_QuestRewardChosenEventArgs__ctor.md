# QuestRewardChosenEventArgs Constructor 
 

Initializes a new instance of the <a href="T_DOL_Events_QuestRewardChosenEventArgs">QuestRewardChosenEventArgs</a> class

**Namespace:**&nbsp;<a href="N_DOL_Events">DOL.Events</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public QuestRewardChosenEventArgs(
	int questGiverID,
	int questID,
	int countChosen,
	int[] itemsChosen
)
```

**VB**<br />
``` VB
Public Sub New ( 
	questGiverID As Integer,
	questID As Integer,
	countChosen As Integer,
	itemsChosen As Integer()
)
```

**C++**<br />
``` C++
public:
QuestRewardChosenEventArgs(
	int questGiverID, 
	int questID, 
	int countChosen, 
	array<int>^ itemsChosen
)
```

**F#**<br />
``` F#
new : 
        questGiverID : int * 
        questID : int * 
        countChosen : int * 
        itemsChosen : int[] -> QuestRewardChosenEventArgs
```


#### Parameters
&nbsp;<dl><dt>questGiverID</dt><dd>Type: System.Int32<br />\[Missing <param name="questGiverID"/> documentation for "M:DOL.Events.QuestRewardChosenEventArgs.#ctor(System.Int32,System.Int32,System.Int32,System.Int32[])"\]</dd><dt>questID</dt><dd>Type: System.Int32<br />\[Missing <param name="questID"/> documentation for "M:DOL.Events.QuestRewardChosenEventArgs.#ctor(System.Int32,System.Int32,System.Int32,System.Int32[])"\]</dd><dt>countChosen</dt><dd>Type: System.Int32<br />\[Missing <param name="countChosen"/> documentation for "M:DOL.Events.QuestRewardChosenEventArgs.#ctor(System.Int32,System.Int32,System.Int32,System.Int32[])"\]</dd><dt>itemsChosen</dt><dd>Type: System.Int32[]<br />\[Missing <param name="itemsChosen"/> documentation for "M:DOL.Events.QuestRewardChosenEventArgs.#ctor(System.Int32,System.Int32,System.Int32,System.Int32[])"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_Events_QuestRewardChosenEventArgs">QuestRewardChosenEventArgs Class</a><br /><a href="N_DOL_Events">DOL.Events Namespace</a><br />