# IP and Port

❗ Did you read and follow the Wiki pages like **[Gamestate Integration: IP](https://github.com/TheAmadeus25/CounterStrike-GlobalOffensive-LiveStat-for-OBS-Studio/wiki/Gamestate-Integration#ip-address)** and **[Gamestate Integration: Port](https://github.com/TheAmadeus25/CounterStrike-GlobalOffensive-LiveStat-for-OBS-Studio/wiki/Gamestate-Integration#port)**? If you can answer this with "**YES**", well **[Congratulation](https://youtu.be/3NuFVQk_CCs?t=14)**! You are almost done!

Open the script `obs.js` with Notepad and adjust `port` and `host`. Use the same as before.

E.g `port=65000;` and `host = '192.168.178.2';`

Save this File as `*.js` and close it.
***
# First Start

Open your console _(cmd)_ on Windows.

Write but don't press **ENTER**: `node ` _(After node, there is a space)_.

Now, _drag and drop_ `obs.js` inside the console and press **ENTER**.

❗ Please use a folder where _node.js_ has permission to create/write files. Otherwise, after first start (and everytime), it won't create any files. Just use another folder. Alternative, you can use `cd` inside of _cmd_ to change the folder. Changing folder with `cd` can solve these problems on Windows 10.

E.g. File is located here `C:\Folder\obs.js`, just write `cd C:\Folder`, followed by `node obs.js`.

![5](https://github.com/TheAmadeus25/CounterStrike-GlobalOffensive-LiveStat-for-OBS-Studio/blob/master/WikiFiles/5.PNG)
***
# Creating Files for OBS

Start _Counter Strike: Global Offensive_ and start a bot game and play 2 rounds. Now, you _cmd_ should look like this one.

![6](https://github.com/TheAmadeus25/CounterStrike-GlobalOffensive-LiveStat-for-OBS-Studio/blob/master/WikiFiles/6.PNG)

Inside the folder of our script, there should be new Textfiles created.

![7](https://github.com/TheAmadeus25/CounterStrike-GlobalOffensive-LiveStat-for-OBS-Studio/blob/master/WikiFiles/7.PNG)

Open it up and you see some information which can use in _OBS-Studio_.
***
Let's configure _OBS-Studio_.