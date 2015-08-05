# LiveChampionsSpecialization.GetSkillStatus Method 
 

\[Missing <summary> documentation for "M:DOL.GS.LiveChampionsSpecialization.GetSkillStatus(System.Collections.Generic.List{System.Tuple{DOL.GS.MiniLineSpecialization,System.Collections.Generic.List{System.Tuple{DOL.GS.Skill,System.Byte}}}},System.Int32,System.Int32)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual Tuple<byte, MiniLineSpecialization> GetSkillStatus(
	List<Tuple<MiniLineSpecialization, List<Tuple<Skill, byte>>>> tree,
	int skillIndex,
	int itemIndex
)
```

**VB**<br />
``` VB
Public Overridable Function GetSkillStatus ( 
	tree As List(Of Tuple(Of MiniLineSpecialization, List(Of Tuple(Of Skill, Byte)))),
	skillIndex As Integer,
	itemIndex As Integer
) As Tuple(Of Byte, MiniLineSpecialization)
```

**C++**<br />
``` C++
public:
virtual Tuple<unsigned char, MiniLineSpecialization^>^ GetSkillStatus(
	List<Tuple<MiniLineSpecialization^, List<Tuple<Skill^, unsigned char>^>^>^>^ tree, 
	int skillIndex, 
	int itemIndex
)
```

**F#**<br />
``` F#
abstract GetSkillStatus : 
        tree : List<Tuple<MiniLineSpecialization, List<Tuple<Skill, byte>>>> * 
        skillIndex : int * 
        itemIndex : int -> Tuple<byte, MiniLineSpecialization> 
override GetSkillStatus : 
        tree : List<Tuple<MiniLineSpecialization, List<Tuple<Skill, byte>>>> * 
        skillIndex : int * 
        itemIndex : int -> Tuple<byte, MiniLineSpecialization> 
```


#### Parameters
&nbsp;<dl><dt>tree</dt><dd>Type: System.Collections.Generic.List(Tuple(<a href="T_DOL_GS_MiniLineSpecialization">MiniLineSpecialization</a>, List(Tuple(<a href="T_DOL_GS_Skill">Skill</a>, Byte))))<br />\[Missing <param name="tree"/> documentation for "M:DOL.GS.LiveChampionsSpecialization.GetSkillStatus(System.Collections.Generic.List{System.Tuple{DOL.GS.MiniLineSpecialization,System.Collections.Generic.List{System.Tuple{DOL.GS.Skill,System.Byte}}}},System.Int32,System.Int32)"\]</dd><dt>skillIndex</dt><dd>Type: System.Int32<br />\[Missing <param name="skillIndex"/> documentation for "M:DOL.GS.LiveChampionsSpecialization.GetSkillStatus(System.Collections.Generic.List{System.Tuple{DOL.GS.MiniLineSpecialization,System.Collections.Generic.List{System.Tuple{DOL.GS.Skill,System.Byte}}}},System.Int32,System.Int32)"\]</dd><dt>itemIndex</dt><dd>Type: System.Int32<br />\[Missing <param name="itemIndex"/> documentation for "M:DOL.GS.LiveChampionsSpecialization.GetSkillStatus(System.Collections.Generic.List{System.Tuple{DOL.GS.MiniLineSpecialization,System.Collections.Generic.List{System.Tuple{DOL.GS.Skill,System.Byte}}}},System.Int32,System.Int32)"\]</dd></dl>

#### Return Value
Type: Tuple(Byte, <a href="T_DOL_GS_MiniLineSpecialization">MiniLineSpecialization</a>)<br />\[Missing <returns> documentation for "M:DOL.GS.LiveChampionsSpecialization.GetSkillStatus(System.Collections.Generic.List{System.Tuple{DOL.GS.MiniLineSpecialization,System.Collections.Generic.List{System.Tuple{DOL.GS.Skill,System.Byte}}}},System.Int32,System.Int32)"\]

## See Also


#### Reference
<a href="T_DOL_GS_LiveChampionsSpecialization">LiveChampionsSpecialization Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />