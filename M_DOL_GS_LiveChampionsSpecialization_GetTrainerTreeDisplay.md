# LiveChampionsSpecialization.GetTrainerTreeDisplay Method 
 

\[Missing <summary> documentation for "M:DOL.GS.LiveChampionsSpecialization.GetTrainerTreeDisplay(DOL.GS.GameLiving,System.Type)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual List<Tuple<MiniLineSpecialization, List<Tuple<Skill, byte>>>> GetTrainerTreeDisplay(
	GameLiving living,
	Type type
)
```

**VB**<br />
``` VB
Public Overridable Function GetTrainerTreeDisplay ( 
	living As GameLiving,
	type As Type
) As List(Of Tuple(Of MiniLineSpecialization, List(Of Tuple(Of Skill, Byte))))
```

**C++**<br />
``` C++
public:
virtual List<Tuple<MiniLineSpecialization^, List<Tuple<Skill^, unsigned char>^>^>^>^ GetTrainerTreeDisplay(
	GameLiving^ living, 
	Type^ type
)
```

**F#**<br />
``` F#
abstract GetTrainerTreeDisplay : 
        living : GameLiving * 
        type : Type -> List<Tuple<MiniLineSpecialization, List<Tuple<Skill, byte>>>> 
override GetTrainerTreeDisplay : 
        living : GameLiving * 
        type : Type -> List<Tuple<MiniLineSpecialization, List<Tuple<Skill, byte>>>> 
```


#### Parameters
&nbsp;<dl><dt>living</dt><dd>Type: <a href="T_DOL_GS_GameLiving">DOL.GS.GameLiving</a><br />\[Missing <param name="living"/> documentation for "M:DOL.GS.LiveChampionsSpecialization.GetTrainerTreeDisplay(DOL.GS.GameLiving,System.Type)"\]</dd><dt>type</dt><dd>Type: System.Type<br />\[Missing <param name="type"/> documentation for "M:DOL.GS.LiveChampionsSpecialization.GetTrainerTreeDisplay(DOL.GS.GameLiving,System.Type)"\]</dd></dl>

#### Return Value
Type: List(Tuple(<a href="T_DOL_GS_MiniLineSpecialization">MiniLineSpecialization</a>, List(Tuple(<a href="T_DOL_GS_Skill">Skill</a>, Byte))))<br />\[Missing <returns> documentation for "M:DOL.GS.LiveChampionsSpecialization.GetTrainerTreeDisplay(DOL.GS.GameLiving,System.Type)"\]

## See Also


#### Reference
<a href="T_DOL_GS_LiveChampionsSpecialization">LiveChampionsSpecialization Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />