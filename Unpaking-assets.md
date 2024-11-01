Unpaking Chivalry 2 game assets. This is the first of a three-step process for using chivalry game assets in your custom maps/mods. 
1. Unpak game assets
2. Serialize unpaked game assets
3. Generate game assets for UE 4.25

## prerequisites

1. Chivalry 2 installed
2. UE 4.25 bin folder added to system path (This is so we can use built-in unreal engine tools from the commandline)

This is an example path to your unreal bin folder:
`C:\Path\to\unreal\install\UE_4.25\Engine\Binaries\Win64`
You will need to find your actual UE installation location and fill it in.

[How to add it to system path](https://www.architectryan.com/2018/03/17/add-to-the-path-on-windows-10/)

## UnPAKing the game
We can use the UnPak tool provided with Unreal Engine. This project include a wrapper for it. Make a folder where you want the files to be unpaked to, and drag the `chiv2unpak.bat` file into it. Then, drag your Chivalry 2 root folder onto the batch file.

![gif showing drag to bat file](https://raw.githubusercontent.com/Chiv2-Community/ArgonSDK/refs/heads/main/docs-assets/unpak/unpak.gif)

The extraction process takes only a couple of minutes (on SSD). It will generate a filelist under ‘lista.txt’ and extract the data. You should see newly created _Engine_ and _TBL_ folders.

## Comparing SDK and original files

You don't *need* to do this, but these commands may be helpful for verifying.

Misc command to extract .uasset names: 
``` bash
grep ".uasset" lista.txt | cut -d "\"" -f 2 | sort > assetlist.txt
```

Same for SDK content folder 
``` bash
find "*.uasset" Content/ -type f | sort > out.txt
```
Get any assets not extracted: 
``` bash
grep -F -x -v -f out.txt assetlist.txt
```