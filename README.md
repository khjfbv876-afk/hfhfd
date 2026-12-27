-- Solara v3 AimBot — GUI first, robust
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

-- ===================== ВЫБОР РОДИТЕЛЯ GUI =====================
local guiParent = nil

-- 1. Попытка через gethui() (лучший вариант для внешних исполнителей)
if type(gethui) == "function" then
    local ok, hui = pcall(gethui)
    if ok and hui then
        guiParent = hui
        print("[Solara Aim] GUI parent: gethui()")
    end
end

-- 2. Fallback: PlayerGui
if not guiParent then
    local ok, pg = pcall(function() return player:WaitForChild("PlayerGui", 5) end)
    if ok and pg then
        guiParent = pg
        print("[Solara Aim] GUI parent: PlayerGui")
    end
end

-- 3. Fallback: CoreGui
if not guiParent then
    local ok, cg = pcall(function() return game:GetService("CoreGui") end)
    if ok and cg then
        guiParent = cg
        print("[Solara Aim] GUI parent: CoreGui")
    end
end

if not guiParent then
    warn("[Solara Aim] НЕ НАЙДЕН родитель GUI — скрипт остановлен")
    return
end

-- ===================== УДАЛЯЕМ СТАРОЕ МЕНЮ =====================
pcall(function()
    local old = guiParent:FindFirstChild("SolaraAimMenu")
    if old then old:Destroy() end
end)

-- ===================== СОЗДАЁМ МЕНЮ (СНАЧАЛА КАРКАС) =====================
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "SolaraAimMenu"
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.Parent = guiParent

-- FOV-круг
local FOVFrame = Instance.new("Frame")
FOVFrame.Name = "FOV"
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
Main.Size = UDim2.new(0, 240, 0, 280)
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
Title.Size = UDim2.new(1, 0, 0, 30)
Title.BackgroundColor3 = Color3.fromRGB(35, 35, 45)
Title.BorderSizePixel = 0
Title.Text = "Solara AimBot"
Title.TextColor3 = Color3.fromRGB(220, 220, 255)
Title.Font = Enum.Font.GothamBold
Title.TextSize = 15
Title.Parent = Main

local TitleCorner = Instance.new("UICorner")
TitleCorner.CornerRadius = UDim.new(0, 8)
TitleCorner.Parent = Title

-- СКРОЛЛ-КОНТЕЙНЕР (внутри Main, под заголовком)
local Scroll = Instance.new("ScrollingFrame")
Scroll.Name = "Scroll"
Scroll.Size = UDim2.new(1, -6, 1, -34)
Scroll.Position = UDim2.new(0, 3, 0, 32)
Scroll.BackgroundTransparency = 1
Scroll.BorderSizePixel = 0
Scroll.ScrollBarThickness = 5
Scroll.ScrollBarImageColor3 = Color3.fromRGB(90, 90, 120)
Scroll.CanvasSize = UDim2.new(0, 0, 0, 340)
Scroll.Parent = Main

print("[Solara Aim] Каркас меню создан")

-- ===================== НАПОЛНЕНИЕ МЕНЮ =====================

local function makeLabel(text, yPos)
    local l = Instance.new("TextLabel")
    l.Size = UDim2.new(1, -20, 0, 16)
    l.Position = UDim2.new(0, 10, 0, yPos)
    l.BackgroundTransparency = 1
    l.Text = text
    l.TextColor3 = Color3.fromRGB(200, 200, 210)
    l.Font = Enum.Font.Gotham
    l.TextSize = 11
    l.TextXAlignment = Enum.TextXAlignment.Left
    l.Parent = Scroll
    return l
end

local function makeBox(text, yPos)
    local b = Instance.new("TextBox")
    b.Size = UDim2.new(1, -20, 0, 24)
    b.Position = UDim2.new(0, 10, 0, yPos)
    b.BackgroundColor3 = Color3.fromRGB(40, 40, 52)
    b.BorderSizePixel = 0
    b.Text = tostring(text)
    b.TextColor3 = Color3.fromRGB(255, 255, 255)
    b.Font = Enum.Font.Gotham
    b.TextSize = 12
    b.Parent = Scroll
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, 6)
    c.Parent = b
    return b
end

local function makeToggle(text, yPos, initial)
    local b = Instance.new("TextButton")
    b.Size = UDim2.new(1, -20, 0, 26)
    b.Position = UDim2.new(0, 10, 0, yPos)
    b.BackgroundColor3 = initial and Color3.fromRGB(40, 140, 70) or Color3.fromRGB(50, 50, 65)
    b.BorderSizePixel = 0
    b.Text = text .. ": " .. (initial and "ВКЛ" or "ВЫКЛ")
    b.TextColor3 = Color3.fromRGB(255, 255, 255)
    b.Font = Enum.Font.Gotham
    b.TextSize = 12
    b.Parent = Scroll
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, 6)
    c.Parent = b
    return b
end

-- Статус
local Status = Instance.new("TextLabel")
Status.Size = UDim2.new(1, -20, 0, 18)
Status.Position = UDim2.new(0, 10, 0, 6)
Status.BackgroundTransparency = 1
Status.Text = "Статус: ВЫКЛ"
Status.TextColor3 = Color3.fromRGB(255, 90, 90)
Status.Font = Enum.Font.Gotham
Status.TextSize = 12
Status.TextXAlignment = Enum.TextXAlignment.Left
Status.Parent = Scroll

-- Кнопка вкл/выкл
local ToggleBtn = Instance.new("TextButton")
ToggleBtn.Size = UDim2.new(1, -20, 0, 30)
ToggleBtn.Position = UDim2.new(0, 10, 0, 28)
ToggleBtn.BackgroundColor3 = Color3.fromRGB(60, 60, 80)
ToggleBtn.BorderSizePixel = 0
ToggleBtn.Text = "Включить"
ToggleBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
ToggleBtn.Font = Enum.Font.GothamBold
ToggleBtn.TextSize = 13
ToggleBtn.Parent = Scroll

local ToggleCorner = Instance.new("UICorner")
ToggleCorner.CornerRadius = UDim.new(0, 6)
ToggleCorner.Parent = ToggleBtn

makeLabel("Радиус FOV (px):", 64)
local FOVBox = makeBox(Settings.fovRadius, 82)

makeLabel("Плавность (0.05 - 1):", 112)
local SmoothBox = makeBox(Settings.smoothness, 130)

makeLabel("Макс. дистанция:", 160)
local DistBox = makeBox(Settings.maxDistance, 178)

local ShowFOVBtn = makeToggle("FOV-круг", 208, Settings.showFOV)
local WallBtn    = makeToggle("Wall Check", 240, Settings.wallCheck)
local TeamBtn    = makeToggle("Team Check", 272, Settings.teamCheck)

print("[Solara Aim] Меню наполнено")

-- ===================== ЛОГИКА GUI =====================
local function refresh()
    if Settings.enabled then
        Status.Text = "Статус: ВКЛ"
        Status.TextColor3 = Color3.fromRGB(90, 255, 120)
        ToggleBtn.Text = "Выключить"
        ToggleBtn.BackgroundColor3 = Color3.fromRGB(40, 140, 70)
        FOVStroke.Color = Color3.fromRGB(90, 255, 120)
    else
        Status.Text = "Статус: ВЫКЛ"
        Status.TextColor3 = Color3.fromRGB(255, 90, 90)
        ToggleBtn.Text = "Включить"
        ToggleBtn.BackgroundColor3 = Color3.fromRGB(60, 60, 80)
        FOVStroke.Color = Color3.fromRGB(255, 90, 90)
    end
    FOVFrame.Visible = Settings.showFOV
    FOVFrame.Size = UDim2.new(0, Settings.fovRadius * 2, 0, Settings.fovRadius * 2)
end

ToggleBtn.MouseButton1Click:Connect(function()
    Settings.enabled = not Settings.enabled
    refresh()
end)

ShowFOVBtn.MouseButton1Click:Connect(function()
    Settings.showFOV = not Settings.showFOV
    ShowFOVBtn.Text = "FOV-круг: " .. (Settings.showFOV and "ВКЛ" or "ВЫКЛ")
    ShowFOVBtn.BackgroundColor3 = Settings.showFOV and Color3.fromRGB(40, 140, 70) or Color3.fromRGB(50, 50, 65)
    refresh()
end)

WallBtn.MouseButton1Click:Connect(function()
    Settings.wallCheck = not Settings.wallCheck
    WallBtn.Text = "Wall Check: " .. (Settings.wallCheck and "ВКЛ" or "ВЫКЛ")
    WallBtn.BackgroundColor3 = Settings.wallCheck and Color3.fromRGB(40, 140, 70) or Color3.fromRGB(50, 50, 65)
end)

TeamBtn.MouseButton1Click:Connect(function()
    Settings.teamCheck = not Settings.teamCheck
    TeamBtn.Text = "Team Check: " .. (Settings.teamCheck and "ВКЛ" or "ВЫКЛ")
    TeamBtn.BackgroundColor3 = Settings.teamCheck and Color3.fromRGB(40, 140, 70) or Color3.fromRGB(50, 50, 65)
end)

local function bindBox(box, key, min, max)
    box.FocusLost:Connect(function()
        local num = tonumber(box.Text)
        if num then
            num = math.clamp(num, min, max)
            Settings[key] = num
            box.Text = tostring(num)
            refresh()
        else
            box.Text = tostring(Settings[key])
        end
    end)
end

bindBox(FOVBox, "fovRadius", 10, 800)
bindBox(SmoothBox, "smoothness", 0.05, 1)
bindBox(DistBox, "maxDistance", 50, 5000)

UserInputService.InputBegan:Connect(function(input, gp)
    if gp then return end
    if input.KeyCode == Enum.KeyCode.LeftBracket then
        Settings.enabled = not Settings.enabled
        refresh()
    end
end)

refresh()
print("[Solara Aim] GUI готово и работает")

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
        if player.Team and plr.Team and player.Team == plr.Team then
            return false
        end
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
        local hit = Workspace:Raycast(origin, part.Position - origin, params)
        if hit then return false end
    end

    return true
end

local function getTargetPart(char)
    return char:FindFirstChild(Settings.targetPart) or char:FindFirstChild("HumanoidRootPart")
end

local function findBestTarget()
    local cam = Workspace.CurrentCamera
    if not cam then return nil end
    local myChar = player.Character
    if not myChar then return nil end
    local myRoot = myChar:FindFirstChild("HumanoidRootPart")
    if not myRoot then return nil end

    local center = Vector2.new(cam.ViewportSize.X / 2, cam.ViewportSize.Y / 2)
    local bestPart, bestDist = nil, math.huge

    for _, plr in ipairs(Players:GetPlayers()) do
        local ok = pcall(function()
            if isValidTarget(plr, myChar, myRoot) then
                local part = getTargetPart(plr.Character)
                if part then
                    local vec, onScreen = cam:WorldToViewportPoint(part.Position)
                    if onScreen and vec.Z > 0 then
                        local spos = Vector2.new(vec.X, vec.Y)
                        local d = (spos - center).Magnitude
                        if d <= Settings.fovRadius and d < bestDist then
                            bestDist = d
                            bestPart = part
                        end
                    end
                end
            end
        end)
    end

    return bestPart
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

-- Используем RenderStepped (стабильнее в Solara, чем BindToRenderStep)
local okRender, errRender = pcall(function()
    RunService.RenderStepped:Connect(function(dt)
        if not Settings.enabled then return end
        local ok, err = pcall(function()
            local target = findBestTarget()
            if target then aimAt(target, dt) end
        end)
        -- ошибки внутри цикла не роняют скрипт, но и не спамят
        if not ok then end
    end)
end)
if not okRender then
    warn("[Solara Aim] RenderStepped не подключился: " .. tostring(errRender))
end

print("[Solara Aim] Запуск завершён")
