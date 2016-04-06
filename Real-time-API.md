# The problem

Media artists work with real-time sensory signals all the time. However, few artists really "know their signals" and how to extract high-level informations from them (such as debouncing, smoothing, normalizing, detecting peaks and regularities). There currently does not exist any simple, widely-adoptable way to do this.

Consider the following case of learning how to work with a simple photoresistor sensor plugged into an Arduino board on analog pin 0. The code reads as follow:
```
int value = analogRead(0);
```

The value read is the raw 10-bits value returned by the ADC and thus reads as an integer between 0 and 1023. But how is that really useful for an artist who wants to use this value creatively. For example, what if one wants to react to a flash of light? Well, one solution is to look at the kind of values we get and set a threshold. For example:
```
if (value > 607)
  // do something
```
Nice. But there are many problems with this. First, while it might work under certain light conditions, it will likely stop working if these conditions change, forcing us to make adjustments by hand to the threshold value. Second, and perhaps more importantly, this piece of code does not really expressed what we are after. We don't want to know of the light is above "607": what we really want to know is whether it is significantly above average.

What this example shows is that the way we are teaching and learning about sensor data is ineffective for creative applications. Raw digital data lacks expressiveness. Furthermore, it makes interoperability difficult, often even within a certain environment.

Continuing with our example, consider how one would take the input value and directly reroute it to an analog (PWM) output on pin 3:
```
analogWrite(3, value / 4);
```

Why do we need to perform that division by 4? That's because while the ADC gives us 10-bit values, the PWM only supports 8-bits. But again, why is this important to know for an artist? And what exactly does it have to do with our artistic intention, which is just to reroute the signal.

These cases are true not only for Arduino, but for most softwares, languages and platforms used by artists, such as Max/MSP, Processing, or Python. And while there certainly exist tools for some of them to process data better (such as signal processing libraries), these tools are often intended for either music practitioners or scientists. Furthermore, there lacks a common, cross-platform approach on how to "deal with data".
