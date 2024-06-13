Welcome to the OpenXcom Lua wiki!

It's been a long time coming, but at long last there is a version of OpenXcom which allows you to build mods using a language that is well documented, supported, and understood by many mod developers. This is not a dig at the existing script framework(y-script), which I think has been well used and has stood up to the test of time, but it does make adding new features and experiences more streamlined by having a unified API through a well known scripting system. Before we begin, I want to take a moment to thank all the contributors of the classic [OpenXcom project](https://github.com/OpenXcom/OpenXcom), as well as the developers who have contributed to [OpenXcom:Extended](https://github.com/MeridianOXC/OpenXcom), and [OpenXcom:Brutal AI](https://github.com/Xilmi/OpenXcom). Without their continued development and support, this project would not exist!

This version of OpenXcom enables Lua to allow a modder to influence in-game objects in real time. The main goal is to enable new experiences through the classic interface we all know and love. We have a [roadmap](https://github.com/ken-noland/OpenXcom/wiki/Roadmap) of sorts, which details what we aim to achieve, but contributions are always welcome. We do have plans for nightly builds and release tags, but this project is too early and we currently do not have any public releases. No official builds exist... yet.

Before you begin, it would be worth cloning and building the project yourself. Please check out our handy build guide for more information on that.

There's a quick start guide for modders, which should get you up and running fairly quickly. 

So let's take a moment to talk about goals. My goal, as stated previously, is just to enable mod developers to make custom experiences using a unified API. We are not trying to take over development of OpenXcom, we are not trying to rip out y-script and replace it with Lua, and we are going to try to keep things as backward compatible as possible, meaning old mods should still work, and new mods can leverage older systems mixed with Lua just fine. This may change in the future, but it's a good starting point.
