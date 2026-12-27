-- ==========================================
-- AimBot v4 — с Configs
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
local hasFileIO     = type(writefile) == "function"
                  and type(readfile) == "function"
                  and type(isfile) == "function"
local hasDelfile    = type(delfile) == "function"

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
    smoothness    = 0.20,
    teamCheck     = false,
    wallCheck     = false,
    targetPart    = "Head",
    showFOV       = true,
    maxDistance   = 2000,
    headOffset    = 0,
    fovHysteresis = 1.15,
    stickiness    = true,
    snapMode      = false,
}

-- ===================== CONFIG MANAGER =====================
local CONFIG_PREFIX = "aimbot_cfg_"
local MANIFEST      = "aimbot_manifest.txt"

local function readManifest()
    if not hasFileIO then return {} end
    if not isfile(MANIFEST) then return {} end
    local ok, content = pcall(readfile, MANIFEST)
    if not ok or not content then return {} end
    local list = {}
    for line in content:gmatch("[^\r\n]+") do
        if line ~= "" then table.insert(list, line) end
    end
    return list
end

local function writeManifest(list)
    if not hasFileIO then return end
    pcall(writefile, MANIFEST, table.concat(list, "\n"))
end

local function saveConfig(name)
    if not hasFileIO then return false, "FileIO недоступен" end
    if not name or name == "" then return false, "Имя пустое" end
    if name:match("[^%w_%-]") then return false, "Только a-z, 0-9, -, _" end

    local path = CONFIG_PREFIX .. name .. ".txt"
    local lines = {}
    for k, v in pairs(Settings) do
        if type(v) == "boolean" then
            table.insert(lines, k .. "=" .. tostring(v))
        elseif type(v) == "number" then
            table.insert(lines, k .. "=" .. tostring(v))
        elseif type(v) == "string" then
            table.insert(lines, k .. '="' .. v .. '"')
        end
    end
    local ok, err = pcall(writefile, path, table.concat(lines, "\n"))
    if not ok then return false, tostring(err) end

    local manifest = readManifest()
    local exists = false
    for _, n in ipairs(manifest) do
        if n == name then exists = true; break end
    end
    if not exists then
        table.insert(manifest, name)
        writeManifest(manifest)
    end
    return true
end

local function loadConfig(name)
    if not hasFileIO then return false, "FileIO недоступен" end
    local path = CONFIG_PREFIX .. name .. ".txt"
    if not isfile(path) then return false, "Файл не найден" end
    local ok, content = pcall(readfile, path)
    if not ok or not content then return false, "Ошибка чтения" end
    for line in content:gmatch("[^\r\n]+") do
        local k, v = line:match("^([%w_]+)=(.+)$")
        if k then
            if v == "true" then Settings[k] = true
            elseif v == "false" then Settings[k] = false
            elseif v:match('^".*"$') then Settings[k] = v:match('^"(.*)"$')
            else
                local num = tonumber(v)
                if num then Settings[k] = num end
            end
        end
    end
    return true
end

local function deleteConfig(name)
    if not hasFileIO then return false end
    local path = CONFIG_PREFIX .. name .. ".txt"
    if hasDelfile and isfile(path) then
        pcall(delfile, path)
    end
    local manifest = readManifest()
    local newManifest = {}
    for _, n in ipairs(manifest) do
        if n ~= name then table.insert(newManifest, n) end
    end
    writeManifest(newManifest)
    return true
end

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

-- ===================== WATCHDOG =====================
local function reparentGui()
    if not ScreenGui or ScreenGui.Parent then return end
    if guiParentRef and tryParent(ScreenGui, guiParentRef) then return end
    if hasGethui then
        local ok, hui = pcall(gethui)
        if ok and hui and tryParent(ScreenGui, hui) then
            protectMethod, guiParentRef = "gethui", hui
            return
        end
    end
    local ok, pg = pcall(function() return player:FindFirstChild("PlayerGui") end)
    if ok and pg and tryParent(ScreenGui, pg) then
        protectMethod, guiParentRef = "PlayerGui", pg
    end
end

task.spawn(function()
    while true do
        task.wait(3)
        reparentGui()
    end
end)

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
Main.Size = UDim2.new(0, 290, 0, 270)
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

-- ===================== ВКЛАДКИ (5 штук) =====================
local TabsBar = Instance.new("Frame")
TabsBar.Size = UDim2.new(1, -10, 0, 26)
TabsBar.Position = UDim2.new(0, 5, 0, 32)
TabsBar.BackgroundTransparency = 1
TabsBar.Parent = Main

local TabsLayout = Instance.new("UIListLayout")
TabsLayout.FillDirection = Enum.FillDirection.Horizontal
TabsLayout.Padding = UDim.new(0, 2)
TabsLayout.Parent = TabsBar

local Content = Instance.new("Frame")
Content.Size = UDim2.new(1, -10, 1, -66)
Content.Position = UDim2.new(0, 5, 0, 62)
Content.BackgroundTransparency = 1
Content.Parent = Main

local TabFrames, TabButtons = {}, {}

local function makeTab(name, titleText, width)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0, width or 52, 1, 0)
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

-- ===================== ССЫЛКИ НА UI (для syncUI) =====================
local fieldRefs  = {}   -- [key] = TextBox
local toggleRefs = {}   -- [key] = function() update visual end
local partBtnRef = nil

-- ===================== ХЕЛПЕРЫ =====================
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

    fieldRefs[key] = box
    return box
end

local function makeToggle(parent, labelText, yPos, key, after)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, 0, 0, 24)
    btn.Position = UDim2.new(0, 0, 0, yPos)
    btn.BorderSizePixel = 0
    btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    btn.Font = Enum.Font.Gotham
    btn.TextSize = 11
    btn.Parent = parent
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 6)

    local function update()
        local v = Settings[key]
        btn.Text = labelText .. ": " .. (v and "ВКЛ" or "ВЫКЛ")
        btn.BackgroundColor3 = v and Color3.fromRGB(40, 140, 70) or Color3.fromRGB(50, 50, 65)
    end

    btn.MouseButton1Click:Connect(function()
        Settings[key] = not Settings[key]
        update()
        if after then pcall(after) end
    end)

    toggleRefs[key] = update
    update()
    return btn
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

makeToggle(filterTab, "Wall Check", 40, "wallCheck")
makeToggle(filterTab, "Team Check", 70, "teamCheck")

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

    partBtnRef = partBtn
end

-- ===================== ВКЛАДКА 3: ADVANCED =====================
local advTab = makeTab("advanced", "Adv")

makeToggle(advTab, "FOV-круг", 0, "showFOV", function()
    FOVFrame.Visible = Settings.showFOV
end)

makeField(advTab, "FOV запас (1 – 1.5):", Settings.fovHysteresis, 30, "fovHysteresis", 1, 1.5)

makeToggle(advTab, "Sticky target", 70, "stickiness")
makeToggle(advTab, "Snap mode", 100, "snapMode")

-- ===================== ВКЛАДКА 4: CONFIGS =====================
local cfgTab = makeTab("configs", "Cfg")

local cfgNameBox = Instance.new("TextBox")
cfgNameBox.Size = UDim2.new(1, 0, 0, 22)
cfgNameBox.Position = UDim2.new(0, 0, 0, 0)
cfgNameBox.BackgroundColor3 = Color3.fromRGB(40, 40, 52)
cfgNameBox.BorderSizePixel = 0
cfgNameBox.Text = ""
cfgNameBox.PlaceholderText = "имя конфига"
cfgNameBox.TextColor3 = Color3.fromRGB(255, 255, 255)
cfgNameBox.PlaceholderColor3 = Color3.fromRGB(130, 130, 150)
cfgNameBox.Font = Enum.Font.Gotham
cfgNameBox.TextSize = 11
cfgNameBox.Parent = cfgTab
Instance.new("UICorner", cfgNameBox).CornerRadius = UDim.new(0, 6)

local saveBtn = Instance.new("TextButton")
saveBtn.Size = UDim2.new(0.5, -2, 0, 22)
saveBtn.Position = UDim2.new(0, 0, 0, 26)
saveBtn.BackgroundColor3 = Color3.fromRGB(40, 140, 70)
saveBtn.BorderSizePixel = 0
saveBtn.Text = "Сохранить"
saveBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
saveBtn.Font = Enum.Font.GothamBold
saveBtn.TextSize = 11
saveBtn.Parent = cfgTab
Instance.new("UICorner", saveBtn).CornerRadius = UDim.new(0, 6)

local refreshBtn = Instance.new("TextButton")
refreshBtn.Size = UDim2.new(0.5, -2, 0, 22)
refreshBtn.Position = UDim2.new(0.5, 2, 0, 26)
refreshBtn.BackgroundColor3 = Color3.fromRGB(60, 80, 120)
refreshBtn.BorderSizePixel = 0
refreshBtn.Text = "Обновить"
refreshBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
refreshBtn.Font = Enum.Font.Gotham
refreshBtn.TextSize = 11
refreshBtn.Parent = cfgTab
Instance.new("UICorner", refreshBtn).CornerRadius = UDim.new(0, 6)

local cfgStatus = Instance.new("TextLabel")
cfgStatus.Size = UDim2.new(1, 0, 0, 16)
cfgStatus.Position = UDim2.new(0, 0, 0, 52)
cfgStatus.BackgroundTransparency = 1
cfgStatus.Text = hasFileIO and "FileIO: OK" or "FileIO: НЕДОСТУПЕН"
cfgStatus.TextColor3 = hasFileIO and Color3.fromRGB(120, 220, 120) or Color3.fromRGB(255, 120, 120)
cfgStatus.Font = Enum.Font.Gotham
cfgStatus.TextSize = 10
cfgStatus.TextXAlignment = Enum.TextXAlignment.Left
cfgStatus.Parent = cfgTab

local cfgList = Instance.new("Frame")
cfgList.Size = UDim2.new(1, 0, 1, -72)
cfgList.Position = UDim2.new(0, 0, 0, 72)
cfgList.BackgroundTransparency = 1
cfgList.Parent = cfgTab

local function setCfgStatus(text, ok)
    cfgStatus.Text = text
    cfgStatus.TextColor3 = ok
        and Color3.fromRGB(120, 220, 120)
        or  Color3.fromRGB(255, 120, 120)
end

local function rebuildConfigList()
    for _, c in ipairs(cfgList:GetChildren()) do
        c:Destroy()
    end

    if not hasFileIO then
        local l = Instance.new("TextLabel")
        l.Size = UDim2.new(1, 0, 0, 20)
        l.BackgroundTransparency = 1
        l.Text = "Нужны writefile/readfile/isfile"
        l.TextColor3 = Color3.fromRGB(255, 120, 120)
        l.Font = Enum.Font.Gotham
        l.TextSize = 10
        l.Parent = cfgList
        return
    end

    local configs = readManifest()
    if #configs == 0 then
        local l = Instance.new("TextLabel")
        l.Size = UDim2.new(1, 0, 0, 20)
        l.BackgroundTransparency = 1
        l.Text = "Нет сохранённых конфигов"
        l.TextColor3 = Color3.fromRGB(140, 140, 160)
        l.Font = Enum.Font.Gotham
        l.TextSize = 10
        l.Parent = cfgList
        return
    end

    local count = 0
    for _, name in ipairs(configs) do
        if count >= 5 then break end
        local row = Instance.new("Frame")
        row.Size = UDim2.new(1, 0, 0, 24)
        row.Position = UDim2.new(0, 0, 0, count * 26)
        row.BackgroundTransparency = 1
        row.Parent = cfgList

        local loadBtn = Instance.new("TextButton")
        loadBtn.Size = UDim2.new(1, -28, 1, 0)
        loadBtn.BackgroundColor3 = Color3.fromRGB(50, 70, 100)
        loadBtn.BorderSizePixel = 0
        loadBtn.Text = name
        loadBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
        loadBtn.Font = Enum.Font.Gotham
        loadBtn.TextSize = 11
        loadBtn.Parent = row
        Instance.new("UICorner", loadBtn).CornerRadius = UDim.new(0, 5)

        loadBtn.MouseButton1Click:Connect(function()
            local ok, err = loadConfig(name)
            if ok then
                syncUI()
                setCfgStatus("Загружено: " .. name, true)
            else
                setCfgStatus("Ошибка: " .. tostring(err), false)
            end
        end)

        local delBtn = Instance.new("TextButton")
        delBtn.Size = UDim2.new(0, 24, 1, 0)
        delBtn.Position = UDim2.new(1, -24, 0, 0)
        delBtn.BackgroundColor3 = Color3.fromRGB(120, 50, 50)
        delBtn.BorderSizePixel = 0
        delBtn.Text = "×"
        delBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
        delBtn.Font = Enum.Font.GothamBold
        delBtn.TextSize = 14
        delBtn.Parent = row
        Instance.new("UICorner", delBtn).CornerRadius = UDim.new(0, 5)

        delBtn.MouseButton1Click:Connect(function()
            deleteConfig(name)
            rebuildConfigList()
            setCfgStatus("Удалён: " .. name, true)
        end)

        count = count + 1
    end
end

saveBtn.MouseButton1Click:Connect(function()
    local name = cfgNameBox.Text:gsub("%s+", "")
    if name == "" then
        setCfgStatus("Введи имя", false)
        return
    end
    local ok, err = saveConfig(name)
    if ok then
        setCfgStatus("Сохранено: " .. name, true)
        rebuildConfigList()
    else
        setCfgStatus("Ошибка: " .. tostring(err), false)
    end
end)

refreshBtn.MouseButton1Click:Connect(function()
    rebuildConfigList()
    setCfgStatus(hasFileIO and "Список обновлён" or "FileIO недоступен", hasFileIO)
end)

rebuildConfigList()

-- ===================== ВКЛАДКА 5: INFO =====================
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

-- ===================== SYNC UI ПОСЛЕ ЗАГРУЗКИ КОНФИГА =====================
function syncUI()
    for k, box in pairs(fieldRefs) do
        if Settings[k] ~= nil then
            box.Text = tostring(Settings[k])
        end
    end
    for _, update in pairs(toggleRefs) do
        update()
    end
    if partBtnRef then
        partBtnRef.Text = "Цель: " .. Settings.targetPart
    end
    pcall(function()
        FOVFrame.Size = UDim2.new(0, Settings.fovRadius * 2, 0, Settings.fovRadius * 2)
        FOVFrame.Visible = Settings.showFOV
        FOVStroke.Color = Settings.enabled
            and Color3.fromRGB(90, 255, 120)
            or  Color3.fromRGB(255, 90, 90)
    end)
    -- Aim-кнопка и статус
    if Settings.enabled then
        statusLabel.Text = "Статус: ВКЛ"
        statusLabel.TextColor3 = Color3.fromRGB(90, 255, 120)
        toggleBtn.Text = "Выключить"
        toggleBtn.BackgroundColor3 = Color3.fromRGB(40, 140, 70)
    else
        statusLabel.Text = "Статус: ВЫКЛ"
        statusLabel.TextColor3 = Color3.fromRGB(255, 90, 90)
        toggleBtn.Text = "Включить"
        toggleBtn.BackgroundColor3 = Color3.fromRGB(60, 60, 80)
    end
end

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

local function getAimPosition(part)
    if not part then return nil end
    local pos = part.Position
    if Settings.headOffset ~= 0 and part.Name == "Head" then
        pos = pos + Vector3.new(0, Settings.headOffset, 0)
    end
    return pos
end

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

    if Settings.stickiness and lockedPlayer and lockedPart and lockedPart.Parent then
        local stillValid = false
        pcall(function()
            if isAlive(lockedPlayer) then
                local aimPos = getAimPosition(lockedPart)
                if aimPos then
                    local vec, onScreen = cam:WorldToViewportPoint(aimPos)
                    if onScreen and vec.Z > 0 then
                        local d = (Vector2.new(vec.X, vec.Y) - center).Magnitude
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

    local s = math.clamp(Settings.smoothness, 0.01, 0.99)
    local k = -60 * math.log(1 - s)
    local alpha = math.clamp(1 - math.exp(-k * dt), 0, 1)
    cam.CFrame = cam.CFrame:Lerp(targetCF, alpha)
end

-- ===================== ЦИКЛ ОБНОВЛЕНИЯ =====================
local lastFpsTime, frameCount, currentFps = 0, 0, 0

local function tick(dt)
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

local bound = pcall(function()
    RunService:BindToRenderStep(
        "AimBot_AimLoop",
        Enum.RenderPriority.Camera.Value + 1,
        function(dt) pcall(tick, dt) end
    )
end)

if not bound then
    RunService.RenderStepped:Connect(function(dt) pcall(tick, dt) end)
end

print("[AimBot v4] executor=" .. executorName
    .. " · GUI=" .. protectMethod
    .. " · FileIO=" .. tostring(hasFileIO))
