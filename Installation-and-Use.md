The following sections provide instructions on installing, configuring, and executing `CalcGamma()`.

## Contents

* [Installation](#installation)
* [Compatibility](#compatibility)
* [Global Variables](#global-variables)
* [Syntax](#syntax)
* [Example](#example)
* [Input Arguments](#input-arguments)
* [Output Arguments](#output-arguments)

## Installation

To install `CalcGamma()`, copy the CalcGamma.m MATLAB file from this repository into your MATLAB path. If installing as a submodule into another git repository, execute `git submodule add https://github.com/mwgeurts/gamma`.

## Compatibility

The Parallel Computing toolbox and a CUDA-compatible GPU are required to run GPU based interpolation. CPU interpolation is automatically supported if not present.  Parallel execution of 1-D interpolation using GPU was introduced in MATLAB R2013a, 2-D interpolation in R2013b, and 3-D interpolation in R2014a.

To test whether the Parallel Computing toolbox is installed and your GPU device is compatible, execute `gpuDevice(1)` in MATLAB.  If successful, the response should be a CUDADevice object as shown in the following example:

```
>> gpuDevice(1)

ans = 

  CUDADevice with properties:

                      Name: 'GeForce GTX 780M'
                     Index: 1
         ComputeCapability: '3.0'
            SupportsDouble: 1
             DriverVersion: 6.5000
            ToolkitVersion: 6
        MaxThreadsPerBlock: 1024
          MaxShmemPerBlock: 49152
        MaxThreadBlockSize: [1024 1024 64]
               MaxGridSize: [2.1475e+09 65535 65535]
                 SIMDWidth: 32
               TotalMemory: 4.2945e+09
           AvailableMemory: 455245824
       MultiprocessorCount: 8
              ClockRateKHz: 784000
               ComputeMode: 'Default'
      GPUOverlapsTransfers: 1
    KernelExecutionTimeout: 1
          CanMapHostMemory: 1
           DeviceSupported: 1
            DeviceSelected: 1
```

## Global Variables


## Syntax

To compute Gamma, execute `CalcGamma()` with one of the following syntaxes:

```matlab
gamma = CalcGamma(reference, target, percent, dta);
gamma = CalcGamma(reference, target, percent, dta, local);
gamma = CalcGamma(reference, target, percent, dta, local, abs);
gamma = CalcGamma(reference, target, percent, dta, local, abs, restrict);
```

## Example

```matlab
reference.start = [-10 -10]; % mm
reference.width = [0.1 0.1]; % mm
reference.data = rand(200);

target.start = [-10 -10]; % mm
target.width = [0.1 0.1]; % mm
target.data = rand(200);

percent = 3;
dta = 0.5; % mm
local = 0; % Perform global gamma
   
gamma = CalcGamma(reference, target, percent, dta, local);
```

## Input Arguments

The following variables are required for proper execution: 

| Variable | Type | Description |
|----------|------|-------------|
| reference | structure | Reference data containing the fields `start`, `width`, and `data`. The field `start` is an array containing the coordinates along each dimension of the first voxel, `width` is an array containing the width of each voxel along each dimension, and `data` is an n-dimensional array |
| target | structure | Target data containing the fields `start`, `width`, and `data`. The field `start` is an array containing the coordinates along each dimension of the first voxel, `width` is an array containing the width of each voxel along each dimension, and `data` is an n-dimensional array |
| percent | double | Gamma absolute criterion percentage |
| dta | double | Gamma Distance To Agreement (DTA) criterion, in the same units as the reference and target width structure fields |
| local (optional)| logical | Indicates whether to perform a local (1) or global (0) Gamma computation.  If not present, the function will assume a global Gamma computation. |
| abs (optional) | double | Reference value for the global absolute criterion.  Is used with the percentage from varargin{3} to compute absolute value.  If not present, the maximum value in the reference data is used. |
| restrict (optional) | logical | restricted search flag. If 1, only the gamma values along the X/Y/Z axes are computed during 3D comptation. If 0 or not provided, the entire rectangular search space is computed. |

## Output Arguments

The following variables are returned upon succesful completion:

| Variable | Type | Description |
|----------|------|-------------|
| gamma | double array | Array of the same dimensions as `target.data` containing the computed Gamma index values |



