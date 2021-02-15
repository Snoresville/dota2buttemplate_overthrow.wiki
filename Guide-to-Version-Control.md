# Just give me the steps
- Make a folder that will be your repo
- Make  a Junction in that folder named ``content``, leading to the contents of the addon folder in ``content/dota_addons``
- Do the same but for ``game`` and ``game/dota_addons/``
- Using GitHub Desktop, go to "Add a local repository" and select your repo folder, it will initially not be recognised as a repo folder, so go ahead and make it

# What is Version Control?
To utilize version control (e.g. GitHub + GitHub Desktop), you'll need to use Junctions to link files from your repo (repository) folder to your addon folders.

The usage of this mechanism allows you to keep an organised repo folder stored separately from Dota's local files + saves headaches with your IDE while also ensuring that changes you make with files in your repo will be matched in Dota 2's local files.

If you're a Windows user (e.g. Snoresville), you can make a Junction with the Command Prompt (you already have this the moment you had Windows).

You can easily open Command Prompt in Windows by typing "cmd" in the File Explorer's directory bar:
![](https://i.imgur.com/xw6xipq.png)

``mklink /J "<path to ghost folder>" "<path to actual folder>"``

The first parameter after ``/J`` (needs to be in quotation marks "") is the absolute path to the start of the Junction link, creating a "folder" that when opened, will lead to the contents of the folder you've linked to in the second parameter.

The path to the ghost folder **MUST NOT EXIST;** it's like trying to place a portal on a spot where a house already exists.

The Junction folder can be named differently from the folder it is linked to. For example, if I have a folder named 'Pictures' at:

``C:\Users\Snoresville\Desktop\a\b\c\Pictures`` 

..then I can input in the Command Prompt: 

``mklink /J "C:\Users\Snoresville\Desktop\blackmail" "C:\Users\Snoresville\Desktop\a\b\c\Pictures"``

This will create a "folder" named ``blackmail`` on the Desktop, which when opened, will lead to the contents of ``Pictures``. Whatever I put in ``blackmail``, it will be seen in ``a\b\c\Pictures``, and vice versa. Keep this in mind when exploring other Dota 2 repos that have their content/game folders lead **STRAIGHT** to the files in their addon folders, this is how they've done it.

### A good start to version control is making a blank folder, named anything you want.

With this folder, you will keep the Junctions inside of them, allowing your Version Control client to see not only the changes you make in the repository folder (following through Junctions), but also the changes you make to the folders your Junctions link to. 

This also means that you can use your IDE to focus onto the repository folder (I use VSCode) and only see the files of the addon you want to work on, as your Junction links reveal to your IDE.