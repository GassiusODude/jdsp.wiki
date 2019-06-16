# Filter Design
| Filter Design Method | Implemented | Reference | Verification |
| --- | --- | --- | --- |
| Bartlett | True | [FIR Wiki](https://en.wikipedia.org/wiki/Finite_impulse_response), [Window Wiki](https://en.wikipedia.org/wiki/Window_function) | scipy.signal.firwin |
| Blackman| | [FIR Wiki](https://en.wikipedia.org/wiki/Finite_impulse_response), [Window Wiki](https://en.wikipedia.org/wiki/Window_function) |  |
| Blackman-Harris | | [FIR Wiki](https://en.wikipedia.org/wiki/Finite_impulse_response), [Window Wiki](https://en.wikipedia.org/wiki/Window_function) |  |
| Blackman-Nuttall | | [FIR Wiki](https://en.wikipedia.org/wiki/Finite_impulse_response), [Window Wiki](https://en.wikipedia.org/wiki/Window_function) |  |
| Hamming | True | [FIR Wiki](https://en.wikipedia.org/wiki/Finite_impulse_response), [Window Wiki](https://en.wikipedia.org/wiki/Window_function) | scipy.signal.firwin |
| Hann | True | [FIR Wiki](https://en.wikipedia.org/wiki/Finite_impulse_response), [Window Wiki](https://en.wikipedia.org/wiki/Window_function) | scipy.signal.firwin |
| Moving Average | True | [FIR Wiki](https://en.wikipedia.org/wiki/Finite_impulse_response) | |
| Nuttall | | [FIR Wiki](https://en.wikipedia.org/wiki/Finite_impulse_response), [Window Wiki](https://en.wikipedia.org/wiki/Window_function) |  |
| Parzen | | [FIR Wiki](https://en.wikipedia.org/wiki/Finite_impulse_response), [Window Wiki](https://en.wikipedia.org/wiki/Window_function) |  |
| Root Raised Cosine | True | [RRC Wiki](https://en.wikipedia.org/wiki/Root-raised-cosine_filter) | |

# Filter
The filter function is implemented as a convolution.  The FilterD and FilterF objects track the previous input and is ready for streaming operation.

| Filter taps | Throughput |
| --- | --- |
| 11 | 4.2 Msps |
| 101 | 0.8 Msps |
