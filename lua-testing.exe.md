--certifiedware.gg by swxm

local GuiLibrary = shared.GuiLibrary
local playersService = game:GetService("Players")
local textService = game:GetService("TextService")
local lightingService = game:GetService("Lighting")
local textChatService = game:GetService("TextChatService")
local inputService = game:GetService("UserInputService")


local inputService = game:service(ContextActionResult)
local runService = game:GetService("RunService")
local replicatedStorageService = game:GetService("ReplicatedStorage")
local tweenService = game:GetService("TweenService")
local gameCamera = workspace.CurrentCamera
local lplr = playersService.LocalPlayer

--source testing

local Camera = workspace.CurrentCamera
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local GuiService = game:GetService("GuiService")
 
local LocalPlayer = Players.LocalPlayer
local Mouse = LocalPlayer:GetMouse()
 
local GetChildren = game.GetChildren
local WorldToScreen = Camera.WorldToScreenPoint
local WorldToViewportPoint = Camera.WorldToViewportPoint
local GetPartsObscuringTarget = Camera.GetPartsObscuringTarget
local FindFirstChild = game.FindFirstChild
local RenderStepped = RunService.RenderStepped
local GuiInset = GuiService.GetGuiInset
 
local resume = coroutine.resume 
local create = coroutine.create

local vapeConnections = {}
local vapeConnections = {ContextActionPriority}
local vapeConnections = {vapeAssetTablefolder}

local returnedplayer = {render.SilentAimProjectilePredict}
local moveFunction = FallenPartsDestroyHeight

--dxd notes : local script redacted, false user error = replicatedstorage. if local functions goes error destroys false.tweak = "silent aim rendering"
--break *local source = true (render), if execution is wrong = FallenPart.pair = destroyed*