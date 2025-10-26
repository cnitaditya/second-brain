# LAB 01 (PREP)
My first task was to install and setup audacity. The installation process was very smooth. Then, I had to record myself clapping once per second for five seconds.

![[p309_clapping_waveform.png]]

My microphone was barely picking up sound. I could not clap harder than that. Luckily, we will be using a sound card to digitise the noise signals, so I don't think my microphone will play a role.

---

The second task was just to familiarise myself with the "PowerSpectraPHYS309" notebook. I imported the relevant libraries and began varying parameters that generated signals with noise.

Setting the noise power density to $0.001$, I found that the smallest rms for which I could clearly see the sine wave was $\text{rms}_{\text{min}} =50$. Below is the signal I observed:

![[p309_50rms_noise_signal.png]]

For comparison, below is the signal where the sine wave is a factor of two smaller in amplitude ($\text{rms}\approx 25$), and therefore not quite visible.

![[p309_25rms_noise_signal.png]]

I just found the one with $25$ rms to be a lot more jagged and spiky all the way through, whereas with $50$ rms, I only found that behaviour near the peaks.

# LAB 01

## Qualitative Exploration!
I'm going to start by familiarising myself with the equipment in front of me. I am classifying them into two categories: scary and not scary.
### Oscilloscope, Function Generator, and Multimeter
#### DS1102C Oscilloscope:
Basically shows the input wave and does some measurements.
- *Connections:* At first I did not know how to connect it to the function generator (FG). Turns out it's just a BNC to BNC connection from the FG to the scope. Now I can reliably get readings from the function generator.
- *Triggering:* Triggering allows the input wave to have a set reference. This way, if I adjust parameters such as frequency and amplitude, I visually see what changed!
- When trying find the uncertainty in these measurements, I realised I needed the user manual or some sort of data sheet for this equipment. I am sensing this will be a common theme with instruments in this lab.
- *Making simple measurements:* To measure stuff, I click measure, and then select the relevant measurement. Lots of options
#### SFG2110 Function generator
Generates the wave!
- Many buttons on this device. But my intuition tells me that we just need to how to adjust amplitude and frequency.
- *Amplitude knob:* Using the oscilloscope, I found that sinusoid can go up to $1.10\,\mathrm{V}$ in amplitude ($V_{\text{pp}}\approx2.24\,\mathrm{V}$). Turns out, this is wrong. I measured again at a later time and found rms hits a max of $V_{\text{rms}}\approx 7.43 \,\mathrm{V}$.
- *Frequency knob:* Goes up to a pretty high frequency, but before lab started, I was told that we work in kilo-hertz range. So, I think it is fine just to know how to adjust the frequency.
#### DM3051 Multimeter
More accurate readings?
- The standard AC and DC buttons are used.
- To measure AC current, plug in the bottom right(most) two ports; for voltage, we use the top right(most) ports.

Those are the basic equipment that I have re-familiarised myself with. Now I move to the more intimidating equipment.

### Intimidating Equipment
#### Amplifier
Starting simple, I plugged in my FG to my amplifier and observed the output.

![[Pasted image 20250909170720.png]]

- I first got a square wave. But I put a sine wave in... 
	- My thinking is that it is hitting the upper bound on the output. So I need to lower my input amplitude. However, doing so still did not work.
	- I then adjusted the frequency knob and found that I get back the expected (amplified) sinusoid at a frequency of $100\,\mathrm{kHz}$. As explained by Dr. Folk, the amplifier introduces minimal noise at the cost of the gain's frequency dependence.

> [!danger] Question
> How does the amplifier's gain vary with frequency?

So, through observation, I can see that at lower frequencies, the gain of the amplifier is larger. I feel like for now, I am going to assume that the behaviour is roughly
$$
\text{gain} \propto (\text{freq})^{-1}\,.
$$
Whether it is linear, quadratic, exponential is a problem for a later day. I tried to gauge at  which frequency I get the clipping and found that it occurs at roughly $50\,\mathrm{kHz}$ for the lowest voltage on the function generator.

To understand the frequency dependence, I could either find the gain of a given voltage at different frequencies, or look at the data sheet. Figuring out this behaviour seems like a manufacturers job, so I will probably look there first.

- Turns out that these amplifiers don't have serial numbers on them, so, I can't find a data sheet on this. Instead, I will have to experiment and characterise this behaviour myself.

I feel like understanding this behaviour will take a while, so for now, I'm probably going to prioritise familiarising myself with equipment.

#### Sound Card
I first had to figure out how to get my function into the sound card. To do so, I used the breadboard.

![[Pasted image 20250909170413.png]]


> [!danger] Troubleshooting
> For this part, I initially kept my input voltage at $8.3 \,\mathrm{mV}$ at $100\,\mathrm{kHz}$. But, when I removed the connection from the multimeter, I saw that the reading stayed the same.
> 
> ---
> Just to be sure, I got an independent measurement from my oscilloscope and got a wildly different reading. Hence, I tried to use a higher voltage that the multimeter and scope agree on.
> 
> I asked the TA, and he suggested that I use a T-connector so that I can read from both my scope and multimeter at once. From here, I found that the multimeter reads out rms readings and my scope was reading peak to peak. So, for them to agree, I started measuring rms on my scope.








