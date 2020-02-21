```
git clone https://github.com/HEPCloud/decisionengine

export PYTHONPATH=`pwd`

cd  decisionengine/framework/logicengine/cxx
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

Current status:
```
[root@fermicloud371 decisionengine]# pytest -v  --tb=native
====================================================================================== test session starts ======================================================================================
platform linux2 -- Python 2.7.5 -- py-1.4.32 -- pytest-2.7.0 -- /usr/kerberos/bin/python
rootdir: /root/tests/decisionengine, inifile: 
collected 20 items 

framework/logicengine/tests/test_cascaded_rules.py::test_rule_that_fires FAILED
framework/logicengine/tests/test_cascaded_rules.py::test_rule_that_does_not_file FAILED
framework/logicengine/tests/test_construction.py::test_default_construction PASSED
framework/logicengine/tests/test_construction.py::test_wrong_configuration PASSED
framework/logicengine/tests/test_construction.py::test_trivial_configuration PASSED
framework/logicengine/tests/test_construction.py::test_configuration_with_fact_using_function PASSED
framework/logicengine/tests/test_construction.py::test_configuration_with_numy_facts PASSED
framework/logicengine/tests/test_facts.py::test_simple_fact FAILED
framework/logicengine/tests/test_facts.py::test_compound_fact PASSED
framework/logicengine/tests/test_facts.py::test_fact_with_nested_names PASSED
framework/logicengine/tests/test_facts.py::test_fact_using_numpy_array PASSED
framework/logicengine/tests/test_facts.py::test_fact_using_numpy_function PASSED
framework/logicengine/tests/test_facts.py::test_no_numpy_found FAILED
framework/logicengine/tests/test_pandas_fact.py::test_rule_that_fires FAILED
framework/logicengine/tests/test_pandas_fact.py::test_rule_that_does_not_fire FAILED
framework/logicengine/tests/test_rule_with_negated_fact.py::test_rule_that_fires FAILED
framework/logicengine/tests/test_rule_with_negated_fact.py::test_rule_that_does_not_fire FAILED
framework/logicengine/tests/test_simple_configuration.py::test_rule_that_fires FAILED
framework/logicengine/tests/test_simple_configuration.py::test_rule_that_does_not_fire FAILED
framework/util/tests/test_tsort.py::TestTsort::test_tsort PASSED

=========================================================================================== FAILURES ============================================================================================

```