# Timelines
Timelines run a sequence of events that can execute different functions depending on the child nodes
(not to be confused with the [Dialogic 2 Timeline](https://docs.dialogic.pro/classes/class_dialogictimeline.html))

The Timeline activates in sequence node after node, looping though the child nodes one at a time, you can manipulate the execution of the timeline by changing the default sequence pause variable, or using a timer node to be more specific

***
## Adding a Timeline to the scene
Timeline handlers are a class node, easiest way to add them is to search for "TimelineHandler" in the Create New Node Menu

<img width="536" height="468" alt="image" src="https://github.com/user-attachments/assets/e28863f1-7cab-4715-ab43-c52bb0e7b236" />

***
## Events
After adding a timeline, you can create a sequence by adding child nodes to the Timeline, 

You can find some example sequence scripts under the sequence components in the scripts section.

<img width="393" height="546" alt="image" src="https://github.com/user-attachments/assets/2224597a-243a-4ce9-a441-4493af82f1f5" />



Built in Nodes that don't require a sequence script are
* AudioStreamPlayback - plays an audio file when the timeline reaches the node
* Timer - pauses the timeline execution by however the time is set


***
## Activating sequences
time line handlers have a function called `activate()`, this function activates the timeline sequence and it's up to you how to call it.

You can use an interact trigger in the same way as an Area2D, this activates a timeline when interacted with (pressing down)

You can set a timeline to activate when the scene begins by setting `Global.sequence_call` to the timeline nodes name, this will call the earliest node that matches the name and reset the variable (it doesn't reset until the variable's overwritten otherwise)

In the stage handler you can set what timeline to execute when the scene starts.

***
## Dialogic interactions
When a timeline manager activates a dialogic timeline it will hook the signal calls into the `_on_dialogic_signal()` function
You can write your own dialogic call but the only default value that can be passed in the signal is "continue_timeline" which will advance the timeline sequence by 1 step if the sequence is set to pause when a Dialogic Timeline is triggered.