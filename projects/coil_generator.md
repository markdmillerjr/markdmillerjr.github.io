---
layout: sub_project
type: sub_project
image: img/motor_project/coil-geometry.png
title: "Coil Generator Macro"
date: 2024-2025
published: true
labels:
  - Excel/VBA
  - Solidworks
  - 2D Plotting
  - Trigonometry
summary: "An Excel macro to automatically generate a coil from a set of inputs."
---

<img class="img-fluid" src="../img/motor_project/stator-design-data.png">

<h3>Project Overview</h3>

In designing PCB motors, a method of drawing the coils rapidly is necessary. While there are multiple scripts online that accomplish this, they usually just output a dxf file for easily inputting into an EDA program. Ironically, when I was first working on a solution I didn't think to extensively search for existing implementations and since I rather enjoy geometry, decided to derive my own implementation.

My implementation is a little different than most methods, rather than drawing the spiral from the inside out it draws it from the outside in. This is because the user can specify the initial outer/inner diameters, the angle of the arc and the spacing and width of the spiral itself.

Developing the algorithm to draw the coil correctly was tricky. The difficulty was finding relations for each dimension in terms of the original dimensions that define the sketch. After multiple attempts, I had to resort to taking measurements in SolidWorks where the segments were failing to connect and determine the relation that relates to that measurement with trigonometry. The following is an overview of the process followed. 

<h5>Algorithm Derivation </h5>

Unfortunately I only have one image remaining of the derivation on the whiteboard

<img class="img-fluid" src="../img/motor_project/Calculations/whiteboard_coil_plotting.jpg">

But the image below should give you a general idea of the work required.

<img class="img-fluid" src="../img/motor_project/Calculations/Calculations.png">

Here are snippets of the VBA code to calculate the coil parameters for each turn of the spiral. Excel was used due to easy integration with SolidWorks. Using the varible pattern feature in SolidWorks, one can draw complex shapes from a simple starting sketch by adjusting each dimension individually.

```vba
Sub Build_Inner_Trace_Length()

    Dim inner_trace_length As Double
    Dim top_arc_radius As Double
    Dim bottom_arc_radius As Double
    Dim trace_width As Double
    Dim trace_offset As Double
    Dim Coil_Turns As Double
    Dim selection1 As Range
    Dim selection2 As Range
    Dim c1 As Double
    
    
    top_arc_radius = Worksheets("Reference Data").Range("B6")
    bottom_arc_radius = Worksheets("Reference Data").Range("B9")
    trace_width = Worksheets("Reference Data").Range("J6")
    trace_offset = Worksheets("Reference Data").Range("J9")
    Coil_Turns = Worksheets("Reference Data").Range("F9")

    
    'Calculations for Inner Trace Length
    For i = 0 To Coil_Turns - 1 Step 1
        ' Step 1: c1
        c1 = WorksheetFunction.Radians(90) - WorksheetFunction.Acos(((trace_width + trace_offset) * (i + 1)) / Cells(3 + i, 4))
        
        ' Step 2: a0
        a0 = 180 - WorksheetFunction.Degrees(c1)
        
        ' Step 3: b0
        b0 = WorksheetFunction.Asin(Cells(3 + i, 4) * Sin(WorksheetFunction.Radians(a0)) / Cells(3 + i + 1, 3))
        
        ' Step 4: c0
        c0 = 180 - a0 - WorksheetFunction.Degrees(b0)
        
        ' Step 5: C0
        inner_trace_length = Sqr((Cells(3 + i + 1, 3)) ^ 2 + (Cells(3 + i, 4)) ^ 2 - 2 * (Cells(3 + i + 1, 3)) * (Cells(3 + i, 4)) * Cos(WorksheetFunction.Radians(c0)))
        Cells(3 + i, 5) = inner_trace_length
        
        If i = Coil_Turns - 1 Then
            ' Step 1: c1
            c1 = WorksheetFunction.Radians(90) - WorksheetFunction.Acos(((trace_width + trace_offset) * (i + 2)) / (Cells(3 + i, 4) + trace_width + trace_offset))
        
            ' Step 2: a0
            a0 = 180 - WorksheetFunction.Degrees(c1)
        
            ' Step 3: b0
            b0 = WorksheetFunction.Asin((Cells(3 + i, 4) + trace_width + trace_offset) * Sin(WorksheetFunction.Radians(a0)) / (Cells(3 + i + 1, 3) - trace_width - trace_offset))
        
            ' Step 4: c0
            c0 = 180 - a0 - WorksheetFunction.Degrees(b0)
        
            ' Step 5: C0
            inner_trace_length = Sqr((Cells(3 + i + 1, 3) - trace_width - trace_offset) ^ 2 + ((Cells(3 + i, 4) + trace_width + trace_offset)) ^ 2 - 2 * ((Cells(3 + i + 1, 3) - trace_width - trace_offset)) * (Cells(3 + i, 4) + trace_width + trace_offset) * Cos(WorksheetFunction.Radians(c0)))
            Cells(3 + i + 1, 5) = inner_trace_length
        End If
    Next
    
End Sub
```
```vba
Sub Build_Arc_Endpoint_Offset()

    Dim arc_endpoint_offset As Double
    Dim gamma As Double
    Dim trace_offset As Double
    Dim bottom_arc_radius As Double
    Dim arc_angle As Double

    Dim top_arc_radius0 As Double
    Dim top_arc_radius1 As Double
    Dim top_arc_radius2 As Double
    Dim arc_endpoint_offset1 As Double
    Dim arc_endpoint_offset2 As Double
    Dim Coil_Turns As Double
    Dim selection1 As Range
    Dim selection2 As Range

    trace_offset = Worksheets("Reference Data").Range("J9")
    bottom_arc_radius = Worksheets("Reference Data").Range("B9")
    arc_angle = Worksheets("Reference Data").Range("F6")
    Coil_Turns = Worksheets("Reference Data").Range("F9")

    For i = 0 To Coil_Turns - 1 Step 1

        gamma = WorksheetFunction.Asin(Cells(3 + i, 6) / Cells(3 + i, 4))
        arc_endpoint_offset = (Cells(3 + i, 4) * Sin(gamma)) / (Sin(WorksheetFunction.Radians(180 - Cells(3 + i, 10))))
        Cells(4 + i, 8) = arc_endpoint_offset

    Next

    Cells(3, 8) = 0

End Sub
```
```vba
Sub Build_Top_Arc_Endpoint()

    Dim arc_endpoint_offset As Double
    Dim gamma As Double
    Dim trace_offset As Double
    Dim bottom_arc_radius As Double
    Dim arc_angle As Double
    Dim top_arc_radius As Double
    Dim Coil_Turns As Double
    
    trace_offset = Worksheets("Reference Data").Range("J9")
    bottom_arc_radius = Worksheets("Reference Data").Range("B9")
    arc_angle = Worksheets("Reference Data").Range("F6")
    Coil_Turns = Worksheets("Reference Data").Range("F9")

    For i = 0 To Coil_Turns Step 1
    
        top_arc_endpoint = WorksheetFunction.Degrees(WorksheetFunction.Radians(180) - WorksheetFunction.Radians(180 - Cells(3 + i, 9)) - WorksheetFunction.Asin(((Cells(3 + i, 8)) / Cells(3 + i, 3)) * Sin(WorksheetFunction.Radians(Cells(3 + i, 9)))))
        Cells(3 + i, 11) = top_arc_endpoint

    Next
    
End Sub
```
```vba
Sub Output_Equations()
    
    Dim Variable1 As String
    Dim Variable2 As String
    Dim Variable3 As String
    Dim Variable4 As String
    Dim Variable5 As String
    
    ' Open text file to write to
    Dim FSO As New FileSystemObject
    Set FSO = CreateObject("Scripting.FileSystemObject")
    Set FileToWrite = FSO.OpenTextFile("C:\ISR UAV\Engineering\MARK-1 MOTOR\CAD\Test Parts\Hubless AFPM Motor V1\equations.txt", ForWriting)

    ' Select sheet with data
    Worksheets("Reference Data").Activate
    ' Pull values from sheet and assign it to the variable Dim_
    With Sheets("Reference Data")
        Dim1 = .Range("B6").Value 'Top Arc Radius
        Dim2 = .Range("B9").Value 'Bottom Arc Radius
        Dim3 = .Range("F6").Value 'Arc Angle
        Dim4 = .Range("J6").Value 'Trace Width
        Dim5 = .Range("J9").Value 'Trace Offset
        Dim6 = .Range("F9").Value 'Coil Turns
    End With
        
    ' Assign dimension names to the variable Variable_
    Variable1 = "Outer Diameter = " 'Is called "Outer Diameter" to match equation table in the solidworks sketch
    Variable2 = "Inner Diameter = " 'Is called "Inner Diameter" to match equation table in the solidworks sketch
    Variable3 = "Arc Angle = "
    Variable4 = "Trace Width = "
    Variable5 = "Trace Offset = "
    Variable6 = "Coil Turns = "
    
    ' Combine dimension names with values
    Equation1 = Variable1 & Dim1
    Equation2 = Variable2 & Dim2
    Equation3 = Variable3 & Dim3
    Equation4 = Variable4 & Dim4
    Equation5 = Variable5 & Dim5
    Equation6 = Variable6 & Dim6

    ' Write combined data to text file
    FileToWrite.Write Equation1 & vbNewLine & Equation2 & vbNewLine & Equation3 & vbNewLine & Equation4 & vbNewLine & Equation5 & vbNewLine & Equation6
    FileToWrite.Close
    
    ' Save workbook
    Workbooks("Stator Design Data.xlsm").Save

End Sub

```
The following images demonstrate the power of variable pattern. By rebuilding the excel sheet based on the inputted parameters, the CAD model can be rapidly modified to match the excel data. 

First the parameters are set to: 6in OD, 3in ID, 15deg half arc, and 9 turns for the coil.

<img class="img-fluid" src="../img/motor_project/6inOD-3inID-9turns-15deg-coil.png">

<img class="img-fluid" src="../img/motor_project/6inOD-3inID-9turns-15deg-coil-solidworks.png">

<img class="img-fluid" src="../img/motor_project/6inOD-3inID-9turns-15deg-coil-model.png">

Second the parameters are set to: 6in OD, 4in ID, 22.5 half arc, and 10 turns for the coil.

<img class="img-fluid" src="../img/motor_project/6inOD-4inID-10turns-22-5deg-coil.png">

<img class="img-fluid" src="../img/motor_project/6inOD-4inID-10turns-22-5deg-coil-solidworks.png">

<img class="img-fluid" src="../img/motor_project/6inOD-4inID-10turns-22-5deg-coil-model.png">