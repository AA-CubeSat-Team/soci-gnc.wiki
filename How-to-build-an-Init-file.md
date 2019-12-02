When making a library it is important that it come with an init file. The purpose of the init file is to fill out any constant variables or initial conditions used in the simulation. To do this we take advantage of MATLAB structures. There are two structures present in the Simulation. fswParams and simParams. These two variables contain all of the relevant variables for running the simulation. In fact the simulation will not run without them. So your variables should be stored in them accordingly. The general workflow is to,

**1. Create Temporary Structure:** myStruct = struct;

**2. Populate with variables:** myStruct.myVar = 5;

**3. Store the struct info in fswParams or simParams:** simParams.myStruct = myStruct;

**4. Clear all remaining variables** clear myStruct; 

for a good example of this see below,
