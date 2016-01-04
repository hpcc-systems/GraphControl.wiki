##Prerequisites

_The following tools are required to manage and build the sources_

* cmake:  https://cmake.org/ (add to path during install)
* git:  https://git-for-windows.github.io/
* tortoiseGit:  https://tortoisegit.org/
* VS2015:  https://www.visualstudio.com/en-us/downloads/download-visual-studio-vs.aspx

##Third Party Libraries

* boost v1.5.8:  http://www.boost.org/
* expat v2.0.1:  http://sourceforge.net/projects/expat/
* FreeType v2.4.8:  http://www.freetype.org/

Note I:  The above libraries will need to be built with VS2015

Note II:  Create an "externals" folder next to you git folder and place the third party libraries there, for boost you will place the built libraries, for the others you will unzip to there and build in place.

##Create development folder
    mkdir ~/git
    cd ~/git

##Get GraphControl Sources
    git clone https://github.com/hpcc-systems/GraphControl.git
    cd GraphControl
    git checkout candidate-6.0.0
    cd ..

##Get Firebreath library
    git clone https://github.com/GordonSmith/FireBreath.git
    cd FireBreath
    git checkout candidate-6.0.0
    cd ..

##Get unrestricted (2.4) agg libraries
    git clone https://github.com/GordonSmith/agg.git
    cd agg
    git checkout candidate-6.0.0
    cd ..

## Get AT&T Graphviz libraries
    wget http://www.graphviz.org/pub/graphviz/stable/SOURCES/graphviz-2.26.3.tar.gz
    tar xf graphviz-2.26.3.tar.gz
    rm graphviz-2.26.3.tar.gz
    cd graphviz-2.26.3
    ./configure
    cd ..

##Create general build folder
    mkdir build
    cd build

##Create build folder for GraphControl
    mkdir GraphControl
    cd GraphControl

##Generate GraphControl make files
    cmake -DCMAKE_BUILD_TYPE=Release -DWITH_SYSTEM_BOOST=1 -DFB_PROJECTS_DIR:PATH=../GraphControl -DGRAPHVIZSRC_DIR=../../graphviz-2.26.3 -DAGGSRC_DIR=../../agg -DEXTERNALS_DIRECTORY:PATH=c:/full/path/to/externals ../../FireBreath

##Compile the sources
    cmake --build . --config Release

##To install the plugin
    regsvr32 npHPCCSystemsGraphViewControl.dll
