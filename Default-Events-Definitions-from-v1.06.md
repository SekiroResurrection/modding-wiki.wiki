This is a list of all the events, so far, that we know how they work and what they do. For the purpose of simplicity we aim to mainly discuss the events in common_func.emevd and some of the major world changing events. 

This list will only contain the events from the vanilla version of Sekiro to act as a guide to a more general audience.

## common_func.emevd
1. **20005820** : This event is used to setup fog-walls for bosses and mini bosses. 
   * _X0_4_ : Dummy Trigger flag for the fog-wall. This can be any unused non-zero flag that is always _OFF_
   * _X4_4_ : Entity ID of the fog-wall object obtained from map studio. Please ensure that the fog-wall has all collision groups set to 0.
   * _X8_4_ : SFX ID which is either 11, or 12. (needs to be tested on which number to choose)
   * _12_4_ : Actual Trigger flag for the fog-wall. If the flag is _ON_, fog-wall will be activated. If the flag is _OFF_ the fog-wall will be de-activated.