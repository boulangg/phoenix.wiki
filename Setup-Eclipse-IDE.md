# Requirements

You need to install Eclipse with CDT for C/C++.

# Importing the project into Eclipse

Select **File** > **Import** > **C/C++** > **Existing code as Makefile Project**.  
Choose a project name, the project location and finally **Linux GCC** 


# Eclipse project properties

Right click on the project >> **Properties** 

## Resource
To remove cross compiler related directories:  
Select **Resource Filters**.  
Click on **Add Filter**: Select **Exclude all**, **Files and Folders**, Name matches _gcc-*_  
Click on **Add Filter**: Select **Exclude all**, **Folders**, Name matches _cross_  

To remove output directory of compilation:  
Click on **Add Filter**: Select **Exclude all**, **Files and Folders**, **All children (recursive)**, Name matches _out_

## C/C++ General

### Formatter

Choose either **Enable project specific settings** or **Configure Workspace Settings**.  
Click on **Import...** and select CodingStyle.xml in the project directory.  
It is possible to check the particularities of the coding style by clicking the **Edit...** button.
This coding style only apply on generated file and for auto-indentation.

### Preprocessor Include Paths ...

In **Providers** only check the following entries: 
* CDT USer Setting Entries
* Exported Entries from Referenced Projet [Shared]
* CDT GCC Build Output Parser
* CDT Managed Build Setting Entries