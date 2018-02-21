# Hi there modder,
Got setup and are ready and on fire to smash that keyboard like you've never done before?<br>
We got good news for you, you don't have to.<br>
We've made sure its as easy as possible to create mods!<br>
<br>
First you open whatever IDE you have installed. (I do **NOT** recommend Notepad++.exe).<br>
You create a new C# Class Liberary project since we want our output to be a .dll file.<br>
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
        public I_Do_not_know_da_wae() : base("{YOUR MOD NAME HERE}","{YOUR MOD DESCRIPTION HERE}","{YOUR VERSION HERE}")
        {
            //Only assign variables here. doing mod related things meight result in errors!
        }
        protected override void onLoad()
        {
            //Do shit here
            ModLoader.mainConsole.log("Hello world", "My Cool Log Tag");
        }

        protected override void onUnload()
        {
            //Not in use atm. will never be calld. dont worry
        }
    }
}
```
Now you compile your awesome mod.<br>
You place it in %your game directory%/%sfs name% data/SFSML/mods/normal/<br>
Restart the game and look how good your dev skills are!!<br>
-> [Tutorial two: Adding a config.](https://github.com/JMteam09/SFSModLoader/wiki/Tutorial-two:-Adding-a-config.)