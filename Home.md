Welcome to the flashmeter wiki!
# Configuration
For the moment, access to the configuration is done using a dedicated button, modification has to be validated using a 'ok' button and navigation is done using 4 directional buttons. It might change in the future, except if I can find a small footprint directional keyboard. A rotary encoder might be prefered to simplify the design.

Dimensions of the screen: 135x240px

* EV for ISO 100 is calculated using (log10(luxValue) - log10(2.5)) / log10(2);
* EV for ISO 200 = EV for ISO 100 + 1
* Couple aperture/speed is retrieved from an array of value using EV calculated for the current sensitivity.

# In progress
The project is being built step by step.
* For now, preferred aperture can be changed, corresponding speed is shown for measured light.
* The array of couple aperture/speed needs to be completed.

# PIN mapping
* UP : 32
* DOWN : 12
* LEFT : 15
* RIGHT: ?
* MIDDLE : 13
* SET : GND



![](https://github.com/cboutelier/flashmeter/blob/621745295e89eb640e268e67a81efc6a8f370574/img/IMG_20210310_110802.jpg)