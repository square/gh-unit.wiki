
create .a file is easy，but prefer to use framework ，so need to compile in terminal.only 3 steps(this is not in doc now)

## first,get source 

    git clone git@github.com:gabriel/gh-unit.git

## change directory to ios project

    cd /Volumes/data/Github/gh-unit/Project-iOS

## make gh-unit framework

    make


building info:

    ** BUILD SUCCEEDED **

    BUILD_DIR="build" BUILD_STYLE="Release" sh ../Scripts/CombineLibs.sh
      adding: libGHUnitIOS.a (deflated 62%)
    sh ../Scripts/iOSFramework.sh
    Framework: Cleaning framework...
    Framework: Setting up directories...
    Framework: Creating symlinks...
    Framework: Creating library...
    Framework: Copying assets into current version...

    The framework was built at: build/Framework/GHUnitIOS.framework 