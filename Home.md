Welcome to the GameDesignPatterns wiki!

1#. Command
- [ ] Create the command.cs which does not derive from Monobheavior. 
Instead, this is an abstract class of its own which other parts of the command.cs will derive from. The class command has its own abstract method called Execute which takes in the Animator called anim. This is the first time I've ever seen a declaration made this way. I wonder what it is about this design pattern that will end up requiring this to be instantiated this way.
The next thing we do in the Command.cs is create another class called PerformJump which derives from our original Command class. Again this is all a fairly new way of developing functions for me. I’ve read about the methods before and seen examples, but it’s going to be interesting to actually make it function. In PerformJump, I call an override to the Execute method, and have that set the anim trigger to “isJumping”
Then there’s a third DoNothing command which does nothing but calls the Execute method again.

Now we’re making the InputHandler.cs. The goal here is to avoid having to use Update a million times all over the place for one or two simple functions, such as control functionality. So InputHandler IS a monobehavior and it will be looking for the GameObject actor in the inspector to be filled out. In this example we set our inputs as 3 new Command types which we call keys Q,W, and E. We’re able to instantiate these Commands with the methods we created in Command easily, but just giving them the value of those commands. We want Q to be equal to PerformJump, while W and E can just DoNothing. 
We of course require the Animator reference in order to pass it in to the publically accessible Execute function. Instantiate it, this time the way that we’re used to seeing. With our GameObject serving as the accessor to GetComponent<Animator>
Then Update takes on the task of reading the inputs, and executing the appropriate animation. Which is only possible once a GameObject in the Hierarchy, which we’ll call InputHandler, has the script attached to it.

Adding this script: 
`Camera.main.GetComponent<CameraFollow360>().player = actor.transform;`
Is a reminder that any script’s properties can be accessed and set in code by accessing the game object the script is attached to.


Flyweight
The way flyweight was explained was by checking out the memory profiler while creating a lovely voxel terrain while using a single instance of a cube vs a cube prefab. This is an example of what flyweight does.
Video Definition of flyweight: bundles up the data for
any particular thing and kind of take it out of any code you've got attached to your actual prefab so in a way it makes your prefabs an awful lot lighter than they normally would be. The goal for the end of this video will be to have a “plant data” come up in the little box when you click on the plant. 
So we looked at the Canvas in the hierarchy which has the Set Plant Info script. It doesn’t do anything yet, but it’s important to familiarize with it for later. 

We’re making a new PlantData script which inherits from the :ScriptableObject 
Once you save the PlantData script after adding the CreateAssetMenu parameters with all the necessary information, that’s it! Unity will automatically add this scriptable object to the menu.
The third script created now is called Plant.cs. Check it out sometime.


