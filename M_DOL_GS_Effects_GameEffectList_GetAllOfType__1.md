# GameEffectList.GetAllOfType(*T*) Method 
 

\[Missing <summary> documentation for "M:DOL.GS.Effects.GameEffectList.GetAllOfType``1"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_Effects">DOL.GS.Effects</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual ICollection<T> GetAllOfType<T>()
where T : IGameEffect

```

**VB**<br />
``` VB
Public Overridable Function GetAllOfType(Of T As IGameEffect) As ICollection(Of T)
```

**C++**<br />
``` C++
public:
generic<typename T>
where T : IGameEffect
virtual ICollection<T>^ GetAllOfType()
```

**F#**<br />
``` F#
abstract GetAllOfType : unit -> ICollection<'T>  when 'T : IGameEffect
override GetAllOfType : unit -> ICollection<'T>  when 'T : IGameEffect
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:DOL.GS.Effects.GameEffectList.GetAllOfType``1"\]</dd></dl>

#### Return Value
Type: ICollection(*T*)<br />\[Missing <returns> documentation for "M:DOL.GS.Effects.GameEffectList.GetAllOfType``1"\]

## See Also


#### Reference
<a href="T_DOL_GS_Effects_GameEffectList">GameEffectList Class</a><br /><a href="Overload_DOL_GS_Effects_GameEffectList_GetAllOfType">GetAllOfType Overload</a><br /><a href="N_DOL_GS_Effects">DOL.GS.Effects Namespace</a><br />