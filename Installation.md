If you want to use Anaconda, see: https://github.com/erdc-cm/RAPIDpy/blob/master/.travis.yml

##Step 1: Install RAPID

### Before Installation Steps:
#### Ubuntu:
```
$ sudo apt-get install gfortran g++ openmpi-bin
```
#### RedHat/CentOS:
```
$ sudo yum install gcc-c++ gcc-gfortran openmpi
```
#### Windows with Cygwin:
Downloaded Cygwin (64-bit) (https://www.cygwin.com/) with these dependencies:
- dos2unix
- gcc-core
- gcc-fortran
- gcc-g++
- gdb
- git
- make
- netcdf
- openmpi
- time
- wget

### Installation Steps:
- Look here for a script to download and install prereqs: http://rapid-hub.org/download.html
- Follow the instructions on page 10-14: http://rapid-hub.org/docs/RAPID_Azure.pdf

##Step 2: Install Python Packages
###Method 1: Use Anaconda
####Linux/Mac
See: https://github.com/erdc-cm/RAPIDpy/blob/master/.travis.yml

#####Download Miniconda
######Linux
```
$ wget http://repo.continuum.io/miniconda/Miniconda-latest-Linux-x86_64.sh -O miniconda.sh
```
######Mac
```
$ curl -o miniconda.sh https://repo.continuum.io/miniconda/Miniconda2-latest-MacOSX-x86_64.sh
```
#####Install Python packages with dependencies
```
$ chmod +x miniconda.sh
$ ./miniconda.sh -b
$ export PATH=$HOME/miniconda2/bin:$PATH
$ conda update --yes conda
$ conda install --yes nose numpy scipy netCDF4 gdal shapely pyproj
$ export GDAL_DATA=$HOME/miniconda2/share/gdal
$ pip install --upgrade pyproj
$ conda install --yes -c https://conda.anaconda.org/ioos rtree
```

####Windows
#####Download & Install Miniconda
- Go to: http://conda.pydata.org/miniconda.html
- Download and run Windows Python 2 version installer
- Install at C:\Users\YOUR_USERNAME\Miniconda2 or wherever you want
- Make default python and export to path

#####Install dependencies
Open CMD window:
```
$ conda update --yes conda
$ conda install --yes nose numpy scipy netCDF4 gdal pyproj pytz python-dateutil
$ pip install --upgrade pyproj
$ conda install --yes -c https://conda.anaconda.org/ioos shapely rtree
```
###Method 2: Manual install
####2a: Install netCDF4
#####On Ubuntu:
```
$ sudo apt-get install python-dev zlib1g-dev libhdf5-serial-dev libnetcdf-dev
```
#####On Redhat/CentOS 7:
```
$ sudo yum install netcdf4-python python-devel hdf5-devel netcdf-devel
```
If you are on RHEL 7 and having troubles, add the epel repo:
```
$ wget https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
$ sudo rpm -Uvh epel-release-7*.rpm
```
If you are on CentOS 7 and having troubles, add the epel repo:
```
$ sudo yum install epel-release
```
Then install packages listed above.

#####On OSX:
```
$ brew install homebrew/science/netcdf
```
####2b: (Optional) Install GIS Dependencies
If you want to use the GIS preprocessing tools, this section helps you install the dependencies.

#####Install GDAL/GEOS/SCIPY:
######Ubuntu:
```
$ sudo apt-get install gdal-bin libproj-dev libgeos-dev python-scipy
```
######RedHat/CentOS:
```
$ sudo yum install gdal proj-devel geos scipy
```
#####Install Rtree: 
See: http://toblerity.org/rtree/install.html

#####Install spatial python libraries
```
# pip install shapely pyproj gdal rtree
```

##Step 3: Install RAPIDpy
To get the latest stable version:
```
$ pip install RAPIDpy
```
To install the latest version:
```
$ git clone https://github.com/erdc-cm/RAPIDpy.git
$ cd RAPIDpy
$ python setup.py install
```
To develop on the latest version:
```
$ git clone https://github.com/erdc-cm/RAPIDpy.git
$ cd RAPIDpy
$ python setup.py develop
```
Note: If installing on system, use:
```
$ sudo su
# (install command here)
# exit
```