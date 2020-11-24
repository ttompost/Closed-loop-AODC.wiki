**[MicroManager](https://micro-manager.org)**:


_Used for hardware control._ We couple our sCMOS Hamamatsu ORCA-Flash2.8 camera with MicroManager and perform fluorescence imaging. MicroManager has scripting option which gives the user the power to further extend its capabilities. For purpose of the closed-loop experiment, we have constructed a script for fast image acquisition and simultaneous communication between MicroManager and image analysis software (see CaImAn below).

**[CaImAn](https://caiman.readthedocs.io/en/master/Overview.html)**: 


_Toolbox for processing recordings obtained with calcium or voltage imaging._ One of its algorithms, namely OnACID, performs powerful online analysis of streaming fluorescence imaging data. This feature is implemented in our protocol as an extension to the MicroManager imaging script. OnACID extracts fluorescence trace from a detected neuron in a streaming fashion by analysing data frame-by-frame, during the ongoing acquisition. Ideally, it would output inferred fluorescence values as they are being acquired, however, we are waiting for such an update from its developers.

**[StdpC](https://sourceforge.net/projects/stdpc/)**: 


_Dynamic clamp software used for modelling of artificial synaptic response._ We use StdpC in all-optical setup to modulate optogenetic signal used for photostimulation. The StdpC should take streaming data points computed by OnACID (see CaImAn above) as its input, model the synaptic conductance and use the simulated synaptic response to affect light intensity used for optogenetic photostimulation.

The software triad should interact in sequence according to the designed protocol (Figure 1).

[url=https://ibb.co/tMhS2QS][img]https://i.ibb.co/bg3xvQx/protocol.png[/img][/url]

[url=https://imgbb.com/]private com hd[/url]
