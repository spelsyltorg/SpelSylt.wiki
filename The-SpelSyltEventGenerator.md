# What is the Event Generator

When creating a UI (link to UI info page to come) you have additional parameter that can be added to the elements.
`event` and `p1-3`. Accepted values for the p's is `string`, `int` and `float`.

When building your game the event generator will read your layouts file before actually commencing the build and create a Events.generated.h file in your project directory.

## What does this mean?

This means that all your events defined in the layout.xml will exist as actuall sendable and subscribeable events in your game code!