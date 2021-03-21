# Table of Contents

* [SampleFilter](#SampleFilter)
  * [Filter\_t](#SampleFilter.Filter_t)
    * [CreatePT1](#SampleFilter.Filter_t.CreatePT1)
  * [CompareFixedStep](#SampleFilter.CompareFixedStep)
  * [CompareVariableStep](#SampleFilter.CompareVariableStep)
  * [ApplyIntegerFilter](#SampleFilter.ApplyIntegerFilter)

<a name="SampleFilter"></a>
# SampleFilter

### Details
- *File:*     SampleFilter.py
- *Details:*  Python 3.9
- *Date:*     2021-03-10
- *Version:*  v1.0.1
- *Description*:
            This script simulates the integer behavior of the implemented discrete
            filter. It can be used to see the effects of decimation, filter gains,
            filter time constants and the influence of the coefficient scaling.

### Author
Sebastian Oberschwendtner, :email: sebastian.oberschwendtner@gmail.com

<a name="SampleFilter.Filter_t"></a>
## Filter\_t Objects

```python
class Filter_t()
```

#### Description

This class defines a discrete filter.

### Attributes

|Name                |Access|Type    |Size |Unit           |Description|
|---                 |:---: |:---:   |:---:|:---:          |---        |
|**a**               |`R/W` |*uint32*| 1x3 |[-]            |The denominator filter coefficients of the discrete filter.|
|**b**               |`R/W` |*uint32*| 1x3 |[-]            |The nominator filter coefficients of the discrete filter.|
|**x**               |`R/W` |*uint16*| 1x3 |[-]            |Array with measured samples.|
|**y**               |`R/W` |*uint32*| 1x3 |[-]            |Array with filtered  values.|
|**scale**           |`R/W` |*uint8* | 1x2 |[-]            |Array with length of bitshifts for the coefficient scaling and the splitted coefficient scaling.|

### Methods
---

<a name="SampleFilter.Filter_t.CreatePT1"></a>
#### CreatePT1

```python
 | CreatePT1(Gain: float, T: float, Fs: float, SampleBits: int, ExtraBitsResult: int)
```

Calculate the filter coefficients for a PT1 filter type
with the specified characteristics.

**Arguments**:

- `Gain` _float_ - [description]
- `T` _float_ - [description]
- `Fs` _float_ - [description]
- `SampleBits` _int_ - [description]
- `ExtraBitsResult` _int_ - [description]
  
  
## Functions

<a name="SampleFilter.CompareFixedStep"></a>
#### CompareFixedStep

```python
CompareFixedStep(StepVal: int = 5, Duration: float = 10.0, StartBits: int = 0, EndBits: int = 10)
```

Compares the step response of a discrete filter with different
numbers of extra bits to increase filter resolution. The resulting
plots show the influence of the increased resolution versus the
increased rounding errors.

**Arguments**:

- `StepVal` _int, optional_ - 1x1 The amplitude of the ideal step input. Defaults to 5.
- `Duration` _float, optional_ - 1x1 The duration of the step intput. Defaults to 10.0.
- `StartBits` _int, optional_ - 1x1 The number of extra bits when stopping the sweep. Defaults to 0.
- `EndBits` _int, optional_ - 1x1 Th number of extra bits when starting the sweep. Defaults to 10.
  
  ---

<a name="SampleFilter.CompareVariableStep"></a>
#### CompareVariableStep

```python
CompareVariableStep(StepVal: int = 5, Duration: float = 10.0, StartBits: int = 0, EndBits: int = 10, BitSteps: int = 1)
```

Compares the maximum response of different numbers of extra bits of an discrete
filter.

**Arguments**:

- `StepVal` _int, optional_ - 1x1 The amplitude of the ideal step input. Defaults to 5.
- `Duration` _float, optional_ - 1x1 The duration of the step intput. Defaults to 10.0.
- `StartBits` _int, optional_ - 1x1 The number of extra bits when stopping the sweep. Defaults to 0.
- `EndBits` _int, optional_ - 1x1 The number of extra bits when starting the sweep. Defaults to 10.
- `BitSteps` _int, optional_ - 1x1 The step size when iterating through the given range of extra bits. Defaults to 1.
  
  ---

<a name="SampleFilter.ApplyIntegerFilter"></a>
#### ApplyIntegerFilter

```python
ApplyIntegerFilter(Filter: Filter_t, Sample: np.uint16) -> np.uint16
```

Applies the filter to the input samples. The current filter value
is stored inside the filter object.

**Arguments**:

- `Filter` _Filter_t_ - 1x1 [-] Filter Object
- `Sample` _np.uint16_ - 1x1 [-] Discrete Sample Value
  

**Returns**:

- `np.uint16` - 1x1 [-] Current Filter Value with the new Sample
  
  ---

