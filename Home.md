# Semi-Automatic Disassembler 
***
## Overview
The Semi-Automatic disassembler (Henceforth known as SAD) is a multiplatform program used to disassemble and understand the inner workings of Ford's proprietary Intel chipsets (8061 and 8065). These interpretations are then used to create tune support for both TunerProRT and Binary Editor.

## Using SAD
Open the program (I recommend adding it to your start menu or desktop), and select "File > Open". This will open the file explorer. Locate the binary to be disassembled, and click "Open".

Next, select "Tools > Disassemble". This will run the binary through the program, and create 2 files. Following this, select "View" then "Messages File". Using this, copy the section of text below the rbase commands until just before the signatures, and use this to create the directive file. Now you're ready to continue disassembly!

I recommend comparing against A9L for EEC-IV binaries.