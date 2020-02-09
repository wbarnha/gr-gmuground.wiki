# Layout
TBD

# Hardware Selection
TBD

# Link Budget Analysis
TBD

# Implementation

### Line loss
When we performed a loopback test from the Communications and Networking Laboratory (CNL) to the roof, and back to the CNL, we transmitted a signal of -5.09 dBm in strength. The following values were obtained via a spectrum analyzer:

| Frequency (Mhz) | Loopback 1,2 (dBm) | Loopback 3,4 (dBm) | Loopback 5,6 (dBm) |
|-----------------|--------------------|--------------------|--------------------|
| 100             | -13.34             | -12.41             | -12.73             |
| 146             | -13.78             | -13.14             | -13.01             |
| 160             | -13.77             | -13.74             | -13.28             |
| 440             | -18.91             | -18.08             | -17.73             |

Overall, the line loss in a loopback test is roughly 8 dBm in our intended operating frequency of 146 MHz. Thus, we approximate our connection directly from the roof-mounted antenna to the CNL to be roughly 4 dBm, which is close to the value estimated in our link budget (3.8 dBm).