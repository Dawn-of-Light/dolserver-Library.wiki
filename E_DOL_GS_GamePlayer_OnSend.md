# GamePlayer.OnSend Event
 

\[Missing <summary> documentation for "E:DOL.GS.GamePlayer.OnSend"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public event GamePlayer.SendHandler OnSend
```

**VB**<br />
``` VB
Public Event OnSend As GamePlayer.SendHandler
```

**C++**<br />
``` C++
public:
 event GamePlayer.SendHandler^ OnSend {
	void add (GamePlayer.SendHandler^ value);
	void remove (GamePlayer.SendHandler^ value);
}
```

**F#**<br />
``` F#
member OnSend : IEvent<GamePlayer.SendHandler,
    EventArgs>

```


#### Value
Type: <a href="T_DOL_GS_GamePlayer_SendHandler">DOL.GS.GamePlayer.SendHandler</a>

## See Also


#### Reference
<a href="T_DOL_GS_GamePlayer">GamePlayer Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />