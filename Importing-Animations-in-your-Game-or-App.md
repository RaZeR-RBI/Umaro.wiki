# Step 1 - add the needed classes
Import the following files into your project:
* AnimationContainer.cs - this file contains the base container class
* AnimationData.cs - this file contains the AnimationInfo and FrameInfo classes
* At least one file parser (from the Formatters folder, like XMLFormatter.cs)

# Step 2 - create an animation container
Create an instance of AnimationContainer for each spritesheet you use.

# Step 3 - read the animation data files
Each formatter inherits the base abstract factory class named FileFormatter, which exposes two methods:
* void Write(string path, AnimationContainer data)
* void Read(string path, AnimationContainer target)

To read the animation data, use the Read method - it needs a path to a file and an AnimationContainer instance.

# Example code
```C#
    //Create an AnimationContainer
    AnimationContainer charAnims = new AnimationContainer();

    //Now load the corresponding file (we'll use the XMLFormatter here)
    XMLFormatter.Instance.Read("theCharacter.xml", charAnims);

    //Get the animation named "walk" from this container
    AnimationInfo walkAnim = charAnims["walk"];
```