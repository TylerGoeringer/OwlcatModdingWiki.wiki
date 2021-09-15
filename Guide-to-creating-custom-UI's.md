## Intro
This guide will go over the basics to creating a UI within Pathfinder: Wrath of the Righteous. This method can be used in Kingmaker as well though there are minor differences. It will detail on how to use Unity to layout the UI and how to reuse parts of the UI in game. A custom UI is usually a mixture of both.
## Basics of UI in Unity
In Unity's UI everything revolves around `RectTransforms` and `Components`. Transforms generally have a parent and children transforms. Transforms can be thought of as a canvas where you will draw your elements such as buttons, text, etc. Components are scripts that tell the transform how to act such as filling the transform with content, dictating layouts, etc. This tutorial will go over the basics on how to create a simple UI in WotR. More advanced tutorials on how Unity UIs function elsewhere. Unity 2019.4.26f1 is required for this tutorial
### Unity Editor
1. Create a new unity project, ensure that it is set to 2019.4.26f1.
2. 


