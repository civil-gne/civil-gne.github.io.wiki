```python

# Macro Begin: /Path/to/folder/MacroName.FCMacro +++

import FreeCAD
import Part

ActiveDoc = FreeCAD.ActiveDocument

ActiveDoc.addObject("Part::Cone","RaiCone")
ActiveDoc.ActiveObject.Label = "ConeConc"

ActiveDoc.getObject("RaiCone").Radius1 = '6 mm'
ActiveDoc.getObject("RaiCone").Height = '5 mm'
ActiveDoc.recompute()
Gui.activeDocument().activeView().viewIsometric()
Gui.SendMsgToActiveView("ViewFit")

# Macro End: /Path/to/folder/MacroName.FCMacro +++

```