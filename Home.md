# My setup to work on add-ons for World of Warcraft

Here's how I setup my computer and my development environment to work on my add-ons for World of Warcraft. Use the informations in this document as you see fit, this is in no way a one solution fit all thing and there surely are ways to improve this.

> _Note: This document was made on macOS. While the tools I use are cross platformed (mainly because I *have* to use Windows from time to time), some menu names or shortcut may differ on Windows._

## IntelliJ IDEA

First, I use [IntelliJ IDEA](https://www.jetbrains.com/idea/) by JetBrains as my IDE. It is a big ass IDE that eats a lot of RAM and will use a lot of CPU when it parses many files, in exchange for a buttload of nice features and helper thingies.

I use the ultimate edition of IntelliJ IDEA to get all the advanced integration that I also use for work, but the free community edition should work exactly the same. Both are available on [IntelliJ IDEA's download page](https://www.jetbrains.com/idea/download/).

> _Note: I'm gonna use "IntelliJ" to refer to "IntelliJ IDEA" as it is shorter and is often called that way anyway._

### IntelliJ's initial setup

I like to disable everything in IntelliJ when I first install it on a computer. It comes with a lot of useless plugins enabled by default. During the setup process I disable the offered plugins, but it still has a bunch of them enabled by default that we will want to disable manually. You can access IntelliJ's plugins preferences using the `Configure` menu in the bottom right corner on the launch screen.

![](intellij-plugins.png)

I uncheck everything in the Plugins preferences to start fresh. You can make it show only enabled plugins using the `Show`
 menu next to the search bar, making it easy to disable all plugins as you can just spam unchecking the first plugin in the list until there are no plugins left.

![](disable-plugins.png)

### The IntelliJ plugins we do want

To work on World of Warcraft add-ons, we need a Lua and XML plugins, and we also want the Git integration and some other nice plugins to help use code. All the plugins I will list are available either as a built-in module in the list or via the "Browse repositories…" button in the Plugins preferences.

![](browse-plugins.png)

#### EmmyLua

[EmmyLua](https://github.com/EmmyLua/IntelliJ-EmmyLua) is the main plugin we will be using. Unlike [Sylvanaar's Lua plugin](https://bitbucket.org/sylvanaar2/lua-for-idea/wiki/Home) it is recent and frequently updated, and is amazing at parsing all project files and libraries to offer code completion. If your own code is well documented, it helps a lot in getting parameters hint and auto-completion too. Search for "EmmyLua" in the repositories of plugins.

![](emmylua-completion.png)
![](emmylua-usage.png)
![](emmylua-doc.png)
![](emmylua-definition.png)

#### Git Integration

The Git Integration built-in module will show lines modified since the last commit in a different color in the gutter, color modified and added files in the project files view, even allows advanced workflow like selecting a few lines of code and right-click to get the Git history of these specific lines of code, to see when and who changed them.

![](git-selection.png)
![](git-history.png)

#### IntelliLang

IntelliLang is a built-in module use to "inject" other languages into string. For example, in our XML files we will have script handlers that will contain Lua code. IntelliLang will allow us to hit `Alt + Enter` when inside the text to inject (tell IntelliJ to use) the Lua language. All the features for that specific language will be available inside the fragment of text (syntax color, code completion, etc.). It is also great when you have strings that are actually HTML or Markdown (_note: you need to have the plugins for HTML or Markdown for them to be used in this case_).

![](intellilang-lua.png)
![](intellilang-md.png)

### Project setup

To get correct code completion of the game's API and UI functions, we need to setup the API and the UI source code export as libraries for our projects.

WIP…
