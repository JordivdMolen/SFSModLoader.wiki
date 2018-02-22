# Hi there modder,
Got setup and are ready and on fire to smash that keyboard like you've never done before?<br>
We got good news for you, you don't have to.<br>
We've made sure it's as easy as possible to create mods!<br>
<br>
First you open your preferred IDE. (Notepad++ is **NOT** an IDE. It is a text editor.).<br>
You create a new C# Class Library project since we want our output to be a .dll file.<br>
Then you import UnityEngine.dll and Assembly-CSharp.dll.<br>
When you got your first class in it should/could look like this:<br>

```csharp
	using System;
	using System.Collections.Generic;
	using System.Linq;
	using System.Text;

	namespace TestMod1
	{
		class I_Do_not_know_da_wae
		{
		}
	}
```
<i>It doesn't? Well then don't use Notepad++ for F*** sakes!<br>
We have been so nice to create a MyMod class for you to setup a good template.<br>
So you change your **main** class to this:<br>
```csharp
using SFSML;
using SFSML.Attributes;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace TestMod1
{
    [MyModEntryPoint] //This tells the modloader this is the class that implements MyMod and is your main class
    class I_Do_not_know_da_wae : MyMod
    {
        public I_Do_not_know_da_wae() : base("{MOD NAME}","{MOD DESCRIPTION}","{MOD VERSION}")
        {
            //Only assign variables here. Doing mod related things might result in errors!
        }
        protected override void onLoad()
        {
            //Do shit here
            ModLoader.mainConsole.log("Hello world", "My Cool Log Tag");
        }

        protected override void onUnload()
        {
            //Not in use at the moment. Will never be called. Don't worry
        }
    }
}
```
Now you compile your awesome mod.<br>
You place it in %your game directory%/%sfs name% data/SFSML/mods/normal/<br>
Restart the game and look how good your dev skills are!!<br>
-> [Tutorial two: Adding a config.](https://github.com/JMteam09/SFSModLoader/wiki/Tutorial-two:-Adding-a-config.)