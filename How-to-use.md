This video is an example of how to use this tool.

https://github.com/user-attachments/assets/3536386a-fb40-458c-a115-24ef8f3060ac


## Step-by-step instructions on how to use dcapst2_input_generator

1. Type dcaspt2_input_generator on the terminal to start this GUI application
  - If you are using Windows, you can start this app by typing python -m dcaspt2_input_generator or dcapst2_input_generator.bat or dcapst2_input_generator.exe
2. Drag and drop the output of DIRAC or the output of the sum_dirac_dfcoef command into the window.
> [!NOTE] 
>  - A table is generated in ascending energy order with one row corresponding to one MO.
>  - By default, the MO assignment is selected to generate inputs for the 8-spinor 4 or 3-electron IVO-CASCI-CASPT2 calculation.

3. Left click to select MO, right click to select which type of space to assign the selected MO to. Multiple MOs can also be selected by left-clicking and dragging.
> [!Caution]
> Currently, if a MO of not used in CASPT2 is selected to be surrounded by MOs of other assignments, IVO calculation with generated input cause an error during IVO execution.

4. Enter inputs such as totsym and selectroot.
  - Please refer to https://github.com/RQC-HU/dirac_caspt2/blob/main/README.md#input-file for the meaning of each setting field.
> [!Important]
> Each input field is checked to see if it is a valid input when the focus is removed from the input field.  
> If it is an invalid input, it is automatically converted to a valid value that is as close as possible to the invalid input.
5. After completing the configuration, select File→Save input file and save as to create an input file for CASCI/CASPT2 or RASCI/RASPT2.
    - You can also launch the input saving dialog by pressing ctlr + s shortcut.