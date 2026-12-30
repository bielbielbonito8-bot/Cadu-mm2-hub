
-- =====================================================================
--  CADU HUB MM2  v2.4  (reescrito e corrigido)
--  GUI nova: janela redonda arrastavel, sidebar, abas, busca
-- =====================================================================
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local HttpService = game:GetService("HttpService")
local CoreGui = game:GetService("CoreGui")
local Workspace = game:GetService("Workspace")
local Lighting = game:GetService("Lighting")

local LocalPlayer = Players.LocalPlayer
local Camera = Workspace.CurrentCamera
local CONFIG_FILE = "CaduHub_MM2_Config.json"

-- Limpa versoes antigas (Nexus / Cadu)
for _, n in ipairs({"CaduHubMain","NexusHubMain","CaduNotifyContainer","NexusNotifyContainer","CaduTracersGui","NexusTracersGui","CaduRoleAlert","NexusRoleAlert","CaduRoundTimer","NexusRoundTimer","ShootGui_Overlay_V19","CaduGrabGunBtn","NexusGrabGunBtn","CaduInvisBtn","NexusInvisBtn","CaduDesyncBtn","NexusDesyncBtn"}) do
    local old = CoreGui:FindFirstChild(n)
    if old then old:Destroy() end
end
if _G.CaduHubLoaded then return end
_G.CaduHubLoaded = true

-- =====================================================================
-- CONFIG
-- =====================================================================
local Config = {
    -- Combat
    SilentAim=false, GunSilentAim=false, KnifeSilentAim=false, LeadShot=false, WallCheck=false,
    HitboxExpand=false, HitboxSize=4, HitboxVisible=false,
    KnifeHoming=false, KnifeTriggerDist=25, KnifeAura=false, KnifeAuraDist=15, KnifeLegitMode=false,
    -- Player
    WalkSpeedEnabled=false, WalkSpeedValue=24, JumpPowerEnabled=false, JumpPowerValue=80,
    InfiniteJump=false, Noclip=false, FlyEnabled=false, FlySpeed=50, FullBright=false,
    AntiFling=false, SecondLife=false, AntiSilentAim=false, AntiSilentAimKey="X",
    DesyncEnabled=false, ShowDesyncBtn=false,
    AutoGrabGun=false, ShowGrabBtn=false, GrabDistance=15, ShowInvisBtn=false,
    -- Notificacoes / Misc
    NotifyRoles=false, NotifyGunPickup=false, NotifyGunDrop=false,
    InstantRole=false, DisableFootstep=false, ShowRoundTimer=false, AutoPrankBomb=false,
    CoinsReach=false, AutoFarmCoins=false, CoinsRemove=false, OptimizerCoins=false,
    -- ESP (por cargo: Fill, Outline, Tracer, Name, Dist)
    Murder_Fill=false, Murder_Outline=false, Murder_Tracer=false, Murder_Name=false, Murder_Dist=false,
    Sheriff_Fill=false, Sheriff_Outline=false, Sheriff_Tracer=false, Sheriff_Name=false, Sheriff_Dist=false,
    Hero_Fill=false, Hero_Outline=false, Hero_Tracer=false, Hero_Name=false, Hero_Dist=false,
    Innocent_Fill=false, Innocent_Outline=false, Innocent_Tracer=false, Innocent_Name=false, Innocent_Dist=false,
    Lobby_Fill=false, Lobby_Outline=false, Lobby_Tracer=false, Lobby_Name=false, Lobby_Dist=false,
    Gun_Fill=false, Gun_Outline=false, Gun_Name=false, Gun_Dist=false, Gun_Tracer=false,
    FillTransparency=0.5, OutlineTransparency=0,
    -- Fling
    FlingSheriff=false, FlingMurderer=false, FlingHero=false, FlingAll=false,
    -- Temas / Gamepad
    CustomTheme="Cadu Roxo", GamepadEnabled=false,
    SilentAimKey="ButtonR2", InvisibleKey="ButtonY", GrabGunKey="ButtonB",
    AutoPrankBombCooldown=0.6, PrankBombRadius=20, FovCircle=false, SilentAimFov=150,
    GuiPositions={}, UiScale=1,
}
local DEFAULTS = {}
for k,v in pairs(Config) do DEFAULTS[k]=v end

local function SaveConfig()
    if not (writefile and isfile) then return end
    local ok, enc = pcall(function() return HttpService:JSONEncode(Config) end)
    if ok then pcall(function() writefile(CONFIG_FILE, enc) end) end
end
local function LoadConfig()
    if not (isfile and readfile) then return end
    local okc, content = pcall(function() return readfile(CONFIG_FILE) end)
    if not okc or not content then return end
    local ok, dec = pcall(function() return HttpService:JSONDecode(content) end)
    if ok and type(dec)=="table" then
        for k,v in pairs(dec) do if Config[k]~=nil then Config[k]=v end end
    end
end
LoadConfig()

-- =====================================================================
-- TEMAS
-- =====================================================================
local Themes = {
    ["Cadu Roxo"] = {Background=Color3.fromRGB(18,16,28), Sidebar=Color3.fromRGB(24,20,38), Accent=Color3.fromRGB(150,90,255), AccentDark=Color3.fromRGB(90,45,180), Ghost=Color3.fromRGB(140,50,255), Text=Color3.fromRGB(255,255,255), TextDim=Color3.fromRGB(160,155,180), ItemBG=Color3.fromRGB(32,28,48), InputBG=Color3.fromRGB(14,12,22)},
    ["Original"]  = {Background=Color3.fromRGB(15,15,20), Sidebar=Color3.fromRGB(20,20,25), Accent=Color3.fromRGB(0,170,255), AccentDark=Color3.fromRGB(0,80,150), Ghost=Color3.fromRGB(140,50,255), Text=Color3.fromRGB(255,255,255), TextDim=Color3.fromRGB(150,150,150), ItemBG=Color3.fromRGB(30,30,35), InputBG=Color3.fromRGB(10,10,15)},
    ["Red"]       = {Background=Color3.fromRGB(20,15,15), Sidebar=Color3.fromRGB(25,20,20), Accent=Color3.fromRGB(255,0,0), AccentDark=Color3.fromRGB(150,0,0), Ghost=Color3.fromRGB(255,50,140), Text=Color3.fromRGB(255,255,255), TextDim=Color3.fromRGB(150,150,150), ItemBG=Color3.fromRGB(35,30,30), InputBG=Color3.fromRGB(15,10,10)},
    ["Blue"]      = {Background=Color3.fromRGB(15,15,20), Sidebar=Color3.fromRGB(20,20,25), Accent=Color3.fromRGB(0,100,255), AccentDark=Color3.fromRGB(0,50,150), Ghost=Color3.fromRGB(50,140,255), Text=Color3.fromRGB(255,255,255), TextDim=Color3.fromRGB(150,150,150), ItemBG=Color3.fromRGB(30,30,35), InputBG=Color3.fromRGB(10,10,15)},
    ["Verde"]     = {Background=Color3.fromRGB(15,20,15), Sidebar=Color3.fromRGB(20,25,20), Accent=Color3.fromRGB(0,255,0), AccentDark=Color3.fromRGB(0,150,0), Ghost=Color3.fromRGB(140,255,50), Text=Color3.fromRGB(255,255,255), TextDim=Color3.fromRGB(150,150,150), ItemBG=Color3.fromRGB(30,35,30), InputBG=Color3.fromRGB(10,15,10)},
    ["Purple"]    = {Background=Color3.fromRGB(20,15,20), Sidebar=Color3.fromRGB(25,20,25), Accent=Color3.fromRGB(170,0,255), AccentDark=Color3.fromRGB(80,0,150), Ghost=Color3.fromRGB(200,50,255), Text=Color3.fromRGB(255,255,255), TextDim=Color3.fromRGB(150,150,150), ItemBG=Color3.fromRGB(35,30,35), InputBG=Color3.fromRGB(15,10,15)},
    ["Yellow"]    = {Background=Color3.fromRGB(20,20,15), Sidebar=Color3.fromRGB(25,25,20), Accent=Color3.fromRGB(255,255,0), AccentDark=Color3.fromRGB(150,150,0), Ghost=Color3.fromRGB(255,255,50), Text=Color3.fromRGB(255,255,255), TextDim=Color3.fromRGB(150,150,150), ItemBG=Color3.fromRGB(35,35,30), InputBG=Color3.fromRGB(15,15,10)},
    ["Branco"]    = {Background=Color3.fromRGB(240,240,240), Sidebar=Color3.fromRGB(220,220,220), Accent=Color3.fromRGB(0,120,255), AccentDark=Color3.fromRGB(0,80,200), Ghost=Color3.fromRGB(100,100,100), Text=Color3.fromRGB(0,0,0), TextDim=Color3.fromRGB(80,80,80), ItemBG=Color3.fromRGB(205,205,205), InputBG=Color3.fromRGB(180,180,180)},
    ["Preto"]     = {Background=Color3.fromRGB(10,10,10), Sidebar=Color3.fromRGB(20,20,20), Accent=Color3.fromRGB(255,255,255), AccentDark=Color3.fromRGB(150,150,150), Ghost=Color3.fromRGB(100,100,100), Text=Color3.fromRGB(255,255,255), TextDim=Color3.fromRGB(150,150,150), ItemBG=Color3.fromRGB(30,30,30), InputBG=Color3.fromRGB(20,20,20)},
}
local Theme = Themes[Config.CustomTheme] or Themes["Cadu Roxo"]
if not Themes[Config.CustomTheme] then Config.CustomTheme = "Cadu Roxo" end

local RoleColors = {
    Murderer=Color3.fromRGB(255,0,0), Sheriff=Color3.fromRGB(0,120,255),
    Hero=Color3.fromRGB(255,255,0), Innocent=Color3.fromRGB(0,255,100),
    Lobby=Color3.fromRGB(150,150,150), Gun=Color3.fromRGB(255,255,255),
}

-- Estado global
local RoleCache = {}
local tabs = {}
local lastMyRole = "FORCE_RESET"
local rolesNotified = false
local playerDataRemote = nil
local foundGunDrop = nil
local desync_on = false
local ghostPart, desyncChair, desyncWeld = nil, nil, nil
local flingActive, flingAllActive, flingInProgress = false, false, false
local flingTargetPlayer, flingThread = nil, nil
local closestHitPart, closestKnifePart = nil, nil
local knifeEquipped = false
local coinOrig, coinReachConn = {}, nil
local autoFarmRunning, autoFarmThread = false, nil
local coinsRemoveConn, optimizerCoinsConn = nil, nil
local footstepConn, roundTimerGui, roundTimerConn = nil, nil, nil
local secondLifeConn = nil
local prankConn = nil
local notifyOrder = 0
local gamepadConns = {}
local isRTPressed, lastRTTime = false, 0
local keyCodes = {}
for _, n in ipairs({"ButtonR2","ButtonY","ButtonB","ButtonA","ButtonX","ButtonL2","ButtonR1","ButtonL1","DPadUp","DPadDown","DPadLeft","DPadRight"}) do
    local ok, kc = pcall(function() return Enum.KeyCode[n] end)
    if ok then keyCodes[n]=kc end
end
local originalHitboxSizes = {}
local antiSilentAimData = {savedCFrame=nil, savedVelocity=nil}

-- Referencias de GUI (pre-declaradas p/ nao quebrar temas)
local ScreenGui, MainFrame, Sidebar, TitleLabel, ToggleButton
local ShootGui, ShootButton, ShootStroke
local GrabFrame, GrabBtn, InvisFrame, InvisBtn, DesyncFrame, DesyncBtn, DesyncStroke
local NotifyContainer, NotifyList
local themeRows = {}

-- =====================================================================
-- HELPERS
-- =====================================================================
local function AddCorner(inst, r) local c=Instance.new("UICorner") c.CornerRadius=UDim.new(0,r) c.Parent=inst return c end
local function AddStroke(inst, col, th) local s=Instance.new("UIStroke") s.Color=col s.Thickness=th s.ApplyStrokeMode=Enum.ApplyStrokeMode.Border s.Parent=inst return s end

local function PlayClick()
    task.spawn(function()
        local s = Instance.new("Sound")
        s.SoundId = "rbxassetid://4499400560" s.Volume = 0.7 s.Parent = CoreGui
        s:Play()
        s.Ended:Connect(function() s:Destroy() end)
    end)
end

local function MakeDraggable(frame, trigger)
    trigger = trigger or frame
    local dragging, dragInput, dragStart, startPos = false, nil, nil, nil
    trigger.InputBegan:Connect(function(input)
        if input.UserInputType==Enum.UserInputType.MouseButton1 or input.UserInputType==Enum.UserInputType.Touch then
            dragging=true; dragInput=input; dragStart=input.Position; startPos=frame.Position
        end
    end)
    trigger.InputChanged:Connect(function(input)
        if input.UserInputType==Enum.UserInputType.MouseMovement or input.UserInputType==Enum.UserInputType.Touch then dragInput=input end
    end)
    UserInputService.InputChanged:Connect(function(input)
        if dragging and input==dragInput then
            local d = input.Position - dragStart
            frame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset+d.X, startPos.Y.Scale, startPos.Y.Offset+d.Y)
            if frame==MainFrame then
                Config.GuiPositions.MainFrame = {frame.Position.X.Scale, frame.Position.X.Offset, frame.Position.Y.Scale, frame.Position.Y.Offset}
            end
        end
    end)
    UserInputService.InputEnded:Connect(function(input)
        if input==dragInput then dragging=false end
    end)
end

local function MyRole() return RoleCache[LocalPlayer.Name] or "Lobby" end

-- =====================================================================
-- NOTIFICACOES
-- =====================================================================
NotifyContainer = Instance.new("ScreenGui")
NotifyContainer.Name = "CaduNotifyContainer"
NotifyContainer.Parent = CoreGui
NotifyContainer.ResetOnSpawn = false
NotifyContainer.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
NotifyContainer.IgnoreGuiInset = true

NotifyList = Instance.new("Frame")
NotifyList.Size = UDim2.new(0,300,1,0)
NotifyList.Position = UDim2.new(0,20,0,80)
NotifyList.BackgroundTransparency = 1
NotifyList.Parent = NotifyContainer
local nl = Instance.new("UIListLayout") nl.Padding=UDim.new(0,8) nl.SortOrder=Enum.SortOrder.LayoutOrder nl.Parent=NotifyList

local function CaduNotify(title, text, duration)
    notifyOrder = notifyOrder - 1
    local f = Instance.new("Frame")
    f.Size = UDim2.new(1,0,0,58) f.BackgroundColor3 = Theme.Sidebar f.BackgroundTransparency = 1
    f.BorderSizePixel = 0 f.LayoutOrder = notifyOrder f.Parent = NotifyList
    AddCorner(f, 8)
    local st = AddStroke(f, Theme.Accent, 1.5) st.Transparency = 1
    local bar = Instance.new("Frame") bar.Size=UDim2.new(0,4,1,0) bar.BackgroundColor3=Theme.Accent bar.BorderSizePixel=0 bar.Parent=f
    AddCorner(bar, 2)
    local t = Instance.new("TextLabel") t.Size=UDim2.new(1,-16,0,20) t.Position=UDim2.new(0,12,0,5)
    t.BackgroundTransparency=1 t.Text=title t.Font=Enum.Font.GothamBlack t.TextColor3=Theme.Accent
    t.TextSize=13 t.TextXAlignment=Enum.TextXAlignment.Left t.TextTransparency=1 t.Parent=f
    local m = Instance.new("TextLabel") m.Size=UDim2.new(1,-16,0,32) m.Position=UDim2.new(0,12,0,24)
    m.BackgroundTransparency=1 m.Text=text m.Font=Enum.Font.GothamSemibold m.TextColor3=Theme.Text
    m.TextSize=12 m.TextXAlignment=Enum.TextXAlignment.Left m.TextWrapped=true m.TextTransparency=1 m.Parent=f
    TweenService:Create(f, TweenInfo.new(0.3), {BackgroundTransparency=0.05}):Play()
    TweenService:Create(t, TweenInfo.new(0.3), {TextTransparency=0}):Play()
    TweenService:Create(m, TweenInfo.new(0.3), {TextTransparency=0}):Play()
    TweenService:Create(st, TweenInfo.new(0.3), {Transparency=0}):Play()
    task.delay(duration or 3, function()
        if f and f.Parent then
            TweenService:Create(f, TweenInfo.new(0.3), {BackgroundTransparency=1}):Play()
            TweenService:Create(t, TweenInfo.new(0.3), {TextTransparency=1}):Play()
            TweenService:Create(m, TweenInfo.new(0.3), {TextTransparency=1}):Play()
            TweenService:Create(st, TweenInfo.new(0.3), {Transparency=1}):Play()
            task.wait(0.35) if f then f:Destroy() end
        end
    end)
end

-- =====================================================================
-- ROLES
-- =====================================================================
local function getRoles()
    if not playerDataRemote then
        local ok, r = pcall(function() return ReplicatedStorage:FindFirstChild("GetPlayerData", true) end)
        if ok then playerDataRemote = r end
    end
    if playerDataRemote then
        local ok, data = pcall(function() return playerDataRemote:InvokeServer() end)
        if ok and type(data)=="table" then
            local newRoles = {}
            for plr, d in pairs(data) do
                if type(d)=="table" and (d.Dead or not d.Role or d.Role=="") then newRoles[plr]="Lobby"
                elseif type(d)=="table" then newRoles[plr]=d.Role end
            end
            return newRoles
        end
    end
    return nil
end

local function ShowRoleAlert(role)
    if not Config.InstantRole or role=="Hero" then return end
    local old = CoreGui:FindFirstChild("CaduRoleAlert") if old then old:Destroy() end
    local gui = Instance.new("ScreenGui") gui.Name="CaduRoleAlert" gui.Parent=CoreGui gui.IgnoreGuiInset=true gui.ResetOnSpawn=false
    local lbl = Instance.new("TextLabel")
    lbl.Size=UDim2.new(1,0,0,100) lbl.Position=UDim2.new(0,0,0.35,0) lbl.BackgroundTransparency=1
    lbl.Font=Enum.Font.GothamBlack lbl.Text="YOU ARE "..string.upper(role)
    lbl.TextColor3 = RoleColors[role] or Color3.fromRGB(255,255,255)
    lbl.TextSize=0 lbl.TextStrokeTransparency=0.5 lbl.TextStrokeColor3=Color3.new(0,0,0) lbl.Parent=gui
    TweenService:Create(lbl, TweenInfo.new(0.5, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {TextSize=60}):Play()
    local s = Instance.new("Sound") s.SoundId="rbxassetid://10548111966" s.Volume=1.5 s.Parent=gui s:Play()
    task.delay(4, function()
        if lbl and lbl.Parent then
            TweenService:Create(lbl, TweenInfo.new(0.5), {TextTransparency=1, TextStrokeTransparency=1}):Play()
            task.wait(0.5) gui:Destroy()
        end
    end)
end

task.spawn(function()
    while true do
        local roles = getRoles()
        if roles then
            RoleCache = roles
            local mr = MyRole()
            if mr~="Lobby" and mr~=lastMyRole then lastMyRole=mr ShowRoleAlert(mr)
            elseif mr=="Lobby" then lastMyRole="Lobby" end
            local hasM=false
            for _,r in pairs(RoleCache) do if r=="Murderer" then hasM=true break end end
            if not hasM then rolesNotified=false end
            if Config.NotifyRoles and not rolesNotified and hasM then
                local m,s2="None","None"
                for p,r in pairs(RoleCache) do
                    if r=="Murderer" then m=p elseif r=="Sheriff" then s2=p end
                end
                CaduNotify("ROLES REVEALED", "Murderer: "..m.."\nSheriff: "..s2, 5)
                rolesNotified=true
            end
        end
        task.wait(0.25)
    end
end)

-- Gun drop watcher
local wasGunDropped = false
task.spawn(function()
    while true do
        local dropped = nil
        local ok, res = pcall(function() return Workspace:FindFirstChild("GunDrop", true) end)
        if ok then dropped = res end
        foundGunDrop = dropped
        if GrabFrame then GrabFrame.Visible = Config.ShowGrabBtn and not Config.GamepadEnabled end
        if InvisFrame then InvisFrame.Visible = Config.ShowInvisBtn and not Config.GamepadEnabled end
        if DesyncFrame then DesyncFrame.Visible = Config.ShowDesyncBtn and Config.DesyncEnabled and not Config.GamepadEnabled end
        if dropped and not wasGunDropped and Config.NotifyGunDrop then
            CaduNotify("GUN DROPPED", "The gun has been dropped on the map!", 4)
        end
        if wasGunDropped and not dropped and Config.NotifyGunPickup then
            task.wait(0.5)
            for _,p in ipairs(Players:GetPlayers()) do
                local ch=p.Character
                local bp=p:FindFirstChildOfClass("Backpack")
                if ch and (ch:FindFirstChild("Gun") or ch:FindFirstChild("Revolver") or (bp and (bp:FindFirstChild("Gun") or bp:FindFirstChild("Revolver")))) then
                    CaduNotify("GUN TAKEN", p.Name.." picked up the gun!", 4) break
                end
            end
        end
        wasGunDropped = (dropped~=nil)
        task.wait(0.2)
    end
end)

-- =====================================================================
-- SILENT AIM (GUN)
-- =====================================================================
local function GetLeadPos(part)
    local pos = part.Position
    if Config.LeadShot then
        local ok, pingObj = pcall(function() return game:GetService("Stats").Network.ServerStatsItem["Data Ping"] end)
        if ok and pingObj then
            local ping = pingObj:GetValue()/1000
            pos = pos + (part.AssemblyLinearVelocity * ping * 1.2)
        end
    end
    return pos
end

local function FindGunTool()
    local char = LocalPlayer.Character
    local bp = LocalPlayer:FindFirstChildOfClass("Backpack")
    local function scan(container)
        if not container then return nil end
        for _,i in ipairs(container:GetChildren()) do
            if i:IsA("Tool") and (i.Name:lower():find("gun") or i.Name=="Revolver") then return i end
        end
        return nil
    end
    return scan(char) or scan(bp)
end

local function GetAimPart(char)
    if not char then return nil end
    return char:FindFirstChild("Head") or char:FindFirstChild("HumanoidRootPart")
end

local function PerformSilentAimDirectly()
    if not Config.SilentAim then return false end
    local char = LocalPlayer.Character
    if not char then return false end
    local gun = FindGunTool()
    if not gun then CaduNotify("CADU AIM","Voce nao esta com a Gun!",2) return false end
    local targetPlr = nil
    for name, role in pairs(RoleCache) do
        if role=="Murderer" then
            local p = Players:FindFirstChild(name)
            if p and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then targetPlr=p break end
        end
    end
    if not targetPlr then return false end
    local targetChar = targetPlr.Character
    local aimPart = GetAimPart(targetChar)
    if not aimPart then return false end
    local targetRoot = targetChar.HumanoidRootPart
    if Config.WallCheck then
        local origin = Camera.CFrame.Position
        local dir = aimPart.Position - origin
        local params = RaycastParams.new()
        local excl = {char, targetChar}
        local gd = Workspace:FindFirstChild("GunDrop", true) if gd then table.insert(excl, gd) end
        params.FilterDescendantsInstances = excl
        params.FilterType = Enum.RaycastFilterType.Exclude
        params.IgnoreWater = true
        if Workspace:Raycast(origin, dir, params) then return false end
    end
    local bp = LocalPlayer:FindFirstChildOfClass("Backpack")
    local wasInBp = (bp and gun.Parent == bp)
    if wasInBp then
        local hum = char:FindFirstChildOfClass("Humanoid")
        if hum then hum:EquipTool(gun) task.wait(0.08) end
    end
    local targetPos = GetLeadPos(aimPart)
    local shot = false
    -- Metodo 1: Remote Shoot padrao do MM2 (2 CFrames)
    local shoot = gun:FindFirstChild("Shoot", true)
    if shoot and shoot:IsA("RemoteEvent") then
        local ok = pcall(function() shoot:FireServer(CFrame.new(Camera.CFrame.Position, targetPos), CFrame.new(targetPos)) end)
        shot = ok
    end
    -- Metodo 2: Remote dentro de Events (variacoes de executor/jogo)
    if not shot then
        local ev = gun:FindFirstChild("Events", true)
        local rem = ev and (ev:FindFirstChild("Shoot") or ev:FindFirstChild("Fire"))
        if rem and rem:IsA("RemoteEvent") then
            shot = pcall(function() rem:FireServer(CFrame.new(Camera.CFrame.Position, targetPos), CFrame.new(targetPos)) end)
        end
    end
    if wasInBp and bp and gun.Parent==char then pcall(function() gun.Parent = bp end) end
    return shot
end

-- Hook __namecall (Gun Silent Aim via Raycast) -- protegido, nao quebra no Arceus
local oldNamecall = nil
local function SetupNamecallHook()
    if oldNamecall or not (hookmetamethod and getnamecallmethod and checkcaller) then return end
    oldNamecall = hookmetamethod(game, "__namecall", function(...)
        local method = getnamecallmethod()
        local args = {...}
        local self = args[1]
        if self==Workspace and not checkcaller() and method=="Raycast" then
            local hit = nil
            if Config.GunSilentAim then hit = closestHitPart
            elseif Config.KnifeSilentAim and knifeEquipped then hit = closestKnifePart end
            if hit and hit.Parent then
                local origin = args[2]
                if origin and args[3] and typeof(origin)=="Vector3" then
                    local dir = (hit.Position - origin)
                    if dir.Magnitude > 0 then
                        args[3] = dir.Unit * 1000
                        return oldNamecall(unpack(args))
                    end
                end
            end
        end
        return oldNamecall(...)
    end)
end
pcall(SetupNamecallHook)

-- Knife Silent Aim: hook no Remote da faca (Events/KnifeThrown) -- re-hook ao equipar
local hookedKnifeRemotes = {}
local function HookKnifeThrown()
    local char = LocalPlayer.Character
    if not char then return end
    local bp = LocalPlayer:FindFirstChildOfClass("Backpack")
    local knife = char:FindFirstChild("Knife") or (bp and bp:FindFirstChild("Knife"))
    if not knife then return end
    local ev = knife:FindFirstChild("Events")
    local rem = ev and ev:FindFirstChild("KnifeThrown")
    if not rem or hookedKnifeRemotes[rem] then return end
    hookedKnifeRemotes[rem]=true
    local orig = rem.FireServer
    rem.FireServer = function(self, ...)
        local a = {...}
        if Config.KnifeSilentAim and knifeEquipped and closestKnifePart and closestKnifePart.Parent then
            local myRoot = char:FindFirstChild("HumanoidRootPart")
            if myRoot then
                local tp = closestKnifePart.Position
                if #a>=1 then a[1]=CFrame.new(myRoot.Position, tp) end
            end
        end
        return orig(self, unpack(a))
    end
end
task.spawn(function() while true do pcall(HookKnifeThrown) task.wait(1) end end)

-- Atualiza alvos de silent aim (a cada frame, barato)
RunService.RenderStepped:Connect(function()
    closestHitPart = nil
    if Config.GunSilentAim and (MyRole()=="Sheriff" or MyRole()=="Hero") then
        for name, role in pairs(RoleCache) do
            if role=="Murderer" then
                local p = Players:FindFirstChild(name)
                if p and p.Character then
                    local hrp = p.Character:FindFirstChild("Head") or p.Character:FindFirstChild("HumanoidRootPart")
                    local hum = p.Character:FindFirstChildOfClass("Humanoid")
                    if hrp and hum and hum.Health>0 then closestHitPart = hrp break end
                end
            end
        end
    end
    closestKnifePart = nil
    if Config.KnifeSilentAim and knifeEquipped then
        local vp = Camera.ViewportSize
        local center = Vector2.new(vp.X/2, vp.Y/2)
        local best, bestD = nil, math.huge
        for _, p in ipairs(Players:GetPlayers()) do
            if p~=LocalPlayer and p.Character then
                local hrp = p.Character:FindFirstChild("HumanoidRootPart")
                local hum = p.Character:FindFirstChildOfClass("Humanoid")
                if hrp and hum and hum.Health>0 and RoleCache[p.Name]~="Murderer" then
                    local sp, on = Camera:WorldToViewportPoint(hrp.Position)
                    if on then
                        local d = (Vector2.new(sp.X, sp.Y)-center).Magnitude
                        if d<bestD then bestD=d best=hrp end
                    end
                end
            end
        end
        closestKnifePart = best
    end
end)

-- Detecta faca equipada
task.spawn(function()
    while true do
        knifeEquipped = false
        local char = LocalPlayer.Character
        if char then
            for _,i in ipairs(char:GetChildren()) do
                if i:IsA("Tool") and (i.Name:lower():find("knife") or i.Name:lower():find("fac")) then knifeEquipped=true break end
            end
        end
        task.wait(0.3)
    end
end)

-- =====================================================================
-- GRAB GUN
-- =====================================================================
local function PerformGrabGun()
    PlayClick()
    local gunDrop = Workspace:FindFirstChild("GunDrop", true) or foundGunDrop
    local char = LocalPlayer.Character
    local root = char and char:FindFirstChild("HumanoidRootPart")
    local gdPart = gunDrop
    if gunDrop and not gunDrop:IsA("BasePart") then gdPart = gunDrop:FindFirstChild("Handle", true) or gunDrop:FindFirstChildWhichIsA("BasePart", true) end
    if gdPart and root then
        gdPart.CanCollide = false
        gdPart.CFrame = root.CFrame + Vector3.new(0,0,-2)
        gdPart.AssemblyLinearVelocity = Vector3.zero
        if GrabBtn then
            GrabBtn.Text="SUCCESS" GrabBtn.TextColor3=Color3.fromRGB(0,255,100)
            task.delay(0.6, function() if GrabBtn then GrabBtn.Text="GRAB GUN" GrabBtn.TextColor3=Theme.Accent end end)
        end
        return true
    end
    CaduNotify("GRAB GUN", "Gun drop not found!", 2)
    return false
end

-- Auto grab gun
RunService.Heartbeat:Connect(function()
    if not Config.AutoGrabGun then return end
    if MyRole()=="Murderer" then return end
    local char = LocalPlayer.Character
    local root = char and char:FindFirstChild("HumanoidRootPart")
    local gd = foundGunDrop
    if root and gd and gd:IsA("BasePart") then
        if (root.Position - gd.Position).Magnitude <= (Config.GrabDistance or 15) then
            pcall(function()
                gd.CanCollide=false
                gd.CFrame = root.CFrame + Vector3.new(0,0,-2)
                gd.AssemblyLinearVelocity = Vector3.zero
            end)
        end
    end
end)

-- =====================================================================
-- KNIFE: aura / homing / kill all
-- =====================================================================
local function GetKnifeRemote()
    local char = LocalPlayer.Character
    if not char then return nil end
    local bp = LocalPlayer:FindFirstChildOfClass("Backpack")
    local tool = char:FindFirstChild("Knife") or (bp and bp:FindFirstChild("Knife"))
    if not tool then return nil end
    local r = tool:FindFirstChild("HandleTouched", true)
    if r then return r end
    local ev = tool:FindFirstChild("Events", true)
    return ev and (ev:FindFirstChild("HandleTouched") or ev:FindFirstChild("Hit") or ev:FindFirstChild("KnifeHit"))
end

local function KnifeHitTarget(targetRoot)
    local remote = GetKnifeRemote()
    if remote then
        local ok = pcall(function() remote:FireServer(targetRoot) end)
        if ok then return true end
        pcall(function() remote:FireServer(targetRoot.CFrame) end)
    end
    return false
end

local function KillAll()
    if RoleCache[LocalPlayer.Name] ~= "Murderer" then
        CaduNotify("KILL ALL", "You must be the Murderer to use this!", 3)
        return
    end
    
    local myChar = LocalPlayer.Character
    local knife = myChar and myChar:FindFirstChild("Knife")
    
    if not knife then
        knife = LocalPlayer.Backpack:FindFirstChild("Knife")
    end
    
    if knife and knife:FindFirstChild("Handle") then
        local killed = 0
        
        for _, enemy in ipairs(Players:GetPlayers()) do
            if enemy ~= LocalPlayer and enemy.Character then
                local eRoot = enemy.Character:FindFirstChild("HumanoidRootPart")
                local eHum = enemy.Character:FindFirstChild("Humanoid")
                local eRole = RoleCache[enemy.Name]
                
                if eRoot and eHum and eHum.Health > 0 and eRole ~= "Murderer" and eRole ~= "Lobby" then
                    eRoot.CFrame = knife.Handle.CFrame
                    eRoot.AssemblyLinearVelocity = Vector3.new(0,0,0)
                    eRoot.AssemblyAngularVelocity = Vector3.new(0,0,0)
                    
                    local remote = GetKnifeRemote()
                    if remote then
                        pcall(function()
                            remote:FireServer(eRoot)
                        end)
                    end
                    
                    killed = killed + 1
                    
                    if Config.KnifeLegitMode then
                        break
                    end
                end
            end
        end
        
        if killed > 0 then
            CaduNotify("KILL ALL", "Attempted to kill " .. killed .. " players.", 3)
        else
            CaduNotify("KILL ALL", "No valid targets found.", 3)
        end
    else
        CaduNotify("KILL ALL", "You need a knife!", 3)
    end
end

task.spawn(function()
    while true do
        if Config.KnifeAura and MyRole()=="Murderer" then
            local char = LocalPlayer.Character
            local knife = char and char:FindFirstChild("Knife")
            local myRoot = char and char:FindFirstChild("HumanoidRootPart")
            if knife and knife:FindFirstChild("Handle") and myRoot then
                for _, enemy in ipairs(Players:GetPlayers()) do
                    if enemy~=LocalPlayer and enemy.Character then
                        local eroot = enemy.Character:FindFirstChild("HumanoidRootPart")
                        local ehum = enemy.Character:FindFirstChildOfClass("Humanoid")
                        local erole = RoleCache[enemy.Name]
                        if eroot and ehum and ehum.Health>0 and erole~="Murderer" and erole~="Lobby" then
                            if (eroot.Position-myRoot.Position).Magnitude <= (Config.KnifeAuraDist or 15) then
                                eroot.CFrame = knife.Handle.CFrame
                                eroot.AssemblyLinearVelocity = Vector3.zero
                                eroot.AssemblyAngularVelocity = Vector3.zero
                                local remote = GetKnifeRemote()
                                KnifeHitTarget(eroot)
                                if Config.KnifeLegitMode then break end
                            end
                        end
                    end
                end
            end
        end
        task.wait()
    end
end)

RunService.RenderStepped:Connect(function()
    if not (Config.KnifeHoming and MyRole()=="Murderer") then return end
    for _, obj in ipairs(Workspace:GetChildren()) do
        if obj.Name=="ThrowingKnife" then
            local isMine = LocalPlayer.Character and obj:IsDescendantOf(LocalPlayer.Character)
            if not isMine then
                local knifePos = nil
                local bp = obj:FindFirstChild("BladePosition")
                local hd = obj:FindFirstChild("Handle")
                if bp and bp:IsA("BasePart") then knifePos = bp.Position
                elseif obj:IsA("BasePart") then knifePos = obj.Position
                elseif hd and hd:IsA("BasePart") then knifePos = hd.Position end
                if knifePos then
                    for _, plr in ipairs(Players:GetPlayers()) do
                        if plr~=LocalPlayer and plr.Character then
                            local eroot = plr.Character:FindFirstChild("HumanoidRootPart")
                            local role = RoleCache[plr.Name]
                            if eroot and role~="Lobby" and role~="Murderer" then
                                if (knifePos-eroot.Position).Magnitude <= (Config.KnifeTriggerDist or 25) then
                                    eroot.CFrame = CFrame.new(knifePos)
                                    eroot.AssemblyLinearVelocity = Vector3.zero
                                    local remote = GetKnifeRemote()
                                    KnifeHitTarget(eroot)
                                    if Config.KnifeLegitMode then break end
                                end
                            end
                        end
                    end
                end
            end
        end
    end
end)

-- =====================================================================
-- HITBOX / ANTI-FLING / MOVIMENTO / SECOND LIFE
-- =====================================================================
RunService.RenderStepped:Connect(function()
    if Config.HitboxExpand then
        local sz = Vector3.new(Config.HitboxSize, Config.HitboxSize, Config.HitboxSize)
        for _, plr in ipairs(Players:GetPlayers()) do
            if plr~=LocalPlayer and plr.Character then
                local root = plr.Character:FindFirstChild("HumanoidRootPart")
                if root then
                    if not originalHitboxSizes[root] then originalHitboxSizes[root]=root.Size end
                    root.Size = sz
                    root.Transparency = Config.HitboxVisible and 0.5 or 1
                    root.CanCollide = false
                end
            end
        end
    elseif next(originalHitboxSizes) then
        for root, sz in pairs(originalHitboxSizes) do
            if root and root.Parent then root.Size=sz root.Transparency=1 root.CanCollide=true end
        end
        originalHitboxSizes = {}
    end
end)

RunService.Stepped:Connect(function()
    if Config.AntiFling then
        for _, plr in ipairs(Players:GetPlayers()) do
            if plr~=LocalPlayer and plr.Character then
                for _, part in ipairs(plr.Character:GetDescendants()) do
                    if part:IsA("BasePart") and part.CanCollide and part.Name~="HumanoidRootPart" then
                        part.CanCollide = false
                    end
                end
            end
        end
    end
    if Config.Noclip then
        local char = LocalPlayer.Character
        if char then
            for _, part in ipairs(char:GetDescendants()) do
                if part:IsA("BasePart") and part.CanCollide then part.CanCollide=false end
            end
        end
    end
end)

RunService.RenderStepped:Connect(function()
    local char = LocalPlayer.Character
    if not char then return end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if hum then
        if Config.WalkSpeedEnabled then hum.WalkSpeed = Config.WalkSpeedValue end
        if Config.JumpPowerEnabled then hum.UseJumpPower=true hum.JumpPower=Config.JumpPowerValue end
    end
end)

UserInputService.JumpRequest:Connect(function()
    if Config.InfiniteJump then
        local char = LocalPlayer.Character
        local hum = char and char:FindFirstChildOfClass("Humanoid")
        if hum then hum:ChangeState(Enum.HumanoidStateType.Jumping) end
    end
end)

local function ApplySecondLife(state)
    if secondLifeConn then secondLifeConn:Disconnect() secondLifeConn=nil end
    if not state then return end
    local function setup(char)
        local hum = char and char:FindFirstChildOfClass("Humanoid")
        if hum then
            if secondLifeConn then secondLifeConn:Disconnect() end
            secondLifeConn = hum.HealthChanged:Connect(function()
                if hum.Health < hum.MaxHealth then hum.Health = hum.MaxHealth end
            end)
        end
    end
    if LocalPlayer.Character then setup(LocalPlayer.Character) end
    LocalPlayer.CharacterAdded:Connect(function(c) task.wait(0.5) if Config.SecondLife then setup(c) end end)
end

-- =====================================================================
-- FLY / FULLBRIGHT
-- =====================================================================
local flyBV, flyBG = nil, nil
local savedLighting = {}
RunService.RenderStepped:Connect(function()
    if Config.FullBright then
        if not savedLighting.Ambient then
            savedLighting = {Ambient=Lighting.Ambient, Top=Lighting.ColorShift_Top, Bottom=Lighting.ColorShift_Bottom, Bright=Lighting.Brightness}
        end
        Lighting.Ambient = Color3.new(1,1,1)
        Lighting.ColorShift_Top = Color3.new(1,1,1)
        Lighting.ColorShift_Bottom = Color3.new(1,1,1)
        Lighting.Brightness = 2
    elseif savedLighting.Ambient then
        Lighting.Ambient = savedLighting.Ambient
        Lighting.ColorShift_Top = savedLighting.Top
        Lighting.ColorShift_Bottom = savedLighting.Bottom
        Lighting.Brightness = savedLighting.Bright
        savedLighting = {}
    end

    local char = LocalPlayer.Character
    local root = char and char:FindFirstChild("HumanoidRootPart")
    if Config.FlyEnabled and root then
        if not flyBV then
            flyBV = Instance.new("BodyVelocity") flyBV.MaxForce=Vector3.new(9e9,9e9,9e9) flyBV.Parent=root
            flyBG = Instance.new("BodyGyro") flyBG.MaxTorque=Vector3.new(9e9,9e9,9e9) flyBG.P=1000 flyBG.Parent=root
        end
        local cam = Workspace.CurrentCamera
        local dir = Vector3.zero
        if UserInputService:IsKeyDown(Enum.KeyCode.W) then dir = dir + cam.CFrame.LookVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.S) then dir = dir - cam.CFrame.LookVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.A) then dir = dir - cam.CFrame.RightVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.D) then dir = dir + cam.CFrame.RightVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.Space) then dir = dir + Vector3.new(0,1,0) end
        if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then dir = dir - Vector3.new(0,1,0) end
        flyBV.Velocity = dir * (Config.FlySpeed or 50)
        flyBG.CFrame = cam.CFrame
    else
        if flyBV then flyBV:Destroy() flyBV=nil end
        if flyBG then flyBG:Destroy() flyBG=nil end
    end
end)

-- =====================================================================
-- DESYNC / GHOST (base original restaurada)
-- =====================================================================
local function setTransparency(character, transparency)
    for _, part in pairs(character:GetDescendants()) do
        if part:IsA("BasePart") or part:IsA("Decal") then
            if part.Name ~= "HumanoidRootPart" then
                part.Transparency = transparency
            end
        end
    end
end

local function setHumanoidRootPartTransparency(character, transparency)
    local humanoidRootPart = character:FindFirstChild("HumanoidRootPart")
    if humanoidRootPart and humanoidRootPart:IsA("BasePart") then
        humanoidRootPart.Transparency = transparency
    end
end

local function CreateGhostPartOrig(cframe)
    if ghostPart then ghostPart:Destroy() end
    
    local ghostColor = Theme.Ghost
    
    local ghost = Instance.new("Part")
    ghost.Name = "CaduDesyncGhost"
    ghost.Size = Vector3.new(4, 6, 4)
    ghost.Shape = Enum.PartType.Cylinder
    ghost.CFrame = cframe * CFrame.Angles(0, 0, math.rad(90))
    ghost.Anchored = true
    ghost.CanCollide = false
    ghost.Material = Enum.Material.ForceField
    ghost.Color = ghostColor
    ghost.Transparency = 0
    ghost.CastShadow = false
    ghost.Parent = Workspace
    
    local highlight = Instance.new("Highlight")
    highlight.Adornee = ghost
    highlight.FillColor = ghostColor
    highlight.OutlineColor = Color3.fromRGB(255, 255, 255)
    highlight.FillTransparency = 0.8
    highlight.OutlineTransparency = 0.2
    highlight.Parent = ghost
    
    local bbGui = Instance.new("BillboardGui")
    bbGui.Adornee = ghost
    bbGui.Size = UDim2.new(0, 200, 0, 50)
    bbGui.StudsOffset = Vector3.new(0, 4, 0)
    bbGui.AlwaysOnTop = true
    
    local txt = Instance.new("TextLabel", bbGui)
    txt.Size = UDim2.new(1, 0, 1, 0)
    txt.BackgroundTransparency = 1
    txt.Text = "SERVER POSITION"
    txt.Font = Enum.Font.Oswald
    txt.TextColor3 = ghostColor
    txt.TextStrokeTransparency = 0
    txt.TextSize = 14
    bbGui.Parent = ghost
    
    local info = TweenInfo.new(2, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut, -1, true)
    local tween = TweenService:Create(highlight, info, {FillTransparency = 0.5})
    tween:Play()
    
    return ghost
end

local function ToggleDesync()
    PlayClickSound()
    desync_on = not desync_on
    
    local character = LocalPlayer.Character
    if not character then return end
    
    if desync_on then
        local originalCFrame = character.HumanoidRootPart.CFrame
        
        desyncChair = Instance.new('Seat', Workspace)
        desyncChair.Anchored = false
        desyncChair.CanCollide = false
        desyncChair.Name = 'CaduDesyncChair'
        desyncChair.Transparency = 1
        desyncChair.CFrame = originalCFrame
        
        local torso = character:FindFirstChild("Torso") or character:FindFirstChild("UpperTorso")
        if torso then
            desyncWeld = Instance.new("Weld", desyncChair)
            desyncWeld.Part0 = desyncChair
            desyncWeld.Part1 = torso
        end
        
        setTransparency(character, 0)
        setHumanoidRootPartTransparency(character, 1)
        
        ghostPart = CreateGhostPartOrig(originalCFrame)
        
        DesyncBtn.Text = "ACTIVE"
        DesyncBtn.TextColor3 = Color3.fromRGB(0, 255, 150)
        if DesyncStroke then DesyncStroke.Color = Color3.fromRGB(0, 255, 150) end
        
        CaduNotify("DESYNC", "Fake Position Enabled!", 3)
    else
        if desyncChair then 
            desyncChair:Destroy() 
            desyncChair = nil 
        end
        
        if ghostPart then 
            ghostPart:Destroy() 
            ghostPart = nil 
        end
        
        desyncWeld = nil
        
        setTransparency(character, 0)
        setHumanoidRootPartTransparency(character, 1)
        
        DesyncBtn.Text = "DESYNC"
        DesyncBtn.TextColor3 = Theme.Ghost
        if DesyncStroke then DesyncStroke.Color = Theme.Ghost end
        
        CaduNotify("DESYNC", "Fake Position Disabled!", 3)
    end
end

local function ToggleInvis()
    PlayClick()
    local char = LocalPlayer.Character
    if not char then return end
    local hrp = char:FindFirstChild("HumanoidRootPart")
    local anyVisible = false
    for _, p in ipairs(char:GetDescendants()) do
        if p:IsA("BasePart") and p.Name~="HumanoidRootPart" then
            if p.Transparency < 1 then anyVisible=true end
        end
    end
    local target = anyVisible and 1 or 0
    for _, p in ipairs(char:GetDescendants()) do
        if p:IsA("BasePart") and p.Name~="HumanoidRootPart" then p.Transparency = target end
        if p:IsA("Accessory") and p:FindFirstChild("Handle") then p.Handle.Transparency = target end
    end
    if hrp then hrp.Transparency = target==1 and 0.8 or 1 end
    CaduNotify("GHOST", target==1 and "Invisible ON" or "Invisible OFF", 2)
end

-- =====================================================================
-- FLING
-- =====================================================================
local function FlingPlayer(targetPlayer)
    flingInProgress = true
    local myChar = LocalPlayer.Character
    local myHum = myChar and myChar:FindFirstChildOfClass("Humanoid")
    local myRoot = myChar and myChar:FindFirstChild("HumanoidRootPart")
    if not (myChar and myHum and myRoot) then flingInProgress=false return end
    local tChar = targetPlayer and targetPlayer.Character
    local tHum = tChar and tChar:FindFirstChildOfClass("Humanoid")
    local tRoot = tHum and tHum.RootPart
    local tHead = tChar and tChar:FindFirstChild("Head")
    local targetPart = tRoot or tHead
    if not targetPart then flingInProgress=false return end
    local oldPos = myRoot.CFrame
    local bv = Instance.new("BodyVelocity") bv.Name="FlingVelocity"
    bv.Velocity=Vector3.new(9e8,9e8,9e8) bv.MaxForce=Vector3.new(math.huge,math.huge,math.huge) bv.Parent=myRoot
    pcall(function() myHum:SetStateEnabled(Enum.HumanoidStateType.Seated, false) end)
    local start = tick() local ang = 0
    local okFling, errFling = pcall(function()
        repeat
            if not (myRoot and targetPart and targetPart.Parent) then break end
            ang = ang + 100
            local offs = {Vector3.new(0,1.5,0), Vector3.new(0,-1.5,0), Vector3.new(2.25,1.5,-2.25), Vector3.new(-2.25,-1.5,2.25)}
            for _, off in ipairs(offs) do
                local cf = CFrame.new(targetPart.Position) * CFrame.new(off) * CFrame.Angles(math.rad(ang),0,0)
                myRoot.CFrame = cf
                myRoot.AssemblyLinearVelocity = Vector3.new(9e7,9e8,9e7)
                myRoot.AssemblyAngularVelocity = Vector3.new(9e8,9e8,9e8)
                task.wait()
            end
        until targetPart.AssemblyLinearVelocity.Magnitude > 500 or tick()-start > 2.5
    end)
    if bv and bv.Parent then bv:Destroy() end
    pcall(function() myHum:SetStateEnabled(Enum.HumanoidStateType.Seated, true) end)
    local t0 = tick()
    repeat
        if myRoot and myRoot.Parent then
            myRoot.CFrame = oldPos * CFrame.new(0,0.5,0)
            for _, part in ipairs(myChar:GetChildren()) do
                if part:IsA("BasePart") then part.AssemblyLinearVelocity=Vector3.zero part.AssemblyAngularVelocity=Vector3.zero end
            end
        end
        task.wait()
    until (myRoot and myRoot.Parent and (myRoot.Position-oldPos.Position).Magnitude < 25) or tick()-t0 > 3
    if Workspace.CurrentCamera and myHum then Workspace.CurrentCamera.CameraSubject = myHum end
    flingInProgress = false
    flingActive = false
    if not okFling then warn("[Cadu Fling]", errFling) end
end

local function StartFling(target)
    if flingInProgress then CaduNotify("FLING","Wait, fling in progress!",2) return end
    if flingThread then pcall(function() task.cancel(flingThread) end) flingThread=nil end
    flingActive=false flingAllActive=false
    if target=="all" then
        flingAllActive=true
        flingThread = task.spawn(function()
            flingInProgress=true
            local players = {}
            for _,p in ipairs(Players:GetPlayers()) do if p~=LocalPlayer then table.insert(players,p) end end
            local idx = 1
            while flingAllActive and #players>0 do
                local t = players[idx]
                if t and t.Character then
                    local h = t.Character:FindFirstChildOfClass("Humanoid")
                    if h and h.Health>0 then flingActive=true flingTargetPlayer=t FlingPlayer(t) end
                end
                idx = idx % #players + 1
                task.wait(0.4)
            end
            flingInProgress=false flingActive=false
        end)
    else
        local tp = nil
        if type(target)=="string" then
            for name, role in pairs(RoleCache) do if role==target then tp=Players:FindFirstChild(name) break end end
        else tp = target end
        if tp then flingActive=true flingTargetPlayer=tp flingThread=task.spawn(FlingPlayer, tp)
        else CaduNotify("FLING","Target not found!",2) end
    end
end

local function StopFling()
    flingActive=false flingAllActive=false
    if flingThread then pcall(function() task.cancel(flingThread) end) flingThread=nil end
    Config.FlingSheriff=false Config.FlingMurderer=false Config.FlingHero=false Config.FlingAll=false
    flingInProgress=false
end

local function ToggleFling(role)
    PlayClick()
    if flingInProgress then CaduNotify("FLING","Wait, fling in progress!",2) return end
    local flag = (role=="Sheriff" and Config.FlingSheriff) or (role=="Murderer" and Config.FlingMurderer) or (role=="Hero" and Config.FlingHero)
    StopFling()
    if not flag then
        StartFling(role)
        if role=="Sheriff" then Config.FlingSheriff=true elseif role=="Murderer" then Config.FlingMurderer=true elseif role=="Hero" then Config.FlingHero=true end
    end
end

local function ToggleFlingAll()
    PlayClick()
    if flingInProgress then CaduNotify("FLING","Wait, fling in progress!",2) return end
    local was = Config.FlingAll
    StopFling()
    if not was then StartFling("all") Config.FlingAll=true end
end

-- =====================================================================
-- ESP / TRACERS (v2.4 - refeito e corrigido)
-- =====================================================================
local TracerGui = Instance.new("ScreenGui") TracerGui.Name="CaduTracersGui" TracerGui.Parent=CoreGui TracerGui.ResetOnSpawn=false TracerGui.ZIndexBehavior=Enum.ZIndexBehavior.Sibling
local espCache = {}
local gunTracerLine = nil
local ghostTracerLine = nil

-- Mapa role do jogo -> prefixo das Config (Murderer_Fill nao existe, o certo e Murder_Fill)
local ROLE_PREFIX = {
    Murderer = "Murder",
    Sheriff = "Sheriff",
    Hero = "Hero",
    Innocent = "Innocent",
}

local function EspColor(role)
    return RoleColors[role] or RoleColors.Lobby
end

local function EspEnabledFor(role)
    local prefix = ROLE_PREFIX[role] or "Lobby"
    return Config[prefix.."_Fill"] or Config[prefix.."_Outline"] or Config[prefix.."_Tracer"]
        or Config[prefix.."_Name"] or Config[prefix.."_Dist"]
end

local function MakeTracerLine()
    local f = Instance.new("Frame")
    f.BorderSizePixel = 0
    f.BackgroundColor3 = Color3.fromRGB(255,255,255)
    f.BackgroundTransparency = 0.15
    f.ZIndex = 5
    f.Parent = TracerGui
    return f
end

local function UpdateLine(frame, fromPos, toPos, color)
    local cam = Workspace.CurrentCamera
    if not cam then frame.Visible=false return end
    local a, onA = cam:WorldToViewportPoint(fromPos)
    local b, onB = cam:WorldToViewportPoint(toPos)
    if not (onA and onB) then frame.Visible=false return end
    local p1 = Vector2.new(a.X, a.Y)
    local p2 = Vector2.new(b.X, b.Y)
    -- tracer nasce do centro inferior da tela (padrao ESP)
    local startP = Vector2.new(cam.ViewportSize.X/2, cam.ViewportSize.Y)
    local mid = (startP + p2)/2
    local len = (p2 - startP).Magnitude
    local angle = math.deg(math.atan2(p2.Y-startP.Y, p2.X-startP.X))
    frame.Visible = true
    frame.Size = UDim2.new(0, len, 0, 2)
    frame.Position = UDim2.new(0, mid.X, 0, mid.Y)
    frame.AnchorPoint = Vector2.new(0.5, 0.5)
    frame.Rotation = angle
    frame.BackgroundColor3 = color
end

local function GetHolder(char)
    local h = char:FindFirstChild("CaduESP_Holder")
    if not h then
        h = Instance.new("Highlight")
        h.Name = "CaduESP_Holder"
        h.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
        h.Parent = char
    end
    return h
end

local function GetBillboard(part, name)
    local bb = part:FindFirstChild(name)
    if not bb then
        bb = Instance.new("BillboardGui")
        bb.Name = name
        bb.Size = UDim2.new(0,160,0,44)
        bb.StudsOffset = Vector3.new(0,2.8,0)
        bb.AlwaysOnTop = true
        bb.MaxDistance = 10000
        bb.Parent = part
        local t = Instance.new("TextLabel")
        t.Name = "Txt"
        t.Size = UDim2.new(1,0,1,0)
        t.BackgroundTransparency = 1
        t.Font = Enum.Font.GothamBlack
        t.TextSize = 13
        t.TextStrokeTransparency = 0.3
        t.TextStrokeColor3 = Color3.new(0,0,0)
        t.TextWrapped = true
        t.Parent = bb
    end
    return bb
end

local function SetBillboardText(part, name, text, color)
    local bb = GetBillboard(part, name)
    bb.Enabled = true
    local txt = bb:FindFirstChild("Txt")
    if txt then
        if txt.Text ~= text then txt.Text = text end
        txt.TextColor3 = color
    end
    return bb
end

local function UpdateESP()
    local camPos = Camera.CFrame.Position
    local fillT = Config.FillTransparency or 0.5
    local outT = Config.OutlineTransparency or 0

    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= LocalPlayer then
            local role = RoleCache[plr.Name] or "Lobby"
            local prefix = ROLE_PREFIX[role] or "Lobby"
            local color = EspColor(role)
            local char = plr.Character
            local data = espCache[plr]
            if not data then data = {line = MakeTracerLine()} espCache[plr] = data end

            local showFill    = Config[prefix.."_Fill"] == true
            local showOutline = Config[prefix.."_Outline"] == true
            local showTracer  = Config[prefix.."_Tracer"] == true
            local showName    = Config[prefix.."_Name"] == true
            local showDist    = Config[prefix.."_Dist"] == true

            local root = char and char:FindFirstChild("HumanoidRootPart")
            local hum  = char and char:FindFirstChildOfClass("Humanoid")
            local alive = hum and hum.Health > 0

            if char and root and alive then
                -- Highlight (Fill / Outline)
                local hl = char:FindFirstChild("CaduESP_Holder")
                if showFill or showOutline then
                    if not hl then hl = GetHolder(char) end
                    hl.Enabled = true
                    hl.FillColor = color
                    hl.OutlineColor = color
                    hl.FillTransparency = showFill and fillT or 1
                    hl.OutlineTransparency = showOutline and outT or 1
                elseif hl then
                    hl.Enabled = false
                end

                -- Tracer
                if showTracer then
                    UpdateLine(data.line, camPos, root.Position, color)
                else
                    data.line.Visible = false
                end

                -- Nome / Distancia
                local bb = root:FindFirstChild("CaduESP_Billboard")
                if showName or showDist then
                    local parts = {}
                    if showName then table.insert(parts, "["..string.upper(role).."] "..plr.Name) end
                    if showDist then table.insert(parts, math.floor((root.Position-camPos).Magnitude).."m") end
                    SetBillboardText(root, "CaduESP_Billboard", table.concat(parts, "  "), color)
                elseif bb then
                    bb.Enabled = false
                end
            else
                -- Sem personagem / morto: esconde tudo
                data.line.Visible = false
                if char then
                    local hl = char:FindFirstChild("CaduESP_Holder")
                    if hl then hl.Enabled = false end
                    if root then
                        local bb = root:FindFirstChild("CaduESP_Billboard")
                        if bb then bb.Enabled = false end
                    end
                end
            end
        end
    end

    -- Gun Drop ESP
    local gd = foundGunDrop
    if not gunTracerLine then gunTracerLine = MakeTracerLine() end
    local gdPart = gd
    if gd and not gd:IsA("BasePart") then
        gdPart = gd:FindFirstChildWhichIsA("BasePart", true)
    end
    if gdPart and gdPart.Parent then
        local hl = gdPart:FindFirstChild("CaduESP_Holder")
        if Config.Gun_Fill or Config.Gun_Outline then
            if not hl then
                hl = Instance.new("Highlight")
                hl.Name = "CaduESP_Holder"
                hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
                hl.Parent = gdPart
            end
            hl.Enabled = true
            hl.FillColor = RoleColors.Gun
            hl.OutlineColor = RoleColors.Gun
            hl.FillTransparency = Config.Gun_Fill and fillT or 1
            hl.OutlineTransparency = Config.Gun_Outline and outT or 1
        elseif hl then
            hl.Enabled = false
        end
        if Config.Gun_Tracer then
            UpdateLine(gunTracerLine, camPos, gdPart.Position, RoleColors.Gun)
        else
            gunTracerLine.Visible = false
        end
        local bb = gdPart:FindFirstChild("CaduESP_Billboard")
        if Config.Gun_Name or Config.Gun_Dist then
            local parts = {}
            if Config.Gun_Name then table.insert(parts, "[GUN]") end
            if Config.Gun_Dist then table.insert(parts, math.floor((gdPart.Position-camPos).Magnitude).."m") end
            SetBillboardText(gdPart, "CaduESP_Billboard", table.concat(parts, "  "), RoleColors.Gun)
        elseif bb then
            bb.Enabled = false
        end
    else
        gunTracerLine.Visible = false
    end

    -- Ghost (Desync) tracer
    if ghostPart and ghostPart.Parent and Config.DesyncEnabled then
        if not ghostTracerLine then ghostTracerLine = MakeTracerLine() end
        UpdateLine(ghostTracerLine, camPos, ghostPart.Position, Theme.Ghost)
    elseif ghostTracerLine then
        ghostTracerLine.Visible = false
    end
end

local function AnyEspOn()
    local prefixes = {"Murder","Sheriff","Hero","Innocent","Lobby"}
    for _, prefix in ipairs(prefixes) do
        if Config[prefix.."_Fill"] or Config[prefix.."_Outline"] or Config[prefix.."_Tracer"] or Config[prefix.."_Name"] or Config[prefix.."_Dist"] then
            return true
        end
    end
    if Config.Gun_Fill or Config.Gun_Outline or Config.Gun_Tracer or Config.Gun_Name or Config.Gun_Dist then
        return true
    end
    return false
end

RunService.RenderStepped:Connect(function()
    if AnyEspOn() then
        local ok, err = pcall(UpdateESP)
        if not ok then warn("[Cadu ESP]", err) end
    end
end)

Players.PlayerRemoving:Connect(function(plr)
    local d = espCache[plr]
    if d and d.line then d.line:Destroy() end
    espCache[plr] = nil
end)

-- =====================================================================
-- COINS / AUTO FARM / OTIMIZACAO
-- =====================================================================
local function ApplyCoinsRemove(state)
    if coinsRemoveConn then coinsRemoveConn:Disconnect() coinsRemoveConn=nil end
    if state then
        for _, obj in ipairs(Workspace:GetDescendants()) do
            if obj.Name=="Coin_Server" and obj:IsA("BasePart") then pcall(function() obj:Destroy() end) end
        end
        coinsRemoveConn = Workspace.DescendantAdded:Connect(function(obj)
            if obj.Name=="Coin_Server" and obj:IsA("BasePart") then task.wait(0.1) pcall(function() obj:Destroy() end) end
        end)
    end
end

local function ApplyOptimizerCoins(state)
    if optimizerCoinsConn then optimizerCoinsConn:Disconnect() optimizerCoinsConn=nil end
    if state then
        local function opt(obj)
            if obj.Name=="Coin_Server" and obj:IsA("BasePart") and obj.Parent then
                obj.Material = Enum.Material.Plastic
                obj.Color = Color3.fromRGB(255,255,0)
                for _, e in ipairs(obj:GetChildren()) do if e:IsA("ParticleEmitter") then e.Enabled=false end end
            end
        end
        for _, obj in ipairs(Workspace:GetDescendants()) do opt(obj) end
        optimizerCoinsConn = Workspace.DescendantAdded:Connect(function(obj) task.wait(0.1) opt(obj) end)
    end
end

local function ApplyCoinsReach(state)
    if coinReachConn then coinReachConn:Disconnect() coinReachConn=nil end
    if state then
        coinOrig = {}
        local function grow(obj)
            if obj.Name=="Coin_Server" and obj:IsA("BasePart") then
                if not coinOrig[obj] then coinOrig[obj]=obj.Size end
                obj.Size = coinOrig[obj] * 4
            end
        end
        for _, obj in ipairs(Workspace:GetDescendants()) do grow(obj) end
        coinReachConn = Workspace.DescendantAdded:Connect(grow)
    else
        for obj, sz in pairs(coinOrig) do if obj and obj.Parent then obj.Size=sz end end
        coinOrig = {}
    end
end

local function GetMap()
    for _, o in ipairs(Workspace:GetChildren()) do
        if o:FindFirstChild("CoinContainer") and o:FindFirstChild("Spawns") then return o end
    end
    return nil
end

local function AutoFarmCoinsFunc()
    local function GetMap()
        while true do
            for _, obj in ipairs(workspace:GetChildren()) do
                if obj:GetAttribute("MapID") and obj:FindFirstChild("CoinContainer") then
                    return obj
                end
            end
            task.wait(0.1)
        end
    end

    local function getNearest()
        local map = GetMap()
        local closest, dist = nil, math.huge
        
        local char = LocalPlayer.Character
        if not char or not char:FindFirstChild("Humanoid") or char.Humanoid.Health <= 0 then
            return nil
        end
        
        local HRP = char:FindFirstChild("HumanoidRootPart")
        if not HRP then return nil end
        
        for _, coin in ipairs(map.CoinContainer:GetChildren()) do
            local v = coin:FindFirstChild("CoinVisual")
            if v and not v:GetAttribute("Collected") then
                local d = (HRP.Position - coin.Position).Magnitude
                if d < dist then
                    closest = coin
                    dist = d
                end
            end
        end
        return closest
    end

    local function tp(hp)
        local char = LocalPlayer.Character
        if not char or not char:FindFirstChild("Humanoid") then return end
        
        local HRP = char:FindFirstChild("HumanoidRootPart")
        local Humanoid = char:FindFirstChild("Humanoid")
        if not HRP or not Humanoid then return end
        
        if Humanoid.Health <= 0 then
            autoFarmRunning = false
            return
        end
        
        Humanoid:ChangeState(11)
        local d = (HRP.Position - hp.Position).Magnitude
        local t = TweenService:Create(HRP, TweenInfo.new(d / 25, Enum.EasingStyle.Linear), {CFrame = hp.CFrame})
        t:Play()
        t.Completed:Wait()
    end

    while autoFarmRunning and task.wait(0.1) do
        local char = LocalPlayer.Character
        if not char or not char:FindFirstChild("Humanoid") or char.Humanoid.Health <= 0 then
            autoFarmRunning = false
            if Config.AutoFarmCoins then
                Config.AutoFarmCoins = false
            end
            break
        end
        
        local target = getNearest()
        if target then
            tp(target)
            local v = target:FindFirstChild("CoinVisual")
            while v and not v:GetAttribute("Collected") and v.Parent do
                local char = LocalPlayer.Character
                if not char or not char:FindFirstChild("Humanoid") or char.Humanoid.Health <= 0 then
                    autoFarmRunning = false
                    break
                end
                
                local n = getNearest()
                if n and n ~= target then break end
                task.wait(0.1)
            end
        else
            task.wait(0.5)
        end
    end
end

local function ApplyAutoPrankBomb(state)
    if state then
        if prankConn then
            prankConn:Disconnect()
        end
        prankConn = Workspace.DescendantAdded:Connect(function(obj)
            if obj.Name == "Handle" then
                task.spawn(function()
                    local creator = obj:WaitForChild("creator", 0.5)
                    if creator then
                        local donoDaBomba = false
                        if creator:IsA("ObjectValue") and creator.Value == LocalPlayer then
                            donoDaBomba = true
                        elseif creator:IsA("StringValue") and creator.Value == LocalPlayer.Name then
                            donoDaBomba = true
                        elseif creator.Value == LocalPlayer.Name then
                            donoDaBomba = true
                        end

                        if donoDaBomba then
                            local character = LocalPlayer.Character
                            if character then
                                local rootPart = character:FindFirstChild("HumanoidRootPart")
                                local humanoid = character:FindFirstChild("Humanoid")
                                if rootPart and humanoid and obj:IsA("BasePart") then
                                    obj.CFrame = rootPart.CFrame * CFrame.new(0, -3, 0)
                                    humanoid:ChangeState(Enum.HumanoidStateType.Jumping)
                                end
                            end
                        end
                    end
                end)
            end
        end)
    else
        if prankConn then
            prankConn:Disconnect()
            prankConn = nil
        end
    end
end

local function ApplyDisableFootstep(state)
    if footstepConn then footstepConn:Disconnect() footstepConn=nil end
    if state then
        footstepConn = Workspace.DescendantAdded:Connect(function(obj)
            if obj.Name=="Footsteps" then task.wait(0.05) if obj.Parent then obj:Destroy() end end
        end)
    end
end

local function ApplyShowRoundTimer(state)
    if roundTimerConn then roundTimerConn:Disconnect() roundTimerConn=nil end
    if roundTimerGui then roundTimerGui:Destroy() roundTimerGui=nil end
    if not state then return end
    roundTimerGui = Instance.new("ScreenGui") roundTimerGui.Name="CaduRoundTimer" roundTimerGui.Parent=CoreGui roundTimerGui.IgnoreGuiInset=true roundTimerGui.ResetOnSpawn=false
    local fr = Instance.new("Frame") fr.Size=UDim2.new(0,150,0,40) fr.Position=UDim2.new(0.5,-75,0,20) fr.BackgroundColor3=Color3.fromRGB(0,0,0) fr.BackgroundTransparency=0.5 fr.BorderSizePixel=0 fr.Parent=roundTimerGui
    AddCorner(fr,8) AddStroke(fr, Theme.Accent, 1)
    local lbl = Instance.new("TextLabel") lbl.Size=UDim2.new(1,0,1,0) lbl.BackgroundTransparency=1 lbl.Text="00:00" lbl.TextColor3=Color3.fromRGB(255,255,255) lbl.Font=Enum.Font.GothamBlack lbl.TextSize=20 lbl.Parent=fr
    roundTimerConn = RunService.Heartbeat:Connect(function()
        local tp = Workspace:FindFirstChild("RoundTimerPart", true)
        local txt = "00:00"
        if tp then
            local sg = tp:FindFirstChildOfClass("SurfaceGui")
            local t = sg and sg:FindFirstChild("Timer")
            if t and t:IsA("TextLabel") then txt = t.Text end
        end
        if lbl.Text~=txt then lbl.Text=txt end
    end)
end

-- =====================================================================
-- BOTOES FLUTUANTES (Grab / Invis / Desync) + SHOOT
-- =====================================================================
local function MakeFloatBtn(name, text, color, posY, callback)
    local gui = Instance.new("ScreenGui") gui.Name=name gui.Parent=CoreGui gui.IgnoreGuiInset=true gui.ResetOnSpawn=false
    local fr = Instance.new("Frame") fr.Size=UDim2.new(0,96,0,32) fr.Position=UDim2.new(0.75,0,posY,0) fr.BackgroundColor3=Theme.Background fr.BackgroundTransparency=0.3 fr.BorderSizePixel=0 fr.Visible=false fr.Parent=gui
    AddCorner(fr,8) AddStroke(fr, color, 1.5)
    local btn = Instance.new("TextButton") btn.Size=UDim2.new(1,0,1,0) btn.BackgroundTransparency=1 btn.Text=text btn.TextColor3=color btn.Font=Enum.Font.GothamBlack btn.TextSize=11 btn.AutoButtonColor=false btn.Parent=fr
    btn.MouseButton1Click:Connect(function() callback(btn) end)
    MakeDraggable(fr, fr)
    return fr, btn
end

GrabFrame, GrabBtn = MakeFloatBtn("CaduGrabGunBtn","GRAB GUN",Theme.Accent,0.45, function() PerformGrabGun() end)
InvisFrame, InvisBtn = MakeFloatBtn("CaduInvisBtn","INVISIBLE",Theme.Ghost,0.55, function() ToggleInvis() end)
DesyncFrame, DesyncBtn = MakeFloatBtn("CaduDesyncBtn","DESYNC",Theme.Ghost,0.65, function() ToggleDesync() end)

ShootGui = Instance.new("ScreenGui") ShootGui.Name="CaduShootGui" ShootGui.Parent=CoreGui ShootGui.Enabled=false ShootGui.ResetOnSpawn=false ShootGui.ZIndexBehavior=Enum.ZIndexBehavior.Sibling
ShootButton = Instance.new("TextButton") ShootButton.Parent=ShootGui ShootButton.BackgroundColor3=Theme.Background ShootButton.BackgroundTransparency=0.4
ShootButton.Position=UDim2.new(0.65,0,0.6,0) ShootButton.Size=UDim2.new(0,220,0,64) ShootButton.Font=Enum.Font.GothamBlack
ShootButton.Text="CADU AIM" ShootButton.TextColor3=Theme.Accent ShootButton.TextSize=24 ShootButton.AutoButtonColor=false
AddCorner(ShootButton,12)
ShootStroke = AddStroke(ShootButton, Theme.Accent, 2)
local sg = Instance.new("UIGradient") sg.Color=ColorSequence.new{ColorSequenceKeypoint.new(0,Theme.Accent), ColorSequenceKeypoint.new(0.5,Color3.fromRGB(255,255,255)), ColorSequenceKeypoint.new(1,Theme.Accent)} sg.Rotation=45 sg.Parent=ShootStroke
MakeDraggable(ShootButton, ShootButton)
ShootButton.MouseButton1Click:Connect(function()
    PlayClick()
    if not Config.SilentAim then return end
    local ok = PerformSilentAimDirectly()
    ShootButton.Text = ok and "FIRED!" or "NO TARGET"
    ShootStroke.Color = ok and Color3.fromRGB(0,255,100) or Color3.fromRGB(255,50,50)
    task.delay(0.5, function()
        if ShootButton then ShootButton.Text="CADU AIM" ShootStroke.Color=Theme.Accent end
    end)
end)
task.spawn(function()
    while ShootGui and ShootGui.Parent do
        if ShootGui.Enabled then sg.Rotation = (sg.Rotation+2)%360 end
        task.wait(0.03)
    end
end)
if Config.SilentAim then ShootGui.Enabled=true end

-- =====================================================================
-- GAMEPAD / TECLAS
-- =====================================================================
local function GetKeyCode(str)
    if keyCodes[str] then return keyCodes[str] end
    local ok, kc = pcall(function() return Enum.KeyCode[str] end)
    if ok then return kc end
    return nil
end

local function SetupGamepad()
    for _, c in ipairs(gamepadConns) do pcall(function() c:Disconnect() end) end
    gamepadConns = {}
    if not Config.GamepadEnabled then return end
    local sk = GetKeyCode(Config.SilentAimKey)
    if sk then
        table.insert(gamepadConns, UserInputService.InputBegan:Connect(function(input, gp)
            if not gp and input.KeyCode==sk then
                isRTPressed=true lastRTTime=tick()
                if Config.SilentAim then PerformSilentAimDirectly() end
            end
        end))
        table.insert(gamepadConns, UserInputService.InputEnded:Connect(function(input, gp)
            if not gp and input.KeyCode==sk then isRTPressed=false end
        end))
    end
    local ik = GetKeyCode(Config.InvisibleKey)
    if ik then table.insert(gamepadConns, UserInputService.InputBegan:Connect(function(input, gp) if not gp and input.KeyCode==ik then ToggleInvis() end end)) end
    local gk = GetKeyCode(Config.GrabGunKey)
    if gk then table.insert(gamepadConns, UserInputService.InputBegan:Connect(function(input, gp) if not gp and input.KeyCode==gk then PerformGrabGun() end end)) end
    task.spawn(function()
        while Config.GamepadEnabled do
            if isRTPressed and Config.SilentAim and tick()-lastRTTime>0.3 then
                PerformSilentAimDirectly() lastRTTime=tick()
            end
            task.wait(0.05)
        end
    end)
end

-- Anti Silent Aim (tecla X padrao) + atalhos
UserInputService.InputBegan:Connect(function(input, gp)
    if gp then return end
    local keyName = tostring(input.KeyCode):gsub("Enum.KeyCode.","")
    -- Anti Silent Aim completo fica no bloco restaurado abaixo (hook __index)
    if input.KeyCode==Enum.KeyCode.RightShift then
        if MainFrame then MainFrame.Visible = not MainFrame.Visible end
    end
end)

-- Hook para __index (spoof de CFrame)
local oldIndex = nil
oldIndex = hookmetamethod(game, "__index", newcclosure(function(self, key)
    if Config.AntiSilentAim and not checkcaller() then
        if key == "CFrame" and LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then
            local hum = LocalPlayer.Character:FindFirstChild("Humanoid")
            if hum and hum.Health > 0 then
                if self == LocalPlayer.Character.HumanoidRootPart then
                    return antiSilentAimData.savedCFrame or CFrame.new()
                elseif self == LocalPlayer.Character.Head then
                    local root = LocalPlayer.Character.HumanoidRootPart
                    if root and antiSilentAimData.savedCFrame then
                        return antiSilentAimData.savedCFrame + Vector3.new(0, root.Size.Y/2 + 0.5, 0)
                    end
                end
            end
        end
    end
    return oldIndex(self, key)
end))

-- Heartbeat loop para aplicar o desync
RunService.Heartbeat:Connect(function()
    if Config.AntiSilentAim then
        local char = LocalPlayer.Character
        if char then
            local root = char:FindFirstChild("HumanoidRootPart")
            local hum = char:FindFirstChild("Humanoid")
            if root and hum and hum.Health > 0 then
                -- Salva posição real
                antiSilentAimData.savedCFrame = root.CFrame
                antiSilentAimData.savedVelocity = root.AssemblyLinearVelocity

                -- Aplica posição falsa (random jitter)
                local fakeCFrame = root.CFrame * CFrame.new(0,0,0) * CFrame.Angles(
                    math.rad(math.random(-18000,18000)/100),
                    math.rad(math.random(-18000,18000)/100),
                    math.rad(math.random(-18000,18000)/100)
                )
                root.CFrame = fakeCFrame
                root.AssemblyLinearVelocity = Vector3.new(1,1,1) * 8192

                RunService.RenderStepped:Wait()

                -- Restaura posição real
                root.CFrame = antiSilentAimData.savedCFrame
                root.AssemblyLinearVelocity = antiSilentAimData.savedVelocity
            end
        end
    else
        -- Se desligado, apenas limpa os dados salvos
        antiSilentAimData.savedCFrame = nil
        antiSilentAimData.savedVelocity = nil
    end
end)

-- Input para toggle via tecla e rejoin
local function onInputBeganAntiSilent(input, gameProcessed)
    if gameProcessed then return end
    if input.KeyCode == Enum.KeyCode[Config.AntiSilentAimKey] then
        Config.AntiSilentAim = not Config.AntiSilentAim
        CaduNotify("ANTI SILENT AIM", Config.AntiSilentAim and "Ativado" or "Desativado", 2)
    elseif input.KeyCode == Enum.KeyCode.Equal then -- tecla "="
        game:GetService("TeleportService"):Teleport(game.PlaceId, LocalPlayer)
    end
end
UserInputService.InputBegan:Connect(onInputBeganAntiSilent)


-- =====================================================================
-- NOVA GUI — CADU HUB MM2
-- =====================================================================
ScreenGui = Instance.new("ScreenGui") ScreenGui.Name="CaduHubMain" ScreenGui.Parent=CoreGui ScreenGui.ResetOnSpawn=false ScreenGui.ZIndexBehavior=Enum.ZIndexBehavior.Sibling

-- Botao flutuante (logo)
ToggleButton = Instance.new("ImageButton") ToggleButton.Parent=ScreenGui
ToggleButton.Size=UDim2.new(0,48,0,48) ToggleButton.Position=UDim2.new(0.08,0,0.12,0)
ToggleButton.BackgroundColor3=Theme.Sidebar ToggleButton.Image="rbxassetid://108999865215827"
ToggleButton.ScaleType=Enum.ScaleType.Fit ToggleButton.ZIndex=100 ToggleButton.AutoButtonColor=false
AddCorner(ToggleButton,14) AddStroke(ToggleButton, Theme.Accent, 2)
MakeDraggable(ToggleButton, ToggleButton)

-- Janela principal
MainFrame = Instance.new("Frame") MainFrame.AnchorPoint=Vector2.new(0.5,0.5)
MainFrame.Size=UDim2.new(0,520,0,360) MainFrame.Position=UDim2.new(0.5,0,0.5,0)
MainFrame.BackgroundColor3=Theme.Background MainFrame.Parent=ScreenGui MainFrame.ClipsDescendants=true MainFrame.ZIndex=10
AddCorner(MainFrame,14) AddStroke(MainFrame, Theme.Accent, 2)
if Config.GuiPositions and Config.GuiPositions.MainFrame then
    local p = Config.GuiPositions.MainFrame
    if type(p)=="table" and #p==4 then MainFrame.Position=UDim2.new(p[1],p[2],p[3],p[4]) MainFrame.AnchorPoint=Vector2.new(0,0) end
end

local uiScale = Instance.new("UIScale") uiScale.Scale=Config.UiScale or 1 uiScale.Parent=MainFrame

Sidebar = Instance.new("Frame") Sidebar.Size=UDim2.new(0,132,1,0) Sidebar.BackgroundColor3=Theme.Sidebar Sidebar.Parent=MainFrame Sidebar.ZIndex=11
local sbCorner = Instance.new("UICorner") sbCorner.CornerRadius=UDim.new(0,14) sbCorner.Parent=Sidebar
local sbCover = Instance.new("Frame") sbCover.Size=UDim2.new(0,14,1,0) sbCover.Position=UDim2.new(1,-14,0,0) sbCover.BackgroundColor3=Theme.Sidebar sbCover.BorderSizePixel=0 sbCover.Parent=Sidebar sbCover.ZIndex=11
MakeDraggable(MainFrame, Sidebar)

TitleLabel = Instance.new("TextLabel") TitleLabel.Parent=Sidebar TitleLabel.Size=UDim2.new(1,0,0,34) TitleLabel.Position=UDim2.new(0,0,0,8)
TitleLabel.BackgroundTransparency=1 TitleLabel.Text="CADU HUB" TitleLabel.TextColor3=Theme.Accent TitleLabel.Font=Enum.Font.GothamBlack TitleLabel.TextSize=17 TitleLabel.ZIndex=12

local subLabel = Instance.new("TextLabel") subLabel.Parent=Sidebar subLabel.Size=UDim2.new(1,0,0,16) subLabel.Position=UDim2.new(0,0,0,40)
subLabel.BackgroundTransparency=1 subLabel.Text="MM2 - v2.4" subLabel.TextColor3=Theme.TextDim subLabel.Font=Enum.Font.GothamSemibold subLabel.TextSize=11 subLabel.ZIndex=12

local tabList = Instance.new("Frame") tabList.Size=UDim2.new(1,0,1,-120) tabList.Position=UDim2.new(0,0,0,62) tabList.BackgroundTransparency=1 tabList.Parent=Sidebar tabList.ZIndex=11
local tabLayout = Instance.new("UIListLayout") tabLayout.Padding=UDim.new(0,5) tabLayout.SortOrder=Enum.SortOrder.LayoutOrder tabLayout.Parent=tabList
local tabPad = Instance.new("UIPadding") tabPad.PaddingLeft=UDim.new(0,8) tabPad.PaddingRight=UDim.new(0,8) tabPad.Parent=tabList

local versionLabel = Instance.new("TextLabel") versionLabel.Parent=Sidebar versionLabel.Size=UDim2.new(1,0,0,18) versionLabel.Position=UDim2.new(0,0,1,-24)
versionLabel.BackgroundTransparency=1 versionLabel.Text="RightShift = abrir/fechar" versionLabel.TextColor3=Theme.TextDim versionLabel.Font=Enum.Font.GothamSemibold versionLabel.TextSize=10 versionLabel.ZIndex=12

local ContentContainer = Instance.new("Frame") ContentContainer.Size=UDim2.new(1,-142,1,-16) ContentContainer.Position=UDim2.new(0,142,0,8)
ContentContainer.BackgroundTransparency=1 ContentContainer.Parent=MainFrame ContentContainer.ZIndex=11

ToggleButton.MouseButton1Click:Connect(function()
    PlayClick()
    MainFrame.Visible = not MainFrame.Visible
    if MainFrame.Visible then
        MainFrame.Size = UDim2.new(0,0,0,0)
        TweenService:Create(MainFrame, TweenInfo.new(0.3, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Size=UDim2.new(0,520,0,360)}):Play()
    end
end)

-- Construtores de UI
local layoutOrder = 0
local function NextOrder() layoutOrder = layoutOrder + 1 return layoutOrder end

local function CreateTab(name, icon)
    local btn = Instance.new("TextButton") btn.Size=UDim2.new(1,0,0,32) btn.BackgroundColor3=Theme.Background
    btn.Text = (icon and (icon.." ") or "")..name btn.Font=Enum.Font.GothamSemibold btn.TextColor3=Theme.TextDim
    btn.TextSize=12 btn.AutoButtonColor=false btn.Parent=tabList btn.ZIndex=12 btn.LayoutOrder=#tabs+1
    AddCorner(btn,8)
    local frame = Instance.new("ScrollingFrame") frame.Size=UDim2.new(1,0,1,0) frame.BackgroundTransparency=1
    frame.ScrollBarThickness=3 frame.ScrollBarImageColor3=Theme.Accent frame.Visible=false
    frame.AutomaticCanvasSize=Enum.AutomaticSize.Y frame.CanvasSize=UDim2.new(0,0,0,0) frame.Parent=ContentContainer frame.ZIndex=11
    local lay = Instance.new("UIListLayout") lay.Padding=UDim.new(0,6) lay.SortOrder=Enum.SortOrder.LayoutOrder lay.Parent=frame
    local pad = Instance.new("UIPadding") pad.PaddingTop=UDim.new(0,4) pad.PaddingLeft=UDim.new(0,4) pad.PaddingRight=UDim.new(0,6) pad.PaddingBottom=UDim.new(0,8) pad.Parent=frame
    local entry = {Btn=btn, Frame=frame, Name=name}
    table.insert(tabs, entry)
    btn.MouseButton1Click:Connect(function()
        PlayClick()
        for _, t in ipairs(tabs) do
            t.Frame.Visible=false
            TweenService:Create(t.Btn, TweenInfo.new(0.2), {TextColor3=Theme.TextDim, BackgroundColor3=Theme.Background}):Play()
        end
        frame.Visible=true
        TweenService:Create(btn, TweenInfo.new(0.2), {TextColor3=Theme.Text, BackgroundColor3=Theme.AccentDark}):Play()
    end)
    if #tabs==1 then frame.Visible=true btn.BackgroundColor3=Theme.AccentDark btn.TextColor3=Theme.Text end
    return frame
end

local function CreateSection(parent, text)
    local lbl = Instance.new("TextLabel") lbl.Size=UDim2.new(1,-8,0,20) lbl.BackgroundTransparency=1 lbl.Text=string.upper(text)
    lbl.TextColor3=Theme.Accent lbl.Font=Enum.Font.GothamBlack lbl.TextSize=11 lbl.TextXAlignment=Enum.TextXAlignment.Left lbl.Parent=parent lbl.LayoutOrder=NextOrder()
    return lbl
end

local function CreateToggle(parent, text, default, callback)
    local fr = Instance.new("Frame") fr.Size=UDim2.new(1,-8,0,34) fr.BackgroundColor3=Theme.ItemBG fr.Parent=parent fr.LayoutOrder=NextOrder()
    AddCorner(fr,8)
    local lbl = Instance.new("TextLabel") lbl.Size=UDim2.new(0.75,0,1,0) lbl.Position=UDim2.new(0,10,0,0) lbl.BackgroundTransparency=1
    lbl.Text=text lbl.TextColor3=Theme.Text lbl.Font=Enum.Font.GothamSemibold lbl.TextSize=12 lbl.TextXAlignment=Enum.TextXAlignment.Left lbl.Parent=fr
    -- switch pill
    local track = Instance.new("Frame") track.Size=UDim2.new(0,36,0,18) track.Position=UDim2.new(1,-44,0.5,-9) track.BackgroundColor3=default and Theme.Accent or Color3.fromRGB(60,60,70) track.BorderSizePixel=0 track.Parent=fr
    AddCorner(track,9)
    local knob = Instance.new("Frame") knob.Size=UDim2.new(0,14,0,14) knob.Position=default and UDim2.new(1,-16,0.5,-7) or UDim2.new(0,2,0.5,-7) knob.BackgroundColor3=Color3.fromRGB(255,255,255) knob.BorderSizePixel=0 knob.Parent=track
    AddCorner(knob,7)
    local btn = Instance.new("TextButton") btn.Size=UDim2.new(1,0,1,0) btn.BackgroundTransparency=1 btn.Text="" btn.Parent=fr
    local state = default and true or false
    local function Refresh(anim)
        local col = state and Theme.Accent or Color3.fromRGB(60,60,70)
        local pos = state and UDim2.new(1,-16,0.5,-7) or UDim2.new(0,2,0.5,-7)
        if anim then
            TweenService:Create(track, TweenInfo.new(0.2), {BackgroundColor3=col}):Play()
            TweenService:Create(knob, TweenInfo.new(0.2), {Position=pos}):Play()
        else track.BackgroundColor3=col knob.Position=pos end
    end
    btn.MouseButton1Click:Connect(function()
        PlayClick() state = not state Refresh(true) if callback then callback(state) end
    end)
    return function(v) state = v and true or false Refresh(false) end
end

local function CreateButton(parent, text, callback)
    local fr = Instance.new("Frame") fr.Size=UDim2.new(1,-8,0,34) fr.BackgroundColor3=Theme.ItemBG fr.Parent=parent fr.LayoutOrder=NextOrder()
    AddCorner(fr,8)
    local btn = Instance.new("TextButton") btn.Size=UDim2.new(1,0,1,0) btn.BackgroundTransparency=1 btn.Text=text btn.TextColor3=Theme.Accent btn.Font=Enum.Font.GothamBold btn.TextSize=12 btn.Parent=fr
    btn.MouseButton1Click:Connect(function()
        PlayClick()
        TweenService:Create(fr, TweenInfo.new(0.08), {BackgroundColor3=Theme.AccentDark}):Play()
        task.delay(0.1, function() if fr then TweenService:Create(fr, TweenInfo.new(0.1), {BackgroundColor3=Theme.ItemBG}):Play() end end)
        if callback then callback(btn, fr) end
    end)
    return btn
end

local function CreateInput(parent, text, placeholder, defaultVal, callback)
    local fr = Instance.new("Frame") fr.Size=UDim2.new(1,-8,0,34) fr.BackgroundColor3=Theme.ItemBG fr.Parent=parent fr.LayoutOrder=NextOrder()
    AddCorner(fr,8)
    local lbl = Instance.new("TextLabel") lbl.Size=UDim2.new(0.55,0,1,0) lbl.Position=UDim2.new(0,10,0,0) lbl.BackgroundTransparency=1
    lbl.Text=text lbl.TextColor3=Theme.Text lbl.Font=Enum.Font.GothamSemibold lbl.TextSize=12 lbl.TextXAlignment=Enum.TextXAlignment.Left lbl.Parent=fr
    local box = Instance.new("TextBox") box.Size=UDim2.new(0.38,0,0,22) box.Position=UDim2.new(0.58,0,0.5,-11) box.BackgroundColor3=Theme.InputBG
    box.Text=defaultVal or "" box.PlaceholderText=placeholder box.TextColor3=Theme.Accent box.Font=Enum.Font.GothamBold box.TextSize=11 box.Parent=fr
    AddCorner(box,6) local st = AddStroke(box, Color3.fromRGB(60,60,80), 1)
    box.Focused:Connect(function() TweenService:Create(st, TweenInfo.new(0.2), {Color=Theme.Accent}):Play() end)
    box.FocusLost:Connect(function(enter)
        TweenService:Create(st, TweenInfo.new(0.2), {Color=Color3.fromRGB(60,60,80)}):Play()
        if callback then callback(box.Text) end
    end)
    return box
end

local function CreateSlider(parent, text, minv, maxv, default, callback)
    local fr = Instance.new("Frame") fr.Size=UDim2.new(1,-8,0,44) fr.BackgroundColor3=Theme.ItemBG fr.Parent=parent fr.LayoutOrder=NextOrder()
    AddCorner(fr,8)
    local lbl = Instance.new("TextLabel") lbl.Size=UDim2.new(0.6,0,0,20) lbl.Position=UDim2.new(0,10,0,4) lbl.BackgroundTransparency=1
    lbl.Text=text lbl.TextColor3=Theme.Text lbl.Font=Enum.Font.GothamSemibold lbl.TextSize=12 lbl.TextXAlignment=Enum.TextXAlignment.Left lbl.Parent=fr
    local valLbl = Instance.new("TextLabel") valLbl.Size=UDim2.new(0.35,0,0,20) valLbl.Position=UDim2.new(0.62,0,0,4) valLbl.BackgroundTransparency=1
    valLbl.Text=tostring(default) valLbl.TextColor3=Theme.Accent valLbl.Font=Enum.Font.GothamBold valLbl.TextSize=12 valLbl.TextXAlignment=Enum.TextXAlignment.Right valLbl.Parent=fr
    local track = Instance.new("Frame") track.Size=UDim2.new(1,-20,0,6) track.Position=UDim2.new(0,10,0,30) track.BackgroundColor3=Theme.InputBG track.BorderSizePixel=0 track.Parent=fr
    AddCorner(track,3)
    local fill = Instance.new("Frame") fill.BackgroundColor3=Theme.Accent fill.BorderSizePixel=0 fill.Parent=track
    AddCorner(fill,3)
    local knob = Instance.new("Frame") knob.Size=UDim2.new(0,14,0,14) knob.BackgroundColor3=Color3.fromRGB(255,255,255) knob.BorderSizePixel=0 knob.Parent=track
    AddCorner(knob,7)
    local value = default
    local function SetFromRatio(r)
        r = math.clamp(r,0,1)
        value = math.floor(minv + (maxv-minv)*r + 0.5)
        fill.Size = UDim2.new(r,0,1,0)
        knob.Position = UDim2.new(r,-7,0.5,-7)
        valLbl.Text = tostring(value)
        if callback then callback(value) end
    end
    local ratio = (default-minv)/(maxv-minv)
    fill.Size = UDim2.new(ratio,0,1,0) knob.Position = UDim2.new(ratio,-7,0.5,-7)
    local dragging=false
    track.InputBegan:Connect(function(input)
        if input.UserInputType==Enum.UserInputType.MouseButton1 or input.UserInputType==Enum.UserInputType.Touch then
            dragging=true
            local r = (input.Position.X - track.AbsolutePosition.X)/track.AbsoluteSize.X
            SetFromRatio(r)
        end
    end)
    UserInputService.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType==Enum.UserInputType.MouseMovement or input.UserInputType==Enum.UserInputType.Touch) then
            local r = (input.Position.X - track.AbsolutePosition.X)/track.AbsoluteSize.X
            SetFromRatio(r)
        end
    end)
    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType==Enum.UserInputType.MouseButton1 or input.UserInputType==Enum.UserInputType.Touch then dragging=false end
    end)
    return function(v) value=v local r=(v-minv)/(maxv-minv) fill.Size=UDim2.new(r,0,1,0) knob.Position=UDim2.new(r,-7,0.5,-7) valLbl.Text=tostring(v) end
end

local function CreateDropdown(parent, text, options, default, callback)
    local fr = Instance.new("Frame") fr.Size=UDim2.new(1,-8,0,34) fr.BackgroundColor3=Theme.ItemBG fr.Parent=parent fr.LayoutOrder=NextOrder()
    AddCorner(fr,8)
    local lbl = Instance.new("TextLabel") lbl.Size=UDim2.new(0.4,0,1,0) lbl.Position=UDim2.new(0,10,0,0) lbl.BackgroundTransparency=1
    lbl.Text=text lbl.TextColor3=Theme.Text lbl.Font=Enum.Font.GothamSemibold lbl.TextSize=12 lbl.TextXAlignment=Enum.TextXAlignment.Left lbl.Parent=fr
    local btn = Instance.new("TextButton") btn.Size=UDim2.new(0.5,0,0,22) btn.Position=UDim2.new(0.46,0,0.5,-11) btn.BackgroundColor3=Theme.InputBG
    btn.Text=default.."  v" btn.TextColor3=Theme.Accent btn.Font=Enum.Font.GothamBold btn.TextSize=11 btn.AutoButtonColor=false btn.Parent=fr
    AddCorner(btn,6)
    local open=false
    local list = Instance.new("Frame") list.Size=UDim2.new(0.5,0,0,#options*24+8) list.Position=UDim2.new(0.46,0,1,4) list.BackgroundColor3=Theme.Sidebar list.Visible=false list.ZIndex=50 list.Parent=fr
    AddCorner(list,8) AddStroke(list, Theme.Accent, 1)
    local lay = Instance.new("UIListLayout") lay.Padding=UDim.new(0,4) lay.SortOrder=Enum.SortOrder.LayoutOrder lay.Parent=list
    local pad = Instance.new("UIPadding") pad.PaddingTop=UDim.new(0,4) pad.PaddingBottom=UDim.new(0,4) pad.PaddingLeft=UDim.new(0,4) pad.PaddingRight=UDim.new(0,4) pad.Parent=list
    for _, opt in ipairs(options) do
        local b = Instance.new("TextButton") b.Size=UDim2.new(1,0,0,20) b.BackgroundColor3=Theme.ItemBG b.Text=opt b.TextColor3=Theme.Text b.Font=Enum.Font.GothamSemibold b.TextSize=11 b.ZIndex=51 b.Parent=list
        AddCorner(b,4)
        b.MouseButton1Click:Connect(function()
            PlayClick() btn.Text=opt.."  v" open=false list.Visible=false
            if callback then callback(opt) end
        end)
    end
    btn.MouseButton1Click:Connect(function()
        PlayClick() open=not open list.Visible=open
    end)
    return btn
end

local function CreateKeybind(parent, text, defaultVal, callback)
    local fr = Instance.new("Frame") fr.Size=UDim2.new(1,-8,0,34) fr.BackgroundColor3=Theme.ItemBG fr.Parent=parent fr.LayoutOrder=NextOrder()
    AddCorner(fr,8)
    local lbl = Instance.new("TextLabel") lbl.Size=UDim2.new(0.6,0,1,0) lbl.Position=UDim2.new(0,10,0,0) lbl.BackgroundTransparency=1
    lbl.Text=text lbl.TextColor3=Theme.Text lbl.Font=Enum.Font.GothamSemibold lbl.TextSize=12 lbl.TextXAlignment=Enum.TextXAlignment.Left lbl.Parent=fr
    local btn = Instance.new("TextButton") btn.Size=UDim2.new(0.32,0,0,22) btn.Position=UDim2.new(0.63,0,0.5,-11) btn.BackgroundColor3=Theme.InputBG
    btn.Text=defaultVal btn.TextColor3=Theme.Accent btn.Font=Enum.Font.GothamBold btn.TextSize=11 btn.AutoButtonColor=false btn.Parent=fr
    AddCorner(btn,6) local st = AddStroke(btn, Color3.fromRGB(60,60,80), 1)
    local listening=false
    btn.MouseButton1Click:Connect(function()
        PlayClick() listening=true btn.Text="..." btn.TextColor3=Color3.fromRGB(255,80,80) st.Color=Color3.fromRGB(255,80,80)
    end)
    local conn
    conn = UserInputService.InputBegan:Connect(function(input, gp)
        if listening and not gp then
            local name = tostring(input.KeyCode):gsub("Enum.KeyCode.","")
            if name~="Unknown" then
                btn.Text=name btn.TextColor3=Theme.Accent st.Color=Theme.Accent listening=false
                if callback then callback(name) end
            end
        end
    end)
    task.delay(30, function() if listening then listening=false btn.Text=defaultVal btn.TextColor3=Theme.Accent st.Color=Theme.Accent end end)
    return btn
end

local function CreateLabel(parent, text, color)
    local lbl = Instance.new("TextLabel") lbl.Size=UDim2.new(1,-8,0,36) lbl.BackgroundTransparency=1 lbl.Text=text
    lbl.TextColor3=color or Theme.TextDim lbl.Font=Enum.Font.GothamSemibold lbl.TextSize=11 lbl.TextXAlignment=Enum.TextXAlignment.Left lbl.TextYAlignment=Enum.TextYAlignment.Top lbl.TextWrapped=true lbl.Parent=parent lbl.LayoutOrder=NextOrder()
    return lbl
end

-- =====================================================================
-- APLICAR TEMA
-- =====================================================================
local function ApplyTheme()
    if MainFrame then MainFrame.BackgroundColor3=Theme.Background local s=MainFrame:FindFirstChildOfClass("UIStroke") if s then s.Color=Theme.Accent end end
    if Sidebar then Sidebar.BackgroundColor3=Theme.Sidebar if sbCover then sbCover.BackgroundColor3=Theme.Sidebar end end
    if TitleLabel then TitleLabel.TextColor3=Theme.Accent end
    if ToggleButton then local s=ToggleButton:FindFirstChildOfClass("UIStroke") if s then s.Color=Theme.Accent end end
    for _, t in ipairs(tabs) do
        if t.Btn then
            local active = t.Frame and t.Frame.Visible
            t.Btn.BackgroundColor3 = active and Theme.AccentDark or Theme.Background
            t.Btn.TextColor3 = active and Theme.Text or Theme.TextDim
        end
        if t.Frame then t.Frame.ScrollBarImageColor3=Theme.Accent end
    end
    if ShootButton then ShootButton.BackgroundColor3=Theme.Background ShootButton.TextColor3=Theme.Accent if ShootStroke then ShootStroke.Color=Theme.Accent end end
    for _, row in ipairs(themeRows) do pcall(row) end
    if ghostPart then
        ghostPart.Color=Theme.Ghost
        local hl=ghostPart:FindFirstChildOfClass("Highlight") if hl then hl.FillColor=Theme.Ghost end
    end
end

local function SetTheme(name)
    if Themes[name] then Theme=Themes[name] Config.CustomTheme=name ApplyTheme() SaveConfig() return true end
    return false
end

-- =====================================================================
-- ABA COMBAT
-- =====================================================================
local TabCombat = CreateTab("COMBAT","")
CreateSection(TabCombat, "Legit Mode")
CreateToggle(TabCombat, "Legit Mode (1 Target Only)", Config.KnifeLegitMode, function(v) Config.KnifeLegitMode=v end)

CreateSection(TabCombat, "Murderer (Knife)")
CreateToggle(TabCombat, "Knife Throwing TP", Config.KnifeHoming, function(v) Config.KnifeHoming=v end)
CreateToggle(TabCombat, "Knife Silent Aim", Config.KnifeSilentAim, function(v) Config.KnifeSilentAim=v end)
CreateSlider(TabCombat, "Throw Trigger Distance", 5, 60, Config.KnifeTriggerDist, function(v) Config.KnifeTriggerDist=v end)
CreateButton(TabCombat, "KILL ALL (MURDERER)", function() KillAll() end)

CreateSection(TabCombat, "Knife Aura")
CreateToggle(TabCombat, "Enable Knife Aura", Config.KnifeAura, function(v) Config.KnifeAura=v end)
CreateSlider(TabCombat, "Aura Distance", 5, 40, Config.KnifeAuraDist, function(v) Config.KnifeAuraDist=v end)

CreateSection(TabCombat, "Hitbox Expander")
CreateToggle(TabCombat, "Enable Expand", Config.HitboxExpand, function(v) Config.HitboxExpand=v end)
CreateSlider(TabCombat, "Hitbox Size", 2, 15, Config.HitboxSize, function(v) Config.HitboxSize=v end)
CreateToggle(TabCombat, "Visible Hitbox", Config.HitboxVisible, function(v) Config.HitboxVisible=v end)

CreateSection(TabCombat, "Sheriff / Hero (Gun)")
CreateToggle(TabCombat, "Silent Aim (Button)", Config.SilentAim, function(v) Config.SilentAim=v ShootGui.Enabled=v end)
CreateToggle(TabCombat, "Gun Silent Aim (Hook)", Config.GunSilentAim, function(v) Config.GunSilentAim=v end)
CreateToggle(TabCombat, "Aim WallCheck", Config.WallCheck, function(v) Config.WallCheck=v end)
CreateToggle(TabCombat, "Lead Shot (Ping Predict)", Config.LeadShot, function(v) Config.LeadShot=v end)

-- =====================================================================
-- ABA VISUALS (ESP)
-- =====================================================================
local TabVisuals = CreateTab("VISUALS","")
CreateSection(TabVisuals, "Notifications")
CreateToggle(TabVisuals, "Notify Roles (Murd/Sher)", Config.NotifyRoles, function(v) Config.NotifyRoles=v end)
CreateToggle(TabVisuals, "Notify Gun Pickup", Config.NotifyGunPickup, function(v) Config.NotifyGunPickup=v end)
CreateToggle(TabVisuals, "Notify Gun Drop", Config.NotifyGunDrop, function(v) Config.NotifyGunDrop=v end)
CreateToggle(TabVisuals, "Instant Role Alert", Config.InstantRole, function(v) Config.InstantRole=v end)

local function EspSection(title, prefix, colorName)
    CreateSection(TabVisuals, title)
    CreateToggle(TabVisuals, "Show Highlight ("..colorName..")", Config[prefix.."_Fill"], function(v) Config[prefix.."_Fill"]=v end)
    CreateToggle(TabVisuals, "Show Outline", Config[prefix.."_Outline"], function(v) Config[prefix.."_Outline"]=v end)
    CreateToggle(TabVisuals, "Show Tracer", Config[prefix.."_Tracer"], function(v) Config[prefix.."_Tracer"]=v end)
    CreateToggle(TabVisuals, "Show Role Text", Config[prefix.."_Name"], function(v) Config[prefix.."_Name"]=v end)
    CreateToggle(TabVisuals, "Show Distance", Config[prefix.."_Dist"], function(v) Config[prefix.."_Dist"]=v end)
end
EspSection("Murderer (RED)", "Murder", "vermelho")
EspSection("Sheriff (BLUE)", "Sheriff", "azul")
EspSection("Hero (YELLOW)", "Hero", "amarelo")
EspSection("Innocent (GREEN)", "Innocent", "verde")
EspSection("Lobby / Dead (GREY)", "Lobby", "cinza")
EspSection("Gun Drop", "Gun", "branco")

CreateSection(TabVisuals, "Transparencies")
CreateSlider(TabVisuals, "Fill Transparency x10", 0, 9, math.floor((Config.FillTransparency or 0.5)*10), function(v) Config.FillTransparency=v/10 end)
CreateSlider(TabVisuals, "Outline Transparency x10", 0, 9, math.floor((Config.OutlineTransparency or 0)*10), function(v) Config.OutlineTransparency=v/10 end)

-- =====================================================================
-- ABA LEGIT / PLAYER
-- =====================================================================
local TabLegit = CreateTab("PLAYER","")
CreateSection(TabLegit, "Anti Silent Aim (Desync)")
CreateToggle(TabLegit, "Enable Anti Silent Aim", Config.AntiSilentAim, function(v) Config.AntiSilentAim=v end)
CreateKeybind(TabLegit, "Anti Silent Key", Config.AntiSilentAimKey, function(k) Config.AntiSilentAimKey=k end)

CreateSection(TabLegit, "Fake Lag / Fake Pos")
CreateToggle(TabLegit, "Enable Desync", Config.DesyncEnabled, function(v)
    Config.DesyncEnabled=v
    if not v and desync_on then ToggleDesync() end
end)
CreateToggle(TabLegit, "Show Desync Button", Config.ShowDesyncBtn, function(v) Config.ShowDesyncBtn=v end)
CreateButton(TabLegit, "TOGGLE DESYNC", function(btn)
    ToggleDesync()
    btn.Text = desync_on and "DESYNC ACTIVE ✓" or "TOGGLE DESYNC"
    task.delay(1.2, function() if btn then btn.Text="TOGGLE DESYNC" end end)
end)

CreateSection(TabLegit, "Fling")
CreateButton(TabLegit, "FLING (SHERIFF)", function() ToggleFling("Sheriff") end)
CreateButton(TabLegit, "FLING (MURDERER)", function() ToggleFling("Murderer") end)
CreateButton(TabLegit, "FLING (HERO)", function() ToggleFling("Hero") end)
CreateButton(TabLegit, "FLING ALL", function() ToggleFlingAll() end)
CreateButton(TabLegit, "STOP FLING", function() StopFling() CaduNotify("FLING","Stopped!",2) end)

CreateSection(TabLegit, "Fling Player (Select)")
local playerList = Instance.new("ScrollingFrame") playerList.Size=UDim2.new(1,-8,0,100) playerList.BackgroundColor3=Theme.ItemBG playerList.Parent=TabLegit playerList.LayoutOrder=NextOrder()
playerList.ScrollBarThickness=3 playerList.ScrollBarImageColor3=Theme.Accent playerList.AutomaticCanvasSize=Enum.AutomaticSize.Y playerList.CanvasSize=UDim2.new(0,0,0,0)
AddCorner(playerList,8)
local plLay = Instance.new("UIListLayout") plLay.Padding=UDim.new(0,3) plLay.SortOrder=Enum.SortOrder.LayoutOrder plLay.Parent=playerList
local plPad = Instance.new("UIPadding") plPad.PaddingTop=UDim.new(0,4) plPad.PaddingBottom=UDim.new(0,4) plPad.PaddingLeft=UDim.new(0,4) plPad.PaddingRight=UDim.new(0,4) plPad.Parent=playerList
local selectedPlayer = nil
local function UpdatePlayerList()
    for _, ch in ipairs(playerList:GetChildren()) do if ch:IsA("TextButton") then ch:Destroy() end end
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr~=LocalPlayer then
            local b = Instance.new("TextButton") b.Size=UDim2.new(1,0,0,24) b.BackgroundColor3=Theme.InputBG b.Text=plr.Name
            b.TextColor3=Theme.Text b.Font=Enum.Font.GothamSemibold b.TextSize=11 b.AutoButtonColor=false b.Parent=playerList
            AddCorner(b,6)
            b.MouseButton1Click:Connect(function()
                selectedPlayer=plr.Name PlayClick()
                for _, ch in ipairs(playerList:GetChildren()) do
                    if ch:IsA("TextButton") then
                        local sel = ch.Text==selectedPlayer
                        ch.BackgroundColor3 = sel and Theme.Accent or Theme.InputBG
                        ch.TextColor3 = sel and Color3.fromRGB(255,255,255) or Theme.Text
                    end
                end
            end)
        end
    end
end
UpdatePlayerList()
Players.PlayerAdded:Connect(UpdatePlayerList)
Players.PlayerRemoving:Connect(UpdatePlayerList)
CreateButton(TabLegit, "FLING SELECTED PLAYER", function()
    if selectedPlayer then
        local plr = Players:FindFirstChild(selectedPlayer)
        if plr then StartFling(plr) else CaduNotify("FLING","Player not found!",2) end
    else CaduNotify("FLING","Select a player first!",2) end
end)
CreateButton(TabLegit, "REFRESH PLAYER LIST", function() UpdatePlayerList() end)

CreateSection(TabLegit, "Protection")
CreateToggle(TabLegit, "Anti-Fling", Config.AntiFling, function(v) Config.AntiFling=v end)
CreateToggle(TabLegit, "Second Life (Godmode)", Config.SecondLife, function(v) Config.SecondLife=v ApplySecondLife(v) end)

CreateSection(TabLegit, "Prank Bomb")
CreateToggle(TabLegit, "Auto Prank Bomb", Config.AutoPrankBomb, function(v) Config.AutoPrankBomb=v ApplyAutoPrankBomb(v) end)

CreateSection(TabLegit, "Auto Grab")
CreateToggle(TabLegit, "Auto Grab Gun", Config.AutoGrabGun, function(v) Config.AutoGrabGun=v end)
CreateToggle(TabLegit, "Show Grab Floating Btn", Config.ShowGrabBtn, function(v) Config.ShowGrabBtn=v end)
CreateButton(TabLegit, "FORCE GRAB GUN", function() PerformGrabGun() end)
CreateSlider(TabLegit, "Grab Distance", 5, 40, Config.GrabDistance, function(v) Config.GrabDistance=v end)

CreateSection(TabLegit, "Teleport")
CreateButton(TabLegit, "TP TO MAP (RANDOM SPAWN)", function()
    PlayClick()
    local map = GetMap()
    if not map then CaduNotify("TELEPORT","Map not found!",2) return end
    local spawns = map:FindFirstChild("Spawns")
    if not spawns or #spawns:GetChildren()==0 then CaduNotify("TELEPORT","No spawn points!",2) return end
    local pts = spawns:GetChildren()
    local sp = pts[math.random(1,#pts)]
    local char = LocalPlayer.Character
    local root = char and char:FindFirstChild("HumanoidRootPart")
    if root and sp then root.CFrame = CFrame.new(sp.Position + Vector3.new(0,3,0)) CaduNotify("TELEPORT","Teleported to map!",2) end
end)

CreateSection(TabLegit, "Ghost / Invisible")
CreateToggle(TabLegit, "Show Ghost Button", Config.ShowInvisBtn, function(v) Config.ShowInvisBtn=v end)
CreateButton(TabLegit, "TOGGLE INVISIBLE", function() ToggleInvis() end)

CreateSection(TabLegit, "Movement Mods")
CreateToggle(TabLegit, "Enable WalkSpeed", Config.WalkSpeedEnabled, function(v) Config.WalkSpeedEnabled=v end)
CreateSlider(TabLegit, "WalkSpeed", 16, 100, Config.WalkSpeedValue, function(v) Config.WalkSpeedValue=v end)
CreateToggle(TabLegit, "Enable JumpPower", Config.JumpPowerEnabled, function(v) Config.JumpPowerEnabled=v end)
CreateSlider(TabLegit, "JumpPower", 50, 200, Config.JumpPowerValue, function(v) Config.JumpPowerValue=v end)

-- =====================================================================
-- ABA EXTRAS & TROLL (NOVO)
-- =====================================================================
local TabExtras = CreateTab("EXTRAS","")
CreateSection(TabExtras, "Player Extras")
CreateToggle(TabExtras, "Infinite Jump", Config.InfiniteJump, function(v) Config.InfiniteJump=v end)
CreateToggle(TabExtras, "Noclip (Atravessar Paredes)", Config.Noclip, function(v) Config.Noclip=v end)
CreateToggle(TabExtras, "Fly (Voar) — WASD + Espaco/Ctrl", Config.FlyEnabled, function(v) Config.FlyEnabled=v end)
CreateSlider(TabExtras, "Fly Speed", 10, 200, Config.FlySpeed, function(v) Config.FlySpeed=v end)

CreateSection(TabExtras, "Mundo / Visual")
CreateToggle(TabExtras, "Fullbright (Luz Maxima)", Config.FullBright, function(v) Config.FullBright=v end)
CreateToggle(TabExtras, "Show Round Timer", Config.ShowRoundTimer, function(v) Config.ShowRoundTimer=v ApplyShowRoundTimer(v) end)
CreateToggle(TabExtras, "Disable Footstep Sounds", Config.DisableFootstep, function(v) Config.DisableFootstep=v ApplyDisableFootstep(v) end)

CreateSection(TabExtras, "Quick Actions")
CreateButton(TabExtras, "RESET CHARACTER", function()
    local char = LocalPlayer.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if hum then hum.Health=0 end
end)
CreateButton(TabExtras, "REJOIN SERVER", function()
    local ts = game:GetService("TeleportService")
    pcall(function() ts:Teleport(game.PlaceId, LocalPlayer) end)
end)
CreateButton(TabExtras, "ANTI-AFK (10s)", function()
    CaduNotify("ANTI-AFK","Ativado por 10 segundos.",2)
    local t0=tick()
    task.spawn(function()
        while tick()-t0<10 do
            local vc = game:GetService("VirtualUser")
            pcall(function() vc:Button2Down(Vector2.new(0,0), Workspace.CurrentCamera.CFrame) end)
            task.wait(0.5)
            pcall(function() vc:Button2Up(Vector2.new(0,0), Workspace.CurrentCamera.CFrame) end)
            task.wait(0.5)
        end
    end)
end)
CreateLabel(TabExtras, "Dica: Fly usa WASD para mover, ESPACO sobe e CTRL desce. Noclip + Fly = atravessa o mapa inteiro.")

-- =====================================================================
-- ABA AUTO FARM
-- =====================================================================
local TabAutoFarm = CreateTab("AUTO FARM","")
CreateSection(TabAutoFarm, "Coins Reach")
CreateToggle(TabAutoFarm, "Coins Reach (4x Size)", Config.CoinsReach, function(v) Config.CoinsReach=v ApplyCoinsReach(v) end)

CreateSection(TabAutoFarm, "Auto Farm Coins")
CreateToggle(TabAutoFarm, "Auto Farm Coins", Config.AutoFarmCoins, function(v)
    Config.AutoFarmCoins=v
    if v and not autoFarmRunning then
        autoFarmRunning=true
        autoFarmThread = task.spawn(AutoFarmCoinsFunc)
    elseif not v then
        autoFarmRunning=false
        if autoFarmThread then pcall(function() task.cancel(autoFarmThread) end) autoFarmThread=nil end
    end
end)
CreateButton(TabAutoFarm, "FORCE STOP FARM", function(btn)
    autoFarmRunning=false Config.AutoFarmCoins=false
    if autoFarmThread then pcall(function() task.cancel(autoFarmThread) end) autoFarmThread=nil end
    btn.Text="STOPPED!" task.delay(1, function() if btn then btn.Text="FORCE STOP FARM" end end)
end)

CreateSection(TabAutoFarm, "Otimizacao de Coins")
CreateToggle(TabAutoFarm, "Remove Coins (Visual)", Config.CoinsRemove, function(v) Config.CoinsRemove=v ApplyCoinsRemove(v) end)
CreateToggle(TabAutoFarm, "Optimizer Coins (Plastic)", Config.OptimizerCoins, function(v) Config.OptimizerCoins=v ApplyOptimizerCoins(v) end)

-- =====================================================================
-- ABA GAMEPAD
-- =====================================================================
local TabPad = CreateTab("GAMEPAD","")
CreateSection(TabPad, "Gamepad")
CreateToggle(TabPad, "Enable Gamepad", Config.GamepadEnabled, function(v) Config.GamepadEnabled=v SetupGamepad() end)
CreateKeybind(TabPad, "Silent Aim Key", Config.SilentAimKey, function(k) Config.SilentAimKey=k SetupGamepad() end)
CreateKeybind(TabPad, "Invisible Key", Config.InvisibleKey, function(k) Config.InvisibleKey=k SetupGamepad() end)
CreateKeybind(TabPad, "Grab Gun Key", Config.GrabGunKey, function(k) Config.GrabGunKey=k SetupGamepad() end)
CreateLabel(TabPad, "Aperte o botao e pressione o botao do controle. Padrao: RT = Silent Aim, Y = Invisible, B = Grab Gun.")

-- =====================================================================
-- ABA SETTINGS
-- =====================================================================
local TabSettings = CreateTab("SETTINGS","")
CreateSection(TabSettings, "Tema da GUI")
local themeNames = {}
for n in pairs(Themes) do table.insert(themeNames, n) end
table.sort(themeNames)
CreateDropdown(TabSettings, "Theme", themeNames, Config.CustomTheme, function(opt) SetTheme(opt) CaduNotify("TEMA", opt, 2) end)
CreateLabel(TabSettings, "Temas disponiveis: Cadu Roxo (padrao), Original, Red, Blue, Verde, Purple, Yellow, Branco, Preto.")

CreateSection(TabSettings, "Interface")
CreateSlider(TabSettings, "UI Scale x10", 7, 15, math.floor((Config.UiScale or 1)*10), function(v)
    Config.UiScale = v/10
    if uiScale then uiScale.Scale = Config.UiScale end
end)
CreateToggle(TabSettings, "GUI Aberta ao Iniciar (padrao)", true, function(v) end)

CreateSection(TabSettings, "Configuracoes")
CreateButton(TabSettings, "SAVE CONFIG", function(btn)
    SaveConfig()
    btn.Text="SAVED!" task.delay(1, function() if btn then btn.Text="SAVE CONFIG" end end)
    CaduNotify("CONFIG","Configuracao salva!",2)
end)
CreateButton(TabSettings, "LOAD CONFIG", function()
    LoadConfig()
    CaduNotify("CONFIG","Configuracao carregada (reinicie o script p/ aplicar tudo).",3)
end)
CreateButton(TabSettings, "RESET CONFIG", function()
    for k,v in pairs(DEFAULTS) do Config[k]=v end
    SaveConfig()
    CaduNotify("RESET","Settings reset! Reexecute o script.",3)
end)
CreateButton(TabSettings, "UNLOAD SCRIPT", function()
    StopFling()
    autoFarmRunning=false
    if autoFarmThread then pcall(function() task.cancel(autoFarmThread) end) end
    if ScreenGui then ScreenGui:Destroy() end
    if NotifyContainer then NotifyContainer:Destroy() end
    if TracerGui then TracerGui:Destroy() end
    if ShootGui then ShootGui:Destroy() end
    _G.CaduHubLoaded=false
    CaduNotify("CADU HUB","Script descarregado.",2)
end)

-- =====================================================================
-- ABA UPDATES / CREDITOS
-- =====================================================================
local TabUpdates = CreateTab("UPDATES","")
CreateSection(TabUpdates, "Ultimas Atualizacoes")
CreateLabel(TabUpdates, "CADU HUB MM2 v2.4\n- GUI nova (janela maior, switch, sliders e dropdowns)\n- Nova aba EXTRAS: Fly, Noclip, Infinite Jump, Fullbright\n- Aba GAMEPAD separada\n- Correcao: linha 1914 e todos os erros do Nexus\n- Hitbox restaura o tamanho ao desligar\n- Coins Reach / Optimizer corrigidos", Theme.Text)
CreateLabel(TabUpdates, "Aviso: Gun Silent Aim foca 100% no Murderer. Knife Silent Aim foca no centro da tela. Use com moderacao.")

local TabCredits = CreateTab("CREDITOS","")
CreateSection(TabCredits, "Creditos")
CreateLabel(TabCredits, "CADU HUB MM2\nScript original baseado no Nexus Hub MM2, refeito e melhorado.\nObrigado a todos que usam o Cadu Hub!", Theme.Text)
CreateButton(TabCredits, "COPY DISCORD (exemplo)", function()
    pcall(function() setclipboard("discord.gg/caduhub") end)
    CaduNotify("CADU HUB","Link copiado!",2)
end)

-- =====================================================================
-- RESTAURAR ESTADOS SALVOS
-- =====================================================================
if Config.SecondLife then ApplySecondLife(true) end
if Config.CoinsReach then ApplyCoinsReach(true) end
if Config.CoinsRemove then ApplyCoinsRemove(true) end
if Config.OptimizerCoins then ApplyOptimizerCoins(true) end
if Config.AutoPrankBomb then ApplyAutoPrankBomb(true) end
if Config.DisableFootstep then ApplyDisableFootstep(true) end
if Config.ShowRoundTimer then ApplyShowRoundTimer(true) end
if Config.GamepadEnabled then SetupGamepad() end
if Config.AutoFarmCoins then
    autoFarmRunning=true
    autoFarmThread=task.spawn(AutoFarmCoinsFunc)
end
ApplyTheme()

-- Auto-save periodico
task.spawn(function()
    while ScreenGui and ScreenGui.Parent do
        SaveConfig()
        task.wait(15)
    end
end)

CaduNotify("CADU HUB MM2 v2.4", "Script carregado! Boa partida.", 4)
