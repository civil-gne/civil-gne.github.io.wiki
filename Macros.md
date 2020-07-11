```python

# Macro Begin: /Path/to/folder/MacroName.FCMacro +++

# importing essential module
import FreeCAD
# As we are goin g to use cone from part workbench, so import Part,
import Part

# A nickname for a longer name "FreeCAD.ActiveDocument"
ActiveDoc = FreeCAD.ActiveDocument

# Add Cone from Part workbench, with name RaiCone
ActiveDoc.addObject("Part::Cone","RaiCone")
# Let us label this object with "ConeConc"
ActiveDoc.ActiveObject.Label = "ConeConc"

# Amend Radius1 and Height
ActiveDoc.getObject("RaiCone").Radius1 = '6 mm'
ActiveDoc.getObject("RaiCone").Height = '5 mm'

# Affect changes
ActiveDoc.recompute()

# Change view
Gui.activeDocument().activeView().viewIsometric()

# Fit items within current view
Gui.SendMsgToActiveView("ViewFit")

# Macro End: /Path/to/folder/MacroName.FCMacro +++

```