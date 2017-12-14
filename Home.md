# I.	Executive Summary
## Summary
This document contains the design specifications of the Keck Observatory Archive (KOA) Data Evaluation and Processing (DEP) redesign. It covers the goals of the project, the functional descriptions of the program, possible points of failure, interaction with the user interface, and the milestones associated with the project. 
## Statement of Goals
The goal of this project is to consolidate the DEP into one language. Currently it is made up of several different languages that are all becoming outdated. Converting the DEP to Python will ensure that the code can be maintained and updated into the future.
## Functional Description
The DEP is used to evaluate data gathered by the Keck Telescopes before sending it to the data repository in at the California Institute of Technology (CIT). It is collected and transformed into a Flexible Image Transport System (FITS) file by the telescope and stored on a local data disk. The DEP evaluates the 
### Functional Requirements
The DEP requires Python3 to be installed for the following packages: os, logging, time, calendar, shutil. It is recommended that Python3 be installed through Anaconda because Anaconda contains more essential packages: numpy, astropy, and scipy.
### List of Functions
This section goes over the different functions of the DEP script. The main modules became: data-quality-assessment, dep-add, dep-locate, dep-obtain, dep-transfer, koa-xfer. These modules handle the different aspects of the data creation, validation, and transfer.
### Possibly Points of Failure
The possible points of failure were included for situations where the program would terminate early. This includes, but is not limited to, the network going down, not being able to connect to CIT, data being deleted early before backup is complete.
## User Interface
The DEP is usually run through a scheduled task manager (CRON), so most interaction with it is through the command line. However, since the CRON handles the execution of the script, the user interface is only necessary when testing and modifying the script.
## Milestones
This section goes over the different milestones for the project.  It is broken down into tasks which consist of the main modules and sub-tasks which consist of additional modules within the main modules that will need to be rewritten for the main modules to work.
## Conclusion
The importance of this project cannot be stressed enough. The conversion of the DEP to Python will save time and money in the future. The time will be saved through maintenance and upkeep costs and the money will be saved through things like not needing an IDL license to operate.  
# II.	Statement of Goals
The goal of this project is to consolidate the Data Evaluation and Processing modules into one language: Python. Currently, there are many sub-modules written in C-shell scripting language, Interactive Data Language (IDL), Python, and even C-language that will be converted to Python for easier maintenance and long term support. Converting all the modules to Python would make portability much easier as Python is a core component of most Linux systems. From there, support is as simple as making sure the right libraries are installed and updated. Since the project is being restricted to modules available in Anaconda, this acts as a solid, reproducible code base for the project. The intended audience includes the software team, system administrators, support astronomers, and managerial staff at W.M. Keck Observatory.  
# III.	Functional Description
The purpose of this application is to process and evaluate data before it is sent off to the Keck Observatory Archive (KOA) at the California Institute of Technology (CIT) data repository. The program will evaluate Flexible Image Transport System (FITS) file headers and stage the files in a directory appropriate for the state of the file. Each raw file processed is renamed with a KOAID consisting of the instrument type, the UT date of capture, and the UT time of capture in microseconds. Any data reduction can also be done during this phase as well. 
## a.	Functional Requirements
* Python3 
** Python 2.x has been discontinued for development, so Python3 will be used 
** os, logging, time, calendar, shutil 
* Anaconda 
** A lot of the default packages in Anaconda are not part of the default Py3 installation 
** numpy, astrop 
** *nix server environment
## b.	List of Functions
* data-quality-assessment – Handles the verification and evaluation of the fits files
** verification.py – Verifies the instrument, date, and time are all valid
** common.py – Determines observation semester and creates a KOAID from the header information
* dep-add – Adds files in the anc directory to a md5-summed tarball 
* dep-locate – Finds all the files for an instrument within a 24-hour period of a given date
** listInstrDirs.py – takes a fits file and constructs the path where the data is located. Returns a list of paths to the data.
** construct_filename – constructs a file’s original name from the header information
** dep_rawfiles – Goes through the located files and moves all the ones with bad headers, no KOAIDs, and duplicates to the anc directory.
** move_bad_file – Moves files with bad header information to the anc directory
* dep-obtain – Gets all the files from an observation based on the telescope schedule
* dep-transfer – Transfers all the fits files located with dep-locate to a staging directory 
* koa-xfer – Transfer copies of the staged files to NExScI
** Emails NExScI as part of the transfer process through procmail
** Updates the database
## c.	Possible points of failure
* If the servers are unavailable, the application will exit
* If the application runs into a keyword that is not in a dictionary, the application will exit
** FITS files for different instruments contain different keywords, even for the same value
***FRAMENO, FRAMENUM, FILENUM1, FILENUM2, IMGNUM all capture the number of the exposure but are each a part of a different instrument
* If an instrument is requested that is not in the list of supported instruments, the application will exit
** Python scripts will need to be updated as new instruments are made for the telescopes in order for their data to be archived
* If a connection is unable to be established with NExScI at CalTech, the data needs to be saved and not wiped from the staging area until NExScI can confirm they received it.
# IV.	User Interface
The user interface is primarily through command line instructions. The majority of these functions are meant to automate the process of the assessment and archival of the data. Each individual module can be run from the command line through an interpreter if the user wants to do a specific task. For example, dep_locfiles can be called from the dep-locate module in order to locate files within a 24 hour period of a given date as long as the files exist and satisfy the search conditions.
# V.	Milestones
1.	Convert dep-locate and its submodules to Python
a.	dep_locate.csh
b.	dep_rawfiles.csh
c.	rawfiles.pro
d.	dep_locfiles.c  (deprecated)*
e.	dep_locfiles.csh (deprecated)*
f.	deimos_find_fcs.csh (deprecated)*
g.	deimos_find_fcs.pro (deprecated)*
*The usefulness of these files became obsolete as dep_locate was developed
2.	Convert dep-add to Python
3.	Convert dep-obtain to Python
4.	Convert dep-transfer to Python
5.	Convert koaxfr to Python
6.	Convert data-quality-assessment and its submodules to Python
7.	Make the project more object-oriented
8.	Implement better Data Reduction techniques
VI.	Conclusion
The KOA Data Evaluation and Processing module is a work in constant progress. As new instruments are created for the telescopes and updates are given to different languages – as programming becomes more sophisticated – the KOA DEP must grow as well. In its current state, the KOA DEP is in too much disarray to be properly updated and most fixes come as a hodgepodge of patches in whatever language is necessary. By converting to Python, the project will gain a much needed increase in sustainability, maintainability, and readability.  As the telescopes grow, the KOA DEP can grow with them providing amazing and awesome astronomy to the world.
