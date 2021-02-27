Collection of tips/tricks for addon dev:

- get vscode (see also https://github.com/WeakAuras/WeakAuras2/wiki/Lua-Dev-Environment )
- use /fstack to look at UI frames
- /tinspect table
- /dump stuff
- /etrace event trace
- get [BugSack](https://www.curseforge.com/wow/addons/bugsack) addon (which depends on Bug Grabber) to see bg and load time errors in your code
- Uppload your code to https://www.townlong-yak.com/globe/ (click the blue O) and check for errors (in particular global writes are likely to be bugs where a `local` is missing)
- get [WowLua](https://www.curseforge.com/wow/addons/wowlua) addon to edit/run small spinets in game
- https://wow.gamepedia.com/Wowpedia:Interface_customization#Interface_documentation
- very simple ui/paint/canvas https://github.com/Stanzilla/Align/blob/master/Align/Align.lua
  or even simpler
  ```lua
  /run local f = CreateFrame('Frame', nil, UIParent); f:SetSize(64, 64); f:SetPoint('CENTER'); local t = f:CreateTexture(nil, 'ARTWORK'); t:SetAllPoints(f); t:SetColorTexture(0, 1, 0, 0.5);
  ```
- https://wowace.gamepedia.com/Coding_Tips
- BNSendGameData and https://us.battle.net/forums/en/wow/topic/11437004031
- check meta tables https://www.wowinterface.com/forums/showpost.php?p=327036&postcount=6
- check https://github.com/BigWigsMods/packager
- https://wow.gamepedia.com/API_debugstack
- https://wow.gamepedia.com/GUID
- Lua for outside of game more wow compatible: https://github.com/cogwheel/lua-wow (idea: make that available with a sandbox, online)
- automated build/release across more than just curse (aka curse and wow interface, with more features than curse one): https://www.wowinterface.com/forums/showthread.php?t=55801 

ps: my actual currently worked on addons are https://www.curseforge.com/members/mooreatv/projects (source on https://github.com/mooreatv/ including my library https://github.com/mooreatv/MoLib). TCA was an early idea but never got around to finish