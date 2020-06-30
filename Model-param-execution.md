# Parametrical execution of the model
In order to perform calculations and/or automated analysis of model parts, a Python script is used, which can analyze Parametric diagrams defined in the system model. The mathematical expressions found in the constraint properties can be executed.

## Modeling structure

The analysis and solver scripts depend on a specific structure of a XML file that can be exported from within Visual Paradigm. The following guideline must be followed:
- Constraint must be formulated in a python conformant way (i.e. c\*\*2=a\*\*2+b\*\*2)
- "to"-end of the binding connectors must point to the constraint property
- result property must contain the string "result" as initial value 
- constraint property must have stereotype „analyzable“
- result variable must be noted at the left side of the "=" (i.e. C=A*B), the same
  applies to inequations (i.e. C<A*B)
- Autosum function is available. Use is: autosum(TYPE), with TYPE -> Name of the type associated with the properties that are to be searched for automatically. I.e. `autosum(Weight)` searches for all occurrences of properties typed by the Value type 'Weight' and sums up the associated values.

Example parametric diagram:
![Propulsion system power Parametric Diagram](https://user-images.githubusercontent.com/42233292/85929602-9dd8a100-b8b6-11ea-913e-2cf160a146bf.png)

## Model export

The complete model must be exported. In Visual paradigm, go to Projects tab -> export -> XML. Choose simple XML structure and set the checkbox for 'Export project'. The save path must be entered as variable value (project_file) in the main.py script file.
![grafik](https://user-images.githubusercontent.com/42233292/85929484-9ebd0300-b8b5-11ea-8a20-8987f3cfd259.png)