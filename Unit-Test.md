```
git clone https://github.com/HEPCloud/decisionengine

export PYTHONPATH=`pwd`

cd  decisionengine
cd framework/logicengine
cd cxx
mkdir build
cd build
cmake ..
make -j <number> # say number of CPUs on your box
cd ../../
ln -s cxx/build/ErrorHandler/RE.so 
ln -s cxx/build/ErrorHandler/libLogicEngine.so
export LD_LIBRARY_PATH=`pwd`
cd ../../
pytest -v --tb=native
```