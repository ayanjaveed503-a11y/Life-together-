-- Life Together Live Character Scanner & Outfit Storage Engine — RED EDITION
-- Delta Executor Optimized GUI | Shirt Drop Fix v3 + Height/Scale Fix + Face/Hat Fix + Skin Tone + Queue Re-Wear
-- Modified & Enhanced by ZM_AYANUU Custom Branding Framework

local Players = game:GetService("Players")
local CoreGui = game:GetService("CoreGui")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local HttpService = game:GetService("HttpService")
local MarketplaceService = game:GetService("MarketplaceService")
local UserInputService = game:GetService("UserInputService")
local HapticService = game:GetService("HapticService")

local LocalPlayer = Players.LocalPlayer
local FILE_NAME = "LifeTogether_LiveScannedOutfits.json"

-- Existing GUI Cleanup
for _, gui in ipairs(CoreGui:GetChildren()) do
    if gui.Name == "LT_LiveScannerGui" or gui.Name == "LT_LiveScannerGui_Red" then
        gui:Destroy()
    end
end

local function vibrateLight()
    pcall(function()
        if UserInputService.TouchEnabled then
            HapticService:SetMotor(Enum.UserInputType.Gamepad1, Enum.VibrationMotor.Small, 0.25)
            task.delay(0.06, function()
                pcall(function()
                    HapticService:SetMotor(Enum.UserInputType.Gamepad1, Enum.VibrationMotor.Small, 0)
                end)
            end)
        end
    end)
end

-- RED EDITION Root GUI
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "LT_LiveScannerGui_Red"
ScreenGui.ResetOnSpawn = false
ScreenGui.Parent = CoreGui

local MainFrame = Instance.new("Frame")
MainFrame.Size = UDim2.new(0, 366, 0, 430)
MainFrame.Position = UDim2.new(0.5, -183, 0.5, -215)
MainFrame.BackgroundColor3 = Color3.fromRGB(16, 8, 12)
MainFrame.BackgroundTransparency = 0.06
MainFrame.BorderSizePixel = 0
MainFrame.Active = true
MainFrame.ZIndex = 5
MainFrame.Parent = ScreenGui
Instance.new("UICorner", MainFrame).CornerRadius = UDim.new(0, 14)

local MainStroke = Instance.new("UIStroke")
MainStroke.Color = Color3.fromRGB(220, 28, 52)
MainStroke.Thickness = 1.8
MainStroke.Parent = MainFrame

local MainGrad = Instance.new("UIGradient")
MainGrad.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, Color3.fromRGB(36, 10, 16)),
    ColorSequenceKeypoint.new(0.5, Color3.fromRGB(18, 7, 11)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(28, 8, 14))
})
MainGrad.Rotation = 135
MainGrad.Parent = MainFrame

-- Header TopBar (Crimson Banner)
local TopBar = Instance.new("Frame")
TopBar.Size = UDim2.new(1, -12, 0, 48)
TopBar.Position = UDim2.new(0, 6, 0, 6)
TopBar.BackgroundColor3 = Color3.fromRGB(58, 12, 22)
TopBar.BorderSizePixel = 0
TopBar.ZIndex = 6
TopBar.Parent = MainFrame
Instance.new("UICorner", TopBar).CornerRadius = UDim.new(0, 10)

local TopStroke = Instance.new("UIStroke")
TopStroke.Color = Color3.fromRGB(255, 65, 88)
TopStroke.Thickness = 1
TopStroke.Transparency = 0.35
TopStroke.Parent = TopBar

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, -96, 1, 0)
Title.Position = UDim2.new(0, 14, 0, 0)
Title.BackgroundTransparency = 1
Title.Text = "OUTFIT MANAGER MADE BY AYANUU"
Title.TextColor3 = Color3.fromRGB(255, 232, 236)
Title.Font = Enum.Font.GothamBlack
Title.TextSize = 12
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.ZIndex = 7
Title.Parent = TopBar

local MinimizeBtn = Instance.new("TextButton")
MinimizeBtn.Size = UDim2.new(0, 28, 0, 28)
MinimizeBtn.Position = UDim2.new(1, -68, 0, 10)
MinimizeBtn.BackgroundColor3 = Color3.fromRGB(92, 22, 34)
MinimizeBtn.Text = "—"
MinimizeBtn.TextColor3 = Color3.fromRGB(255, 210, 216)
MinimizeBtn.Font = Enum.Font.GothamBold
MinimizeBtn.TextSize = 14
MinimizeBtn.ZIndex = 7
MinimizeBtn.Parent = TopBar
Instance.new("UICorner", MinimizeBtn).CornerRadius = UDim.new(0, 7)

local CloseBtn = Instance.new("TextButton")
CloseBtn.Size = UDim2.new(0, 28, 0, 28)
CloseBtn.Position = UDim2.new(1, -35, 0, 10)
CloseBtn.BackgroundColor3 = Color3.fromRGB(215, 25, 48)
CloseBtn.Text = "✕"
CloseBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
CloseBtn.Font = Enum.Font.GothamBold
CloseBtn.TextSize = 12
CloseBtn.ZIndex = 7
CloseBtn.Parent = TopBar
Instance.new("UICorner", CloseBtn).CornerRadius = UDim.new(0, 7)

-- Content Holder
local BodyHolder = Instance.new("Frame")
BodyHolder.Size = UDim2.new(1, 0, 1, -58)
BodyHolder.Position = UDim2.new(0, 0, 0, 58)
BodyHolder.BackgroundTransparency = 1
BodyHolder.ZIndex = 5
BodyHolder.Parent = MainFrame

-- Custom Name Input
local NameInput = Instance.new("TextBox")
NameInput.Size = UDim2.new(0.92, 0, 0, 40)
NameInput.Position = UDim2.new(0.04, 0, 0, 4)
NameInput.BackgroundColor3 = Color3.fromRGB(34, 12, 18)
NameInput.PlaceholderText = "Outfit name (e.g. Crimson Mafia)..."
NameInput.PlaceholderColor3 = Color3.fromRGB(185, 120, 130)
NameInput.Text = ""
NameInput.TextColor3 = Color3.fromRGB(255, 240, 242)
NameInput.Font = Enum.Font.GothamMedium
NameInput.TextSize = 12
NameInput.ZIndex = 6
NameInput.Parent = BodyHolder
Instance.new("UIPadding", NameInput).PaddingLeft = UDim.new(0, 12)
Instance.new("UICorner", NameInput).CornerRadius = UDim.new(0, 8)
local NameStroke = Instance.new("UIStroke")
NameStroke.Color = Color3.fromRGB(140, 24, 38)
NameStroke.Thickness = 1
NameStroke.Parent = NameInput

-- Scan Button
local ScanBtn = Instance.new("TextButton")
ScanBtn.Size = UDim2.new(0.92, 0, 0, 42)
ScanBtn.Position = UDim2.new(0.04, 0, 0, 52)
ScanBtn.BackgroundColor3 = Color3.fromRGB(195, 22, 42)
ScanBtn.Text = "🩸 SCAN & SAVE LIVE FIT"
ScanBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
ScanBtn.Font = Enum.Font.GothamBlack
ScanBtn.TextSize = 12
ScanBtn.ZIndex = 6
ScanBtn.Parent = BodyHolder
Instance.new("UICorner", ScanBtn).CornerRadius = UDim.new(0, 9)

-- Saved Outfits Scroll
local ScrollFrame = Instance.new("ScrollingFrame")
ScrollFrame.Size = UDim2.new(0.92, 0, 0, 260)
ScrollFrame.Position = UDim2.new(0.04, 0, 0, 104)
ScrollFrame.BackgroundColor3 = Color3.fromRGB(22, 9, 14)
ScrollFrame.BackgroundTransparency = 0.35
ScrollFrame.BorderSizePixel = 0
ScrollFrame.ScrollBarThickness = 4
ScrollFrame.ScrollBarImageColor3 = Color3.fromRGB(235, 32, 58)
ScrollFrame.CanvasSize = UDim2.new(0, 0, 0, 0)
ScrollFrame.ZIndex = 6
ScrollFrame.Parent = BodyHolder
Instance.new("UICorner", ScrollFrame).CornerRadius = UDim.new(0, 9)

local ListLayout = Instance.new("UIListLayout")
ListLayout.Padding = UDim.new(0, 6)
ListLayout.Parent = ScrollFrame
ListLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
    ScrollFrame.CanvasSize = UDim2.new(0, 0, 0, ListLayout.AbsoluteContentSize.Y + 10)
end)

-- Side Elements Matrix Panel (Red Edition)
local MiniOpenPanel = Instance.new("Frame")
MiniOpenPanel.Size = UDim2.new(0, 286, 0, 340)
MiniOpenPanel.Position = UDim2.new(1, 12, 0, 36)
MiniOpenPanel.BackgroundColor3 = Color3.fromRGB(20, 8, 13)
MiniOpenPanel.BorderSizePixel = 0
MiniOpenPanel.Visible = false
MiniOpenPanel.ZIndex = 10
MiniOpenPanel.Parent = MainFrame
Instance.new("UICorner", MiniOpenPanel).CornerRadius = UDim.new(0, 12)
local MiniStroke = Instance.new("UIStroke")
MiniStroke.Color = Color3.fromRGB(220, 28, 52)
MiniStroke.Thickness = 1.5
MiniStroke.Parent = MiniOpenPanel

local MiniTitle = Instance.new("TextLabel")
MiniTitle.Size = UDim2.new(1, -12, 0, 34)
MiniTitle.Position = UDim2.new(0, 6, 0, 6)
MiniTitle.BackgroundColor3 = Color3.fromRGB(64, 12, 22)
MiniTitle.Text = "  🔥 FIT ITEMS MATRIX"
MiniTitle.TextColor3 = Color3.fromRGB(255, 225, 230)
MiniTitle.Font = Enum.Font.GothamBold
MiniTitle.TextSize = 10
MiniTitle.TextXAlignment = Enum.TextXAlignment.Left
MiniTitle.ZIndex = 11
MiniTitle.Parent = MiniOpenPanel
Instance.new("UICorner", MiniTitle).CornerRadius = UDim.new(0, 8)

local MiniScroll = Instance.new("ScrollingFrame")
MiniScroll.Size = UDim2.new(1, -12, 1, -50)
MiniScroll.Position = UDim2.new(0, 6, 0, 44)
MiniScroll.BackgroundTransparency = 1
MiniScroll.ScrollBarThickness = 3
MiniScroll.ScrollBarImageColor3 = Color3.fromRGB(235, 32, 58)
MiniScroll.CanvasSize = UDim2.new(0, 0, 0, 0)
MiniScroll.ZIndex = 11
MiniScroll.Parent = MiniOpenPanel

local MiniListLayout = Instance.new("UIListLayout")
MiniListLayout.Padding = UDim.new(0, 5)
MiniListLayout.Parent = MiniScroll
MiniListLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
    MiniScroll.CanvasSize = UDim2.new(0, 0, 0, MiniListLayout.AbsoluteContentSize.Y + 6)
end)

-- Confirmation Warning Popup (Red Edition)
local WarnFrame = Instance.new("Frame")
WarnFrame.Size = UDim2.new(0, 248, 0, 126)
WarnFrame.Position = UDim2.new(0.5, -124, 0.5, -63)
WarnFrame.BackgroundColor3 = Color3.fromRGB(32, 10, 16)
WarnFrame.BorderSizePixel = 0
WarnFrame.ZIndex = 50
WarnFrame.Visible = false
WarnFrame.Parent = MainFrame
Instance.new("UICorner", WarnFrame).CornerRadius = UDim.new(0, 10)
local WarnStroke = Instance.new("UIStroke")
WarnStroke.Thickness = 1.6
WarnStroke.Color = Color3.fromRGB(255, 48, 72)
WarnStroke.Parent = WarnFrame

local WarnLabel = Instance.new("TextLabel")
WarnLabel.Size = UDim2.new(1, -20, 0, 52)
WarnLabel.Position = UDim2.new(0, 10, 0, 10)
WarnLabel.BackgroundTransparency = 1
WarnLabel.Text = "Delete this saved outfit?"
WarnLabel.TextColor3 = Color3.fromRGB(255, 235, 238)
WarnLabel.Font = Enum.Font.GothamBold
WarnLabel.TextSize = 12
WarnLabel.TextWrapped = true
WarnLabel.ZIndex = 51
WarnLabel.Parent = WarnFrame

local YesBtn = Instance.new("TextButton")
YesBtn.Size = UDim2.new(0, 100, 0, 32)
YesBtn.Position = UDim2.new(0, 16, 1, -44)
YesBtn.BackgroundColor3 = Color3.fromRGB(210, 28, 48)
YesBtn.Text = "YES, DEL"
YesBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
YesBtn.Font = Enum.Font.GothamBold
YesBtn.TextSize = 11
YesBtn.ZIndex = 51
YesBtn.Parent = WarnFrame
Instance.new("UICorner", YesBtn).CornerRadius = UDim.new(0, 6)

local NoBtn = Instance.new("TextButton")
NoBtn.Size = UDim2.new(0, 100, 0, 32)
NoBtn.Position = UDim2.new(1, -116, 1, -44)
NoBtn.BackgroundColor3 = Color3.fromRGB(58, 22, 30)
NoBtn.Text = "CANCEL"
NoBtn.TextColor3 = Color3.fromRGB(255, 220, 225)
NoBtn.Font = Enum.Font.GothamBold
NoBtn.TextSize = 11
NoBtn.ZIndex = 51
NoBtn.Parent = WarnFrame
Instance.new("UICorner", NoBtn).CornerRadius = UDim.new(0, 6)

-- Dragging (Mobile + PC)
do
    local dragging, dragStart, startPos
    TopBar.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            startPos = MainFrame.Position
            input.Changed:Connect(function()
                if input.UserInputState == Enum.UserInputState.End then dragging = false end
            end)
        end
    end)
    UserInputService.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            local delta = input.Position - dragStart
            MainFrame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
        end
    end)
end

CloseBtn.MouseButton1Click:Connect(function()
    vibrateLight()
    ScreenGui:Destroy()
end)

local isMinimized = false
MinimizeBtn.MouseButton1Click:Connect(function()
    vibrateLight()
    isMinimized = not isMinimized
    BodyHolder.Visible = not isMinimized
    MiniOpenPanel.Visible = false
    MainFrame.Size = isMinimized and UDim2.new(0, 366, 0, 60) or UDim2.new(0, 366, 0, 430)
    MinimizeBtn.Text = isMinimized and "+" or "—"
end)

-- Storage
local StorageData = { outfits = {} }
local currentActiveOutfitIdx = nil
local pendingDeleteIdx = nil

local function loadStorage()
    if readfile and isfile then
        pcall(function()
            if isfile(FILE_NAME) then
                local decoded = HttpService:JSONDecode(readfile(FILE_NAME))
                if type(decoded) == "table" and type(decoded.outfits) == "table" then
                    StorageData = decoded
                end
            end
        end)
    end
end

local function saveStorage()
    if writefile then
        pcall(function()
            writefile(FILE_NAME, HttpService:JSONEncode(StorageData))
        end)
    end
end

local function getNetModule()
    local success, net = pcall(function() return require(ReplicatedStorage.Modules.Core.Net) end)
    return success and net or nil
end

local function normalizeCategory(category)
    local raw = tostring(category or "")
    if raw:find("BodyPart:") then
        return raw:gsub("^BodyPart:%s*", "")
    elseif raw == "T-Shirt" or raw == "TShirt" or raw == "GraphicTShirt" then
        return "TShirt"
    elseif raw == "Shirt" or raw == "Pants" then
        return raw
    elseif raw == "Face" or raw == "FaceAccessory" then
        return "Face"
    elseif raw == "Hat" or raw == "HatAccessory" then
        return "Hat"
    elseif raw:find("Animation") then
        return raw
    elseif not raw:find("Accessory") then
        return raw .. "Accessory"
    end
    return raw
end

local function wearSingleItem(Net, assetId, category)
    if not Net then return false end
    local idNum = tonumber(assetId)
    if not idNum or idNum == 0 then return false end

    local normType = normalizeCategory(category)
    local ok = pcall(function()
        Net.get("code", idNum, tostring(normType))
    end)

    if normType == "Hat" then
        task.wait(0.1)
        pcall(function() Net.get("code", idNum, "HatAccessory") end)
    elseif normType == "Face" then
        task.wait(0.1)
        pcall(function() Net.get("code", idNum, "FaceAccessory") end)
    end
    return ok
end

local function applyGameOutfitStructure(outfitEntry)
    local Net = getNetModule()
    if not Net then return end

    local itemsArray = type(outfitEntry) == "table" and (outfitEntry.structureData or outfitEntry) or {}
    local scales = type(outfitEntry) == "table" and outfitEntry.scales or {}
    local skinTone = type(outfitEntry) == "table" and outfitEntry.skinTone or nil

    local shirtItems = {}
    local tShirtItems = {}
    local faceItems = {}
    local otherItems = {}

    if type(itemsArray) == "table" then
        for _, item in ipairs(itemsArray) do
            local assetId = tonumber(item.id)
            local category = tostring(item.category)
            if assetId and assetId ~= 0 and not category:find("Scale") then
                local norm = normalizeCategory(category)
                if norm == "Shirt" then
                    table.insert(shirtItems, item)
                elseif norm == "TShirt" then
                    table.insert(tShirtItems, item)
                elseif norm == "Face" then
                    table.insert(faceItems, item)
                else
                    table.insert(otherItems, item)
                end
            end
        end
    end

    -- Clean base reset (keep Shirt/Pants 0 so code remote doesn't conflict)
    pcall(function()
        Net.send("ClearOutfit")
        Net.send("wear_outfit_from_desc", {
            ["accessories"] = {},
            ["properties"] = {
                ["Shirt"] = 0, ["Pants"] = 0, ["GraphicTShirt"] = 0, ["Face"] = 0,
                ["Head"] = 0, ["Torso"] = 0, ["LeftArm"] = 0, ["RightArm"] = 0,
                ["LeftLeg"] = 0, ["RightLeg"] = 0, ["WalkAnimation"] = 0, ["RunAnimation"] = 0,
                ["JumpAnimation"] = 0, ["FallAnimation"] = 0, ["ClimbAnimation"] = 0,
                ["IdleAnimation"] = 0, ["SwimAnimation"] = 0,
                ["HeightScale"] = scales.HeightScale or 1,
                ["HeadScale"] = scales.HeadScale or 1,
                ["WidthScale"] = scales.WidthScale or 1,
                ["DepthScale"] = scales.DepthScale or 1,
                ["ProportionScale"] = scales.ProportionScale or 0,
                ["BodyTypeScale"] = scales.BodyTypeScale or 0
            }
        })
        Net.send("skin_tone", 0.6, 0.6, 0.6)
    end)
    task.wait(0.5)

    -- 1. Accessories, Pants, BodyParts, Animations
    for _, item in ipairs(otherItems) do
        wearSingleItem(Net, item.id, item.category)
        task.wait(0.25)
    end

    -- 2. Skin Tone
    if skinTone then
        pcall(function()
            Net.send("skin_tone", skinTone.r or 1, skinTone.g or 1, skinTone.b or 1)
        end)
        task.wait(0.2)
    end

    -- 3. Face
    for _, f in ipairs(faceItems) do
        wearSingleItem(Net, f.id, f.category)
        task.wait(0.25)
    end

    -- 4. T-Shirt & Shirt (single pass, no extra re-strip)
    for _, t in ipairs(tShirtItems) do
        wearSingleItem(Net, t.id, "TShirt")
        task.wait(0.2)
    end
    for _, s in ipairs(shirtItems) do
        wearSingleItem(Net, s.id, "Shirt")
        task.wait(0.25)
    end

    -- 5. One-time safety check after server settles (only if Shirt actually got wiped to 0)
    if shirtItems[1] then
        task.wait(0.8)
        local char = LocalPlayer.Character
        local hum = char and char:FindFirstChildOfClass("Humanoid")
        local ok, desc = pcall(function() return hum and hum:GetAppliedDescription() end)
        if ok and desc and desc.Shirt == 0 then
            wearSingleItem(Net, shirtItems[1].id, "Shirt")
        end
    end
end

-- Sequential wear queue (no loop, completes current wear then runs next queued wear)
local wearQueue = {}
local isWearingQueue = false
local wearButtonsByIdx = {}

local function updateWearButtonState(idx)
    local btn = wearButtonsByIdx[idx]
    if not btn or not btn.Parent then return end
    local count = wearQueue[idx] or 0
    if count > 0 then
        btn.Text = "W+" .. count
        btn.BackgroundColor3 = Color3.fromRGB(255, 95, 35)
    else
        btn.Text = "WEAR"
        btn.BackgroundColor3 = Color3.fromRGB(190, 22, 42)
    end
end

local function enqueueWear(idx, data)
    vibrateLight()
    wearQueue[idx] = (wearQueue[idx] or 0) + 1
    updateWearButtonState(idx)

    if isWearingQueue then return end
    isWearingQueue = true

    task.spawn(function()
        while true do
            local nextIdx, nextData = nil, nil
            for i, c in pairs(wearQueue) do
                if c and c > 0 and StorageData.outfits[i] then
                    nextIdx = i
                    nextData = StorageData.outfits[i]
                    break
                end
            end
            if not nextIdx then break end

            wearQueue[nextIdx] -= 1
            local btn = wearButtonsByIdx[nextIdx]
            if btn and btn.Parent then
                btn.Text = "WAIT"
                btn.BackgroundColor3 = Color3.fromRGB(95, 25, 36)
            end

            pcall(function()
                applyGameOutfitStructure(nextData or data)
            end)
            task.wait(0.35)
            updateWearButtonState(nextIdx)
        end
        isWearingQueue = false
    end)
end

local function popMiniPanelItems(itemsArray)
    for _, child in pairs(MiniScroll:GetChildren()) do
        if child:IsA("Frame") then child:Destroy() end
    end
    if type(itemsArray) ~= "table" or #itemsArray == 0 then return end

    for _, item in ipairs(itemsArray) do
        local labelType = tostring(item.category)
        local assetId = tonumber(item.id) or 0
        if assetId ~= 0 and not labelType:find("Scale") then
            local itemRow = Instance.new("Frame")
            itemRow.Size = UDim2.new(1, -4, 0, 44)
            itemRow.BackgroundColor3 = Color3.fromRGB(36, 13, 20)
            itemRow.ZIndex = 12
            itemRow.Parent = MiniScroll
            Instance.new("UICorner", itemRow).CornerRadius = UDim.new(0, 7)

            local img = Instance.new("ImageLabel")
            img.Size = UDim2.new(0, 32, 0, 32)
            img.Position = UDim2.new(0, 6, 0, 6)
            img.BackgroundColor3 = Color3.fromRGB(18, 7, 11)
            img.Image = "rbxthumb://type=Asset&id=" .. tostring(assetId) .. "&w=150&h=150"
            img.ZIndex = 13
            img.Parent = itemRow
            Instance.new("UICorner", img).CornerRadius = UDim.new(0, 5)

            local txt = Instance.new("TextLabel")
            txt.Size = UDim2.new(1, -142, 1, 0)
            txt.Position = UDim2.new(0, 44, 0, 0)
            txt.BackgroundTransparency = 1
            local itemName = tostring(assetId)
            txt.Text = labelType .. ": Loading..."
            txt.TextColor3 = Color3.fromRGB(255, 232, 236)
            txt.Font = Enum.Font.GothamMedium
            txt.TextSize = 8
            txt.TextWrapped = true
            txt.TextXAlignment = Enum.TextXAlignment.Left
            txt.ZIndex = 13
            txt.Parent = itemRow

            local cpId = Instance.new("TextButton")
            cpId.Size = UDim2.new(0, 28, 0, 24)
            cpId.Position = UDim2.new(1, -96, 0, 10)
            cpId.BackgroundColor3 = Color3.fromRGB(150, 20, 36)
            cpId.Text = "ID"
            cpId.TextColor3 = Color3.fromRGB(255, 255, 255)
            cpId.Font = Enum.Font.GothamBold
            cpId.TextSize = 8
            cpId.ZIndex = 13
            cpId.Parent = itemRow
            Instance.new("UICorner", cpId).CornerRadius = UDim.new(0, 5)
            cpId.MouseButton1Click:Connect(function()
                if setclipboard then
                    setclipboard(tostring(assetId))
                    cpId.Text = "✓"
                    task.wait(0.8)
                    cpId.Text = "ID"
                end
            end)

            local cpName = Instance.new("TextButton")
            cpName.Size = UDim2.new(0, 34, 0, 24)
            cpName.Position = UDim2.new(1, -65, 0, 10)
            cpName.BackgroundColor3 = Color3.fromRGB(95, 16, 28)
            cpName.Text = "NAME"
            cpName.TextColor3 = Color3.fromRGB(255, 220, 225)
            cpName.Font = Enum.Font.GothamBold
            cpName.TextSize = 7
            cpName.ZIndex = 13
            cpName.Parent = itemRow
            Instance.new("UICorner", cpName).CornerRadius = UDim.new(0, 5)
            cpName.MouseButton1Click:Connect(function()
                if setclipboard then
                    setclipboard(tostring(itemName))
                    cpName.Text = "✓"
                    task.wait(0.8)
                    cpName.Text = "NAME"
                end
            end)

            local wearOne = Instance.new("TextButton")
            wearOne.Size = UDim2.new(0, 26, 0, 24)
            wearOne.Position = UDim2.new(1, -28, 0, 10)
            wearOne.BackgroundColor3 = Color3.fromRGB(225, 32, 54)
            wearOne.Text = "W"
            wearOne.TextColor3 = Color3.fromRGB(255, 255, 255)
            wearOne.Font = Enum.Font.GothamBold
            wearOne.TextSize = 8
            wearOne.ZIndex = 13
            wearOne.Parent = itemRow
            Instance.new("UICorner", wearOne).CornerRadius = UDim.new(0, 5)
            wearOne.MouseButton1Click:Connect(function()
                local Net = getNetModule()
                if not Net then return end
                wearOne.Text = ".."
                task.spawn(function()
                    wearSingleItem(Net, assetId, labelType)
                    wearOne.Text = "✓"
                    task.wait(0.8)
                    wearOne.Text = "W"
                end)
            end)

            task.spawn(function()
                local success, info = pcall(function() return MarketplaceService:GetProductInfo(assetId) end)
                if success and info and info.Name then
                    itemName = info.Name
                    txt.Text = labelType .. ": " .. info.Name
                else
                    txt.Text = labelType .. ": [" .. tostring(assetId) .. "]"
                end
            end)
        end
    end
end

local renderManagerPanel
renderManagerPanel = function()
    table.clear(wearButtonsByIdx)
    for _, child in pairs(ScrollFrame:GetChildren()) do
        if child:IsA("Frame") then child:Destroy() end
    end

    for idx, data in ipairs(StorageData.outfits) do
        local cardFrame = Instance.new("Frame")
        cardFrame.Size = UDim2.new(1, -8, 0, 56)
        cardFrame.BackgroundColor3 = Color3.fromRGB(36, 12, 19)
        cardFrame.ZIndex = 7
        cardFrame.Parent = ScrollFrame
        Instance.new("UICorner", cardFrame).CornerRadius = UDim.new(0, 8)
        local cardStroke = Instance.new("UIStroke")
        cardStroke.Color = Color3.fromRGB(130, 22, 36)
        cardStroke.Thickness = 1
        cardStroke.Transparency = 0.4
        cardStroke.Parent = cardFrame

        local playerPreviewImg = Instance.new("ImageLabel")
        playerPreviewImg.Size = UDim2.new(0, 44, 0, 44)
        playerPreviewImg.Position = UDim2.new(0, 6, 0, 6)
        playerPreviewImg.BackgroundColor3 = Color3.fromRGB(18, 7, 11)
        playerPreviewImg.Image = "rbxthumb://type=AvatarHeadShot&id=" .. tostring(LocalPlayer.UserId) .. "&w=150&h=150"
        playerPreviewImg.ZIndex = 8
        playerPreviewImg.Parent = cardFrame
        Instance.new("UICorner", playerPreviewImg).CornerRadius = UDim.new(0, 8)

        local nameEditor = Instance.new("TextBox")
        nameEditor.Size = UDim2.new(0.35, 0, 0, 22)
        nameEditor.Position = UDim2.new(0, 56, 0, 5)
        nameEditor.BackgroundTransparency = 1
        nameEditor.Text = data.name or ("Outfit #" .. idx)
        nameEditor.TextColor3 = Color3.fromRGB(255, 238, 240)
        nameEditor.Font = Enum.Font.GothamBold
        nameEditor.TextSize = 11
        nameEditor.TextXAlignment = Enum.TextXAlignment.Left
        nameEditor.ClearTextOnFocus = false
        nameEditor.ZIndex = 8
        nameEditor.Parent = cardFrame
        nameEditor.FocusLost:Connect(function()
            if nameEditor.Text ~= "" and StorageData.outfits[idx] then
                StorageData.outfits[idx].name = nameEditor.Text
                saveStorage()
            end
        end)

        local codeLabel = Instance.new("TextLabel")
        codeLabel.Size = UDim2.new(0.35, -5, 0, 18)
        codeLabel.Position = UDim2.new(0, 56, 0, 27)
        codeLabel.BackgroundTransparency = 1
        codeLabel.Text = tostring(data.code)
        codeLabel.TextColor3 = Color3.fromRGB(255, 92, 112)
        codeLabel.Font = Enum.Font.GothamMedium
        codeLabel.TextSize = 9
        codeLabel.TextXAlignment = Enum.TextXAlignment.Left
        codeLabel.ZIndex = 8
        codeLabel.Parent = cardFrame

        -- OPEN
        local openBtn = Instance.new("TextButton")
        openBtn.Size = UDim2.new(0, 46, 0, 28)
        openBtn.Position = UDim2.new(1, -152, 0, 14)
        openBtn.BackgroundColor3 = Color3.fromRGB(95, 16, 28)
        openBtn.Text = "OPEN"
        openBtn.TextColor3 = Color3.fromRGB(255, 225, 230)
        openBtn.Font = Enum.Font.GothamBold
        openBtn.TextSize = 9
        openBtn.ZIndex = 8
        openBtn.Parent = cardFrame
        Instance.new("UICorner", openBtn).CornerRadius = UDim.new(0, 6)
        openBtn.MouseButton1Click:Connect(function()
            vibrateLight()
            if MiniOpenPanel.Visible and currentActiveOutfitIdx == idx then
                MiniOpenPanel.Visible = false
                currentActiveOutfitIdx = nil
            else
                currentActiveOutfitIdx = idx
                MiniOpenPanel.Visible = true
                popMiniPanelItems(data.structureData)
            end
        end)

        -- WEAR (queued re-wear after completion)
        local wearBtn = Instance.new("TextButton")
        wearBtn.Size = UDim2.new(0, 48, 0, 28)
        wearBtn.Position = UDim2.new(1, -101, 0, 14)
        wearBtn.BackgroundColor3 = Color3.fromRGB(190, 22, 42)
        wearBtn.Text = "WEAR"
        wearBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
        wearBtn.Font = Enum.Font.GothamBold
        wearBtn.TextSize = 9
        wearBtn.ZIndex = 8
        wearBtn.Parent = cardFrame
        Instance.new("UICorner", wearBtn).CornerRadius = UDim.new(0, 6)
        wearButtonsByIdx[idx] = wearBtn
        updateWearButtonState(idx)
        wearBtn.MouseButton1Click:Connect(function()
            enqueueWear(idx, data)
        end)

        -- DEL
        local delBtn = Instance.new("TextButton")
        delBtn.Size = UDim2.new(0, 40, 0, 28)
        delBtn.Position = UDim2.new(1, -48, 0, 14)
        delBtn.BackgroundColor3 = Color3.fromRGB(235, 35, 58)
        delBtn.Text = "DEL"
        delBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
        delBtn.Font = Enum.Font.GothamBold
        delBtn.TextSize = 9
        delBtn.ZIndex = 8
        delBtn.Parent = cardFrame
        Instance.new("UICorner", delBtn).CornerRadius = UDim.new(0, 6)
        delBtn.MouseButton1Click:Connect(function()
            vibrateLight()
            pendingDeleteIdx = idx
            WarnFrame.Visible = true
        end)
    end
end

YesBtn.MouseButton1Click:Connect(function()
    if pendingDeleteIdx then
        wearQueue[pendingDeleteIdx] = nil
        table.remove(StorageData.outfits, pendingDeleteIdx)
        saveStorage()
        if currentActiveOutfitIdx == pendingDeleteIdx then
            MiniOpenPanel.Visible = false
            currentActiveOutfitIdx = nil
        end
        pendingDeleteIdx = nil
        WarnFrame.Visible = false
        renderManagerPanel()
    end
end)

NoBtn.MouseButton1Click:Connect(function()
    pendingDeleteIdx = nil
    WarnFrame.Visible = false
end)

ScanBtn.MouseButton1Click:Connect(function()
    vibrateLight()
    local nameText = NameInput.Text
    if nameText == "" then return end
    local character = LocalPlayer.Character
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")
    if not humanoid then return end
    local desc = humanoid:GetAppliedDescription()
    if not desc then return end

    ScanBtn.Text = "SCANNING LIVE FIT..."
    ScanBtn.BackgroundColor3 = Color3.fromRGB(120, 16, 28)

    local scannedItemsList = {}
    if desc.Shirt ~= 0 then table.insert(scannedItemsList, { id = desc.Shirt, category = "Shirt" }) end
    if desc.Pants ~= 0 then table.insert(scannedItemsList, { id = desc.Pants, category = "Pants" }) end
    if desc.GraphicTShirt ~= 0 then table.insert(scannedItemsList, { id = desc.GraphicTShirt, category = "T-Shirt" }) end
    if desc.Face ~= 0 then table.insert(scannedItemsList, { id = desc.Face, category = "Face" }) end

    if desc.Head ~= 0 then table.insert(scannedItemsList, { id = desc.Head, category = "BodyPart:Head" }) end
    if desc.Torso ~= 0 then table.insert(scannedItemsList, { id = desc.Torso, category = "BodyPart:Torso" }) end
    if desc.LeftArm ~= 0 then table.insert(scannedItemsList, { id = desc.LeftArm, category = "BodyPart:LeftArm" }) end
    if desc.RightArm ~= 0 then table.insert(scannedItemsList, { id = desc.RightArm, category = "BodyPart:RightArm" }) end
    if desc.LeftLeg ~= 0 then table.insert(scannedItemsList, { id = desc.LeftLeg, category = "BodyPart:LeftLeg" }) end
    if desc.RightLeg ~= 0 then table.insert(scannedItemsList, { id = desc.RightLeg, category = "BodyPart:RightLeg" }) end

    if desc.WalkAnimation ~= 0 then table.insert(scannedItemsList, { id = desc.WalkAnimation, category = "WalkAnimation" }) end
    if desc.RunAnimation ~= 0 then table.insert(scannedItemsList, { id = desc.RunAnimation, category = "RunAnimation" }) end
    if desc.IdleAnimation ~= 0 then table.insert(scannedItemsList, { id = desc.IdleAnimation, category = "IdleAnimation" }) end
    if desc.JumpAnimation ~= 0 then table.insert(scannedItemsList, { id = desc.JumpAnimation, category = "JumpAnimation" }) end

    local success, accList = pcall(function() return desc:GetAccessories(true) end)
    if success and type(accList) == "table" then
        for _, acc in ipairs(accList) do
            if acc.AssetId and acc.AssetId ~= 0 then
                table.insert(scannedItemsList, {
                    id = acc.AssetId,
                    category = tostring(acc.AccessoryType and acc.AccessoryType.Name or "Accessory")
                })
            end
        end
    end

    local bc = character:FindFirstChildOfClass("BodyColors")
    local headCol = (bc and bc.HeadColor3) or desc.HeadColor or Color3.new(1, 1, 1)

    table.insert(StorageData.outfits, {
        name = nameText,
        code = "ZM_" .. string.upper(HttpService:GenerateGUID(false):sub(1, 4)),
        scales = {
            HeightScale     = desc.HeightScale or 1,
            HeadScale       = desc.HeadScale or 1,
            WidthScale      = desc.WidthScale or 1,
            DepthScale      = desc.DepthScale or 1,
            ProportionScale = desc.ProportionScale or 0,
            BodyTypeScale   = desc.BodyTypeScale or 0,
        },
        skinTone = { r = headCol.R, g = headCol.G, b = headCol.B },
        structureData = scannedItemsList
    })

    saveStorage()
    renderManagerPanel()
    NameInput.Text = ""
    ScanBtn.Text = "SAVED IN RED VAULT ✓"
    ScanBtn.BackgroundColor3 = Color3.fromRGB(225, 32, 54)
    task.wait(1.4)
    ScanBtn.Text = "🩸 SCAN & SAVE LIVE FIT"
    ScanBtn.BackgroundColor3 = Color3.fromRGB(195, 22, 42)
end)

loadStorage()
renderManagerPanel()
