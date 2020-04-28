First command `cd` is just to make sure that you end up in a directory that will contain two subdirectory `decisionengine` and `decisionengine_modules`. Of course this can be done in any directory, not necessarily home directory. 

Decisionengine framework
========================

### TO 

```
cd
git clone https://github.com/HEPCloud/decisionengine

export PYTHONPATH=`pwd`

mkdir decisionengine/framework/logicengine/cxx/build
cd decisionengine/framework/logicengine/cxx/build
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

Decisionengine_modules
======================


```
cd

git clone  https://:@hepcloud-git.fnal.gov:8443/hepcloud/decisionengine_modules.git
cd decisionengine_modules
pytest -v  --tb=native
```

Current status:

```
[root@fermicloud371 decisionengine_modules]# pytest -v  --tb=native
====================================================================================== test session starts ======================================================================================
platform linux2 -- Python 2.7.5 -- py-1.4.32 -- pytest-2.7.0 -- /usr/kerberos/bin/python
rootdir: /root/tests/decisionengine_modules, inifile: 
collected 58 items / 14 errors 

tests/test_AwsBurnRate.py::TestAwsBurnRate::test_produces PASSED
tests/test_AwsBurnRate.py::TestAwsBurnRate::test_transform PASSED
tests/test_GCEFigureOfMerit_publisher.py::TestGCEFigureOfMeritPublisher::test_consumes PASSED
tests/test_GCEFigureOfMerit_publisher.py::TestGCEFigureOfMeritPublisher::test_graphite_context PASSED
tests/test_GCEPricePerformance_publisher.py::TestGCEPricePerformancePublisher::test_consumes PASSED
tests/test_GCEPricePerformance_publisher.py::TestGCEPricePerformancePublisher::test_graphite_context PASSED
tests/test_GCEResourceLimits.py::TestGCEResourceLimits::test_produces FAILED
tests/test_GCEResourceLimits.py::TestGCEResourceLimits::test_acquire FAILED
tests/test_NerscAllocationInfo.py::TestNerscAllocationInfo::test_produces FAILED
tests/test_NerscAllocationInfo.py::TestNerscAllocationInfo::test_acquire FAILED
tests/test_NerscFigureOfMerit.py::TestNerscFigureOfMerit::test_produces PASSED
tests/test_NerscFigureOfMerit.py::TestNerscFigureOfMerit::test_transform FAILED
tests/test_NerscFigureOfMerit_publisher.py::TestNerscFigureOfMeritPublisher::test_consumes PASSED
tests/test_NerscFigureOfMerit_publisher.py::TestNerscFigureOfMeritPublisher::test_graphite_context PASSED
tests/test_factory_client.py::TestFactoryClientManifests::test_produces PASSED
tests/test_factory_client.py::TestFactoryClientManifests::test_acquire FAILED
tests/test_factory_client.py::TestFactoryClientManifests::test_acquire_live PASSED
tests/test_factory_client.py::TestFactoryClientManifests::test_acquire_bad PASSED
tests/test_factory_entries.py::TestFactoryEntries::test_produces PASSED
tests/test_factory_entries.py::TestFactoryEntries::test_acquire FAILED
tests/test_factory_entries.py::TestFactoryEntries::test_acquire_live PASSED
tests/test_factory_entries.py::TestFactoryEntries::test_acquire_bad FAILED
tests/test_factory_global.py::TestFactoryGlobalManifests::test_produces PASSED
tests/test_factory_global.py::TestFactoryGlobalManifests::test_acquire FAILED
tests/test_factory_global.py::TestFactoryGlobalManifests::test_acquire_live PASSED
tests/test_factory_global.py::TestFactoryGlobalManifests::test_acquire_bad PASSED
tests/test_fomorderplugin.py::TestFOMOrderPlugin::test_order_resources FAILED
tests/test_fomorderplugin.py::TestFOMOrderPlugin::test_eligible_resources FAILED
tests/test_fomorderplugin.py::TestFOMOrderPlugin::test_eligible_resources_with_constraints FAILED
tests/test_fomorderplugin.py::TestFOMOrderPlugin::test_eligible_resources_with_constraints_limit FAILED
tests/test_grid_figure_of_merit.py::TestGridFigureOfMerit::test_eligible_resources_with_constraints PASSED
tests/test_htcondor_query.py::TestCondorQ::test_condorq_live [root@fermicloud371 decisionengine_modules]# 
```