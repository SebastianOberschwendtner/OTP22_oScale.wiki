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
> Category: **IIR**, 1<sup>st</sup> Order 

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

The multiplication of integer variables causes the most issues. When multiplying an *N*-bit integer  with an *M*-bit integer, the result has a maximum of ***N+M*** bits!

Addition of integer variables increases the size by **one** bit. The implemented filters use a maximum of **4** additions with the fixed maximum order of *2*.

The library uses an `unsigned long` *accumulator variable* which has 32-bits. This accumulator is used for the internal filter calculations. A filter uses a maximum of 4 additions, that means that the sum of the bit size of the coefficients and the bit size of the input value **cannot exceed 28**! Otherwise variable overflows could occur.

That is why you have to specify the bit size of the input value when initializing a new filter. The library calculates the maximum available bit size for the filter coefficients according to this information. The coefficients are then scaled to fit in the available space to increase the filter resolution. 

&rarr; Read [this](#coefficient-scaling) for more information on the scaling.

## Data Types
The filter library implements different filter structs depending on the category of filter.
### `struct` IIR_Filter_t

|Entry|Type|Size|Description|
|---|:---:|:---:|---|
|a|`unsigned long`|1x3|Filter Denominator Coefficients|
|b|`unsigned long`|1x3|Filter Nominator Coefficients|
|x|`unsigned int`|1x3|Array with Sample Values|
|y|`unsigned long`|1x3|Array with Filtered Values|
|ScaleBits| `unsigned char`|1x1|Number of Bits the Coefficients are Scaled|
|ExtraBits| `unsigned char`|1x1|Number of Extra Bits for Internal Calculations|

## Coefficient Scaling
### General Principle
The coefficient scaling is based on the application note [*AVR223*](http://ww1.microchip.com/downloads/en/AppNotes/doc2527.pdf) from <i>Atmel<sup>&reg;</sup></i> on the design of digital filters with AVRs.

Depending on the bit size of the sampled values, the filter coefficients are scaled to fit in the remaining available bits. Since the sum of the number of bits of the sampled values and the number of bits of the filter coefficients cannot exceed 28 for a 32-bit accumulator, the maximum bit size for the coefficients is:

- <b> N<sub>Coeff</sub> = 28 - N<sub>Samples</sub> </b>

When creating a filter instance, you have to specify the bit size of the sampled values and define the filter time constant, gain, and damping (for a general filter). The library then calculates the filter coefficients and tries to fit them in a value range which uses the remaining available bits by bitshifting. Bitshifting is used, because it is more efficient than multiplying and dividing. After calculating with the scaled coefficients, the result has to be divided by the scaling factor again or bitshifted in the opposite direction.

The number of bits the coefficients are shifted is stored in `a[0]`, because for non-scaled coefficients this coefficient is 1 anyways. The formula for the discrete filter with coefficient scaling is then:

- <b>k = Scale Bits</b>
- <b>y<sub>0</sub> = [(b<sub>0</sub> << k) x<sub>0</sub> + (b<sub>1</sub> << k) x<sub>1</sub> + (b<sub>2</sub> << k) x<sub>2</sub> + (a<sub>1</sub> << k) y<sub>1</sub> + (a<sub>2</sub> << k) y<sub>2</sub>] >> k </b>

The filter struct stores the scaled/bitshifted coefficients directly to save computation time and to fit the "floating" coefficients inside an integer variable. By applying and the scaling and using the index notation for the integer arrays, the filter equation becomes:

- <b>y[0] = ( b[0] * x[0] + b[1] * x[1] + b[2] * x[2] + a[1] * y[1] + a[2] * y[2] ) >> k</b>

As a quick side note: With this coefficient scaling, the results which are stored within the accumulator have effectively a fixed point resolution. This resolution is needed to capture the influence of small changes of the sample values, which would otherwise get lost due to rounding errors.

> :nerd_face: When the number of shifted bits is higher than **a multiple of 8**, you can use the array indexing of the accumulator *union* to efficiently access higher *MSBs* and save bitshift operations.

### Effect of Rounding Errors
In the following figure, you can see the simulated step response of a PT1 filter type, with the  following parameters:
- Gain = 1.0
- T = 0.5s
- F<sub>Sample</sub> = 100 Hz
- Size<sub>Sample</sub> = 12bit

> The following plots are created using the python :snake: filter simulation **SampleFilter.py** 
> &rArr; Read the documentation [here](samplefilter).

![Figure 1](./Figures/PT1_BigStepResponse_0ExtraBits.png)

The filter response behaves like you expect from a PT1 filter, but the step value of *4000* is not quite reached until the end. This effect gets more severe the smaller the step value gets:

![Figure 2](./Figures/PT1_SmallStepResponse_0ExtraBits.png)

In this response plot, you can see the rounding errors taking affect in the calculations. The slope during the rise of the filtered signal is split into linear pieces. The error of the end value of the filtered signal compared to the step value is **more than 10%**.

The next plot shows this influence for different amplitudes of the input step value. The step response for one amplitude is calculated and the settled value is compared to the actual input value:

![Figure 3](./Figures/PT1_SettledValues_0ExtraBits.png)

> The filter was reset after each simulated step.

The y-value of each dot in this figure represents the settled value of the discrete filter compared to the actual step value, which is the x-value of each dot.
You can see how the error for the step response increases for smaller step values.

This error can be minimized by splitting the scaling of the filter coefficients into multiple parts, to increase the internal resolution and use the bit size of the accumulator more efficient.

### Splitting of Coefficient Scaling
The discussed coefficient scaling methods stores the filtered value with the same resolution (bit size) as the input samples. This means that there is information lost after rescaling the accumulator value back to the initial bit size.

You can increase the resolution of the filter by increasing the bit size of the stored filter values. This effectively splits the scaling for the filter denominator (a-) coefficients into two parts:
- Keep one part of the scaling stored within the filtered values *y*.
- Use a sufficient number of bits to scale the coefficient to increase the resolution if the coefficient.

&rArr; **The total amount of the scaling has to be same as the scaling for the denominator coefficients!**

This concepts becomes clear when looking at the modified equation for the filter.
To keep things short, the equation for a PT1 filter is used. This means that the filter coefficients b<sub>1</sub>, b<sub>2</sub>, and a<sub>1</sub> are 0.
The filter equation with the split scaling for the y values is then:
-  y<sub>0</sub> = [(b<sub>0</sub> <b><< k</b>) x<sub>0</sub> + (a<sub>1</sub> <b><< k</b>) y<sub>1</sub> ] <b>>> k</b> 

By splitting **k** for the a-coefficients such that: <b> k = l + m </b>, then you can rewrite the equation:
-  y<sub>0</sub> = [(b<sub>0</sub> <b><< k</b>) x<sub>0</sub> + (a<sub>1</sub> <b><< l</b>) (y<sub>1</sub> <b><< m</b>)] <b>>> (l + m)</b> 
-  (y<sub>0</sub> <b> << m</b>) = [(b<sub>0</sub> <b><< k</b>) x<sub>0</sub> + (a<sub>1</sub> <b><< l</b>) (y<sub>1</sub> <b><< m</b>)] <b>>> l</b> 

The scaled y-values are stored with their extended size to increase the filter resolution. With those filter values <b>y<sub>i</sub>\* = y<sub>i</sub> << m</b>, the filter equation is:
-  <b>y<sub>0</sub>\*</b> = [(b<sub>0</sub> <b><< k</b>) x<sub>0</sub> + (a<sub>1</sub> <b><< l</b>) <b>y<sub>1</sub>\*</b>] <b>>> l</b> 

The actual filter value is obtained by shifting the internal y-value by **m**. Therefore, **m** effectively denotes the number of *extra bits* used for storing the filter calculations. The array data type for the filtered values has to be chosen to fit those extra bits. 

&rArr; In the current implementation the bit size is 32. Although this cannot be completely utilized, because the accumulator is also "just" 32 bit and could overflow when using the full bit range.
You still have to make sure that the sum of the bits of the a-coefficient and the y-value does **not exceed** 28 bits! (You could argue in the PT1 case, that there are only 2 additions. So the maximum bit size for one summand can be 30 bits instead of 28...)

You can see the effect of the split coefficient scaling for different numbers of extra bits on the previously discussed filter in the following plot:

![Figure 4](./Figures/PT1_SettledValues_ComparisonExtraBits.png)

This plot shows the deviation from the nominal step input compared to the actual settled value for different amplitudes of the input step. (Same idea as in *Figure 3*.) You can see that the performance for smaller input steps has improved by increasing the number of extra bits for the intermediate calculation results. 

But the accuracy for bigger step amplitudes decreases with more extra bits, because by increasing the bit size for the y-values you have to decrease the size of the a-coefficients, which effectively decreases their resolution. There comes a break even point where the increased resolution of the y-values is cancelled by the decreased resolution of the a-coefficients.

This effect can be seen in the next plot:

![Figure 5](./Figures/PT1_SettledValues_vs_ExtraBits_Step4000.png)

This plot compares the settled filter values for a step amplitude of *4000* to different numbers of extra bits. You can see the accuracy loss when the number of extra bits increases beyond 6. So the positive effect of the extra bits is not visible here inherently.

When selecting the optimum number of extra bits, you also have to consider the step response for small step amplitudes. The effect of this can be seen in the next plot:

![Figure 6](./Figures/PT1_SettledValues_vs_ExtraBits_Step200.png)

The step amplitude of this comparison is *200*. You can see that the use of extra bits increases the accuracy of the filter until the negative effect of the a-coefficients decreases the accuracy again.
The investigated filter has its best performance when using **4** extra bits for the y-values.

&rArr; This value will vary depending on the filter type and sample bit size!

One limitation of the accuracy of the filter implementation is also the limited size of the accumulator with 32 bits. The precision could be improved by using 64 bits here. But after all the filter library is intended to run on a 8-bit microcontroller. :sweat_smile:
So maybe there are better platforms for doing high performance DSP.