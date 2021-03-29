Welcome to the nionswift-tool wiki!


# Building Manually on Linux

Tested on Ubuntu 16.04 and Ubuntu 20.04. 2021-03-29. CM.

```
# from scratch. run the sudo commands individually.
sudo add-apt-repository ppa:deadsnakes/ppa -y
sudo apt-get update
sudo apt-get install git qt5-default python3.9 python3.9-dev python3.9-venv -y
sudo apt-get install build-essential -y
# build the Python environment
/usr/bin/python3.9 -m venv venv-nionswift
source ./venv-nionswift/bin/activate
python -m pip install --upgrade pip
pip install cmake numpy==1.19.4 wheel packaging
git clone https://github.com/nion-software/nionswift-tool.git
cd nionswift-tool
cd launcher
cmake CMakeLists.txt
cmake --build . --config Release
rm -rf linux; mkdir -p linux; mv build linux/x64
cd ..
python setup.py bdist_wheel
cd ..
pip install nionswift nionswift-tool/dist/nionswift_tool-0.4.9-cp37.cp38.cp39-abi3-manylinux1_x86_64.whl
# run the application
nionswift
```
