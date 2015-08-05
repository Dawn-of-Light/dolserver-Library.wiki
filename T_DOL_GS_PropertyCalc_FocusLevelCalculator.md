# FocusLevelCalculator Class
 

\[Missing <summary> documentation for "T:DOL.GS.PropertyCalc.FocusLevelCalculator"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_GS_PropertyCalc_PropertyCalculator">DOL.GS.PropertyCalc.PropertyCalculator</a><br />&nbsp;&nbsp;&nbsp;&nbsp;DOL.GS.PropertyCalc.FocusLevelCalculator<br />
**Namespace:**&nbsp;<a href="N_DOL_GS_PropertyCalc">DOL.GS.PropertyCalc</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[PropertyCalculatorAttribute(eProperty.Focus_Mind, eProperty.Focus_Arboreal)]
[PropertyCalculatorAttribute(eProperty.Focus_Darkness, eProperty.Focus_Matter)]
[PropertyCalculatorAttribute(eProperty.Focus_EtherealShriek, eProperty.Focus_Witchcraft)]
public class FocusLevelCalculator : PropertyCalculator
```

**VB**<br />
``` VB
<PropertyCalculatorAttribute(eProperty.Focus_Mind, eProperty.Focus_Arboreal)>
<PropertyCalculatorAttribute(eProperty.Focus_Darkness, eProperty.Focus_Matter)>
<PropertyCalculatorAttribute(eProperty.Focus_EtherealShriek, eProperty.Focus_Witchcraft)>
Public Class FocusLevelCalculator
	Inherits PropertyCalculator
```

**C++**<br />
``` C++
[PropertyCalculatorAttribute(eProperty::Focus_Mind, eProperty::Focus_Arboreal)]
[PropertyCalculatorAttribute(eProperty::Focus_Darkness, eProperty::Focus_Matter)]
[PropertyCalculatorAttribute(eProperty::Focus_EtherealShriek, eProperty::Focus_Witchcraft)]
public ref class FocusLevelCalculator : public PropertyCalculator
```

**F#**<br />
``` F#
[<PropertyCalculatorAttribute(eProperty.Focus_Mind, eProperty.Focus_Arboreal)>]
[<PropertyCalculatorAttribute(eProperty.Focus_Darkness, eProperty.Focus_Matter)>]
[<PropertyCalculatorAttribute(eProperty.Focus_EtherealShriek, eProperty.Focus_Witchcraft)>]
type FocusLevelCalculator =  
    class
        inherit PropertyCalculator
    end
```

The FocusLevelCalculator type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PropertyCalc_FocusLevelCalculator__ctor">FocusLevelCalculator</a></td><td>
Initializes a new instance of the FocusLevelCalculator class</td></tr></table>&nbsp;
<a href="#focuslevelcalculator-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PropertyCalc_FocusLevelCalculator_CalcValue">CalcValue</a></td><td> (Overrides <a href="M_DOL_GS_PropertyCalc_PropertyCalculator_CalcValue">PropertyCalculator.CalcValue(GameLiving, eProperty)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PropertyCalc_PropertyCalculator_CalcValueBase">CalcValueBase</a></td><td> (Inherited from <a href="T_DOL_GS_PropertyCalc_PropertyCalculator">PropertyCalculator</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PropertyCalc_PropertyCalculator_CalcValueFromBuffs">CalcValueFromBuffs</a></td><td> (Inherited from <a href="T_DOL_GS_PropertyCalc_PropertyCalculator">PropertyCalculator</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PropertyCalc_PropertyCalculator_CalcValueFromItems">CalcValueFromItems</a></td><td> (Inherited from <a href="T_DOL_GS_PropertyCalc_PropertyCalculator">PropertyCalculator</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#focuslevelcalculator-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_PropertyCalc">DOL.GS.PropertyCalc Namespace</a><br />