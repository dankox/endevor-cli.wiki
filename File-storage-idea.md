The basic idea behind Endevor SCM CLI is to have Endevor files (element/type) stored locally and be able to update them and check the changes before pushing into Endevor.

Files are defined like this:
1. remote files are those which you can locate in Endevor (on mainframe)
2. local files are locally updated files and saved (commited)
3. working directory files are files in working directory which might be either remote, or local or one of them with more changes (therefore none of them)

Directory used for storing all the data is '.endevor' (maybe change to '.edo' in future).

Map is defined in `submap` file in `.endevor` directory.

Locations in Endevor environment are called **stage** (this is used becauge stage is shorter than location:) and refers to full location to `env-stgnum-system-subsystem`.    
**Stage** is stored in `STAGE` file and each **stage** has a directory (if checked out) in `.endevor/map/env-stgnum-sys-sub`.     
Each **stage** directory may contain `index` file containing list of elements (files) in that specific **stage**. 



.endevor/STAGE contains information about currently checked out stage
