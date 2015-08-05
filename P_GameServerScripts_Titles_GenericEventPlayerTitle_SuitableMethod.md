# GenericEventPlayerTitle.SuitableMethod Property 
 

\[Missing <summary> documentation for "P:GameServerScripts.Titles.GenericEventPlayerTitle.SuitableMethod"\]

**Namespace:**&nbsp;<a href="N_GameServerScripts_Titles">GameServerScripts.Titles</a><br />**Assembly:**&nbsp;GameServerScripts (in GameServerScripts.dll) Version: 1.9.7.18698

## Syntax

**C#**<br />
``` C#
protected abstract Func<GamePlayer, bool> SuitableMethod { get; }
```

**VB**<br />
``` VB
Protected MustOverride ReadOnly Property SuitableMethod As Func(Of GamePlayer, Boolean)
	Get
```

**C++**<br />
``` C++
protected:
virtual property Func<GamePlayer^, bool>^ SuitableMethod {
	Func<GamePlayer^, bool>^ get () abstract;
}
```

**F#**<br />
``` F#
abstract SuitableMethod : Func<GamePlayer, bool> with get

```


#### Property Value
Type: Func(<a href="T_DOL_GS_GamePlayer">GamePlayer</a>, Boolean)

## See Also


#### Reference
<a href="T_GameServerScripts_Titles_GenericEventPlayerTitle">GenericEventPlayerTitle Class</a><br /><a href="N_GameServerScripts_Titles">GameServerScripts.Titles Namespace</a><br />