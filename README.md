-- ==========================================
-- AimBot — v3 (fix RIVALS shaking + head aim)
-- Клавиша [ — вкл/выкл
-- ==========================================

-- ===================== ИДЕНТИФИКАЦИЯ =====================
local executorName = "Unknown"
pcall(function()
    if identifyexecutor then
        executorName = tostring(identifyexecutor())
    elseif getexecutorname then
        executorName = tostring(getexecutorname())
    end
end)

local hasGethui     = type(gethui) == "function"
local hasProtectGui = type(protect_gui) == "function"
local hasSynProtect = (type(syn) == "table" and type(syn.protect_gui) == "function")

-- ===================== СЕРВИСЫ =====================
local Players          = game:GetService("Players")
local RunService       = game:GetService("RunService")
local Workspace        = game:GetService("Workspace")
local UserInputService = game:GetService("UserInputService")
local player           = Players.LocalPlayer

-- ===================== НАСТРОЙКИ =====================
local Settings = {
    enabled       = false,
    fovRadius     = 150,
    smoothness    = 0.20,     -- ⬅️ снижено с 0.25 для стабильности
    teamCheck     = false,
    wallCheck     = false,
    targetPart    = "Head",
    showFOV       = true,
    maxDistance   = 2000,
    headOffset    = 0,        -- ⬅️ НОВОЕ: вертикальный сдвиг головы
    fovHysteresis = 1.15,     -- ⬅️ НОВОЕ: запас FOV для удержания цели
    stickiness    = true,     -- ⬅️ НОВОЕ: не переключаться на другую цель
    snapMode      = false,    -- ⬅️ НОВОЕ: мгновенный снап (для теста)
}

-- ===================== СОЗДАНИЕ GUI =====================
local function newScreenGui()
    local sg = Instance.new("ScreenGui")
    sg.Name = "Gui_" .. tostring(math.random(100000, 999999))
    sg.ResetOnSpawn = false
    sg.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    sg.IgnoreGuiInset = true
    sg.DisplayOrder = 999999
    sg.Enabled = true
    return sg
end

local function tryParent(sg, parent)
    if not sg or not parent then return false end
    local ok = pcall(function() sg.Parent = parent end)
    return ok and sg.Parent == parent
end

local ScreenGui, protectMethod, guiParentRef = nil, "none", nil

if not ScreenGui and hasGethui then
    local ok, hui = pcall(gethui)
    if ok and hui then
        local sg = newScreenGui()
        if tryParent(sg, hui) then
            ScreenGui, protectMethod, guiParentRef = sg, "gethui", hui
        else pcall(function() sg:Destroy() end) end
    end
end
if not ScreenGui and hasSynProtect then
    local ok, cg = pcall(function() return game:GetService("CoreGui") end)
    if ok and cg then
        local sg = newScreenGui()
        if pcall(function() syn.protect_gui(sg) end) and tryParent(sg, cg) then
            ScreenGui, protectMethod, guiParentRef = sg, "syn.protect_gui", cg
        else pcall(function() sg:Destroy() end) end
    end
end
if not ScreenGui and hasProtectGui then
    local ok, cg = pcall(function() return game:GetService("CoreGui") end)
    if ok and cg then
        local sg = newScreenGui()
        if pcall(function() protect_gui(sg) end) and tryParent(sg, cg) then
            ScreenGui, protectMethod, guiParentRef = sg, "protect_gui", cg
        else pcall(function() sg:Destroy() end) end
    end
end
if not ScreenGui then
    local ok, pg = pcall(function() return player:WaitForChild("PlayerGui", 20) end)
    if ok and pg then
        local sg = newScreenGui()
        if tryParent(sg, pg) then
            ScreenGui, protectMethod, guiParentRef = sg, "PlayerGui", pg
        else pcall(function() sg:Destroy() end) end
    end
end
if not ScreenGui then
    warn("[AimBot] Не удалось создать GUI")
    return
end

-- ===================== FOV-КРУГ =====================
local FOVFrame = Instance.new("Frame")
FOVFrame.Size = UDim2.new(0, Settings.fovRadius * 2, 0, Settings.fovRadius * 2)
FOVFrame.AnchorPoint = Vector2.new(0.5, 0.5)
FOVFrame.Position = UDim2.new(0.5, 0, 0.5, 0)
FOVFrame.BackgroundTransparency = 1
FOVFrame.BorderSizePixel = 0
FOVFrame.Visible = Settings.showFOV
FOVFrame.Parent = ScreenGui
Instance.new("UICorner", FOVFrame).CornerRadius = UDim.new(1, 0)

local FOVStroke = Instance.new("UIStroke")
FOVStroke.Color = Color3.fromRGB(90, 255, 120)
FOVStroke.Thickness = 1
FOVStroke.Transparency = 0.4
FOVStroke.Parent = FOVFrame

-- ===================== ОКНО =====================
local Main = Instance.new("Frame")
Main.Size = UDim2.new(0, 260, 0, 260)
Main.Position = UDim2.new(0, 20, 0, 20)
Main.BackgroundColor3 = Color3.fromRGB(25, 25, 30)
Main.BorderSizePixel = 0
Main.Active = true
Main.Draggable = true
Main.Parent = ScreenGui
Instance.new("UICorner", Main).CornerRadius = UDim.new(0, 8)

local MainStroke = Instance.new("UIStroke")
MainStroke.Color = Color3.fromRGB(80, 80, 100)
MainStroke.Thickness = 1
MainStroke.Parent = Main

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, 0, 0, 28)
Title.BackgroundColor3 = Color3.fromRGB(35, 35, 45)
Title.BorderSizePixel = 0
Title.Text = "AimBot"
Title.TextColor3 = Color3.fromRGB(220, 220, 255)
Title.Font = Enum.Font.GothamBold
Title.TextSize = 14
Title.Parent = Main
Instance.new("UICorner", Title).CornerRadius = UDim.new(0, 8)

-- ===================== ВКЛАДКИ (4 штуки) =====================
local TabsBar = Instance.new("Frame")
TabsBar.Size = UDim2.new(1, -10, 0, 26)
TabsBar.Position = UDim2.new(0, 5, 0, 32)
TabsBar.BackgroundTransparency = 1
TabsBar.Parent = Main

local TabsLayout = Instance.new("UIListLayout")
TabsLayout.FillDirection = Enum.FillDirection.Horizontal
TabsLayout.Padding = UDim.new(0, 3)
TabsLayout.Parent = TabsBar

local Content = Instance.new("Frame")
Content.Size = UDim2.new(1, -10, 1, -66)
Content.Position = UDim2.new(0, 5, 0, 62)
Content.BackgroundTransparency = 1
Content.Parent = Main

local TabFrames, TabButtons = {}, {}

local function makeTab(name, titleText)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0, 60, 1, 0)
    btn.BackgroundColor3 = Color3.fromRGB(45, 45, 60)
    btn.BorderSizePixel = 0
    btn.Text = titleText
    btn.TextColor3 = Color3.fromRGB(220, 220, 240)
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 10
    btn.Parent = TabsBar
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 5)
    TabButtons[name] = btn

    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(1, 0, 1, 0)
    frame.BackgroundTransparency = 1
    frame.Visible = false
    frame.Parent = Content
    TabFrames[name] = frame

    btn.MouseButton1Click:Connect(function()
        for n, f in pairs(TabFrames) do f.Visible = (n == name) end
        for n, b in pairs(TabButtons) do
            b.BackgroundColor3 = (n == name)
                and Color3.fromRGB(60, 90, 150)
                or  Color3.fromRGB(45, 45, 60)
        end
    end)

    return frame
end

local function makeField(parent, labelText, value, yPos, key, minV, maxV, onAfter)
    local lbl = Instance.new("TextLabel")
    lbl.Size = UDim2.new(1, 0, 0, 15)
    lbl.Position = UDim2.new(0, 0, 0, yPos)
    lbl.BackgroundTransparency = 1
    lbl.Text = labelText
    lbl.TextColor3 = Color3.fromRGB(200, 200, 210)
    lbl.Font = Enum.Font.Gotham
    lbl.TextSize = 10
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.Parent = parent

    local box = Instance.new("TextBox")
    box.Size = UDim2.new(1, 0, 0, 22)
    box.Position = UDim2.new(0, 0, 0, yPos + 15)
    box.BackgroundColor3 = Color3.fromRGB(40, 40, 52)
    box.BorderSizePixel = 0
    box.Text = tostring(value)
    box.TextColor3 = Color3.fromRGB(255, 255, 255)
    box.Font = Enum.Font.Gotham
    box.TextSize = 11
    box.Parent = parent
    Instance.new("UICorner", box).CornerRadius = UDim.new(0, 6)

    box.FocusLost:Connect(function()
        local n = tonumber(box.Text)
        if n then
            n = math.clamp(n, minV, maxV)
            Settings[key] = n
            box.Text = tostring(n)
            if onAfter then onAfter() end
        else
            box.Text = tostring(Settings[key])
        end
    end)

    return box
end

local function makeToggle(parent, labelText, yPos, initial, onClick)
    local b = Instance.new("TextButton")
    b.Size = UDim2.new(1, 0, 0, 24)
    b.Position = UDim2.new(0, 0, 0, yPos)
    b.BackgroundColor3 = initial and Color3.fromRGB(40, 140, 70) or Color3.fromRGB(50, 50, 65)
    b.BorderSizePixel = 0
    b.Text = labelText .. ": " .. (initial and "ВКЛ" or "ВЫКЛ")
    b.TextColor3 = Color3.fromRGB(255, 255, 255)
    b.Font = Enum.Font.Gotham
    b.TextSize = 11
    b.Parent = parent
    Instance.new("UICorner", b).CornerRadius = UDim.new(0, 6)

    b.MouseButton1Click:Connect(function()
        local new = onClick()
        b.Text = labelText .. ": " .. (new and "ВКЛ" or "ВЫКЛ")
        b.BackgroundColor3 = new and Color3.fromRGB(40, 140, 70) or Color3.fromRGB(50, 50, 65)
    end)

    return b
end

-- ===================== ВКЛАДКА 1: AIM =====================
local aimTab = makeTab("aim", "Aim")

local toggleBtn = Instance.new("TextButton")
toggleBtn.Size = UDim2.new(1, 0, 0, 28)
toggleBtn.Position = UDim2.new(0, 0, 0, 0)
toggleBtn.BackgroundColor3 = Color3.fromRGB(60, 60, 80)
toggleBtn.BorderSizePixel = 0
toggleBtn.Text = "Включить"
toggleBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
toggleBtn.Font = Enum.Font.GothamBold
toggleBtn.TextSize = 12
toggleBtn.Parent = aimTab
Instance.new("UICorner", toggleBtn).CornerRadius = UDim.new(0, 6)

makeField(aimTab, "Радиус FOV (px):", Settings.fovRadius, 34, "fovRadius", 10, 800, function()
    FOVFrame.Size = UDim2.new(0, Settings.fovRadius * 2, 0, Settings.fovRadius * 2)
end)

makeField(aimTab, "Плавность (0.05 – 0.9):", Settings.smoothness, 74, "smoothness", 0.05, 0.9)

makeField(aimTab, "Сдвиг головы (studs):", Settings.headOffset, 114, "headOffset", -2, 2)

-- ===================== ВКЛАДКА 2: FILTERS =====================
local filterTab = makeTab("filters", "Filters")

makeField(filterTab, "Макс. дистанция:", Settings.maxDistance, 0, "maxDistance", 50, 5000)

makeToggle(filterTab, "Wall Check", 40, Settings.wallCheck, function()
    Settings.wallCheck = not Settings.wallCheck
    return Settings.wallCheck
end)

makeToggle(filterTab, "Team Check", 70, Settings.teamCheck, function()
    Settings.teamCheck = not Settings.teamCheck
    return Settings.teamCheck
end)

do
    local partBtn = Instance.new("TextButton")
    partBtn.Size = UDim2.new(1, 0, 0, 24)
    partBtn.Position = UDim2.new(0, 0, 0, 100)
    partBtn.BackgroundColor3 = Color3.fromRGB(50, 70, 100)
    partBtn.BorderSizePixel = 0
    partBtn.Text = "Цель: " .. Settings.targetPart
    partBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    partBtn.Font = Enum.Font.Gotham
    partBtn.TextSize = 11
    partBtn.Parent = filterTab
    Instance.new("UICorner", partBtn).CornerRadius = UDim.new(0, 6)

    local order = {"Head", "HumanoidRootPart", "UpperTorso", "Torso"}
    partBtn.MouseButton1Click:Connect(function()
        local idx = 1
        for i, p in ipairs(order) do
            if p == Settings.targetPart then idx = i; break end
        end
        idx = idx % #order + 1
        Settings.targetPart = order[idx]
        partBtn.Text = "Цель: " .. Settings.targetPart
    end)
end

-- ===================== ВКЛАДКА 3: ADVANCED =====================
local advTab = makeTab("advanced", "Advanced")

makeToggle(advTab, "FOV-круг", 0, Settings.showFOV, function()
    Settings.showFOV = not Settings.showFOV
    FOVFrame.Visible = Settings.showFOV
    return Settings.showFOV
end)

makeField(advTab, "FOV запас (1 – 1.5):", Settings.fovHysteresis, 30, "fovHysteresis", 1, 1.5)

makeToggle(advTab, "Sticky target", 70, Settings.stickiness, function()
    Settings.stickiness = not Settings.stickiness
    return Settings.stickiness
end)

makeToggle(advTab, "Snap mode (мгновенно)", 100, Settings.snapMode, function()
    Settings.snapMode = not Settings.snapMode
    return Settings.snapMode
end)

-- ===================== ВКЛАДКА 4: INFO =====================
local infoTab = makeTab("info", "Info")

local statusLabel = Instance.new("TextLabel")
statusLabel.Size = UDim2.new(1, 0, 0, 15)
statusLabel.Position = UDim2.new(0, 0, 0, 0)
statusLabel.BackgroundTransparency = 1
statusLabel.Text = "Статус: ВЫКЛ"
statusLabel.TextColor3 = Color3.fromRGB(255, 90, 90)
statusLabel.Font = Enum.Font.Gotham
statusLabel.TextSize = 10
statusLabel.TextXAlignment = Enum.TextXAlignment.Left
statusLabel.Parent = infoTab

local execLabel = Instance.new("TextLabel")
execLabel.Size = UDim2.new(1, 0, 0, 14)
execLabel.Position = UDim2.new(0, 0, 0, 18)
execLabel.BackgroundTransparency = 1
execLabel.Text = "Executor: " .. executorName
execLabel.TextColor3 = Color3.fromRGB(180, 180, 200)
execLabel.Font = Enum.Font.Gotham
execLabel.TextSize = 9
execLabel.TextXAlignment = Enum.TextXAlignment.Left
execLabel.Parent = infoTab

local protoLabel = Instance.new("TextLabel")
protoLabel.Size = UDim2.new(1, 0, 0, 14)
protoLabel.Position = UDim2.new(0, 0, 0, 34)
protoLabel.BackgroundTransparency = 1
protoLabel.Text = "GUI: " .. protectMethod
protoLabel.TextColor3 = Color3.fromRGB(180, 180, 200)
protoLabel.Font = Enum.Font.Gotham
protoLabel.TextSize = 9
protoLabel.TextXAlignment = Enum.TextXAlignment.Left
protoLabel.Parent = infoTab

local targetInfo = Instance.new("TextLabel")
targetInfo.Size = UDim2.new(1, 0, 0, 14)
targetInfo.Position = UDim2.new(0, 0, 0, 50)
targetInfo.BackgroundTransparency = 1
targetInfo.Text = "Цель: —"
targetInfo.TextColor3 = Color3.fromRGB(180, 180, 200)
targetInfo.Font = Enum.Font.Gotham
targetInfo.TextSize = 9
targetInfo.TextXAlignment = Enum.TextXAlignment.Left
targetInfo.Parent = infoTab

local fpsLabel = Instance.new("TextLabel")
fpsLabel.Size = UDim2.new(1, 0, 0, 14)
fpsLabel.Position = UDim2.new(0, 0, 0, 66)
fpsLabel.BackgroundTransparency = 1
fpsLabel.Text = "FPS: —"
fpsLabel.TextColor3 = Color3.fromRGB(180, 180, 200)
fpsLabel.Font = Enum.Font.Gotham
fpsLabel.TextSize = 9
fpsLabel.TextXAlignment = Enum.TextXAlignment.Left
fpsLabel.Parent = infoTab

local hintLabel = Instance.new("TextLabel")
hintLabel.Size = UDim2.new(1, 0, 0, 14)
hintLabel.Position = UDim2.new(0, 0, 0, 96)
hintLabel.BackgroundTransparency = 1
hintLabel.Text = "[ — вкл/выкл"
hintLabel.TextColor3 = Color3.fromRGB(140, 140, 160)
hintLabel.Font = Enum.Font.Gotham
hintLabel.TextSize = 9
hintLabel.TextXAlignment = Enum.TextXAlignment.Left
hintLabel.Parent = infoTab

TabButtons["aim"].BackgroundColor3 = Color3.fromRGB(60, 90, 150)
TabFrames["aim"].Visible = true

-- ===================== ЛОГИКА ИНТЕРФЕЙСА =====================
local function refresh()
    if Settings.enabled then
        statusLabel.Text = "Статус: ВКЛ"
        statusLabel.TextColor3 = Color3.fromRGB(90, 255, 120)
        toggleBtn.Text = "Выключить"
        toggleBtn.BackgroundColor3 = Color3.fromRGB(40, 140, 70)
        FOVStroke.Color = Color3.fromRGB(90, 255, 120)
    else
        statusLabel.Text = "Статус: ВЫКЛ"
        statusLabel.TextColor3 = Color3.fromRGB(255, 90, 90)
        toggleBtn.Text = "Включить"
        toggleBtn.BackgroundColor3 = Color3.fromRGB(60, 60, 80)
        FOVStroke.Color = Color3.fromRGB(255, 90, 90)
    end
end

toggleBtn.MouseButton1Click:Connect(function()
    Settings.enabled = not Settings.enabled
    refresh()
end)

UserInputService.InputBegan:Connect(function(input, gp)
    if gp then return end
    if input.KeyCode == Enum.KeyCode.LeftBracket then
        Settings.enabled = not Settings.enabled
        refresh()
    end
end)

refresh()

-- ===================== ЛОГИКА AIMBOT =====================
local function isAlive(plr)
    local char = plr.Character
    if not char then return false end
    local hum = char:FindFirstChildOfClass("Humanoid")
    return hum and hum.Health > 0
end

local function isValidTarget(plr, myChar, myRoot)
    if plr == player then return false end
    if not isAlive(plr) then return false end
    local char = plr.Character

    if Settings.teamCheck then
        if player.Team and plr.Team and player.Team == plr.Team then return false end
    end

    local targetRoot = char:FindFirstChild("HumanoidRootPart")
    if not targetRoot then return false end

    if (targetRoot.Position - myRoot.Position).Magnitude > Settings.maxDistance then
        return false
    end

    if Settings.wallCheck then
        local part = char:FindFirstChild(Settings.targetPart) or targetRoot
        local params = RaycastParams.new()
        params.FilterType = Enum.RaycastFilterType.Exclude
        params.FilterDescendantsInstances = {myChar, char}
        local origin = Workspace.CurrentCamera.CFrame.Position
        if Workspace:Raycast(origin, part.Position - origin, params) then return false end
    end

    return true
end

local function getTargetPart(char)
    return char:FindFirstChild(Settings.targetPart) or char:FindFirstChild("HumanoidRootPart")
end

-- Возвращает позицию для наведения с учётом headOffset
local function getAimPosition(part)
    if not part then return nil end
    local pos = part.Position
    if Settings.headOffset ~= 0 and part.Name == "Head" then
        pos = pos + Vector3.new(0, Settings.headOffset, 0)
    end
    return pos
end

-- ⬇️ СТИКИ-ТАРГЕТ: удерживаем текущую цель, пока она валидна
local lockedPlayer, lockedPart = nil, nil

local function findBestTarget()
    local cam = Workspace.CurrentCamera
    if not cam then return nil, 0, nil end
    local myChar = player.Character
    if not myChar then return nil, 0, nil end
    local myRoot = myChar:FindFirstChild("HumanoidRootPart")
    if not myRoot then return nil, 0, nil end

    local center = Vector2.new(cam.ViewportSize.X / 2, cam.ViewportSize.Y / 2)
    local hysteresis = Settings.fovHysteresis or 1.15

    -- Проверяем, валидна ли текущая залоченная цель
    if Settings.stickiness and lockedPlayer and lockedPart and lockedPart.Parent then
        local stillValid = false
        pcall(function()
            if isAlive(lockedPlayer) then
                local aimPos = getAimPosition(lockedPart)
                if aimPos then
                    local vec, onScreen = cam:WorldToViewportPoint(aimPos)
                    if onScreen and vec.Z > 0 then
                        local d = (Vector2.new(vec.X, vec.Y) - center).Magnitude
                        -- FOV-гистерезис: цель может быть чуть дальше радиуса
                        if d <= Settings.fovRadius * hysteresis then
                            stillValid = true
                        end
                    end
                end
            end
        end)
        if stillValid then
            return lockedPart, 1, lockedPlayer
        end
    end

    -- Сканируем заново
    lockedPlayer, lockedPart = nil, nil
    local bestPart, bestPlayer, bestDist, count = nil, nil, math.huge, 0

    for _, plr in ipairs(Players:GetPlayers()) do
        pcall(function()
            if isValidTarget(plr, myChar, myRoot) then
                local part = getTargetPart(plr.Character)
                if part then
                    local aimPos = getAimPosition(part)
                    if aimPos then
                        local vec, onScreen = cam:WorldToViewportPoint(aimPos)
                        if onScreen and vec.Z > 0 then
                            local d = (Vector2.new(vec.X, vec.Y) - center).Magnitude
                            if d <= Settings.fovRadius then
                                count = count + 1
                                if d < bestDist then
                                    bestDist = d
                                    bestPart = part
                                    bestPlayer = plr
                                end
                            end
                        end
                    end
                end
            end
        end)
    end

    lockedPart, lockedPlayer = bestPart, bestPlayer
    return bestPart, count, bestPlayer
end

-- ⬇️ ФИКС: frame-rate independent smoothing (не превышает 1 даже при 30 FPS)
local function aimAt(targetPart, dt)
    local cam = Workspace.CurrentCamera
    if not cam or not targetPart then return end
    local aimPos = getAimPosition(targetPart)
    if not aimPos then return end

    local from = cam.CFrame.Position
    local dir  = (aimPos - from).Unit
    local targetCF = CFrame.new(from, from + dir)

    if Settings.snapMode then
        cam.CFrame = targetCF
        return
    end

    -- Точная формула: alpha = 1 - exp(-k*dt), где k = -60*ln(1-s)
    -- Всегда < 1, не экстраполирует, работает стабильно при любом FPS
    local s = math.clamp(Settings.smoothness, 0.01, 0.99)
    local k = -60 * math.log(1 - s)
    local alpha = math.clamp(1 - math.exp(-k * dt), 0, 1)

    cam.CFrame = cam.CFrame:Lerp(targetCF, alpha)
end

-- ===================== ЦИКЛ ОБНОВЛЕНИЯ =====================
local lastFpsTime, frameCount, currentFps = 0, 0, 0

local function tick(dt)
    -- FPS-счётчик
    frameCount = frameCount + 1
    lastFpsTime = lastFpsTime + dt
    if lastFpsTime >= 1 then
        currentFps = math.floor(frameCount / lastFpsTime)
        frameCount = 0
        lastFpsTime = 0
        pcall(function() fpsLabel.Text = "FPS: " .. currentFps end)
    end

    if not Settings.enabled then return end
    pcall(function()
        local target, count, targetPlayer = findBestTarget()
        if targetPlayer then
            targetInfo.Text = "Цель: " .. targetPlayer.Name .. " (" .. tostring(target.Name) .. ")"
        else
            targetInfo.Text = "Цель: —"
        end
        if target then aimAt(target, dt) end
    end)
end

-- ⬇️ ФИКС: BindToRenderStep с приоритетом ПОСЛЕ камеры
-- Камера Roblox обновляется на RenderPriority.Camera (200).
-- Мы встаём на 201, чтобы наши изменения не затирались.
local bound = pcall(function()
    RunService:BindToRenderStep(
        "AimBot_AimLoop",
        Enum.RenderPriority.Camera.Value + 1,
        function(dt)
            pcall(tick, dt)
        end
    )
end)

if not bound then
    warn("[AimBot] BindToRenderStep недоступен, fallback на RenderStepped")
    RunService.RenderStepped:Connect(function(dt)
        pcall(tick, dt)
    end)
end

print("[AimBot] v3 запущен · executor=" .. executorName .. " · GUI=" .. protectMethod)
