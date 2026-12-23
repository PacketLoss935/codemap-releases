# CodeMap

**See your code as a map, and edit it right there.**

Open a project folder and CodeMap draws it: every code file is a card, and lines show which files use each other. Zoom in to see the classes and functions inside a file, click one to edit it, and see at a glance what an AI agent just changed.

### [⬇ Download CodeMap for Windows](https://github.com/PacketLoss935/codemap-releases/releases/latest)

![A map of a Python project: files as cards inside a folder, with lines between files that import each other](images/map.png)

## What you can do with it

**Look inside a file and edit it.** Double-click a file to see its functions and classes as cards. Click one and its code opens beside the map. Changes save by themselves.

![A file opened on the map, showing its five functions as cards, with its code open next to it](images/code.png)

**Check what an AI agent changed.** When another program edits your files, their cards glow on the map. Review shows every change side by side, and you tick them off as you go.

![The review screen, with the old and new version of a file side by side](images/review.png)

**And more:**

- Create, rename, move and delete files on the map, and undo it if you change your mind.
- Run files, single functions and terminals without leaving the app.
- Write small tests for a function and see a green or red dot on its card.
- Find the messy spots: files that import each other in circles, files that do too much, and files that seem unused.
- Arrange the map however you like, pick one of six themes, or turn on Vim keys.

It understands Python, JavaScript, TypeScript, Go, Rust, Java and C#. To run code or tests, you need that language installed on your computer.

## Install

1. Open the [download page](https://github.com/PacketLoss935/codemap-releases/releases/latest) and click the file named **CodeMap-Setup** that ends in **.exe**.
2. Open the file. Windows will probably warn you first; see below.
3. CodeMap installs itself. Choose **Open folder…** and pick any folder with code in it. A short walkthrough shows you around.

When there's a new version, an **Update** button appears at the top of the app.

### Getting past the Windows warning

CodeMap isn't signed with a paid certificate, so Windows doesn't recognize it and warns you. Only continue if you downloaded it from this page.

- **"Windows protected your PC":** click **More info**, then **Run anyway**.
- **Edge says the file "isn't commonly downloaded":** in the downloads list, click the **…** next to the file, then **Keep**, **Show more** and **Keep anyway**.
- **Smart App Control blocked it:** some Windows 11 computers have this stricter check, and it has [no exception for single apps](https://support.microsoft.com/windows/smart-app-control-faq-285ea03d-fa88-4d56-882e-6698afdb7003). CodeMap only runs there if you turn Smart App Control off, which lowers the protection for every app, so think about whether you want that.

## Connect Claude

If you use Claude, it can look things up in the project you have open, see what you've selected, and point things out on your map. This part is new and has had little real-world use so far.

![Four functions lit up on the map, with a note at the top that says "Claude shows you: What needs a login"](images/claude.png)

1. Open a project in CodeMap and click **Claude** at the top.
2. Click **Connect** next to the one you use:
   - **Claude Code:** start a new Claude Code session afterwards.
   - **Claude desktop app:** Claude should ask to install CodeMap. Choose **Install**.
3. Keep CodeMap open and ask something like *"Show me on the map how a request gets handled."*

It uses your own Claude plan. Claude can't change files through CodeMap, and you can turn the connection off in the same window.

## Your code stays yours

CodeMap runs on your computer and doesn't upload your code. If you connect Claude, the code Claude looks at goes to Anthropic, as in any Claude chat.

---

<sub>The screenshots show [Flask](https://github.com/pallets/flask) and its tutorial project. CodeMap is an independent project and isn't affiliated with Anthropic.</sub>
