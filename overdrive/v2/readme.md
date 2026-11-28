> [!IMPORTANT]
> this is up-to-date for rev_e

this overdrive circuit is meant to be a "swiss-army" type of pedal
some parts are part of the **JHS Morning Glory** pedal

---

![front pcb](overdrive/v2/rev_e/images/rev_e_front_A.png)
![back pcb](overdrive/v2/rev_e/images/rev_e_back_A.png)

---

# power supply
- uses a `LM317` variable linear voltage regulator to regulate the voltage
- uses a `P-Channel MOSFET` reverse voltage protection circuit
- **filtering** for ripples
- adjustable final **VCC** voltage (`0-6v` as per `LM317` specification, can be pushed to around `7.7v` but can be unstable)


# input buffer
- has a 1MΩ input **impedance** 
- uses a `J201 N-Channel JFET` as a buffer (around **-1dB** gain)

---

# signal stages
## gain stage 1 (toggleable)
- has 4 *fixed* gain settings
	- 12dB
	- 18dB
	- 24dB
	- 30dB
- fixed **high-cut** frequency at **14.1kHz**[^1] slope

## gain stage 2
- two **high-cut** frequencies (toggleable)[^1]

|       | 100kΩ   | 200kΩ   | 500kΩ  | 1MΩ    |
| ----- | ------- | ------- | ------ | ------ |
| 47pF  | 33.8kHz | 16.9kHz | 6.8kHz | 3.4kHz |
| 100pF[^2] | 15.9kHz | 7.6kHz  | 3.2kHz | 1.6kHz |
| 147pF | 10.8kHz | 5.4kHz  | 2.2kHz | 1kHz   |
- toggleable **high-shelf** boost frequencies at **4.8kHz** (**+7dB** boost)
- toggleable **gain** range
	- max 25dB
	- max 46dB

> [!note]
> the final gains that can be achieved
> <table>
>   <thead>
>     <tr>
>       <th>Gain Stage 2 (dB)</th>
>       <th>Gain Stage 1 (dB)</th>
>       <th>Total Gain</th>
>     </tr>
>   </thead>
>   <tbody>
>     <tr>
>       <td rowspan="5">25</td>
>       <td>0</td>
>       <td>25</td>
>     </tr>
>     <tr>
>       <td>12</td>
>       <td>37</td>
>     </tr>
>     <tr>
>       <td>18</td>
>       <td>43</td>
>     </tr>
>     <tr>
>       <td>24</td>
>       <td>49</td>
>     </tr>
>     <tr>
>       <td>30</td>
>       <td>55</td>
>     </tr>
>     <tr>
>       <td rowspan="5">46</td>
>       <td>0</td>
>       <td>46</td>
>     </tr>
>     <tr>
>       <td>12</td>
>       <td>58</td>
>     </tr>
>     <tr>
>       <td>18</td>
>       <td>64</td>
>     </tr>
>     <tr>
>       <td>24</td>
>       <td>70</td>
>     </tr>
>     <tr>
>       <td>30</td>
>       <td>76</td>
>     </tr>
>   </tbody>
> </table>

## op-amp stage 3 (soft-clipping)
- **soft clipping** stage achieved using diodes (can be setup asymmetrically as each side of the wave has their own diode array)
	- Silicon (1N4148, single): ~0.6–1.0 V
	- Silicon (1N4148, two in series): ~1.2–2.0 V
	- Germanium (1N34A, single): ~0.2–0.4 V (up to 1.0 V max at 5 mA)
	- Germanium (1N34A, two in series): ~0.4–0.8 V (up to 2.0 V max at 5 mA)
	- Schottky (BAT85, single): ~0.15–0.45 V (up to 0.8 V max)
	- Schottky (BAT85, two in series): ~0.3–0.9 V (up to 1.6 V max)
- **unity** gain
- toggleable **high-cuts** 
	- no cuts
	- 7.9kHz
	- 15.9kHz

## sub-stage 3.1 (hard-clipping)
- toggleable **hard-clipping** stage with the same diode array

## stage 4 (tone)
- high-pass tone (15.9Hz - 1.3kHz)[^1] 
- low-pass tone (1.5kHz - 23.4kHz)[^1][^3]

## stage 5 (dry-wet blend)
- the wet and dry signals can be blended
	- the dry signal's **gain** can be adjusted from -∞dB - 40dB

## stage 6 (output buffer)
- unity gain opamp buffer
- 0Ω - 10kΩ output impedance 

[^1]: all of the RC filter slopes are **6dB/per oct.**
[^2]: this can be achieved by omitting C15 (C15 is a fixed capacitor that acts as a variable high-cut, the cutoff decreases as the gain increases)
[^3]: C10 can be omitted to remove some low-pass filtering (allowing for high-end)
