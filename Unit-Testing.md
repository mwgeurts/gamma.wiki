Unit testing was performed using an automated test harness developed to execute each unit test stored in `UnitTest()` and, where relevant, compare the results to pre-validated reference data.  Refer to the documentation `UnitTest()` for a description and conditions of each unit test. 

## Contents

* [System Configuration](#system-configuration)
* [Test Suite Results](#test-suite-results)

## Test System Configuration

Computation times are documented based on the following system configuration and reflect elapsed real time (as opposed to CPU time). Note, other hardware configurations may also be run during compatibility testing.

| Specification | Configuration |
|----|----|
| Operating System | Mac OS X 10.10.2 |
| Processor | Intel(R) Core(TM) i7-4771 CPU @ 3.50GHz |
| Frequency | 3500 MHz |
| Number of Cores | 4 |
| L2 Cache (per core) | 256 KB |
| Memory | 15.99 GB (7.77 GB available) |
| Graphics Card | GeForce GTX 780M |
| Graphics Memory | 4096 MB (573 MB available) |
| CUDA Version | 3.0 |
| MATLAB Version | R2014b |

## Test Suite Results

| Input Data | Value |
|------------|-------|
| Input Data | ../test_data/InputData.mat |
| Reference Data | ../test_data/OutputData.mat |