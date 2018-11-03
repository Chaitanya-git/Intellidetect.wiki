# Building Intellidetect
By far the easiest way to build Intellidetect is to import the project using Qt Creator and build it from there.
Alternatively, run the following commands to build Intellidetect:
```bash
git clone https://github.com/Chaitanya-git/Intellidetect.git
cd Intellidetect/intelliui
mkdir build
cd build
qmake ../IntelliUI/IntelliUI.pro -spec linux-g++
make
```