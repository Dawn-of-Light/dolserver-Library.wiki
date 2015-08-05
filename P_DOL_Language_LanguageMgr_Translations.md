# LanguageMgr.Translations Property 
 

\[Missing <summary> documentation for "P:DOL.Language.LanguageMgr.Translations"\]

**Namespace:**&nbsp;<a href="N_DOL_Language">DOL.Language</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public static IDictionary<string, IDictionary<LanguageDataObject.eTranslationIdentifier, IList<LanguageDataObject>>> Translations { get; }
```

**VB**<br />
``` VB
Public Shared ReadOnly Property Translations As IDictionary(Of String, IDictionary(Of LanguageDataObject.eTranslationIdentifier, IList(Of LanguageDataObject)))
	Get
```

**C++**<br />
``` C++
public:
static property IDictionary<String^, IDictionary<LanguageDataObject.eTranslationIdentifier, IList<LanguageDataObject^>^>^>^ Translations {
	IDictionary<String^, IDictionary<LanguageDataObject.eTranslationIdentifier, IList<LanguageDataObject^>^>^>^ get ();
}
```

**F#**<br />
``` F#
static member Translations : IDictionary<string, IDictionary<LanguageDataObject.eTranslationIdentifier, IList<LanguageDataObject>>> with get

```


#### Property Value
Type: IDictionary(String, IDictionary(<a href="T_DOL_Database_LanguageDataObject_eTranslationIdentifier">LanguageDataObject.eTranslationIdentifier</a>, IList(<a href="T_DOL_Database_LanguageDataObject">LanguageDataObject</a>)))

## See Also


#### Reference
<a href="T_DOL_Language_LanguageMgr">LanguageMgr Class</a><br /><a href="N_DOL_Language">DOL.Language Namespace</a><br />