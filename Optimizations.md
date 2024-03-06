# Optimizations

Existing optimziations are focused on improving the algorithm performance by improving speed and are not mutually exclusive (Several can be used simultaneously).

## `FFT_SPEED_OVER_PRECISION`

Replaces most divisions in the code, instead using a multiplication by a reciprocal value. This is faster but prone to precision errors caused by the binary representation of decimal values.

### Usage

When including the library, add `#define FFT_SPEED_OVER_PRECISION` before `#include <arduinoFFT.h>`

## `FFT_SQRT_APPROXIMATION`

Uses a square root approximation based on the "Quake 3 fast inverse square root" instead of calling the sqrt() function. More information [here](https://en.wikipedia.org/wiki/Methods_of_computing_square_roots#Iterative_methods_for_reciprocal_square_roots)

### Usage

When including the library, add `#define FFT_SQRT_APPROXIMATION` before `#include <arduinoFFT.h>`

## `USE_AVR_PROGMEM`

Stores factors for the FFT computation along with the program instead of computing them as required. Only has effect on **AVR** architecture devices.

### Usage

When including the library, add `#define USE_AVR_PROGMEM` before `#include <arduinoFFT.h>`
