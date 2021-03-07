**Content:**
- [Z-Transform](#z-transform)
- [Filter Types](#filter-types)
    - [PT1](#pt1)
    - [PT2](#pt2)
    - [DT1](#dt1)
- [Implementation *filter8*](#implementation-filter8)
    - [Data Types](#data-types)
    - [Coefficient Scaling](#coefficient-scaling)

---
# Z-Transform
The Z-transform is a useful tool to convert equations or ODEs from the time domain to the Z-domain or discrete domain. Once you have an algebraic equation of your system you can convert it to a discrete linear equation with these simple transform rules/equations:

|Time Domain| Discrete Domain|
|---|---|
|f(t)|f<sub>k</sub>|
|f'(t)|(f<sub>k</sub> - f<sub>k-1</sub>) * F<sub>Sample</sub>|
|f''(t)|(f<sub>k</sub> - 2*f<sub>k-1</sub> + f<sub>k-2</sub>) * F<sub>Sample</sub><sup>2</sup>|
# Filter Types
Filters are categorized with how many previous samples they use and whether they use recursion or not. 

Filters which only use previous *samples* and not previous filtered *values* are called **FIR** filters (Finite Impulse Response), because after applying a step input they reach the step value after a **finite** time. The number of used *samples* is called number of *tabs* with this type of filter.

Recursive filters which use previous *samples* <u>and</u> previous filtered *values* have an **IIR** (Infinite Impulse Response). In theory, they take an infinite time to reach the step value after applying a step input. The number of used previous filtered *values* defines the *order* of this filter type.

> The filter order in the filter library is **limited** to 2!

The general filter equation is:

- <b>a<sub>0</sub> y<sub>0</sub> + a<sub>1</sub> y<sub>1</sub> + a<sub>2</sub> y<sub>2</sub> = b<sub>0</sub> x<sub>0</sub> + b<sub>1</sub> x<sub>1</sub> + b<sub>2</sub> x<sub>2</sub> </b>

In general, the equation is normalized so that *a<sub>0</sub> = 1.0*. Then the equation can be simplified:

- <b> y<sub>0</sub> = b<sub>0</sub> x<sub>0</sub> + b<sub>1</sub> x<sub>1</sub> + b<sub>2</sub> x<sub>2</sub> - a<sub>1</sub> y<sub>1</sub> - a<sub>2</sub> y<sub>2</sub> </b>

The negative sign of the a-coefficients can be moved "inside" the definition/calculation of the coefficients. This results in only positive coefficients for most filter types. It is then sufficient to use unsigned data types for the coefficients and get that extra bit of range/resolution. :wink:
The filter equation is then defined as:

- <b> y<sub>0</sub> = b<sub>0</sub> x<sub>0</sub> + b<sub>1</sub> x<sub>1</sub> + b<sub>2</sub> x<sub>2</sub> + a<sub>1</sub> y<sub>1</sub> + a<sub>2</sub> y<sub>2</sub></b>

## PT1
> Type: **IIR**, 1<sup>st</sup> Order 

**ODE**
- y(t) + T * y'(t) = G * x(t)

**Coefficients**
|Coefficient|Value|
|---|:---:|
|a0| 1.0 |
|a1| (T * F<sub>a</sub>) / (1 + T * F<sub>s</sub>)|
|a2| 0.0 |
|b0| G / (1 + T * F<sub>s</sub>)|
|b1| 0.0 |
|b2| 0.0 |
## PT2
> :construction: tbi

## DT1
> :construction: tbi

# Implementation *filter8*
The implementation of the filter library mainly focuses on avoiding overflow of variables. The library is mainly optimized for **8-bit** microcontrollers.

The multiplication of integer variables is the main problem. When multiplying an *N*-bit integer  with an *M*-bit integer, the result has a maximum of ***N+M*** bits!

Addition of integer variables increases the size by **one** bit. The implemented filters use a maximum of **4** additions with the fixed maximum order of *2*.

The library uses an `unsigned long` *accumulator variable* which has 32-bits. This accumulator is used for the internal filter calculations. A filter uses a maximum of 4 additions, that means that the sum of the bit size of the coefficients and the bit size of the input value **cannot exceed 28**! Otherwise variable overflows could occur.

That is why you have to specify the bit size of the input value when initializing a new filter. The library calculates the maximum available bit size for the filter coefficients according to this information. The coefficients are then scaled to fit in the available space to increase the filter resolution. 

&rarr; Read [this](#coefficient-scaling) for more information on the scaling.

## Data Types
The filter library implements different filter structs depending on the bit size of the samples.
### `struct` uint16_Filter_t

|Entry|Type|Size|Description|
|---|:---:|:---:|---|
|a|`unsigned int`|1x3|Filter Denominator Coefficients|
|b|`unsigned int`|1x3|Filter Nominator Coefficients|
|x|`unsigned int`|1x3|Array with Sample Values|
|y|`unsigned int`|1x3|Array with Filtered Values|

## Coefficient Scaling
The coefficient scaling is based on the application note [*AVR223*](http://ww1.microchip.com/downloads/en/AppNotes/doc2527.pdf) from <i>Atmel<sup>&reg;</sup></i> on the design of digital filters with AVRs.

Depending on the bit size of the sampled values, the filter coefficients are scaled to fit in the remaining available bits. Since the sum of the number of bits of the sampled values and the number of bits of the filter coefficients cannot exceed 28 for a 32-bit accumulator, the maximum bit size for the coefficients is:

- <b> N<sub>Coeff</sub> = 28 - N<sub>Samples</sub> </b>

When creating a filter instance, you have to specify the bit size of the sampled values and define the filter time constant, gain, and damping (for a general filter). The library then calculates the filter coefficients and tries to fit them in a value range which uses the remaining available bits by bitshifting. Bitshifting is used, because it is more efficient than multiplying and dividing. After calculating with the scaled coefficients, the result has to be divided by the scaling factor again or bitshifted in the opposite direction.

The number of bits the coefficients are shifted is stored in `a[0]`, because for non-scaled coefficients this coefficient is 1 anyways. The formula for the discrete filter with coefficient scaling is then:

- <b>k = a[0]</b>
- <b>y<sub>0</sub> = [(b<sub>0</sub> << k) x<sub>0</sub> + (b<sub>1</sub> << k) x<sub>1</sub> + (b<sub>2</sub> << k) x<sub>2</sub> + (a<sub>1</sub> << k) y<sub>1</sub> + (a<sub>2</sub> << k) y<sub>2</sub>] >> k </b>

The filter struct stores the scaled/bitshifted coefficients directly to save computation time and to fit the "floating" coefficients inside an integer variable. By applying and the scaling and using the index notation for the integer arrays, the filter equation becomes:

- <b>y[0] = ( b[0] * x[0] + b[1] * x[1] + b[2] * x[2] + a[1] * y[1] + a[2] * y[2] ) >> a[0]</b>

As a quick side note: With this coefficient scaling, the results which are stored within the accumulator have effectively a fixed point resolution. This resolution is needed to capture the influence of small changes of the sample values, which would otherwise get lost due to rounding errors.

:nerd_face: When the number of shifted bits is higher than **a multiple of 8**, you can use the array indexing of the accumulator *union* to efficiently access higher *MSBs* and save bitshift operations.