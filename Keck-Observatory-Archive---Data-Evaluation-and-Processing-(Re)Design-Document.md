# I.	Statement of Goals
The intended audience of this document includes the software team, system administrators, support astronomers, and managerial staff at W.M. Keck Observatory (WMKO).  The goal of this project is to consolidate the Data Evaluation and Processing (DEP) modules into one language: Python. Currently, there are many sub-modules written in C-shell scripting language (CSH), Interactive Data Language (IDL), Python, and even C-language (C) that will be converted to Python for easier maintenance and long term support. Converting all the modules to Python would make portability much easier as Python is a core component of most Linux systems. From there, support is as simple as making sure the right libraries are installed and updated. Since the project is being restricted to modules available in Anaconda, a Python Package manager, this acts as a solid, reproducible infrastructure for the project. The conversion of the DEP to Python will also save WKMO money – IDL requires a license to use whereas Python is free. 
# II.	Functional Description
The purpose of this application is to process and evaluate data before it is sent off to the Keck Observatory Archive (KOA) at the California Institute of Technology (CIT) data repository. The program will evaluate Flexible Image Transport System (FITS) file headers and stage the files in a directory appropriate for the state of the file. Each raw file processed is renamed with a KOAID consisting of the instrument type, the Universal Timecode (UT) date of capture, and the UT time of capture in microseconds (i.e. HI.20170123.12345). Any data reduction can also be done during this phase as well. Future implementations will include instrument classes to help further streamline the process.
## a.	Functional Requirements
* Python3 
* * Python 2.x has been discontinued for development, so Python3 will be used 
* * os, logging, time, calendar, shutil 
* Anaconda 
* * A lot of the default packages in Anaconda are not part of the default Py3 installation 
* * numpy, astropy 
* nix server environment
* * o	While python scripts can be run in any environment with a python interpreter and the right packages installed, this project is being developed and tested in a Linux server environment and functionality is not guaranteed in any other environment.
## b.	List of Functions
* data-quality-assessment – Handles the verification and evaluation of the fits files
* * verification.py – Verifies the instrument, date, and time are all valid
* * common.py – Determines observation semester and creates a KOAID from the header information
* dep-add – Adds files in the anc directory to a md5-summed tarball 
* dep-locate – Finds all the files for an instrument within a 24-hour period of a given date
* * listInstrDirs.py – takes a fits file and constructs the path where the data is located. Returns a list of paths to the data.
* * construct_filename – constructs a file’s original name from the header information
* * dep_rawfiles – Goes through the located files and moves all the ones with bad headers, no KOAIDs, and duplicates to the anc directory.
* * move_bad_file – Moves files with bad header information to the anc directory
* dep-obtain – Gets all the files from an observation based on the telescope schedule
* dep-transfer – Transfers all the fits files located with dep-locate to a staging directory 
* koa-xfer – Transfer copies of the staged files to NExScI
* * Emails NExScI as part of the transfer process through procmail
* * Updates the database
## c.	Possible points of failure
* If the servers are unavailable, the application will exit
* If the application runs into a keyword that is not in a dictionary, the application will exit
* * FITS files for different instruments contain different keywords, even for the same value
* * * FRAMENO, FRAMENUM, FILENUM1, FILENUM2, IMGNUM all capture the number of the exposure but are each a part of a different instrument
* If an instrument is requested that is not in the list of supported instruments, the application will exit
* * Python scripts will need to be updated as new instruments are made for the telescopes in order for their data to be archived
* If a connection is unable to be established with NExScI at CalTech, the data needs to be saved and not wiped from the staging area until NExScI can confirm they received it.
# III.	User Interface
The user interface is primarily through command line instructions. The majority of these functions are meant to automate the process of the assessment and archival of the data. As a result, the main script is usually called through a scheduled task manager (CRON). However, each individual module can be run from the command line through an interpreter for testing and debugging purposes or if the user wants to do a specific task. For example, listInstrDirs.py can be called from the command line to create all the path directories where a given instrument stores the data it collects.
# IV.	Milestones
1.	Convert dep-locate and its submodules to Python
* *	dep_locate.csh
* *	dep_rawfiles.csh
* *	rawfiles.pro
* *	dep_locfiles.c  (deprecated)*
* *	dep_locfiles.csh (deprecated)*
* *	deimos_find_fcs.csh (deprecated)*
* *	deimos_find_fcs.pro (deprecated)*
*The usefulness of these files became obsolete as dep_locate was developed
2.	Convert dep-add to Python
3.	Convert dep-obtain to Python
4.	Convert dep-transfer to Python
5.	Convert koaxfr to Python
6.	Convert data-quality-assessment and its submodules to Python
7.	Make the project more object-oriented
8.	Implement better Data Reduction techniques
# V.	Conclusion
The KOA Data Evaluation and Processing module is a work in constant progress. As new instruments are created for the telescopes and updates are given to different languages – as programming becomes more sophisticated – the KOA DEP must grow as well. In its current state, the KOA DEP is in too much disarray to be properly updated and most fixes come as a hodgepodge of patches in whatever language is necessary. By converting to Python, the project will gain a much needed increase in sustainability, maintainability, and readability.  As the telescopes grow, the KOA DEP can grow with them providing amazing and awesome astronomy to the world.
