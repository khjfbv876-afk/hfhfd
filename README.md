-- Solara v3 AimBot — вкладки, по 4 настройки в каждой
-- Клавиша [ для вкл/выкл

-- ===================== ИДЕНТИФИКАЦИЯ =====================
local executorName = "Unknown"
if identifyexecutor then
    local ok, name = pcall(identifyexecutor)
    if ok and name then executorName = tostring(name) end
end
print("[Solara Aim] Executor: " .. executorName)

-- ===================== СЕРВИСЫ =====================
local Players          = game:GetService("Players")
local RunService       = game:GetService("RunService")
local Workspace        = game:GetService("Workspace")
local UserInputService = game:GetService("UserInputService")
local player           = Players.LocalPlayer

-- ===================== НАСТРОЙКИ =====================
local Settings = {
    enabled      = false,
    fovRadius    = 150,
    smoothness   = 0.25,
    teamCheck    = false,
    wallCheck    = false,
    targetPart   = "Head",
    showFOV      = true,
    maxDistance  = 2000,
}

-- ===================== РОДИТЕЛЬ GUI =====================
local guiParent = nil
if type(gethui) == "function" then
    local ok, hui = pcall(gethui)
    if ok and hui then guiParent = hui; print("[Solara Aim] parent: gethui()") end
end
if not guiParent then
    local ok, pg = pcall(function() return player:WaitForChild("PlayerGui", 5) end)
    if ok and pg then guiParent = pg; print("[Solara Aim] parent: PlayerGui") end
end
if not guiParent then
    local ok, cg = pcall(function() return game:GetService("CoreGui") end)
    if ok and cg then guiParent = cg; print("[Solara Aim] parent: CoreGui") end
end
if not guiParent then
    warn("[Solara Aim] Нет родителя GUI — стоп")
    return
end

-- Удаляем старое
pcall(function()
    local old = guiParent:FindFirstChild("SolaraAimMenu")
    if old then old:Destroy() end
end)

-- ===================== СОЗДАНИЕ GUI =====================
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "SolaraAimMenu"
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.Parent = guiParent

-- FOV-круг (отдельно от меню)
local FOVFrame = Instance.new("Frame")
FOVFrame.Size = UDim2.new(0, Settings.fovRadius * 2, 0, Settings.fovRadius * 2)
FOVFrame.AnchorPoint = Vector2.new(0.5, 0.5)
FOVFrame.Position = UDim2.new(0.5, 0, 0.5, 0)
FOVFrame.BackgroundTransparency = 1
FOVFrame.BorderSizePixel = 0
FOVFrame.Visible = Settings.showFOV
FOVFrame.Parent = ScreenGui

local FOVCorner = Instance.new("UICorner")
FOVCorner.CornerRadius = UDim.new(1, 0)
FOVCorner.Parent = FOVFrame

local FOVStroke = Instance.new("UIStroke")
FOVStroke.Color = Color3.fromRGB(90, 255, 120)
FOVStroke.Thickness = 1
FOVStroke.Transparency = 0.4
FOVStroke.Parent = FOVFrame

-- Главное окно
local Main = Instance.new("Frame")
Main.Name = "Main"
Main.Size = UDim2.new(0, 260, 0, 240)
Main.Position = UDim2.new(0, 20, 0, 20)
Main.BackgroundColor3 = Color3.fromRGB(25, 25, 30)
Main.BorderSizePixel = 0
Main.Active = true
Main.Draggable = true
Main.Parent = ScreenGui

local MainCorner = Instance.new("UICorner")
MainCorner.CornerRadius = UDim.new(0, 8)
MainCorner.Parent = Main

local MainStroke = Instance.new("UIStroke")
MainStroke.Color = Color3.fromRGB(80, 80, 100)
MainStroke.Thickness = 1
MainStroke.Parent = Main

-- Заголовок
local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, 0, 0, 28)
Title.BackgroundColor3 = Color3.fromRGB(35, 35, 45)
Title.BorderSizePixel = 0
Title.Text = "Solara AimBot"
Title.TextColor3 = Color3.fromRGB(220, 220, 255)
Title.Font = Enum.Font.GothamBold
Title.TextSize = 14
Title.Parent = Main

local TitleCorner = Instance.new("UICorner")
TitleCorner.CornerRadius = UDim.new(0, 8)
TitleCorner.Parent = Title

-- ===================== ВКЛАДКИ =====================
local TabsBar = Instance.new("Frame")
TabsBar.Size = UDim2.new(1, -10, 0, 26)
TabsBar.Position = UDim2.new(0, 5, 0, 32)
TabsBar.BackgroundTransparency = 1
TabsBar.Parent = Main

local TabsLayout = Instance.new("UIListLayout")
TabsLayout.FillDirection = Enum.FillDirection.Horizontal
TabsLayout.Padding = UDim.new(0, 4)
TabsLayout.Parent = TabsBar

-- Контейнер для содержимого вкладок
local Content = Instance.new("Frame")
Content.Size = UDim2.new(1, -10, 1, -66)
Content.Position = UDim2.new(0, 5, 0, 62)
Content.BackgroundTransparency = 1
Content.Parent = Main

-- Хранилища
local TabFrames   = {}   -- [name] = Frame
local TabButtons  = {}   -- [name] = TextButton

-- Создание вкладки
local function makeTab(name, titleText)
    local btn = Instance.new("TextButton")
    btn.Name = name .. "Btn"
    btn.Size = UDim2.new(0, 78, 1, 0)
    btn.BackgroundColor3 = Color3.fromRGB(45, 45, 60)
    btn.BorderSizePixel = 0
    btn.Text = titleText
    btn.TextColor3 = Color3.fromRGB(220, 220, 240)
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 11
    btn.Parent = TabsBar
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, 5)
    c.Parent = btn
    TabButtons[name] = btn

    local frame = Instance.new("Frame")
    frame.Name = name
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

-- ===================== ХЕЛПЕРЫ ДЛЯ КОНТРОЛОВ =====================

-- Строка: Label + TextBox
local function makeField(parent, labelText, value, yPos, key, minV, maxV, onAfter)
    local lbl = Instance.new("TextLabel")
    lbl.Size = UDim2.new(1, 0, 0, 16)
    lbl.Position = UDim2.new(0, 0, 0, yPos)
    lbl.BackgroundTransparency = 1
    lbl.Text = labelText
    lbl.TextColor3 = Color3.fromRGB(200, 200, 210)
    lbl.Font = Enum.Font.Gotham
    lbl.TextSize = 11
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.Parent = parent

    local box = Instance.new("TextBox")
    box.Size = UDim2.new(1, 0, 0, 24)
    box.Position = UDim2.new(0, 0, 0, yPos + 17)
    box.BackgroundColor3 = Color3.fromRGB(40, 40, 52)
    box.BorderSizePixel = 0
    box.Text = tostring(value)
    box.TextColor3 = Color3.fromRGB(255, 255, 255)
    box.Font = Enum.Font.Gotham
    box.TextSize = 12
    box.Parent = parent
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, 6)
    c.Parent = box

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

-- Кнопка-переключатель
local function makeToggle(parent, labelText, yPos, initial, onClick)
    local b = Instance.new("TextButton")
    b.Size = UDim2.new(1, 0, 0, 26)
    b.Position = UDim2.new(0, 0, 0, yPos)
    b.BackgroundColor3 = initial and Color3.fromRGB(40, 140, 70) or Color3.fromRGB(50, 50, 65)
    b.BorderSizePixel = 0
    b.Text = labelText .. ": " .. (initial and "ВКЛ" or "ВЫКЛ")
    b.TextColor3 = Color3.fromRGB(255, 255, 255)
    b.Font = Enum.Font.Gotham
    b.TextSize = 12
    b.Parent = parent
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, 6)
    c.Parent = b

    b.MouseButton1Click:Connect(function()
        local new = onClick()
        b.Text = labelText .. ": " .. (new and "ВКЛ" or "ВЫКЛ")
        b.BackgroundColor3 = new and Color3.fromRGB(40, 140, 70) or Color3.fromRGB(50, 50, 65)
    end)

    return b
end

-- ===================== ВКЛАДКА 1: ОСНОВНОЕ (4 настройки) =====================
local aimTab = makeTab("aim", "Основное")

local toggleBtn = Instance.new("TextButton")
toggleBtn.Size = UDim2.new(1, 0, 0, 30)
toggleBtn.Position = UDim2.new(0, 0, 0, 0)
toggleBtn.BackgroundColor3 = Color3.fromRGB(60, 60, 80)
toggleBtn.BorderSizePixel = 0
toggleBtn.Text = "Включить"
toggleBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
toggleBtn.Font = Enum.Font.GothamBold
toggleBtn.TextSize = 13
toggleBtn.Parent = aimTab
local tc = Instance.new("UICorner"); tc.CornerRadius = UDim.new(0, 6); tc.Parent = toggleBtn

makeField(aimTab, "Радиус FOV (px):", Settings.fovRadius, 38, "fovRadius", 10, 800, function()
    FOVFrame.Size = UDim2.new(0, Settings.fovRadius * 2, 0, Settings.fovRadius * 2)
end)

makeField(aimTab, "Плавность (0.05 – 1):", Settings.smoothness, 84, "smoothness", 0.05, 1)

makeToggle(aimTab, "FOV-круг", 130, Settings.showFOV, function()
    Settings.showFOV = not Settings.showFOV
    FOVFrame.Visible = Settings.showFOV
    return Settings.showFOV
end)

-- ===================== ВКЛАДКА 2: ФИЛЬТРЫ (4 настройки) =====================
local filterTab = makeTab("filters", "Фильтры")

makeField(filterTab, "Макс. дистанция (studs):", Settings.maxDistance, 0, "maxDistance", 50, 5000)

makeToggle(filterTab, "Wall Check", 46, Settings.wallCheck, function()
    Settings.wallCheck = not Settings.wallCheck
    return Settings.wallCheck
end)

makeToggle(filterTab, "Team Check", 78, Settings.teamCheck, function()
    Settings.teamCheck = not Settings.teamCheck
    return Settings.teamCheck
end)

-- Target Part — циклический переключатель
local partBtn = Instance.new("TextButton")
partBtn.Size = UDim2.new(1, 0, 0, 26)
partBtn.Position = UDim2.new(0, 0, 0, 110)
partBtn.BackgroundColor3 = Color3.fromRGB(50, 70, 100)
partBtn.BorderSizePixel = 0
partBtn.Text = "Цель: " .. Settings.targetPart
partBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
partBtn.Font = Enum.Font.Gotham
partBtn.TextSize = 12
partBtn.Parent = filterTab
local pc = Instance.new("UICorner"); pc.CornerRadius = UDim.new(0, 6); pc.Parent = partBtn

local partOrder = {"Head", "HumanoidRootPart", "UpperTorso", "Torso"}
partBtn.MouseButton1Click:Connect(function()
    local idx = 1
    for i, p in ipairs(partOrder) do
        if p == Settings.targetPart then idx = i; break end
    end
    idx = idx % #partOrder + 1
    Settings.targetPart = partOrder[idx]
    partBtn.Text = "Цель: " .. Settings.targetPart
end)

-- ===================== ВКЛАДКА 3: ИНФО (3 строки) =====================
local infoTab = makeTab("info", "Инфо")

local statusLabel = Instance.new("TextLabel")
statusLabel.Size = UDim2.new(1, 0, 0, 18)
statusLabel.Position = UDim2.new(0, 0, 0, 0)
statusLabel.BackgroundTransparency = 1
statusLabel.Text = "Статус: ВЫКЛ"
statusLabel.TextColor3 = Color3.fromRGB(255, 90, 90)
statusLabel.Font = Enum.Font.Gotham
statusLabel.TextSize = 12
statusLabel.TextXAlignment = Enum.TextXAlignment.Left
statusLabel.Parent = infoTab

local execLabel = Instance.new("TextLabel")
execLabel.Size = UDim2.new(1, 0, 0, 18)
execLabel.Position = UDim2.new(0, 0, 0, 22)
execLabel.BackgroundTransparency = 1
execLabel.Text = "Executor: " .. executorName
execLabel.TextColor3 = Color3.fromRGB(180, 180, 200)
execLabel.Font = Enum.Font.Gotham
execLabel.TextSize = 11
execLabel.TextXAlignment = Enum.TextXAlignment.Left
execLabel.Parent = infoTab

local targetsLabel = Instance.new("TextLabel")
targetsLabel.Size = UDim2.new(1, 0, 0, 18)
targetsLabel.Position = UDim2.new(0, 0, 0, 44)
targetsLabel.BackgroundTransparency = 1
targetsLabel.Text = "Целей в FOV: 0"
targetsLabel.TextColor3 = Color3.fromRGB(180, 180, 200)
targetsLabel.Font = Enum.Font.Gotham
targetsLabel.TextSize = 11
targetsLabel.TextXAlignment = Enum.TextXAlignment.Left
targetsLabel.Parent = infoTab

local hintLabel = Instance.new("TextLabel")
hintLabel.Size = UDim2.new(1, 0, 0, 18)
hintLabel.Position = UDim2.new(0, 0, 0, 72)
hintLabel.BackgroundTransparency = 1
hintLabel.Text = "Клавиша [ — быстрый вкл/выкл"
hintLabel.TextColor3 = Color3.fromRGB(140, 140, 160)
hintLabel.Font = Enum.Font.Gotham
hintLabel.TextSize = 10
hintLabel.TextXAlignment = Enum.TextXAlignment.Left
hintLabel.Parent = infoTab

-- Открываем первую вкладку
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
print("[Solara Aim] GUI построено")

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

local function findBestTarget()
    local cam = Workspace.CurrentCamera
    if not cam then return nil, 0 end
    local myChar = player.Character
    if not myChar then return nil, 0 end
    local myRoot = myChar:FindFirstChild("HumanoidRootPart")
    if not myRoot then return nil, 0 end

    local center = Vector2.new(cam.ViewportSize.X / 2, cam.ViewportSize.Y / 2)
    local bestPart, bestDist, count = nil, math.huge, 0

    for _, plr in ipairs(Players:GetPlayers()) do
        pcall(function()
            if isValidTarget(plr, myChar, myRoot) then
                local part = getTargetPart(plr.Character)
                if part then
                    local vec, onScreen = cam:WorldToViewportPoint(part.Position)
                    if onScreen and vec.Z > 0 then
                        local d = (Vector2.new(vec.X, vec.Y) - center).Magnitude
                        if d <= Settings.fovRadius then
                            count = count + 1
                            if d < bestDist then
                                bestDist = d
                                bestPart = part
                            end
                        end
                    end
                end
            end
        end)
    end

    return bestPart, count
end

local function aimAt(targetPart, dt)
    local cam = Workspace.CurrentCamera
    if not cam or not targetPart then return end
    local from = cam.CFrame.Position
    local dir  = (targetPart.Position - from).Unit
    local targetCF = CFrame.new(from, from + dir)
    local alpha = math.clamp(Settings.smoothness, 0.01, 1)
    cam.CFrame = cam.CFrame:Lerp(targetCF, alpha * (dt * 60))
end

local okRender, errRender = pcall(function()
    RunService.RenderStepped:Connect(function(dt)
        if not Settings.enabled then return end
        pcall(function()
            local target, count = findBestTarget()
            targetsLabel.Text = "Целей в FOV: " .. tostring(count)
            if target then aimAt(target, dt) end
        end)
    end)
end)
if not okRender then
    warn("[Solara Aim] RenderStepped: " .. tostring(errRender))
end

print("[Solara Aim] Запуск завершён v2")
