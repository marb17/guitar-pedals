this overdrive circuit is meant to be a "swiss-army" type of pedal

---

# power supply
- uses a `LM317` variable voltage regulator to set the voltage as needed
- uses a `P-Channel MOSFET` reverse voltage protection circuit
- some filtering for ripples

---

# main circuit
- uses a jfet buffer for the input, biases the signal to vref (half of vcc)

> [!info] gain stages
> a first fixed toggleable gain stage (~27dB of gain)
> second stage is variable from 1.6 - 46.6dB of gain (can be reduced using a parallel resistor with the potentiometer to limit it to 26dB)
> max gain is 74.57dB

> [!info] clipping
> this pedal has a soft and hard clipper
> uses 5 different types of diodes (silicone, germanium, zener, led and schottky)


- it incorporates the high-cut from the `jhs morning glory`
- has a low cut aswell
- TODO: add a dry/wet mix
