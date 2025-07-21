> Disclaimer: This is example software documentation and help content on GitHub Wiki for Dago's technical writing portfolio. I am not affiliated with Twine in any way. This is for example purposes only. Content in this guide may be incorrect or outdated as of July 17, 2025. 

# Table of Contents
1. [What is Twine?](https://github.com/diagtex/MyFirstProject/wiki/Twine-%3A-A-Quick-Start-Guide/_edit#what-is-twine)
2. [How to Download and Install Twine ](https://github.com/diagtex/MyFirstProject/wiki/Twine-%3A-A-Quick-Start-Guide/_edit#how-to-download-and-install-twine)
3. [How to Use twine](https://github.com/diagtex/MyFirstProject/wiki/Twine-%3A-A-Quick-Start-Guide/_edit#how-to-use-twine)
4. [Visual Installation Guide](https://github.com/diagtex/MyFirstProject/wiki/Twine-%3A-A-Quick-Start-Guide/_edit#visual-guide) 

# Overview

## What is Twine?
Twine is an open-source tool for telling interactive, nonlinear stories. It can be used in either a Desktop application (required download and installation) or via your devices web browser.

From The Twine Website...  
> _Twine is an open-source tool for telling interactive, nonlinear stories._
> _You don't need to write any code to create a simple story with Twine, but you can extend your stories with variables, conditional logic, images, CSS, and JavaScript when you're ready._

> _Twine publishes directly to HTML, so you can post your work nearly anywhere. Anything you create with it is completely free to use any way you like, including for commercial purposes._

## How to Download and Install Twine  
> Additional information available on [Twines Installation Guide](https://twinery.org/reference/en/getting-started/installing.html) 
1. Head to: [Twine](https://twinery.org/)
2. Click on the "Download Desktop app", or "Use in your Browser"
<img width="536" height="74" alt="image" src="https://github.com/user-attachments/assets/ac5a2d69-8b19-4a1a-bb64-7797f1a88e77" />  

3. _Browsers_, you will be given a few messages then launched directly into the story editor. 
> Launching in your browser will not require an installation,  

4. _Desktop App_, You will be taken to the Twine GitHub. Select the installer for your device  
<img width="919" height="515" alt="image" src="https://github.com/user-attachments/assets/14171087-3848-430c-8293-e27e90baec3b" />
  
5. Go through the remaining installation prompts...
<img width="749" height="582" alt="image" src="https://github.com/user-attachments/assets/98a2f251-73aa-496c-bcbc-d678ab53c9da" />

* Select if this will be for you or any user on the device
* Select your installation location (default: _C:\Program Files\Twine_)

> You can see more on the installation prompts below, in our [Visual Guide Section](https://github.com/diagtex/MyFirstProject/wiki/Twine-%3A-A-Quick-Start-Guide/_edit#examples).


### _Difference Between the Desktop App and Browser versions_

| Version | Description | 
--- | ---
| Desktop App | Installed to your device, progress is saved locally |\
| Browser | No need to download or use an account, Progress is stored in your browsers Cache Data. Clearing your browser data will DELETE all progress.|  

<details>
<img width="996" height="547" alt="image" src="https://github.com/user-attachments/assets/5dd10a7f-603f-4f56-9aa0-5ed6f1f4f133" />
</details>

## How to Use twine

[What Is Twine Good At?](https://twinery.org/reference/en/#what-is-twine-good-at)
* Text-based storytelling. Twine is very text-focused, though you can use images, sound, and video.

* Branching narratives. Twine's user interface is designed to make it easy to visualize the flow through branches of a narrative.

* Web-based publishing. Twine publishes to HTML files which can be uploaded on any web hosting service or shared privately. People can play the things you make without installing any extra software.

[What Is Twine Bad At?](https://twinery.org/reference/en/#what-is-twine-bad-at)
This is especially difficult to define, because authors are so ingenious and constantly push at the boundaries of what is possible. Because Twine is deeply enmeshed with the web platform, anything that can be done in a browser can be done with Twine--but you might be better-served using a different tool.

* Heavy use of multimedia. It's possible to incorporate images, sound, and video into the things you create with Twine, but the workflow can feel awkward, especially if you are using lots of multimedia assets. You might be happier using a tool like [Ren'Py](https://www.renpy.org/).

* Online and multiplayer play. There have been experiments with making Twine games that are playable by multiple people simultaneously, but doing so requires a good deal of programming knowledge. There have not been many modern successors to the [MUD](https://en.wikipedia.org/wiki/MUD) model, but [Seltani](http://seltani.net/) is one.

Works that involve a world model, or that use interaction models other than clicking links, like a text parser or a graphical world. [Inform](http://inform7.com/) or [Bitsy](http://www.bitsy.org/), for example, might be better fits for these.

### Getting Started:  
> You can also visit the [Tine Cookbook](https://twinery.org/cookbook/) or the [Twine Reference Guide](https://twinery.org/reference/en/index.html) for more information. 

<img width="622" height="167" alt="image" src="https://github.com/user-attachments/assets/10cdddd6-3607-4d83-89b0-fd8bfd9665f5" />

* [The Top Toolbar](https://twinery.org/reference/en/getting-started/getting-around.html#the-top-toolbar)
There's a toolbar that sits at the top of the screen no matter where you are in Twine. It's split into labelled tabs. The active tab has a blue border beneath the label.

> In general, when you're using Twine, you'll select items below the top toolbar, then use buttons in the toolbar to perform an action on them.

* [The Back Button](https://twinery.org/reference/en/getting-started/getting-around.html#the-back-button)
In most parts of Twine, there is a Back button nestled in one corner of the top toolbar. It's blue to help it stand out. This button works like a back button in a web browser. If you've navigated between different screens in Twine, it will take you back to the screen you were last in.

* The Back button isn't present in the [Story Library screen](https://twinery.org/reference/en/story-library) because it's Twine's equivalent of a home page.

* [The Help Button](https://twinery.org/reference/en/getting-started/getting-around.html#the-help-button)
You'll find a Help button on the opposite side of where the Back button resides. This opens this guide in your web browser.

* [The Twine Toolbar Tab](https://twinery.org/reference/en/getting-started/getting-around.html#the-twine-toolbar-tab)
No matter where you are in Twine, there will be a tab at the end of the top toolbar labeled Twine. This tab contains actions related to Twine itself.

1. Preferences opens the [Preferences dialog](https://twinery.org/reference/en/preferences), where you can customize how Twine works.
2. Story Formats takes you to the [Story Formats](https://twinery.org/reference/en/story-formats) screen, where you can manage story formats installed in your version of Twine.
3. About Twine opens a dialog showing the version of Twine you're using and a list of people who have contributed to Twine.
4. Report a Bug takes you to Twine's source code repository, where you can report a bug or suggest an improvement to the application.

* [Dialogs](https://twinery.org/reference/en/getting-started/getting-around.html#dialogs)
Certain actions in Twine will open dialog boxes along one side of the screen with more detail about a particular action. For example, editing a passage will open a dialog box with the passage text.  

<img width="1022" height="656" alt="image" src="https://github.com/user-attachments/assets/83840ea2-4e81-467d-bedc-57bff8760638" />

Dialog boxes have a few controls in their title bar:

1. An x button in their corner that closes the dialog.
2. A chevron (›) button on the opposite side that collapses the dialog so that only its title bar is visible.
3. Some dialogs have a maximize button beside their close button which allows a dialog to fill the available space. To restore a maximized dialog's original size, use the maximize button again. Only one dialog can be maximized at a time.  

You can have as many dialogs open as you have room onscreen for. Right now, the order of dialogs can't be changed, nor can their position onscreen be changed. The width of dialogs can be changed in [preferences](https://twinery.org/reference/en/preferences).

### Updating Twine:
[Browser Twine](https://twinery.org/reference/en/getting-started/updating.html#browser-twine)
Browser Twine is updated when there's a new release, so there's no work for you to do to stay up-to-date. 
> If you need to use an older version, go to https://twinery.org/[version number]. That is, to use 2.3.13, go to https://twinery.org/2.3.13. These different versions will use the same story library and preferences.  

[App Twine](https://twinery.org/reference/en/getting-started/updating.html#app-twine)
To check if a newer version of Twine is available, choose Check for Updates from the menu named Twine in the menu bar (not the top toolbar). Twine will tell you if there's an update available and, if you like, will direct you to where to go to download the new version. Twine doesn't automatically update itself.

### [Uninstalling Twine](https://twinery.org/reference/en/getting-started/uninstalling.html#uninstalling-twine):
If you're using Twine in a web browser, there's of course nothing to uninstall. If you'd like, you can delete your browser's storage for twinery.org to remove your stories.

If you're using Twine on a computer, how you uninstall varies by the platform you're using.

* **On Linux**, delete the directory containing Twine, or use your package manager to uninstall it.
* **On macOS**, delete the Twine app from your Applications folder.
* **On Windows**, right-click the Twine entry in your Start menu and choose Uninstall.

### Visual Guide

<details>
  <summary>Visual Installation Guide (Click to expand)</summary> 
Visual Installation Guide 

1. Select Who will use the Twine Program  
  <img width="749" height="582" alt="image" src="https://github.com/user-attachments/assets/dd4ac268-ee73-4549-a553-f2bf1c64aadb" />  

2. Select where to install Twine  
<img width="374" height="291" alt="image" src="https://github.com/user-attachments/assets/fa9f9132-acf9-4e2a-8ca1-b201d9fe35fa" />  
  
3. Select "Install"  

4. Once Finished, make sure "Run Twine" is toggled and select finish
<img width="374" height="291" alt="image" src="https://github.com/user-attachments/assets/a8611457-d720-4940-bbe9-f5d16afa4acc" />

> From here, you can open twine with the desktop icon or searching it in your devices list of applications. 
</details>


