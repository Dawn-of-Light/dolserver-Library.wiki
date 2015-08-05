# DOLEventHandler Delegate
 

\[Missing <summary> documentation for "T:DOL.Events.DOLEventHandler"\]

**Namespace:**&nbsp;<a href="N_DOL_Events">DOL.Events</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public delegate void DOLEventHandler(
	DOLEvent e,
	Object sender,
	EventArgs arguments
)
```

**VB**<br />
``` VB
Public Delegate Sub DOLEventHandler ( 
	e As DOLEvent,
	sender As Object,
	arguments As EventArgs
)
```

**C++**<br />
``` C++
public delegate void DOLEventHandler(
	DOLEvent^ e, 
	Object^ sender, 
	EventArgs^ arguments
)
```

**F#**<br />
``` F#
type DOLEventHandler = 
    delegate of 
        e : DOLEvent * 
        sender : Object * 
        arguments : EventArgs -> unit
```


#### Parameters
&nbsp;<dl><dt>e</dt><dd>Type: <a href="T_DOL_Events_DOLEvent">DOL.Events.DOLEvent</a><br /></dd><dt>sender</dt><dd>Type: System.Object<br /></dd><dt>arguments</dt><dd>Type: System.EventArgs<br /></dd></dl>

## See Also


#### Reference
<a href="N_DOL_Events">DOL.Events Namespace</a><br />