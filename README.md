local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")

local Config = table.freeze({
    menuButton = table.freeze({
        label  = "MENU",
        anchor = "top-right",
        offset = table.freeze({ x = -16, y = 120 }),
        size   = table.freeze({ w = 96, h = 48 }),
    }),

    publicAccess      = true,
    allowCodeEditing  = false,
    adminOnlyFeatures = table.freeze({
        fly = false,
    }),
    adminUserIds      = table.freeze({}),

    teleportDelay     = 0.35,
    fadeTime          = 0.15,
    cooldown          = 30,
    minRaceTime       = 15,
    rewardMultiplier  = 0.5,

    loopDelay         = 2,
    maxLoops          = 20,

    fly = table.freeze({
        speed         = 60,
        verticalSpeed = 35,
    }),

    speedLevels       = table.freeze({ 1, 1.5, 2, 3, 5 }),
})

local function isAdmin(userId)
    if not userId then return false end
    for _, id in ipairs(Config.adminUserIds) do
        if id == userId then
            return true
        end
    end
    return false
end

local function canAccessFeature(featureName, userId)
    if not Config.publicAccess and not isAdmin(userId) then
        return false, "Acesso restrito a administradores."
    end
    if Config.adminOnlyFeatures[featureName] and not isAdmin(userId) then
        return false, "Esta opcao e exclusiva para administradores."
    end
    return true
end

local Adapter = {}

local UI = {
    screenGui = nil,
    mainFrame = nil,
    contentFrame = nil,
    toggleBtn = nil,
    itemButtons = {},
    minimized = false,
}

local function getVehicleModel()
    local char = LocalPlayer.Character
    if not char then return nil end
    local humanoid = char:FindFirstChildOfClass("Humanoid")
    if not humanoid or not humanoid.SeatPart then return nil end
    local seat = humanoid.SeatPart
    return seat:FindFirstAncestorOfClass("Model") or seat
end

function Adapter.getLocalUserId()
    return LocalPlayer and LocalPlayer.UserId or nil
end

function Adapter.now()
    return os.clock()
end

function Adapter.after(seconds, fn)
    task.delay(seconds, fn)
end

function Adapter.notify(text)
    if not UI.screenGui then return end
    local toast = Instance.new("TextLabel")
    toast.Size = UDim2.new(0, 320, 0, 36)
    toast.Position = UDim2.new(0.5, -160, 0.85, 0)
    toast.BackgroundColor3 = Color3.fromRGB(25, 25, 30)
    toast.BackgroundTransparency = 0.15
    toast.TextColor3 = Color3.fromRGB(255, 255, 255)
    toast.Font = Enum.Font.GothamSemibold
    toast.TextSize = 14
    toast.Text = tostring(text)
    toast.Active = false
    toast.Parent = UI.screenGui

    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 8)
    corner.Parent = toast

    task.delay(2.5, function()
        if toast and toast.Parent then
            toast:Destroy()
        end
    end)
end

function Adapter.fade(duration)
    if not UI.screenGui or duration <= 0 then return end
    local overlay = Instance.new("Frame")
    overlay.Size = UDim2.new(1, 0, 1, 0)
    overlay.BackgroundColor3 = Color3.new(0, 0, 0)
    overlay.BackgroundTransparency = 1
    overlay.BorderSizePixel = 0
    overlay.Active = false
    overlay.ZIndex = 100
    overlay.Parent = UI.screenGui

    local tweenIn = TweenService:Create(overlay, TweenInfo.new(duration * 0.5), { BackgroundTransparency = 0.35 })
    tweenIn:Play()
    tweenIn.Completed:Connect(function()
        local tweenOut = TweenService:Create(overlay, TweenInfo.new(duration * 0.5), { BackgroundTransparency = 1 })
        tweenOut:Play()
        tweenOut.Completed:Connect(function()
            overlay:Destroy()
        end)
    end)
end

function Adapter.isInVehicle()
    return getVehicleModel() ~= nil
end

function Adapter.onUpdate(fn)
    RunService.Heartbeat:Connect(fn)
end

function Adapter.requestServerAction(actionName, payload)
    local remote = ReplicatedStorage:FindFirstChild("AutoMenuRemote")
    if remote and remote:IsA("RemoteEvent") then
        remote:FireServer(actionName, payload)
    end
    return true
end

function Adapter.teleportVehicle(pos)
    local vehicle = getVehicleModel()
    if not vehicle then return end
    local targetCFrame = CFrame.new(pos.x, pos.y, pos.z)
    if vehicle:IsA("Model") then
        vehicle:PivotTo(targetCFrame)
    elseif vehicle:IsA("BasePart") then
        vehicle.CFrame = targetCFrame
    end
end

function Adapter.getVehicleForward()
    local vehicle = getVehicleModel()
    if not vehicle then return { x = 0, y = 0, z = 1 } end
    local cf = vehicle:IsA("Model") and vehicle:GetPivot() or vehicle.CFrame
    local look = cf.LookVector
    return { x = look.X, y = look.Y, z = look.Z }
end

function Adapter.setVehicleVelocity(x, y, z)
    local vehicle = getVehicleModel()
    if not vehicle then return end
    local root = vehicle:IsA("Model") and (vehicle.PrimaryPart or vehicle:FindFirstChildWhichIsA("BasePart")) or vehicle
    if root then
        root.AssemblyLinearVelocity = Vector3.new(x, y, z)
    end
end

function Adapter.setGravity(enabled)
    local vehicle = getVehicleModel()
    if not vehicle then return end
    local root = vehicle:IsA("Model") and (vehicle.PrimaryPart or vehicle:FindFirstChildWhichIsA("BasePart")) or vehicle
    if not root then return end

    local existing = root:FindFirstChild("AutoMenuAntiGravity")
    if enabled then
        if existing then existing:Destroy() end
    else
        if not existing then
            local attachment = root:FindFirstChildOfClass("Attachment") or Instance.new("Attachment", root)
            local vf = Instance.new("VectorForce")
            vf.Name = "AutoMenuAntiGravity"
            vf.Attachment0 = attachment
            vf.RelativeTo = Enum.ActuatorRelativeTo.World
            vf.Force = Vector3.new(0, root.AssemblyMass * workspace.Gravity, 0)
            vf.Parent = root
        end
    end
end

function Adapter.setSpeedMultiplier(mult)
    local vehicle = getVehicleModel()
    if not vehicle then return end
    vehicle:SetAttribute("AutoMenuSpeedMult", mult)
    for _, desc in ipairs(vehicle:GetDescendants()) do
        if desc:IsA("VehicleSeat") then
            if not desc:GetAttribute("BaseMaxSpeed") then
                desc:SetAttribute("BaseMaxSpeed", desc.MaxSpeed)
            end
            desc.MaxSpeed = desc:GetAttribute("BaseMaxSpeed") * mult
        end
    end
end

function Adapter.getInput()
    local throttle = 0
    local vertical = 0
    if UserInputService:IsKeyDown(Enum.KeyCode.W) or UserInputService:IsKeyDown(Enum.KeyCode.Up) then
        throttle = throttle + 1
    end
    if UserInputService:IsKeyDown(Enum.KeyCode.S) or UserInputService:IsKeyDown(Enum.KeyCode.Down) then
        throttle = throttle - 1
    end
    if UserInputService:IsKeyDown(Enum.KeyCode.E) or UserInputService:IsKeyDown(Enum.KeyCode.Space) then
        vertical = vertical + 1
    end
    if UserInputService:IsKeyDown(Enum.KeyCode.Q) or UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then
        vertical = vertical - 1
    end
    return { throttle = throttle, vertical = vertical }
end

function Adapter.getCurrentRace()
    local raceFolder = workspace:FindFirstChild("ActiveRace")
    if not raceFolder then return nil end
    local checkpoints = {}
    for _, cp in ipairs(raceFolder:GetChildren()) do
        if cp:IsA("BasePart") then
            checkpoints[#checkpoints + 1] = { x = cp.Position.X, y = cp.Position.Y, z = cp.Position.Z, part = cp }
        end
    end
    if #checkpoints == 0 then return nil end
    return { checkpoints = checkpoints }
end

function Adapter.startNextRace()
    Adapter.requestServerAction("startNextRace", {})
end

function Adapter.triggerCheckpoint(race, index)
    local cp = race.checkpoints[index]
    if cp and cp.part then
        Adapter.requestServerAction("triggerCheckpoint", { index = index })
    end
end

function Adapter.finishRace(race, elapsed, rewardMult)
    Adapter.requestServerAction("finishRace", { elapsed = elapsed, rewardMult = rewardMult })
end

function Adapter.getCurrentMission()
    local missionFolder = workspace:FindFirstChild("ActiveMission")
    if not missionFolder then return nil end
    local pickup = missionFolder:FindFirstChild("Pickup")
    local dest = missionFolder:FindFirstChild("Destination")
    if not (pickup and dest) then return nil end
    return {
        pickup = { x = pickup.Position.X, y = pickup.Position.Y, z = pickup.Position.Z },
        destination = { x = dest.Position.X, y = dest.Position.Y, z = dest.Position.Z },
        cargoLoaded = missionFolder:GetAttribute("CargoLoaded") == true,
    }
end

function Adapter.startNextMission()
    Adapter.requestServerAction("startNextMission", {})
end

function Adapter.triggerPickup(mission)
    Adapter.requestServerAction("triggerPickup", {})
end

function Adapter.completeMission(mission, rewardMult)
    Adapter.requestServerAction("completeMission", { rewardMult = rewardMult })
end

local function makeDraggable(dragHandle, targetFrame)
    local dragging = false
    local dragInput, dragStart, startPos

    dragHandle.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            startPos = targetFrame.Position

            input.Changed:Connect(function()
                if input.UserInputState == Enum.UserInputState.End then
                    dragging = false
                end
            end)
        end
    end)

    dragHandle.InputChanged:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
            dragInput = input
        end
    end)

    UserInputService.InputChanged:Connect(function(input)
        if input == dragInput and dragging then
            local delta = input.Position - dragStart
            targetFrame.Position = UDim2.new(
                startPos.X.Scale,
                startPos.X.Offset + delta.X,
                startPos.Y.Scale,
                startPos.Y.Offset + delta.Y
            )
        end
    end)
end

function Adapter.buildMenu(title, items)
    local oldGui = PlayerGui:FindFirstChild("DriveWorldAutoMenuGui")
    if oldGui then oldGui:Destroy() end

    local screenGui = Instance.new("ScreenGui")
    screenGui.Name = "DriveWorldAutoMenuGui"
    screenGui.ResetOnSpawn = false
    screenGui.IgnoreGuiInset = true
    screenGui.Parent = PlayerGui
    UI.screenGui = screenGui

    local mainFrame = Instance.new("Frame")
    mainFrame.Name = "MainWindow"
    mainFrame.Size = UDim2.new(0, 250, 0, 44 + (#items * 38) + 12)
    mainFrame.Position = UDim2.new(1, -270, 0, 180)
    mainFrame.BackgroundColor3 = Color3.fromRGB(22, 24, 30)
    mainFrame.BorderSizePixel = 0
    mainFrame.Active = true
    mainFrame.Parent = screenGui
    UI.mainFrame = mainFrame

    local mainCorner = Instance.new("UICorner")
    mainCorner.CornerRadius = UDim.new(0, 10)
    mainCorner.Parent = mainFrame

    local topBar = Instance.new("Frame")
    topBar.Name = "TopBar"
    topBar.Size = UDim2.new(1, 0, 0, 40)
    topBar.BackgroundColor3 = Color3.fromRGB(34, 38, 48)
    topBar.BorderSizePixel = 0
    topBar.Active = true
    topBar.Parent = mainFrame

    local topCorner = Instance.new("UICorner")
    topCorner.CornerRadius = UDim.new(0, 10)
    topCorner.Parent = topBar

    local titleLabel = Instance.new("TextLabel")
    titleLabel.Size = UDim2.new(1, -48, 1, 0)
    titleLabel.Position = UDim2.new(0, 12, 0, 0)
    titleLabel.BackgroundTransparency = 1
    titleLabel.Text = title
    titleLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
    titleLabel.Font = Enum.Font.GothamBold
    titleLabel.TextSize = 14
    titleLabel.TextXAlignment = Enum.TextXAlignment.Left
    titleLabel.Active = false
    titleLabel.Parent = topBar

    local minBtn = Instance.new("TextButton")
    minBtn.Name = "MinimizeButton"
    minBtn.Size = UDim2.new(0, 32, 0, 28)
    minBtn.Position = UDim2.new(1, -38, 0, 6)
    minBtn.BackgroundColor3 = Color3.fromRGB(52, 58, 72)
    minBtn.Text = "-"
    minBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    minBtn.Font = Enum.Font.GothamBold
    minBtn.TextSize = 16
    minBtn.Active = true
    minBtn.Parent = topBar

    local minCorner = Instance.new("UICorner")
    minCorner.CornerRadius = UDim.new(0, 6)
    minCorner.Parent = minBtn

    local contentFrame = Instance.new("Frame")
    contentFrame.Name = "Content"
    contentFrame.Size = UDim2.new(1, -16, 1, -48)
    contentFrame.Position = UDim2.new(0, 8, 0, 44)
    contentFrame.BackgroundTransparency = 1
    contentFrame.Active = false
    contentFrame.Parent = mainFrame
    UI.contentFrame = contentFrame

    local layout = Instance.new("UIListLayout")
    layout.Padding = UDim.new(0, 6)
    layout.SortOrder = Enum.SortOrder.LayoutOrder
    layout.Parent = contentFrame

    UI.itemButtons = {}
    for idx, item in ipairs(items) do
        local btn = Instance.new("TextButton")
        btn.Name = "Option_" .. idx
        btn.Size = UDim2.new(1, 0, 0, 32)
        btn.BackgroundColor3 = Color3.fromRGB(40, 45, 58)
        btn.TextColor3 = Color3.fromRGB(240, 240, 245)
        btn.Font = Enum.Font.GothamSemibold
        btn.TextSize = 13
        btn.Active = true
        btn.LayoutOrder = idx
        btn.Text = type(item.label) == "function" and item.label() or tostring(item.label)
        btn.Parent = contentFrame

        local btnCorner = Instance.new("UICorner")
        btnCorner.CornerRadius = UDim.new(0, 6)
        btnCorner.Parent = btn

        btn.MouseButton1Click:Connect(function()
            item.action()
        end)

        UI.itemButtons[#UI.itemButtons + 1] = { button = btn, label = item.label }
    end

    local expandedSize = mainFrame.Size
    minBtn.MouseButton1Click:Connect(function()
        UI.minimized = not UI.minimized
        contentFrame.Visible = not UI.minimized
        minBtn.Text = UI.minimized and "+" or "-"
        mainFrame.Size = UI.minimized and UDim2.new(0, 250, 0, 40) or expandedSize
    end)

    makeDraggable(topBar, mainFrame)
end

function Adapter.refreshMenu()
    for _, entry in ipairs(UI.itemButtons) do
        if entry.button and entry.button.Parent then
            entry.button.Text = type(entry.label) == "function" and entry.label() or tostring(entry.label)
        end
    end
end

function Adapter.toggleMenu()
    if UI.mainFrame then
        UI.mainFrame.Visible = not UI.mainFrame.Visible
    end
end

function Adapter.createButton(cfg, onClick)
    if not UI.screenGui then return end

    local btn = Instance.new("TextButton")
    btn.Name = "FloatingMenuToggle"
    btn.Size = UDim2.new(0, cfg.size.w, 0, cfg.size.h)
    btn.Position = UDim2.new(1, cfg.offset.x - cfg.size.w, 0, cfg.offset.y)
    btn.BackgroundColor3 = Color3.fromRGB(30, 34, 44)
    btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 14
    btn.Text = cfg.label
    btn.Active = true
    btn.ZIndex = 50
    btn.Parent = UI.screenGui

    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 10)
    corner.Parent = btn

    makeDraggable(btn, btn)

    btn.MouseButton1Click:Connect(function()
        onClick()
    end)
end

local State = {
    busy       = false,
    lastUse    = -math.huge,
    looping    = false,
    loopMode   = nil,
    loopCount  = 0,
    stop       = false,
    fly        = false,
    speedIndex = 1,
}

local function canUse(featureName)
    local allowed, reason = canAccessFeature(featureName, Adapter.getLocalUserId())
    if not allowed then
        return false, reason
    end

    if State.busy then
        return false, "O piloto automatico ja esta em andamento."
    end

    local left = Config.cooldown - (Adapter.now() - State.lastUse)
    if left > 0 then
        return false, ("Aguarde %ds para usar de novo."):format(math.ceil(left))
    end

    return true
end

local function walk(points, reach, onDone, i)
    i = i or 1
    if i > #points then return onDone() end

    Adapter.fade(Config.fadeTime)
    Adapter.after(Config.fadeTime, function()
        Adapter.teleportVehicle(points[i])
        reach(points[i], i)
        Adapter.after(Config.teleportDelay, function()
            walk(points, reach, onDone, i + 1)
        end)
    end)
end

local function runRace(onDone)
    local race = Adapter.getCurrentRace()
    if not race or #race.checkpoints == 0 then
        return onDone(false, "Nenhuma corrida ativa.")
    end

    local startedAt = Adapter.now()

    walk(race.checkpoints,
        function(_, i) Adapter.triggerCheckpoint(race, i) end,
        function()
            local wait = math.max(0, Config.minRaceTime - (Adapter.now() - startedAt))
            Adapter.after(wait, function()
                local elapsed = math.max(Adapter.now() - startedAt, Config.minRaceTime)
                Adapter.finishRace(race, elapsed, Config.rewardMultiplier)
                onDone(true, "Corrida concluida no piloto automatico!")
            end)
        end
    )
end

local function runMission(onDone)
    local mission = Adapter.getCurrentMission()
    if not mission then
        return onDone(false, "Nenhuma missao ativa.")
    end

    local stops = {}
    if not mission.cargoLoaded then
        stops[#stops + 1] = { pos = mission.pickup, kind = "pickup" }
    end
    stops[#stops + 1] = { pos = mission.destination, kind = "delivery" }

    local positions = {}
    for idx, s in ipairs(stops) do positions[idx] = s.pos end

    walk(positions,
        function(_, i)
            if stops[i].kind == "pickup" then
                Adapter.triggerPickup(mission)
            end
        end,
        function()
            Adapter.completeMission(mission, Config.rewardMultiplier)
            onDone(true, "Missao entregue no piloto automatico!")
        end
    )
end

local function runOnce(featureName, runner)
    local ok, err = canUse(featureName)
    if not ok then return Adapter.notify(err) end

    if not Adapter.requestServerAction("runOnce", { feature = featureName }) then
        return Adapter.notify("Acao bloqueada pelo servidor.")
    end

    State.busy = true

    runner(function(_, message)
        State.busy    = false
        State.lastUse = Adapter.now()
        Adapter.notify(message)
    end)
end

local function endLoop(message)
    State.looping = false
    State.busy    = false
    State.lastUse = Adapter.now()
    Adapter.notify(message or ("Piloto automatico parou. Ciclos feitos: " .. State.loopCount))
    Adapter.refreshMenu()
end

local function startLoop(kind)
    local featureName = (kind == "mission") and "autoMission" or "autoRace"
    local ok, err = canUse(featureName)
    if not ok then return Adapter.notify(err) end

    if not Adapter.requestServerAction("startLoop", { kind = kind }) then
        return Adapter.notify("Loop bloqueado pelo servidor.")
    end

    State.busy      = true
    State.looping   = true
    State.loopMode  = kind
    State.loopCount = 0
    State.stop      = false
    Adapter.refreshMenu()

    local function cycle()
        if State.stop then
            return endLoop()
        end
        if not Adapter.isInVehicle() then
            return endLoop("Parou: voce saiu do veiculo.")
        end
        if Config.maxLoops > 0 and State.loopCount >= Config.maxLoops then
            return endLoop("Limite de ciclos atingido (" .. Config.maxLoops .. ").")
        end

        if kind == "mission" then
            if not Adapter.getCurrentMission() then Adapter.startNextMission() end
        else
            if not Adapter.getCurrentRace() then Adapter.startNextRace() end
        end

        local runner = (kind == "mission") and runMission or runRace
        runner(function(success, message)
            if not success then
                return endLoop(message)
            end
            State.loopCount = State.loopCount + 1
            Adapter.after(Config.loopDelay, cycle)
        end)
    end

    cycle()
end

local function toggleLoop(kind)
    if State.looping then
        State.stop = true
        Adapter.notify("Vai parar ao fim do ciclo atual...")
    else
        startLoop(kind)
    end
end

local function setFly(on)
    local allowed, reason = canAccessFeature("fly", Adapter.getLocalUserId())
    if on and not allowed then
        return Adapter.notify(reason)
    end

    if on and not Adapter.requestServerAction("setFly", { enabled = true }) then
        return Adapter.notify("Voo bloqueado pelo servidor.")
    end

    State.fly = on
    Adapter.setGravity(not on)
    Adapter.notify(on and "Voo ligado." or "Voo desligado.")
    Adapter.refreshMenu()
end

Adapter.onUpdate(function(dt)
    if not State.fly then return end

    if not Adapter.isInVehicle() then
        return setFly(false)
    end

    local input = Adapter.getInput()
    local fwd   = Adapter.getVehicleForward()
    local s     = Config.fly.speed * input.throttle
    local up    = Config.fly.verticalSpeed * input.vertical

    Adapter.setVehicleVelocity(fwd.x * s, fwd.y * s + up, fwd.z * s)
end)

local function cycleSpeed()
    local allowed, reason = canAccessFeature("speed", Adapter.getLocalUserId())
    if not allowed then
        return Adapter.notify(reason)
    end

    local nextIndex = State.speedIndex % #Config.speedLevels + 1
    local mult = Config.speedLevels[nextIndex]

    if not Adapter.requestServerAction("setSpeed", { multiplier = mult }) then
        return Adapter.notify("Velocidade bloqueada pelo servidor.")
    end

    State.speedIndex = nextIndex
    Adapter.setSpeedMultiplier(mult)
    Adapter.notify(("Velocidade: %sx"):format(mult))
    Adapter.refreshMenu()
end

local function loopLabel(kind, onText, offText)
    return function()
        if State.looping and State.loopMode == kind then
            return ("%s (%d ciclos)"):format(onText, State.loopCount)
        end
        return offText
    end
end

local function setupMenu()
    local allowed, reason = canAccessFeature("menu", Adapter.getLocalUserId())
    if not allowed then
        return Adapter.notify(reason)
    end

    Adapter.buildMenu("Piloto Automatico", {
        { label = "Completar corrida atual",
          action = function() runOnce("race", runRace) end },

        { label = "Completar missao atual",
          action = function() runOnce("mission", runMission) end },

        { label = loopLabel("mission", "Parar auto-missoes", "Auto-missoes (loop)"),
          action = function() toggleLoop("mission") end },

        { label = loopLabel("race", "Parar auto-corridas", "Auto-corridas (loop)"),
          action = function() toggleLoop("race") end },

        { label = function() return State.fly and "Voo: LIGADO" or "Voo: desligado" end,
          action = function() setFly(not State.fly) end },

        { label = function() return ("Velocidade: %sx"):format(Config.speedLevels[State.speedIndex]) end,
          action = cycleSpeed },
    })

    Adapter.createButton(Config.menuButton, Adapter.toggleMenu)
end

setupMenu()

return table.freeze({
    runRace     = function() runOnce("race", runRace) end,
    runMission  = function() runOnce("mission", runMission) end,
    toggleLoop  = toggleLoop,
    setFly      = setFly,
    cycleSpeed  = cycleSpeed,
})
