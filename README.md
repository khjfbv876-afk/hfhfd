-- ==========================================
-- Solara v3 — AimBot + ESP (combined)
-- Вкладки: Aim | Filters | ESP | Info
-- Клавиши: [ — aim вкл/выкл, RightShift — показать/скрыть меню
-- ==========================================

-- ===================== ИДЕНТИФИКАЦИЯ =====================
local executorName = "Unknown"
if identifyexecutor then
    local ok, name = pcall(identifyexecutor)
    if ok and name then executorName = tostring(name) end
end
print("[Solara] Executor: " .. executorName)

-- ===================== СЕРВИСЫ =====================
local Players          = game:GetService("Players")
local RunService       = game:GetService("RunService")
local Workspace        = game:GetService("Workspace")
local UserInputService = game:GetService("UserInputService")
local player           = Players.LocalPlayer

-- ===================== НАСТРОЙКИ =====================
local AimSettings = {
    enabled      = false,
    fovRadius    = 150,
    smoothness   = 0.25,
    teamCheck    = false,
    wallCheck    = false,
    targetPart   = "Head",
    showFOV      = true,
    maxDistance  = 2000,
}

local ESPSettings = {
    enabled      = true,
    rgb          = true,
    transparency = 0.35,
    rgbSpeed     = 0.25,
}

local ToggleKey = Enum.KeyCode.RightShift
local WaitingForKey = false

-- ===================== РОДИТЕЛЬ GUI =====================
local guiParent = nil
if type(gethui) == "function" then
    local ok, hui = pcall(gethui)
    if ok and hui then guiParent = hui; print("[Solara] parent: gethui()") end
end
if not guiParent then
    local ok, pg = pcall(function() return player:WaitForChild("PlayerGui", 5) end)
    if ok and pg then guiParent = pg; print("[Solara] parent: PlayerGui") end
end
if not guiParent then
    local ok, cg = pcall(function() return game:GetService("CoreGui") end)
    if ok and cg then guiParent = cg; print("[Solara] parent: CoreGui") end
end
if not guiParent then
    warn("[Solara] Нет родителя GUI — стоп")
    return
end

pcall(function()
    local old = guiParent:FindFirstChild("SolaraComboMenu")
    if old then old:Destroy() end
end)

-- ===================== КАРКАС GUI =====================
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "SolaraComboMenu"
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.Parent = guiParent

-- FOV-круг
local FOVFrame = Instance.new("Frame")
FOVFrame.Size = UDim2.new(0, AimSettings.fovRadius * 2, 0, AimSettings.fovRadius * 2)
FOVFrame.AnchorPoint = Vector2.new(0.5, 0.5)
FOVFrame.Position = UDim2.new(0.5, 0, 0.5, 0)
FOVFrame.BackgroundTransparency = 1
FOVFrame.BorderSizePixel = 0
FOVFrame.Visible = AimSettings.showFOV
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
Main.Size = UDim2.new(0, 280, 0, 260)
Main.Position = UDim2.new(0, 20, 0, 20)
Main.BackgroundColor3 = Color3.fromRGB(20, 20, 27)
Main.BorderSizePixel = 0
Main.Active = true
Main.Parent = ScreenGui

local MainCorner = Instance.new("UICorner")
MainCorner.CornerRadius = UDim.new(0, 10)
MainCorner.Parent = Main

local MainStroke = Instance.new("UIStroke")
MainStroke.Color = Color3.fromRGB(130, 60, 255)
MainStroke.Thickness = 1.5
MainStroke.Parent = Main

-- Заголовок
local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, 0, 0, 34)
Title.BackgroundColor3 = Color3.fromRGB(32, 25, 45)
Title.BorderSizePixel = 0
Title.Text = "Solara AimBot + ESP"
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.Font = Enum.Font.GothamBold
Title.TextSize = 14
Title.Parent = Main
Instance.new("UICorner", Title).CornerRadius = UDim.new(0, 10)

-- Drag через Title
do
    local dragging, dragStart, startPos = false, nil, nil
    Title.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = true
            dragStart = input.Position
            startPos = Main.Position
        end
    end)
    UserInputService.InputChanged:Connect(function(input)
        if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
            local delta = input.Position - dragStart
            Main.Position = UDim2.new(
                startPos.X.Scale, startPos.X.Offset + delta.X,
                startPos.Y.Scale, startPos.Y.Offset + delta.Y
            )
        end
    end)
    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = false
        end
    end)
end

-- ===================== ВКЛАДКИ =====================
local TabsBar = Instance.new("Frame")
TabsBar.Size = UDim2.new(1, -10, 0, 26)
TabsBar.Position = UDim2.new(0, 5, 0, 38)
TabsBar.BackgroundTransparency = 1
TabsBar.Parent = Main

local TabsLayout = Instance.new("UIListLayout")
TabsLayout.FillDirection = Enum.FillDirection.Horizontal
TabsLayout.Padding = UDim.new(0, 4)
TabsLayout.Parent = TabsBar

local Content = Instance.new("Frame")
Content.Size = UDim2.new(1, -10, 1, -72)
Content.Position = UDim2.new(0, 5, 0, 68)
Content.BackgroundTransparency = 1
Content.Parent = Main

local TabFrames, TabButtons = {}, {}

local function makeTab(name, titleText)
    local btn = Instance.new("TextButton")
    btn.Name = name .. "Btn"
    btn.Size = UDim2.new(0, 62, 1, 0)
    btn.BackgroundColor3 = Color3.fromRGB(45, 45, 60)
    btn.BorderSizePixel = 0
    btn.Text = titleText
    btn.TextColor3 = Color3.fromRGB(220, 220, 240)
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 11
    btn.Parent = TabsBar
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 5)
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

-- ===================== ХЕЛПЕРЫ =====================
local function makeField(parent, labelText, value, yPos, minV, maxV, onApply)
    local lbl = Instance.new("TextLabel")
    lbl.Size = UDim2.new(1, 0, 0, 15)
    lbl.Position = UDim2.new(0, 0, 0, yPos)
    lbl.BackgroundTransparency = 1
    lbl.Text = labelText
    lbl.TextColor3 = Color3.fromRGB(200, 200, 210)
    lbl.Font = Enum.Font.Gotham
    lbl.TextSize = 11
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.Parent = parent

    local box = Instance.new("TextBox")
    box.Size = UDim2.new(1, 0, 0, 22)
    box.Position = UDim2.new(0, 0, 0, yPos + 16)
    box.BackgroundColor3 = Color3.fromRGB(40, 40, 52)
    box.BorderSizePixel = 0
    box.Text = tostring(value)
    box.TextColor3 = Color3.fromRGB(255, 255, 255)
    box.Font = Enum.Font.Gotham
    box.TextSize = 12
    box.Parent = parent
    Instance.new("UICorner", box).CornerRadius = UDim.new(0, 6)

    box.FocusLost:Connect(function()
        local n = tonumber(box.Text)
        if n then
            n = math.clamp(n, minV, maxV)
            box.Text = tostring(n)
            onApply(n)
        else
            box.Text = tostring(value)
        end
    end)

    return box
end

local function makeToggle(parent, labelText, yPos, initial, onToggle)
    local b = Instance.new("TextButton")
    b.Size = UDim2.new(1, 0, 0, 24)
    b.Position = UDim2.new(0, 0, 0, yPos)
    b.BackgroundColor3 = initial and Color3.fromRGB(40, 140, 70) or Color3.fromRGB(50, 50, 65)
    b.BorderSizePixel = 0
    b.Text = labelText .. ": " .. (initial and "ВКЛ" or "ВЫКЛ")
    b.TextColor3 = Color3.fromRGB(255, 255, 255)
    b.Font = Enum.Font.Gotham
    b.TextSize = 12
    b.Parent = parent
    Instance.new("UICorner", b).CornerRadius = UDim.new(0, 6)

    b.MouseButton1Click:Connect(function()
        local new = onToggle()
        b.Text = labelText .. ": " .. (new and "ВКЛ" or "ВЫКЛ")
        b.BackgroundColor3 = new and Color3.fromRGB(40, 140, 70) or Color3.fromRGB(50, 50, 65)
    end)

    return b
end

-- ===================== ВКЛАДКА 1: AIM =====================
local aimTab = makeTab("aim", "Aim")

local aimToggleBtn = Instance.new("TextButton")
aimToggleBtn.Size = UDim2.new(1, 0, 0, 28)
aimToggleBtn.Position = UDim2.new(0, 0, 0, 0)
aimToggleBtn.BackgroundColor3 = Color3.fromRGB(60, 60, 80)
aimToggleBtn.BorderSizePixel = 0
aimToggleBtn.Text = "AIM: ВЫКЛ"
aimToggleBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
aimToggleBtn.Font = Enum.Font.GothamBold
aimToggleBtn.TextSize = 13
aimToggleBtn.Parent = aimTab
Instance.new("UICorner", aimToggleBtn).CornerRadius = UDim.new(0, 6)

makeField(aimTab, "Радиус FOV (px):", AimSettings.fovRadius, 34, 10, 800, function(n)
    AimSettings.fovRadius = n
    FOVFrame.Size = UDim2.new(0, n * 2, 0, n * 2)
end)

makeField(aimTab, "Плавность (0.05 – 1):", AimSettings.smoothness, 78, 0.05, 1, function(n)
    AimSettings.smoothness = n
end)

makeToggle(aimTab, "FOV-круг", 122, AimSettings.showFOV, function()
    AimSettings.showFOV = not AimSettings.showFOV
    FOVFrame.Visible = AimSettings.showFOV
    return AimSettings.showFOV
end)

-- ===================== ВКЛАДКА 2: FILTERS =====================
local filtersTab = makeTab("filters", "Filters")

makeField(filtersTab, "Макс. дистанция (studs):", AimSettings.maxDistance, 0, 50, 5000, function(n)
    AimSettings.maxDistance = n
end)

makeToggle(filtersTab, "Wall Check", 44, AimSettings.wallCheck, function()
    AimSettings.wallCheck = not AimSettings.wallCheck
    return AimSettings.wallCheck
end)

makeToggle(filtersTab, "Team Check", 74, AimSettings.teamCheck, function()
    AimSettings.teamCheck = not AimSettings.teamCheck
    return AimSettings.teamCheck
end)

do
    local partBtn = Instance.new("TextButton")
    partBtn.Size = UDim2.new(1, 0, 0, 24)
    partBtn.Position = UDim2.new(0, 0, 0, 104)
    partBtn.BackgroundColor3 = Color3.fromRGB(50, 70, 100)
    partBtn.BorderSizePixel = 0
    partBtn.Text = "Цель: " .. AimSettings.targetPart
    partBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    partBtn.Font = Enum.Font.Gotham
    partBtn.TextSize = 12
    partBtn.Parent = filtersTab
    Instance.new("UICorner", partBtn).CornerRadius = UDim.new(0, 6)

    local order = {"Head", "HumanoidRootPart", "UpperTorso", "Torso"}
    partBtn.MouseButton1Click:Connect(function()
        local idx = 1
        for i, p in ipairs(order) do
            if p == AimSettings.targetPart then idx = i; break end
        end
        idx = idx % #order + 1
        AimSettings.targetPart = order[idx]
        partBtn.Text = "Цель: " .. AimSettings.targetPart
    end)
end

-- ===================== ВКЛАДКА 3: ESP =====================
local espTab = makeTab("esp", "ESP")

makeToggle(espTab, "ESP", 0, ESPSettings.enabled, function()
    ESPSettings.enabled = not ESPSettings.enabled
    return ESPSettings.enabled
end)

makeToggle(espTab, "RGB", 30, ESPSettings.rgb, function()
    ESPSettings.rgb = not ESPSettings.rgb
    return ESPSettings.rgb
end)

makeField(espTab, "RGB скорость (0.05 – 1):", ESPSettings.rgbSpeed, 60, 0.05, 1, function(n)
    ESPSettings.rgbSpeed = n
end)

-- Слайдер прозрачности
local TranspLabel = Instance.new("TextLabel")
TranspLabel.Size = UDim2.new(1, 0, 0, 15)
TranspLabel.Position = UDim2.new(0, 0, 0, 104)
TranspLabel.BackgroundTransparency = 1
TranspLabel.Text = "Прозрачность: " .. math.floor(ESPSettings.transparency * 100) .. "%"
TranspLabel.TextColor3 = Color3.fromRGB(200, 200, 210)
TranspLabel.Font = Enum.Font.Gotham
TranspLabel.TextSize = 11
TranspLabel.TextXAlignment = Enum.TextXAlignment.Left
TranspLabel.Parent = espTab

local SliderBg = Instance.new("Frame")
SliderBg.Size = UDim2.new(1, 0, 0, 12)
SliderBg.Position = UDim2.new(0, 0, 0, 122)
SliderBg.BackgroundColor3 = Color3.fromRGB(55, 55, 70)
SliderBg.BorderSizePixel = 0
SliderBg.Parent = espTab
Instance.new("UICorner", SliderBg).CornerRadius = UDim.new(1, 0)

local SliderFill = Instance.new("Frame")
SliderFill.Size = UDim2.new(ESPSettings.transparency, 0, 1, 0)
SliderFill.BackgroundColor3 = Color3.fromRGB(150, 70, 255)
SliderFill.BorderSizePixel = 0
SliderFill.Parent = SliderBg
Instance.new("UICorner", SliderFill).CornerRadius = UDim.new(1, 0)

local SliderBtn = Instance.new("TextButton")
SliderBtn.Size = UDim2.new(1, 0, 1, 0)
SliderBtn.BackgroundTransparency = 1
SliderBtn.Text = ""
SliderBtn.Parent = SliderBg

local function updateSlider(input)
    local pos = math.clamp(
        (input.Position.X - SliderBg.AbsolutePosition.X) / SliderBg.AbsoluteSize.X,
        0, 1
    )
    ESPSettings.transparency = pos
    SliderFill.Size = UDim2.new(pos, 0, 1, 0)
    TranspLabel.Text = "Прозрачность: " .. math.floor(pos * 100) .. "%"
end

local sliderDragging = false
SliderBtn.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        sliderDragging = true
        updateSlider(input)
    end
end)
UserInputService.InputChanged:Connect(function(input)
    if sliderDragging and input.UserInputType == Enum.UserInputType.MouseMovement then
        updateSlider(input)
    end
end)
UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        sliderDragging = false
    end
end)

-- ===================== ВКЛАДКА 4: INFO =====================
local infoTab = makeTab("info", "Info")

local statusLabel = Instance.new("TextLabel")
statusLabel.Size = UDim2.new(1, 0, 0, 16)
statusLabel.Position = UDim2.new(0, 0, 0, 0)
statusLabel.BackgroundTransparency = 1
statusLabel.Text = "AIM: ВЫКЛ | ESP: ВКЛ"
statusLabel.TextColor3 = Color3.fromRGB(255, 90, 90)
statusLabel.Font = Enum.Font.Gotham
statusLabel.TextSize = 11
statusLabel.TextXAlignment = Enum.TextXAlignment.Left
statusLabel.Parent = infoTab

local execLabel = Instance.new("TextLabel")
execLabel.Size = UDim2.new(1, 0, 0, 16)
execLabel.Position = UDim2.new(0, 0, 0, 20)
execLabel.BackgroundTransparency = 1
execLabel.Text = "Executor: " .. executorName
execLabel.TextColor3 = Color3.fromRGB(180, 180, 200)
execLabel.Font = Enum.Font.Gotham
execLabel.TextSize = 11
execLabel.TextXAlignment = Enum.TextXAlignment.Left
execLabel.Parent = infoTab

local targetsLabel = Instance.new("TextLabel")
targetsLabel.Size = UDim2.new(1, 0, 0, 16)
targetsLabel.Position = UDim2.new(0, 0, 0, 40)
targetsLabel.BackgroundTransparency = 1
targetsLabel.Text = "Целей в FOV: 0"
targetsLabel.TextColor3 = Color3.fromRGB(180, 180, 200)
targetsLabel.Font = Enum.Font.Gotham
targetsLabel.TextSize = 11
targetsLabel.TextXAlignment = Enum.TextXAlignment.Left
targetsLabel.Parent = infoTab

local keybindBtn = Instance.new("TextButton")
keybindBtn.Size = UDim2.new(1, 0, 0, 24)
keybindBtn.Position = UDim2.new(0, 0, 0, 64)
keybindBtn.BackgroundColor3 = Color3.fromRGB(50, 50, 65)
keybindBtn.BorderSizePixel = 0
keybindBtn.Text = "Показать меню: " .. ToggleKey.Name
keybindBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
keybindBtn.Font = Enum.Font.Gotham
keybindBtn.TextSize = 12
keybindBtn.Parent = infoTab
Instance.new("UICorner", keybindBtn).CornerRadius = UDim.new(0, 6)

keybindBtn.MouseButton1Click:Connect(function()
    WaitingForKey = true
    keybindBtn.Text = "Нажмите клавишу..."
end)

-- Открываем первую вкладку
TabButtons["aim"].BackgroundColor3 = Color3.fromRGB(60, 90, 150)
TabFrames["aim"].Visible = true

-- ===================== ЛОГИКА ИНТЕРФЕЙСА =====================
local function refresh()
    if AimSettings.enabled then
        aimToggleBtn.Text = "AIM: ВКЛ"
        aimToggleBtn.BackgroundColor3 = Color3.fromRGB(40, 140, 70)
        FOVStroke.Color = Color3.fromRGB(90, 255, 120)
    else
        aimToggleBtn.Text = "AIM: ВЫКЛ"
        aimToggleBtn.BackgroundColor3 = Color3.fromRGB(60, 60, 80)
        FOVStroke.Color = Color3.fromRGB(255, 90, 90)
    end

    statusLabel.Text = (AimSettings.enabled and "AIM: ВКЛ" or "AIM: ВЫКЛ")
        .. " | ESP: " .. (ESPSettings.enabled and "ВКЛ" or "ВЫКЛ")
    statusLabel.TextColor3 = AimSettings.enabled
        and Color3.fromRGB(90, 255, 120)
        or Color3.fromRGB(255, 90, 90)
end

aimToggleBtn.MouseButton1Click:Connect(function()
    AimSettings.enabled = not AimSettings.enabled
    refresh()
end)

refresh()
print("[Solara] GUI построено")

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

    if AimSettings.teamCheck then
        if player.Team and plr.Team and player.Team == plr.Team then return false end
    end

    local targetRoot = char:FindFirstChild("HumanoidRootPart")
    if not targetRoot then return false end

    if (targetRoot.Position - myRoot.Position).Magnitude > AimSettings.maxDistance then
        return false
    end

    if AimSettings.wallCheck then
        local part = char:FindFirstChild(AimSettings.targetPart) or targetRoot
        local params = RaycastParams.new()
        params.FilterType = Enum.RaycastFilterType.Exclude
        params.FilterDescendantsInstances = {myChar, char}
        local origin = Workspace.CurrentCamera.CFrame.Position
        if Workspace:Raycast(origin, part.Position - origin, params) then return false end
    end

    return true
end

local function getTargetPart(char)
    return char:FindFirstChild(AimSettings.targetPart) or char:FindFirstChild("HumanoidRootPart")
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
                        if d <= AimSettings.fovRadius then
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
    local alpha = math.clamp(AimSettings.smoothness, 0.01, 1)
    cam.CFrame = cam.CFrame:Lerp(targetCF, alpha * (dt * 60))
end

-- ===================== ЛОГИКА ESP =====================
local ESP = {}
local Hue = 0

local function addPlayerESP(plr)
    if plr == player then return end

    local function apply(char)
        if ESP[plr] then
            ESP[plr]:Destroy()
            ESP[plr] = nil
        end

        local hl = Instance.new("Highlight")
        hl.Name = "SolaraESP"
        hl.Adornee = char
        hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
        hl.FillTransparency = ESPSettings.transparency
        hl.OutlineTransparency = 0
        hl.Parent = char

        ESP[plr] = hl
    end

    if plr.Character then apply(plr.Character) end
    plr.CharacterAdded:Connect(apply)
end

for _, plr in ipairs(Players:GetPlayers()) do addPlayerESP(plr) end
Players.PlayerAdded:Connect(addPlayerESP)
Players.PlayerRemoving:Connect(function(plr)
    if ESP[plr] then
        ESP[plr]:Destroy()
        ESP[plr] = nil
    end
end)

-- ===================== ОБЪЕДИНЁННЫЙ RENDER LOOP =====================
pcall(function()
    RunService.RenderStepped:Connect(function(dt)
        -- AIM
        if AimSettings.enabled then
            pcall(function()
                local target, count = findBestTarget()
                targetsLabel.Text = "Целей в FOV: " .. tostring(count)
                if target then aimAt(target, dt) end
            end)
        end

        -- ESP
        Hue = (Hue + dt * ESPSettings.rgbSpeed) % 1
        local color = Color3.fromHSV(Hue, 1, 1)

        for _, hl in pairs(ESP) do
            if hl and hl.Parent then
                hl.Enabled = ESPSettings.enabled
                hl.FillTransparency = ESPSettings.transparency
                if ESPSettings.rgb then
                    hl.FillColor = color
                    hl.OutlineColor = color
                else
                    hl.FillColor = Color3.fromRGB(255, 40, 40)
                    hl.OutlineColor = Color3.new(1, 1, 1)
                end
            end
        end
    end)
end)

-- ===================== KEYBINDS =====================
UserInputService.InputBegan:Connect(function(input, gp)
    if WaitingForKey then
        if input.UserInputType == Enum.UserInputType.Keyboard
            and input.KeyCode ~= Enum.KeyCode.Unknown then
            ToggleKey = input.KeyCode
            WaitingForKey = false
            keybindBtn.Text = "Показать меню: " .. ToggleKey.Name
        end
        return
    end

    if gp then return end

    if input.KeyCode == ToggleKey then
        Main.Visible = not Main.Visible
        FOVFrame.Visible = Main.Visible and AimSettings.showFOV
    elseif input.KeyCode == Enum.KeyCode.LeftBracket then
        AimSettings.enabled = not AimSettings.enabled
        refresh()
    end
end)

print("[Solara] AimBot + ESP запущены")
