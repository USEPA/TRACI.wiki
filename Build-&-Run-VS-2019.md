- [1. Installation Instructions for Developers](#1-installation-instructions-for-developers)
  - [1.1. Local Installation](#11-local-installation)
  - [1.2. Please refer to the User Manual (UM) and SOPs](#12-please-refer-to-the-user-manual-um-and-sops)
  - [1.3. Prerequisites](#13-prerequisites)
  - [1.4. Setup Virtual Environments](#14-setup-virtual-environments)
  - [1.5. Setup Python Django project in Visual Studio 2019](#15-setup-python-django-project-in-visual-studio-2019)
  - [1.6. INSTALLATION SETUP IDE](#16-installation-setup-ide)
  - [1.7. Install postgreSQL @ <https://www.postgresql.org/download/windows/>](#17-install-postgresql--httpswwwpostgresqlorgdownloadwindows)
  - [1.8. Install Python 64-bit 3.10.2 <https://www.python.org/downloads/>](#18-install-python-64-bit-3102-httpswwwpythonorgdownloads)
  - [1.9. Install VS 2019 @ <https://www.visualstudio.com/vs/>](#19-install-vs-2019--httpswwwvisualstudiocomvs)
  - [1.10. Install VS 2019 Extensions & Updates](#110-install-vs-2019-extensions--updates)
  - [1.11. Install and Setup Python Virtual Environments](#111-install-and-setup-python-virtual-environments)
    - [1.11.1. If traci is not yet a VS project, you will need to open it in visual studio to get a proj file. Else, skip these steps](#1111-if-traci-is-not-yet-a-vs-project-you-will-need-to-open-it-in-visual-studio-to-get-a-proj-file-else-skip-these-steps)
    - [1.11.2. Add the 'traci' virtual environment to your VS project](#1112-add-the-traci-virtual-environment-to-your-vs-project)
  - [1.12. Install Python Packages (if they weren't installed)](#112-install-python-packages-if-they-werent-installed)
    - [1.12.1. The following pip packages are used and listed in requirements.txt](#1121-the-following-pip-packages-are-used-and-listed-in-requirementstxt)
  - [1.13. Installing Spatial Dependencies for Data Viz](#113-installing-spatial-dependencies-for-data-viz)
  - [1.14. BUILD and RUN DJANGO APP](#114-build-and-run-django-app)
  - [1.15. INSTALLATION & UPDATES (to server)](#115-installation--updates-to-server)
    - [1.15.1. RHEL/FEDORA Server](#1151-rhelfedora-server)
      - [1.15.1.1. PostgreSQL Install](#11511-postgresql-install)
    - [1.15.2. traci](#1152-traci)
      - [1.15.2.1. Weekly security update commands](#11521-weekly-security-update-commands)

***

# 1. Installation Instructions for Developers

The software has been developed by CESER to run as a Django/Python web app on the EPA RTP RHEL server.
No build & run instructions for users is therefore required. All data uploaded to the RTP RHEL server
is QA'd and uploaded by CESER/LRTD/EDAB research staff or contractor support. Access this tool @
<https://traci.epa.gov> for use.

## 1.1. Local Installation

## 1.2. Please refer to the User Manual (UM) and SOPs

[Software Configuration Management (SCM)](https://qatrack.epa.gov/media/sop_tab/1399/G-LMMD-SOP-1399-0_SCM_signed.pdf) SOP for more information.

## 1.3. Prerequisites

1. **Windows** development machine preferred
2. **Git** - [https://git-scm.com/downloads](https://git-scm.com/downloads)
a.  Plus any Git clients.
3. **Python 3.9.1** - [https://www.python.org/downloads/](https://www.python.org/downloads/)
a.  When installing, make sure that pip gets chosen as an additional feature.
4. Latest version of **Pip**. Included with Python installation.
5. **Visual Studio Professional 2019** - [https://www.visualstudio.com/downloads/](https://www.visualstudio.com/downloads/)
or other Integrated Development Environment with support for Django apps.
   * The free Community Edition is sufficient.
6. **PostgreSQL** v 10 or higher.
7. **PgAdmin4**

## 1.4. Setup Virtual Environments

These steps use the Windows Command Prompt to set up the Python environments necessary for developing multiple Python projects.

1. Add pip to your path if necessary.
2. Install necessary packages
    * **pip install virtualenv**
    * **pip install virtualenvwrapper**
    * **pip install virtualenvwrapper-win**
3. Add an environment variable WORKON_HOME to specify the path to store environments. By default, this is **%USERPROFILE%\Envs**
4. Create a Food Waste virtual environment with the command **mkvirtualenv traci**
5. Switch between environments with the command **workon {traci}**

## 1.5. Setup Python Django project in Visual Studio 2019

A fresh clone of the repository should not have any Visual Studio related files, such as .sln, .pyproj, .vs/, etc.
If it does, then delete them. You’ll need to set up your local environment anyway.

1. Open Visual Studio and select File > New > Project
2. In the left pane, select Python and choose 'From Existing Python Code'
3. For the location, enter the file path to the python project (C:/Git/traci)
4. Name the project.
5. Submit and click next. Choose manage.py as the startup file and press next.
6. On this final page, select **both** check boxes and change the project type to **Django Web Project**. Click finish.
7. In the solution explorer, right click on Python Environments and select Add Virtual Environment.
    * Navigate the location to the virtual environment previously created (look in %USERPROFILE%\Envs).
        Alternatively, you can just create a new one in the default location through Visual Studio,
        which is inside the source code. This is okay and will be ignored by git
8. In the solution explorer, right click on the new virtual environment and select install from requirements.txt
    * Alternatively, you can do this via command line with the following commands
        * **cd /working/directory**
        * **workon {traci_env}**
        * **pip install –r requirements.txt**
9. Create a database called traci and import the latest data from the databases/ directory.
10. Download and configure the [local_settings.py](local_settings.py) file. Make sure to configure the proper Database settings.

## 1.6. INSTALLATION SETUP IDE

1. Install Git @ <https://git-scm.com/downloads>
    * Additionally, install any GUI based client you’d like to use, such as Git Hub Desktop: <https://desktop.github.com/>
2. Clone the repository to a local location. For example: C:\Repos\traci
3. If the clone fails, you may need to extend the available path length and restart the cloning process:
    * From the git hub install, open Git shell (Alternatively, open Powershell.exe and cd to C:\Users\username\Documents\GitHub)
    * Type the command:
        **git config –system core.longpaths true**

## 1.7. Install postgreSQL @ <https://www.postgresql.org/download/windows/>

    *  Note: Make sure you include StackBuilder with your install. This will be used to install Postgres related software
    *  Once Stack Builder is launched, select to install pgAdmin 4.
    *  Also inside Stack Builder, expand the spatial dropdown and select to install PostGIS 3.1.

    *    Command run for importing a psql data dump:
         **psql -U postgres -d traci -f dumpfilename**
         Or if psql isn’t in the path, we cd into the psql installation directory\bin\ (location of psql.exe) and ran
         **psql.exe-U postgres –d scfw- [1. Installation Instructions for Developers](#1-installation-instructions-for-developers)

## 1.8. Install Python 64-bit 3.10.2 <https://www.python.org/downloads/>

    *  The installation takes a while to get started.
    *  When choosing additional features, make sure that pip gets installed as well.

## 1.9. Install VS 2019 @ <https://www.visualstudio.com/vs/>

    *  Note: There are SDK .NETFramework issues when using older VS versions.

## 1.10. Install VS 2019 Extensions & Updates

    *  Install SDK (.NETFramework 4.5.2)
    *  Install GitHub Extension for Visual Studio

## 1.11. Install and Setup Python Virtual Environments

    *  **pip install virtualenv**
    *  **pip install virtualenvwrapper**
    *  **pip install virtualenvwrapper-win**
    *  Create a trac virtual environment with the command **mkvirtualenv traci**

### 1.11.1. If traci is not yet a VS project, you will need to open it in visual studio to get a proj file. Else, skip these steps

    *  Open Visual Studio and select File > New > Project
    *  In the left pane, select Python and choose From Existing Python Code'
    *  For the location, enter the file path to the python project (C:/Git/traci)
    *  The project name should derive itself from the chosen file location, if not, give it a name.
    *  Submit and click next. Choose manage.py as the startup file and press next.
    *  On this final page, select both check boxes and change the project type to Django Web Project. Click finish.

### 1.11.2. Add the 'traci' virtual environment to your VS project

    *  In the solution explorer on the right, right-click on 'Python Environments' and select 'Add Virtual Environment'.
    *  For 'Location of the virtual environment', browse to the traci virtual environment location, usually found in 'C:\Users\%Username%\Envs\'
    *  Using the checkbox, you can let VS automatically install all required pip packages.

## 1.12. Install Python Packages (if they weren't installed)

    *  In the solution explorer, expand Python Environment, right click the traci environment, and select 'Install from requirements.txt'

### 1.12.1. The following pip packages are used and listed in requirements.txt

## 1.13. Installing Spatial Dependencies for Data Viz

## 1.14. BUILD and RUN DJANGO APP

1. Set up a PostgreSQL server if one is not already installed on the machine.
2. Use traci.backup to import data into your local PostgreSQL.
3. In the traci Project, edit (or create if not exists) the local_settings.py file, in the same directory as all the other python code.(traci> traci). This file will be imported by settings.py and used to overwrite data in the setting.py
4. Change the credentials in DATABASES so that it will work with your local copy.
5. Open a terminal, go into the traci>traci directory, and run the following python commands:

>python manage.py migrate
>python manage.py createsuperuser

Follow the prompts to create the user name and password. This will be used for logging into the local version.

6. Launch the application from the terminal using

>python manage.py runserver

This will run the application on <http://localhost:8000> by default.

## 1.15. INSTALLATION & UPDATES (to server)

### 1.15.1. RHEL/FEDORA Server

#### 1.15.1.1. PostgreSQL Install

[**sudo yum install postgresql-server**]

### 1.15.2. traci

Installation and updating traci Web Tool on Fedora Server.
Fedora Command Line. The 'dnf' command (equivalent to apt-get)

#### 1.15.2.1. Weekly security update commands

Update traci Web Tool from US EPA GitHub server
<https://github.com/USEPA/traci>
From root E4S folder, execute as sudo:

* **git add [file_names]** (if any new files/directories were created)
  * **git commit -m "Insert Comments Here"**
  * **git remote add origin <https://dyoung11@github.com/USEPA/traci.git>**
  * **git push origin master/branch_name** (to merge server version with github version)
  * **git pull origin master/branch_name** (to merge github version with server version)
