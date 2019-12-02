When making a library it is important that it come with an init file. The purpose of the init file is to fill out any constant variables or initial conditions used in the simulation. To do this we take advantage of MATLAB structures. There are two structures present in the Simulation. fswParams and simParams. These two variables contain all of the relevant variables for running the simulation. In fact the simulation will not run without them. So your variables should be stored in them accordingly. The general workflow is to,

**1. Create Temporary Structure:** myStruct = struct;

**2. Populate with variables:** myStruct.myVar = 5;

**3. Store the struct info in fswParams or simParams:** simParams.myStruct = myStruct;

**4. Clear all remaining variables** clear myStruct; 

for a good example of this see below,

```ruby
time = struct;

% ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
% REFERENCE EPOCH YEAR
% ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
time.y_epoch = 2000 + simParams.orbit_tle(1);

% ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
% OFFSETS FOR TIME FRAME CHANGE
% ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
time.DUT1 = -0.0361535; %UTC -> UT1 Offset
time.TAI_offset = 37; %UTC -> TAI offset
time.DTT_TAI = 32.184; %TAI -> TT offset

% Mission start time (orbit_tle(2) is epoch in JD_UTC_J2000)
time.epoch_utc_s = ...
              simParams.orbit_tle(2) * fswParams.constants.convert.DAY2SEC;

% Clock resolution
time.res = 1e-6;

simParams.time = time;
clear time;
```

This init file should then be run by include/init_params.m and should be properly commented (tell us what you are initializing!)