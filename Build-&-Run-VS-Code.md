- [1. Installation Instructions for Developers](#1-installation-instructions-for-developers)
  - [1.1. Please refer to the User Manual (UM) and SOPs](#11-please-refer-to-the-user-manual-um-and-sops)
  - [1.2. Prerequisites](#12-prerequisites)
  - [1.3. Setup Virtual Environments](#13-setup-virtual-environments)
  - [1.4. INSTALLATION SETUP IDE](#14-installation-setup-ide)
  - [1.5. Install postgreSQL @ <https://www.postgresql.org/download/windows/>](#15-install-postgresql--httpswwwpostgresqlorgdownloadwindows)
  - [1.6. Install Python 64-bit 3.9.1 <https://www.python.org/downloads/>](#16-install-python-64-bit-391-httpswwwpythonorgdownloads)
  - [1.7. Install and Setup Python Virtual Environments](#17-install-and-setup-python-virtual-environments)
    - [1.7.1. Add the 'traci' virtual environment to VS Code](#171-add-the-traci-virtual-environment-to-vs-code)
  - [1.8. BUILD and RUN DJANGO APP](#18-build-and-run-django-app)
  - [1.9. INSTALLATION & UPDATES (to server)](#19-installation--updates-to-server)
    - [1.9.1. RHEL/FEDORA Server](#191-rhelfedora-server)
      - [1.9.1.1. PostgreSQL Install](#1911-postgresql-install)
    - [1.9.2. traci](#192-traci)
      - [1.9.2.1. Weekly security update commands](#1921-weekly-security-update-commands)

***

# 1. Installation Instructions for Developers

The software has been developed by CESER to run as a Django/Python web app on the EPA RTP RHEL server.
No build & run instructions for users is therefore required. All data uploaded to the RTP RHEL server
is QA'd and uploaded by CESER/LRTD/EDAB research staff or contractor support. Access this tool @
<https://traci.epa.gov> for use.

## 1.1. Please refer to the User Manual (UM) and SOPs

[Software Configuration Management (SCM)](https://qatrack.epa.gov/media/sop_tab/1399/G-LMMD-SOP-1399-0_SCM_signed.pdf) SOP for more information.

## 1.2. Prerequisites

1. **Windows** development machine preferred
2. **Git** - [https://git-scm.com/downloads](https://git-scm.com/downloads)
a.  Plus any Git clients.
3. **Python 3.10.2** - [https://www.python.org/downloads/](https://www.python.org/downloads/)
a.  When installing, make sure that pip gets chosen as an additional feature.
4. Latest version of **Pip**. Included with Python installation.
5. **Visual Studio Code** - [https://www.visualstudio.com/downloads/](https://www.visualstudio.com/downloads/)
or other Integrated Development Environment with support for Django apps.
6. **PostgreSQL** v 10 or higher.
7. **PgAdmin4**

## 1.3. Setup Virtual Environments

These steps use the Windows Command Prompt to set up the Python environments necessary for developing multiple Python projects.

1. Add pip to your path if necessary.
2. Install necessary packages
    - **pip install virtualenv**
    - **pip install virtualenvwrapper**
    - **pip install virtualenvwrapper-win**
3. Add an environment variable WORKON_HOME to specify the path to store environments. By default, this is **%USERPROFILE%\Envs**
4. Create a Food Waste virtual environment with the command **mkvirtualenv traci**
5. Switch between environments with the command **workon {traci}**

## 1.4. INSTALLATION SETUP IDE

1. Install Git @ <https://git-scm.com/downloads>
    - Additionally, install any GUI based client you’d like to use, such as Git Hub Desktop: <https://desktop.github.com/>
2. Clone the repository to a local location. For example: C:\Repos\traci
3. If the clone fails, you may need to extend the available path length and restart the cloning process:
    - From the git hub install, open Git shell (Alternatively, open Powershell.exe and cd to C:\Users\username\Documents\GitHub)
    - Type the command:
        **git config –system core.longpaths true**

## 1.5. Install postgreSQL @ <https://www.postgresql.org/download/windows/>

    *  Note: Make sure you include StackBuilder with your install. This will be used to install Postgres related software
    *  Once Stack Builder is launched, select to install pgAdmin 4.
    *  Also inside Stack Builder, expand the spatial dropdown and select to install PostGIS 3.1.

    *    Command run for importing a psql data dump:
         **psql -U postgres -d scfw -f dumpfilename**
         Or if psql isn’t in the path, we cd into the psql installation directory\bin\ (location of psql.exe) and ran
         **psql.exe-U postgres –d scfwe –f “path\to\filename.sql”**

## 1.6. Install Python 64-bit 3.9.1 <https://www.python.org/downloads/>

    *  The installation takes a while to get started.
    *  When choosing additional features, make sure that pip gets installed as well.

## 1.7. Install and Setup Python Virtual Environments

    * **pip install virtualenv**
    * **pip install virtualenvwrapper**
    * **pip install virtualenvwrapper-win**
    * Create a traci virtual environment with the command **mkvirtualenv traci**

### 1.7.1. Add the 'traci' virtual environment to VS Code

    * In the bottom-left corner of the application, click the box that shows your current Python version.
    * In the resulting drop down at the top of the application, choose the proper virtual environment.
    * If the virtual environment is not listed, choose the Browse option to find the right version.
    * Navigate to the **python.exe** file in your virtual environment directory, by default **C:\Users\username\Envs\traci\Scripts\python.exe**

## 1.8. BUILD and RUN DJANGO APP

1. Set up a PostgreSQL server if one is not already installed on the machine.
2. Use traci.backup to import data into your local PostgreSQL.
3. In the traci Project, edit (or download from **file_downloads** if not exists) the local_settings.py file, in the same directory as all the other python code (traci> traci). This file will be imported by settings.py and used to overwrite data in the setting.py
4. Change the credentials in DATABASES so that it will work with your local copy.
5. Open a terminal, go into the traci>traci directory, and run the following python commands

>python manage.py migrate
>python manage.py createsuperuser

Follow the prompts to create the user name and password. This will be used for logging into the local version.

6. If this is the initial setup of a new database, import the US States' Geometry data from the same command prompt:

>python manage.py shell
>from data_visualization import load
>load.import_state_geo()
>quit()

7. You should now be able to launch the application from the terminal using the following command:

>python manage.py runserver

This will run the application on <http://localhost:8000> by default.

## 1.9. INSTALLATION & UPDATES (to server)

### 1.9.1. RHEL/FEDORA Server

#### 1.9.1.1. PostgreSQL Install

[**sudo yum install postgresql-server**]

### 1.9.2. traci

Installation and updating traci Web Tool on Fedora Server.
Fedora Command Line. The 'dnf' command (equivalent to apt-get)

#### 1.9.2.1. Weekly security update commands

Update traci Web Tool from US EPA GitHub server
<https://github.com/USEPA/traci>
From root E4S folder, execute as sudo:

- **git add [file_names]** (if any new files/directories were created)
  - **git commit -m "Insert Comments Here"**
  - **git remote add origin <https://dyoung11@github.com/USEPA/traci.git>**
  - **git push origin master/branch_name** (to merge server version with github version)
  - **git pull origin master/branch_name** (to merge github version with server version)
