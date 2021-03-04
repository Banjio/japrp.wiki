# Getting meta data from an url to display the current song playing

## What do we need

* We need to get the data as string &Rightarrow; Implement in audio backend
   * Different protocols must be supported: ICY, Shoutcast
   * Currently we only support ICY 

* Text label in UI  
* Periodic Updates on text label, only if player is active &Rightarrow; Player is active flag 
* Player is active True, when play is clicked in search event and false if stopped or at start  
