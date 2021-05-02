Although Reheat is focused on a PC release, we've decided to focus our attention on controller support (specifically the Xbox One controller) as they allow for a more immersive and streamlined experience, especially given that we're heavily focusing on the "twin-stick shooter" genre. This doesn't mean that we're not supporting keyboard and mouse though, as keyboard and mouse will likely be the main input device on PC, however it will mean they'll have a more limited experience as they won't experience haptic feedback (discussed below), nor will they have the same level of control as a controller. The mouse can replicate the control of a joystick to an acceptable degree, however users only have one and would require the keyboard for movement (the mouse would be used for aiming for better precision).

Below is the controller layout for the Xbox One controller (applicable for most controllers though).
![](https://raw.githubusercontent.com/JarrydWorland/2021_Capstone_GP2_Team/wiki-images/Non-Unity%20Files/xbox-one-controller-layout.jpg)

# Haptic Feedback
Haptic feedback is an important aspect of controllers that we will be utilising where we can. Some triggers of haptic feedback that we have considered are shooting, taking damage, and terrain.

# Technical Implementation
In order to have a scalable and extensible movement system, we opted to use Unity's recent reimplementation of their input system. This system allows for the easy addition of new input devices through a graphical interface that allows for the mapping of inputs from controllers, keyboard, mice, etc. to pre-defined movements such as up, down, hatswitch, etc. (as seen below).

![](https://raw.githubusercontent.com/JarrydWorland/2021_Capstone_GP2_Team/wiki-images/Non-Unity%20Files/unity-new-input-system-editor.png)

To receive / parse these inputs, we opted to use the "invoke unity events" method which allows us to explicity state which method each event will invoke (as seen below).

![](https://raw.githubusercontent.com/JarrydWorland/2021_Capstone_GP2_Team/wiki-images/Non-Unity%20Files/unity-new-input-system-component.png)

![](https://raw.githubusercontent.com/JarrydWorland/2021_Capstone_GP2_Team/wiki-images/Non-Unity%20Files/unity-new-input-system-event.png)