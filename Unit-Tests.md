First command `cd` is just to make sure that you end up in a directory that will contain two subdirectory `decisionengine` and `decisionengine_modules`. Of course this can be done in any directory, not necessarily home directory. 

Decisionengine framework
========================

### Prerequisites:

```
yum install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
yum install -y https://download.postgresql.org/pub/repos/yum/reporpms/EL-7-x86_64/pgdg-redhat-repo-latest.noarch.rpm
yum install -y python3 python3-pip cmake3 boost-devel python36-devel boost-python36-devel postgresql11 postgresql11-server
pip3 install pandas DBUtils psycopg2-binary tabulate mock pytest
```

### Build & test

```
cd
git clone https://github.com/HEPCloud/decisionengine

export PYTHONPATH=`pwd`

mkdir decisionengine/framework/logicengine/cxx/build
cd decisionengine/framework/logicengine/cxx/build
cmake3 ..-DPYVER=3.6
make -j <number> # say number of CPUs on your box
cd ../../
ln -s cxx/build/ErrorHandler/RE.so 
ln -s cxx/build/ErrorHandler/libLogicEngine.so
export LD_LIBRARY_PATH=`pwd`
cd ../../
#pytest -v --tb=native

python3 -m pytest
==================================== test session starts =====================================
platform linux -- Python 3.6.8, pytest-5.3.5, py-1.8.1, pluggy-0.13.1
rootdir: /root/junjk/decisionengine
collected 26 items                                                                           

framework/dataspace/tests/test_Reaper.py .......                                       [ 26%]
framework/logicengine/tests/test_cascaded_rules.py ..                                  [ 34%]
framework/logicengine/tests/test_construction.py .....                                 [ 53%]
framework/logicengine/tests/test_facts.py .....                                        [ 73%]
framework/logicengine/tests/test_pandas_fact.py ..                                     [ 80%]
framework/logicengine/tests/test_rule_with_negated_fact.py ..                          [ 88%]
framework/logicengine/tests/test_simple_configuration.py ..                            [ 96%]
framework/util/tests/test_tsort.py .                                                   [100%]

==================================== 26 passed in 23.86s =====================================
```



### Prerequisites:
In Addition to above installed packages

```
yum install condor
pip3 install htcondor boto boto3 google_auth google-api-python-client gcs-oauth2-boto-plugin
```

### test 

cd
git clone https://github.com/HEPCloud/decisionengine

export PYTHONPATH=`pwd`

mkdir decisionengine/framework/logicengine/cxx/build
cd decisionengine/framework/logicengine/cxx/build
cmake3 .. -DPYVER=3.6
make -j <number> # say number of CPUs on your box
cd ../../
ln -s cxx/build/ErrorHandler/RE.so 
ln -s cxx/build/ErrorHandler/libLogicEngine.so
export LD_LIBRARY_PATH=`pwd`
cd ../../
#pytest -v --tb=native
python3 -m pytest
```

Current status:

```

[root@fermicloud371 decisionengine]# python3 -m pytest
================================================================================= test session starts ==================================================================================
platform linux -- Python 3.6.8, pytest-5.3.5, py-1.8.1, pluggy-0.13.1
rootdir: /root/junjk/decisionengine
collected 26 items                                                                                                                                                                     

framework/dataspace/tests/test_Reaper.py .......                                                                                                                                 [ 26%]
framework/logicengine/tests/test_cascaded_rules.py ..                                                                                                                            [ 34%]
framework/logicengine/tests/test_construction.py .....                                                                                                                           [ 53%]
framework/logicengine/tests/test_facts.py .....                                                                                                                                  [ 73%]
framework/logicengine/tests/test_pandas_fact.py ..                                                                                                                               [ 80%]
framework/logicengine/tests/test_rule_with_negated_fact.py ..                                                                                                                    [ 88%]
framework/logicengine/tests/test_simple_configuration.py ..                                                                                                                      [ 96%]
framework/util/tests/test_tsort.py .                                                                                                                                             [100%]

================================================================================= 26 passed in 24.19s ==================================================================================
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