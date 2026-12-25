-- AYANUU // CRIMSON OUTFIT STEALER (Red Edition + DisplayName/Username/Photo Dropdown + Pill Dock)
-- Core logic preserved, styled in Crimson Red Glassmorphism

-- Services
local Players = game:GetService("Players")
local CoreGui = game:GetService("CoreGui")
local MarketplaceService = game:GetService("MarketplaceService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local HttpService = game:GetService("HttpService")
local TweenService = game:GetService("TweenService")

local LocalPlayer = Players.LocalPlayer
local FILE_NAME = "AyanSavedOutfitsV3.json"

-- Palette (Crimson Red System)
local C = {
    Void        = Color3.fromRGB(12, 4, 6),
    Panel       = Color3.fromRGB(22, 7, 11),
    Card        = Color3.fromRGB(34, 10, 16),
    CardHover   = Color3.fromRGB(52, 14, 23),
    HeaderA     = Color3.fromRGB(145, 12, 28),
    HeaderB     = Color3.fromRGB(48, 4, 10),
    Crimson     = Color3.fromRGB(220, 28, 48),
    CrimsonGlow = Color3.fromRGB(255, 65, 85),
    Ember       = Color3.fromRGB(185, 55, 25),
    Ruby        = Color3.fromRGB(130, 18, 42),
    Emerald     = Color3.fromRGB(42, 195, 110),
    Text        = Color3.fromRGB(255, 242, 244),
    Muted       = Color3.fromRGB(215, 155, 162),
    Stroke      = Color3.fromRGB(165, 24, 42),
}

-- Clean old GUIs
for _, gui in ipairs(CoreGui:GetChildren()) do
    if gui.Name == "MonKOutfitCopierGui"
        or gui.Name == "MONKOutfitCopierGui"
        or gui.Name == "AyanuuCrimsonStealerGui" then
        gui:Destroy()
    end
end

local function corner(parent, r)
    local uc = Instance.new("UICorner")
    uc.CornerRadius = UDim.new(0, r)
    uc.Parent = parent
    return uc
end

local function stroke(parent, color, thickness, transparency)
    local s = Instance.new("UIStroke")
    s.Color = color or C.Stroke
    s.Thickness = thickness or 1.2
    s.Transparency = transparency or 0.25
    s.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    s.Parent = parent
    return s
end

local function tween(obj, props, t)
    local info = TweenInfo.new(t or 0.18, Enum.EasingStyle.Quint, Enum.EasingDirection.Out)
    local tw = TweenService:Create(obj, info, props)
    tw:Play()
    return tw
end

-- Root GUI
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "AyanuuCrimsonStealerGui"
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.Parent = CoreGui

-- Docked Crimson Pill (when minimized)
local DockPill = Instance.new("TextButton")
DockPill.Size = UDim2.new(0, 148, 0, 34)
DockPill.Position = UDim2.new(0, 16, 0.5, -17)
DockPill.BackgroundColor3 = C.Panel
DockPill.Text = "OUTFIT STEALER▲"
DockPill.TextColor3 = C.Text
DockPill.TextSize = 11
DockPill.Font = Enum.Font.GothamBlack
DockPill.Active = true
DockPill.Draggable = true
DockPill.Visible = false
DockPill.ZIndex = 60
DockPill.Parent = ScreenGui
corner(DockPill, 10)
stroke(DockPill, C.CrimsonGlow, 1.6, 0.15)

local DockAccent = Instance.new("Frame")
DockAccent.Size = UDim2.new(0, 5, 1, -8)
DockAccent.Position = UDim2.new(0, 5, 0, 4)
DockAccent.BackgroundColor3 = C.Crimson
DockAccent.BorderSizePixel = 0
DockAccent.Parent = DockPill
corner(DockAccent, 3)

-- Main Crimson Frame
local MainFrame = Instance.new("Frame")
MainFrame.Size = UDim2.new(0, 350, 0, 405)
MainFrame.Position = UDim2.new(0.5, -265, 0.5, -202)
MainFrame.BackgroundColor3 = C.Void
MainFrame.BorderSizePixel = 0
MainFrame.Active = true
MainFrame.Draggable = true
MainFrame.ClipsDescendants = false
MainFrame.Parent = ScreenGui
corner(MainFrame, 14)
stroke(MainFrame, C.Crimson, 1.8, 0.15)

-- Top Gradient Header
local TopBar = Instance.new("Frame")
TopBar.Size = UDim2.new(1, 0, 0, 50)
TopBar.BackgroundColor3 = Color3.new(1, 1, 1)
TopBar.BorderSizePixel = 0
TopBar.Parent = MainFrame
corner(TopBar, 14)

local TopGrad = Instance.new("UIGradient")
TopGrad.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, C.HeaderA),
    ColorSequenceKeypoint.new(1, C.HeaderB),
})
TopGrad.Rotation = 12
TopGrad.Parent = TopBar

local AccentBar = Instance.new("Frame")
AccentBar.Size = UDim2.new(1, -24, 0, 2)
AccentBar.Position = UDim2.new(0, 12, 1, -2)
AccentBar.BackgroundColor3 = C.CrimsonGlow
AccentBar.BorderSizePixel = 0
AccentBar.Parent = TopBar

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, -92, 0, 22)
Title.Position = UDim2.new(0, 14, 0, 6)
Title.BackgroundTransparency = 1
Title.Text = "OUTFIT STEALER MADE BY AYANUU"
Title.TextColor3 = C.Text
Title.Font = Enum.Font.GothamBlack
Title.TextSize = 12
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.Parent = TopBar

local SubTitle = Instance.new("TextLabel")
SubTitle.Size = UDim2.new(1, -92, 0, 14)
SubTitle.Position = UDim2.new(0, 14, 0, 28)
SubTitle.BackgroundTransparency = 1
SubTitle.Text = "MADE BY AYANUU  •  V3 RED EDITION"
SubTitle.TextColor3 = C.Muted
SubTitle.Font = Enum.Font.GothamBold
SubTitle.TextSize = 8.5
SubTitle.TextXAlignment = Enum.TextXAlignment.Left
SubTitle.Parent = TopBar

local MinimizeBtn = Instance.new("TextButton")
MinimizeBtn.Size = UDim2.new(0, 28, 0, 28)
MinimizeBtn.Position = UDim2.new(1, -68, 0, 11)
MinimizeBtn.BackgroundColor3 = C.Ruby
MinimizeBtn.Text = "—"
MinimizeBtn.TextColor3 = C.Text
MinimizeBtn.Font = Enum.Font.GothamBold
MinimizeBtn.TextSize = 13
MinimizeBtn.Parent = TopBar
corner(MinimizeBtn, 7)
stroke(MinimizeBtn, C.CrimsonGlow, 1, 0.4)

local CloseBtn = Instance.new("TextButton")
CloseBtn.Size = UDim2.new(0, 28, 0, 28)
CloseBtn.Position = UDim2.new(1, -34, 0, 11)
CloseBtn.BackgroundColor3 = C.Crimson
CloseBtn.Text = "✕"
CloseBtn.TextColor3 = C.Text
CloseBtn.Font = Enum.Font.GothamBold
CloseBtn.TextSize = 12
CloseBtn.Parent = TopBar
corner(CloseBtn, 7)

-- Side Saved Vault Panel
local SavePanel = Instance.new("Frame")
SavePanel.Size = UDim2.new(0, 188, 0, 405)
SavePanel.Position = UDim2.new(1, 10, 0, 0)
SavePanel.BackgroundColor3 = C.Panel
SavePanel.BorderSizePixel = 0
SavePanel.ClipsDescendants = true
SavePanel.Parent = MainFrame
corner(SavePanel, 14)
stroke(SavePanel, C.Crimson, 1.5, 0.25)

local PanelTitle = Instance.new("TextLabel")
PanelTitle.Size = UDim2.new(1, 0, 0, 46)
PanelTitle.BackgroundColor3 = C.HeaderB
PanelTitle.Text = "SAVED VAULT 🔻"
PanelTitle.TextColor3 = C.Text
PanelTitle.Font = Enum.Font.GothamBlack
PanelTitle.TextSize = 11
PanelTitle.Parent = SavePanel
corner(PanelTitle, 14)

local SaveScroll = Instance.new("ScrollingFrame")
SaveScroll.Size = UDim2.new(1, -12, 1, -104)
SaveScroll.Position = UDim2.new(0, 6, 0, 54)
SaveScroll.BackgroundTransparency = 1
SaveScroll.ScrollBarThickness = 4
SaveScroll.ScrollBarImageColor3 = C.Crimson
SaveScroll.CanvasSize = UDim2.new(0, 0, 0, 0)
SaveScroll.Parent = SavePanel

local SaveListLayout = Instance.new("UIListLayout")
SaveListLayout.Padding = UDim.new(0, 7)
SaveListLayout.Parent = SaveScroll

SaveListLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
    SaveScroll.CanvasSize = UDim2.new(0, 0, 0, SaveListLayout.AbsoluteContentSize.Y + 12)
end)

local ActionPanelSaveBtn = Instance.new("TextButton")
ActionPanelSaveBtn.Size = UDim2.new(1, -16, 0, 36)
ActionPanelSaveBtn.Position = UDim2.new(0, 8, 1, -44)
ActionPanelSaveBtn.BackgroundColor3 = C.Crimson
ActionPanelSaveBtn.Text = "+ SAVE OUTFIT"
ActionPanelSaveBtn.TextColor3 = C.Text
ActionPanelSaveBtn.Font = Enum.Font.GothamBold
ActionPanelSaveBtn.TextSize = 10.5
ActionPanelSaveBtn.Parent = SavePanel
corner(ActionPanelSaveBtn, 8)
stroke(ActionPanelSaveBtn, C.CrimsonGlow, 1, 0.35)

-- Target Input & Player Picker
local InputBox = Instance.new("TextBox")
InputBox.Size = UDim2.new(0.73, 0, 0, 38)
InputBox.Position = UDim2.new(0.045, 0, 0, 62)
InputBox.BackgroundColor3 = C.Card
InputBox.PlaceholderText = "DisplayName or @username..."
InputBox.PlaceholderColor3 = C.Muted
InputBox.Text = ""
InputBox.TextColor3 = C.Text
InputBox.Font = Enum.Font.GothamMedium
InputBox.TextSize = 11
InputBox.TextXAlignment = Enum.TextXAlignment.Left
InputBox.Parent = MainFrame
corner(InputBox, 8)
stroke(InputBox, C.Stroke, 1, 0.35)

local InputPad = Instance.new("UIPadding")
InputPad.PaddingLeft = UDim.new(0, 10)
InputPad.Parent = InputBox

local DropdownToggle = Instance.new("TextButton")
DropdownToggle.Size = UDim2.new(0.15, 0, 0, 38)
DropdownToggle.Position = UDim2.new(0.805, 0, 0, 62)
DropdownToggle.BackgroundColor3 = C.Ruby
DropdownToggle.Text = "▼"
DropdownToggle.TextColor3 = C.Text
DropdownToggle.Font = Enum.Font.GothamBold
DropdownToggle.TextSize = 13
DropdownToggle.Parent = MainFrame
corner(DropdownToggle, 8)
stroke(DropdownToggle, C.CrimsonGlow, 1, 0.4)

-- Primary Action Buttons
local RevealBtn = Instance.new("TextButton")
RevealBtn.Size = UDim2.new(0.44, 0, 0, 38)
RevealBtn.Position = UDim2.new(0.045, 0, 0, 109)
RevealBtn.BackgroundColor3 = C.Ruby
RevealBtn.Text = "SCAN IDs"
RevealBtn.TextColor3 = C.Text
RevealBtn.Font = Enum.Font.GothamBold
RevealBtn.TextSize = 11.5
RevealBtn.Parent = MainFrame
corner(RevealBtn, 8)
stroke(RevealBtn, C.CrimsonGlow, 1, 0.35)

local StealBtn = Instance.new("TextButton")
StealBtn.Size = UDim2.new(0.44, 0, 0, 38)
StealBtn.Position = UDim2.new(0.515, 0, 0, 109)
StealBtn.BackgroundColor3 = C.Crimson
StealBtn.Text = "STEAL FIT"
StealBtn.TextColor3 = C.Text
StealBtn.Font = Enum.Font.GothamBlack
StealBtn.TextSize = 11.5
StealBtn.Parent = MainFrame
corner(StealBtn, 8)
stroke(StealBtn, C.CrimsonGlow, 1.2, 0.2)

-- Scanned Items List
local ScrollFrame = Instance.new("ScrollingFrame")
ScrollFrame.Size = UDim2.new(0.91, 0, 0, 236)
ScrollFrame.Position = UDim2.new(0.045, 0, 0, 158)
ScrollFrame.BackgroundColor3 = C.Panel
ScrollFrame.BorderSizePixel = 0
ScrollFrame.ScrollBarThickness = 4
ScrollFrame.ScrollBarImageColor3 = C.Crimson
ScrollFrame.CanvasSize = UDim2.new(0, 0, 0, 0)
ScrollFrame.Parent = MainFrame
corner(ScrollFrame, 10)
stroke(ScrollFrame, C.Stroke, 1, 0.5)

local ScrollPad = Instance.new("UIPadding")
ScrollPad.PaddingTop = UDim.new(0, 6)
ScrollPad.PaddingLeft = UDim.new(0, 6)
ScrollPad.PaddingRight = UDim.new(0, 6)
ScrollPad.Parent = ScrollFrame

local ListLayout = Instance.new("UIListLayout")
ListLayout.Padding = UDim.new(0, 6)
ListLayout.Parent = ScrollFrame

ListLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
    ScrollFrame.CanvasSize = UDim2.new(0, 0, 0, ListLayout.AbsoluteContentSize.Y + 14)
end)

-- Player Dropdown (DisplayName + @Username + Side Avatar Photo)
local DropdownList = Instance.new("ScrollingFrame")
DropdownList.Size = UDim2.new(0.91, 0, 0, 178)
DropdownList.Position = UDim2.new(0.045, 0, 0, 105)
DropdownList.BackgroundColor3 = C.Void
DropdownList.BorderSizePixel = 0
DropdownList.ScrollBarThickness = 4
DropdownList.ScrollBarImageColor3 = C.CrimsonGlow
DropdownList.ZIndex = 20
DropdownList.Visible = false
DropdownList.Parent = MainFrame
corner(DropdownList, 8)
stroke(DropdownList, C.CrimsonGlow, 1.4, 0.2)

local DropLayout = Instance.new("UIListLayout")
DropLayout.Padding = UDim.new(0, 4)
DropLayout.Parent = DropdownList

-- Delete Confirmation Pop-Up
local WarnFrame = Instance.new("Frame")
WarnFrame.Size = UDim2.new(0, 250, 0, 128)
WarnFrame.Position = UDim2.new(0.5, -125, 0.5, -64)
WarnFrame.BackgroundColor3 = C.Void
WarnFrame.BorderSizePixel = 0
WarnFrame.ZIndex = 50
WarnFrame.Visible = false
WarnFrame.Parent = MainFrame
corner(WarnFrame, 10)
stroke(WarnFrame, C.CrimsonGlow, 1.8, 0.1)

local WarnLabel = Instance.new("TextLabel")
WarnLabel.Size = UDim2.new(1, -20, 0, 54)
WarnLabel.Position = UDim2.new(0, 10, 0, 10)
WarnLabel.BackgroundTransparency = 1
WarnLabel.Text = "Delete this saved outfit from vault?"
WarnLabel.TextColor3 = C.Text
WarnLabel.Font = Enum.Font.GothamBold
WarnLabel.TextSize = 11.5
WarnLabel.TextWrapped = true
WarnLabel.ZIndex = 51
WarnLabel.Parent = WarnFrame

local YesBtn = Instance.new("TextButton")
YesBtn.Size = UDim2.new(0, 104, 0, 32)
YesBtn.Position = UDim2.new(0, 14, 1, -44)
YesBtn.BackgroundColor3 = C.Crimson
YesBtn.Text = "DELETE"
YesBtn.TextColor3 = C.Text
YesBtn.Font = Enum.Font.GothamBold
YesBtn.TextSize = 11
YesBtn.ZIndex = 51
YesBtn.Parent = WarnFrame
corner(YesBtn, 7)

local NoBtn = Instance.new("TextButton")
NoBtn.Size = UDim2.new(0, 104, 0, 32)
NoBtn.Position = UDim2.new(1, -118, 1, -44)
NoBtn.BackgroundColor3 = C.Card
NoBtn.Text = "CANCEL"
NoBtn.TextColor3 = C.Muted
NoBtn.Font = Enum.Font.GothamBold
NoBtn.TextSize = 11
NoBtn.ZIndex = 51
NoBtn.Parent = WarnFrame
corner(NoBtn, 7)
stroke(NoBtn, C.Stroke, 1, 0.4)

-- Storage & Core Logic
local LoadedData = { outfits = {} }
local currentScannedOutfit = nil

local function loadStorage()
    if readfile and isfile then
        pcall(function()
            if isfile(FILE_NAME) then
                local decoded = HttpService:JSONDecode(readfile(FILE_NAME))
                if type(decoded) == "table" and type(decoded.outfits) == "table" then
                    LoadedData = decoded
                end
            end
        end)
    end
end

local function saveStorage()
    if writefile then
        pcall(function()
            writefile(FILE_NAME, HttpService:JSONEncode(LoadedData))
        end)
    end
end

local function getNetModule()
    local ok, net = pcall(function() return require(ReplicatedStorage.Modules.Core.Net) end)
    return ok and net or nil
end

local function getScalesFromDesc(desc)
    return {
        HeightScale     = desc.HeightScale or 1,
        HeadScale       = desc.HeadScale or 1,
        WidthScale      = desc.WidthScale or 1,
        DepthScale      = desc.DepthScale or 1,
        ProportionScale = desc.ProportionScale or 0,
        BodyTypeScale   = desc.BodyTypeScale or 0,
    }
end

local function findPlayerByQuery(nameQuery)
    local clean = string.match(tostring(nameQuery or ""), "^%s*(.-)%s*$"):lower()
    clean = string.gsub(clean, "^@", "")
    if clean == "" then return nil end
    for _, plr in ipairs(Players:GetPlayers()) do
        local u = plr.Name:lower()
        local d = plr.DisplayName:lower()
        if string.sub(u, 1, #clean) == clean or string.sub(d, 1, #clean) == clean then
            return plr
        end
    end
    return nil
end

local function getCharacterByName(nameQuery)
    local plr = findPlayerByQuery(nameQuery)
    return plr and plr.Character or nil
end

local function buildOutfitDataFromCharacter(targetChar)
    local humanoid = targetChar and targetChar:FindFirstChildOfClass("Humanoid")
    if not humanoid then return nil end
    local ok, desc = pcall(function() return humanoid:GetAppliedDescription() end)
    if not ok or not desc then return nil end

    local outfit = {
        name = targetChar.Name,
        scales = getScalesFromDesc(desc),
        items = {},
        desc = desc
    }

    local function addItem(category, assetId)
        if assetId and assetId ~= 0 then
            table.insert(outfit.items, { category = category, id = assetId })
        end
    end

    for _, acc in ipairs(desc:GetAccessories(true)) do
        addItem(acc.AccessoryType.Name, acc.AssetId)
    end
    addItem("Shirt", desc.Shirt)
    addItem("Pants", desc.Pants)
    addItem("T-Shirt", desc.GraphicTShirt)
    addItem("Face", desc.Face)

    local anims = {
        {"Idle", desc.IdleAnimation}, {"Walk", desc.WalkAnimation},
        {"Run", desc.RunAnimation}, {"Jump", desc.JumpAnimation},
        {"Fall", desc.FallAnimation}, {"Climb", desc.ClimbAnimation},
        {"Swim", desc.SwimAnimation}
    }
    for _, anim in ipairs(anims) do
        addItem("Anim: " .. anim[1], anim[2])
    end

    local bodyParts = {
        {"Head", desc.Head}, {"Torso", desc.Torso},
        {"LeftArm", desc.LeftArm}, {"RightArm", desc.RightArm},
        {"LeftLeg", desc.LeftLeg}, {"RightLeg", desc.RightLeg}
    }
    for _, body in ipairs(bodyParts) do
        addItem("Body: " .. body[1], body[2])
    end

    return outfit
end

local function normalizeItemType(category)
    local rawType = tostring(category or "")
    if string.match(rawType, "^Anim:") then
        return string.gsub(rawType, "^Anim:%s*", "") .. "Animation"
    elseif string.match(rawType, "^Body:") then
        return string.gsub(rawType, "^Body:%s*", "")
    elseif rawType == "T-Shirt" or rawType == "TShirt" then
        return "TShirt"
    elseif rawType == "Shirt" or rawType == "Pants" then
        return rawType
    elseif rawType == "Face" or rawType == "FaceAccessory" then
        return "Face"
    elseif rawType == "Hat" or rawType == "HatAccessory" then
        return "Hat"
    elseif not string.match(rawType, "Accessory") then
        return rawType .. "Accessory"
    end
    return rawType
end

local function wearSingleItem(Net, assetId, category)
    if not Net then return false end
    local idNum = tonumber(assetId)
    if not idNum or idNum == 0 then return false end

    local primaryType = normalizeItemType(category)
    local ok = pcall(function()
        Net.get("code", idNum, tostring(primaryType))
    end)

    if primaryType == "Hat" then
        task.wait(0.1)
        pcall(function() Net.get("code", idNum, "HatAccessory") end)
    elseif primaryType == "Face" then
        task.wait(0.1)
        pcall(function() Net.get("code", idNum, "FaceAccessory") end)
        task.wait(0.1)
        pcall(function() Net.get("code", idNum, "DynamicHead") end)
    end
    return ok
end

local function sendCleanBaseWithScales(Net, scales, resetTone)
    if not Net then return end
    local s = scales or {}
    pcall(function()
        Net.send("wear_outfit_from_desc", {
            ["accessories"] = {},
            ["properties"] = {
                ["Shirt"] = 0, ["Pants"] = 0, ["GraphicTShirt"] = 0, ["Face"] = 0,
                ["Head"] = 0, ["Torso"] = 0, ["LeftArm"] = 0, ["RightArm"] = 0,
                ["LeftLeg"] = 0, ["RightLeg"] = 0, ["WalkAnimation"] = 0, ["RunAnimation"] = 0,
                ["JumpAnimation"] = 0, ["FallAnimation"] = 0, ["ClimbAnimation"] = 0,
                ["IdleAnimation"] = 0, ["SwimAnimation"] = 0,
                ["HeightScale"] = s.HeightScale or 1,
                ["HeadScale"] = s.HeadScale or 1,
                ["WidthScale"] = s.WidthScale or 1,
                ["DepthScale"] = s.DepthScale or 1,
                ["ProportionScale"] = s.ProportionScale or 0,
                ["BodyTypeScale"] = s.BodyTypeScale or 0
            }
        })
    end)
    if resetTone then
        task.wait(0.2)
        pcall(function()
            Net.send("skin_tone", 0.6, 0.6, 0.6)
        end)
    end
end

-- Populate Player Dropdown (DisplayName + @Username + Side Avatar Photo)
local function populateDropdown(filterText)
    for _, child in pairs(DropdownList:GetChildren()) do
        if child:IsA("Frame") then child:Destroy() end
    end

    local q = string.match(tostring(filterText or ""), "^%s*(.-)%s*$"):lower()
    q = string.gsub(q, "^@", "")
    local count = 0

    for _, plr in ipairs(Players:GetPlayers()) do
        local u = plr.Name:lower()
        local d = plr.DisplayName:lower()
        if q == "" or string.find(u, q, 1, true) or string.find(d, q, 1, true) then
            count += 1
            local row = Instance.new("Frame")
            row.Size = UDim2.new(1, -8, 0, 44)
            row.BackgroundColor3 = C.Card
            row.ZIndex = 21
            row.Parent = DropdownList
            corner(row, 7)
            stroke(row, C.Stroke, 1, 0.45)

            local avatar = Instance.new("ImageLabel")
            avatar.Size = UDim2.new(0, 34, 0, 34)
            avatar.Position = UDim2.new(0, 5, 0.5, -17)
            avatar.BackgroundColor3 = C.Void
            avatar.Image = "rbxthumb://type=AvatarHeadShot&id=" .. tostring(plr.UserId) .. "&w=150&h=150"
            avatar.ZIndex = 22
            avatar.Parent = row
            corner(avatar, 6)
            stroke(avatar, C.Crimson, 1, 0.35)

            local dispLbl = Instance.new("TextLabel")
            dispLbl.Size = UDim2.new(1, -48, 0, 18)
            dispLbl.Position = UDim2.new(0, 45, 0, 4)
            dispLbl.BackgroundTransparency = 1
            dispLbl.Text = plr.DisplayName
            dispLbl.TextColor3 = C.Text
            dispLbl.Font = Enum.Font.GothamBold
            dispLbl.TextSize = 11
            dispLbl.TextXAlignment = Enum.TextXAlignment.Left
            dispLbl.ZIndex = 22
            dispLbl.Parent = row

            local userLbl = Instance.new("TextLabel")
            userLbl.Size = UDim2.new(1, -48, 0, 14)
            userLbl.Position = UDim2.new(0, 45, 0, 22)
            userLbl.BackgroundTransparency = 1
            userLbl.Text = "@" .. plr.Name
            userLbl.TextColor3 = C.Muted
            userLbl.Font = Enum.Font.GothamMedium
            userLbl.TextSize = 9.5
            userLbl.TextXAlignment = Enum.TextXAlignment.Left
            userLbl.ZIndex = 22
            userLbl.Parent = row

            local hit = Instance.new("TextButton")
            hit.Size = UDim2.new(1, 0, 1, 0)
            hit.BackgroundTransparency = 1
            hit.Text = ""
            hit.ZIndex = 25
            hit.Parent = row

            hit.MouseButton1Click:Connect(function()
                InputBox.Text = plr.Name
                DropdownList.Visible = false
                DropdownToggle.Text = "▼"
            end)
        end
    end

    DropdownList.CanvasSize = UDim2.new(0, 0, 0, count * 48)
end

InputBox:GetPropertyChangedSignal("Text"):Connect(function()
    if DropdownList.Visible then
        populateDropdown(InputBox.Text)
    end
end)

-- Window Controls
CloseBtn.MouseButton1Click:Connect(function()
    ScreenGui:Destroy()
end)

local isMinimized = false
local function setMinimized(state)
    isMinimized = state
    if isMinimized then
        MainFrame.Visible = false
        DockPill.Visible = true
        DropdownList.Visible = false
        DropdownToggle.Text = "▼"
    else
        DockPill.Visible = false
        MainFrame.Visible = true
        SavePanel.Visible = true
        tween(MainFrame, { Size = UDim2.new(0, 350, 0, 405) }, 0.2)
    end
end

MinimizeBtn.MouseButton1Click:Connect(function()
    setMinimized(true)
end)

DockPill.MouseButton1Click:Connect(function()
    setMinimized(false)
end)

DropdownToggle.MouseButton1Click:Connect(function()
    if isMinimized then return end
    DropdownList.Visible = not DropdownList.Visible
    if DropdownList.Visible then
        DropdownToggle.Text = "▲"
        populateDropdown(InputBox.Text)
    else
        DropdownToggle.Text = "▼"
    end
end)

-- Item Card Builder
local function createItemCard(category, assetId)
    local itemFrame = Instance.new("Frame")
    itemFrame.Size = UDim2.new(1, -6, 0, 58)
    itemFrame.BackgroundColor3 = C.Card
    itemFrame.Parent = ScrollFrame
    corner(itemFrame, 8)
    local itemStroke = stroke(itemFrame, C.Stroke, 1, 0.55)

    itemFrame.MouseEnter:Connect(function()
        tween(itemFrame, { BackgroundColor3 = C.CardHover }, 0.14)
        itemStroke.Color = C.CrimsonGlow
        itemStroke.Transparency = 0.2
    end)
    itemFrame.MouseLeave:Connect(function()
        tween(itemFrame, { BackgroundColor3 = C.Card }, 0.14)
        itemStroke.Color = C.Stroke
        itemStroke.Transparency = 0.55
    end)

    local imgPreview = Instance.new("ImageLabel")
    imgPreview.Size = UDim2.new(0, 46, 0, 46)
    imgPreview.Position = UDim2.new(0, 6, 0, 6)
    imgPreview.BackgroundColor3 = C.Void
    imgPreview.Image = "rbxthumb://type=Asset&id=" .. tostring(assetId) .. "&w=150&h=150"
    imgPreview.Parent = itemFrame
    corner(imgPreview, 6)
    stroke(imgPreview, C.Crimson, 1, 0.45)

    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(0.38, 0, 1, -8)
    label.Position = UDim2.new(0, 58, 0, 4)
    label.BackgroundTransparency = 1
    label.TextWrapped = true
    local prefixText = category .. " [" .. tostring(assetId) .. "] "
    local itemName = "Unknown Item"
    label.Text = prefixText .. "Loading..."
    label.TextColor3 = C.Text
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.TextYAlignment = Enum.TextYAlignment.Top
    label.Font = Enum.Font.GothamMedium
    label.TextSize = 8.5
    label.Parent = itemFrame

    task.spawn(function()
        local ok, info = pcall(function() return MarketplaceService:GetProductInfo(assetId) end)
        if ok and info and info.Name then
            itemName = info.Name
        end
        label.Text = prefixText .. itemName
    end)

    local copyBtn = Instance.new("TextButton")
    copyBtn.Size = UDim2.new(0, 36, 0, 26)
    copyBtn.Position = UDim2.new(1, -130, 0.5, -13)
    copyBtn.BackgroundColor3 = C.Ruby
    copyBtn.Text = "ID"
    copyBtn.TextColor3 = C.Text
    copyBtn.Font = Enum.Font.GothamBold
    copyBtn.TextSize = 9
    copyBtn.Parent = itemFrame
    corner(copyBtn, 6)

    copyBtn.MouseButton1Click:Connect(function()
        if setclipboard then
            setclipboard(tostring(assetId))
            copyBtn.Text = "✓"
            copyBtn.BackgroundColor3 = C.Emerald
            task.wait(1)
            copyBtn.Text = "ID"
            copyBtn.BackgroundColor3 = C.Ruby
        end
    end)

    local copyNameBtn = Instance.new("TextButton")
    copyNameBtn.Size = UDim2.new(0, 42, 0, 26)
    copyNameBtn.Position = UDim2.new(1, -90, 0.5, -13)
    copyNameBtn.BackgroundColor3 = C.Ember
    copyNameBtn.Text = "NAME"
    copyNameBtn.TextColor3 = C.Text
    copyNameBtn.Font = Enum.Font.GothamBold
    copyNameBtn.TextSize = 8
    copyNameBtn.Parent = itemFrame
    corner(copyNameBtn, 6)

    copyNameBtn.MouseButton1Click:Connect(function()
        if setclipboard then
            setclipboard(tostring(itemName))
            copyNameBtn.Text = "✓"
            copyNameBtn.BackgroundColor3 = C.Emerald
            task.wait(1)
            copyNameBtn.Text = "NAME"
            copyNameBtn.BackgroundColor3 = C.Ember
        end
    end)

    local wearItemBtn = Instance.new("TextButton")
    wearItemBtn.Size = UDim2.new(0, 40, 0, 26)
    wearItemBtn.Position = UDim2.new(1, -44, 0.5, -13)
    wearItemBtn.BackgroundColor3 = C.Crimson
    wearItemBtn.Text = "WEAR"
    wearItemBtn.TextColor3 = C.Text
    wearItemBtn.Font = Enum.Font.GothamBold
    wearItemBtn.TextSize = 8.5
    wearItemBtn.Parent = itemFrame
    corner(wearItemBtn, 6)

    wearItemBtn.MouseButton1Click:Connect(function()
        local Net = getNetModule()
        if not Net then
            wearItemBtn.Text = "ERR"
            task.wait(1)
            wearItemBtn.Text = "WEAR"
            return
        end
        wearItemBtn.Text = ".."
        task.spawn(function()
            wearSingleItem(Net, assetId, category)
            wearItemBtn.Text = "✓"
            wearItemBtn.BackgroundColor3 = C.Emerald
            task.wait(1)
            wearItemBtn.Text = "WEAR"
            wearItemBtn.BackgroundColor3 = C.Crimson
        end)
    end)
end

-- Saved Vault Renderer
local renderSavedPanel
local pendingDeleteIdx = nil

renderSavedPanel = function()
    for _, child in pairs(SaveScroll:GetChildren()) do
        if child:IsA("Frame") then child:Destroy() end
    end

    for idx, data in ipairs(LoadedData.outfits) do
        local savedFrame = Instance.new("Frame")
        savedFrame.Size = UDim2.new(1, -4, 0, 56)
        savedFrame.BackgroundColor3 = C.Card
        savedFrame.Parent = SaveScroll
        corner(savedFrame, 8)
        stroke(savedFrame, C.Stroke, 1, 0.5)

        local nameEditor = Instance.new("TextBox")
        nameEditor.Size = UDim2.new(1, -12, 0, 20)
        nameEditor.Position = UDim2.new(0, 6, 0, 3)
        nameEditor.BackgroundTransparency = 1
        nameEditor.Text = data.name or ("Outfit #" .. idx)
        nameEditor.TextColor3 = C.Text
        nameEditor.Font = Enum.Font.GothamBold
        nameEditor.TextSize = 10
        nameEditor.TextXAlignment = Enum.TextXAlignment.Left
        nameEditor.ClearTextOnFocus = false
        nameEditor.Parent = savedFrame

        nameEditor.FocusLost:Connect(function()
            if nameEditor.Text ~= "" and LoadedData.outfits[idx] then
                LoadedData.outfits[idx].name = nameEditor.Text
                saveStorage()
            end
        end)

        local openBtn = Instance.new("TextButton")
        openBtn.Size = UDim2.new(0, 46, 0, 22)
        openBtn.Position = UDim2.new(0, 6, 0, 28)
        openBtn.BackgroundColor3 = C.Ruby
        openBtn.Text = "OPEN"
        openBtn.TextColor3 = C.Text
        openBtn.Font = Enum.Font.GothamBold
        openBtn.TextSize = 8.5
        openBtn.Parent = savedFrame
        corner(openBtn, 5)

        openBtn.MouseButton1Click:Connect(function()
            for _, child in pairs(ScrollFrame:GetChildren()) do
                if child:IsA("Frame") then child:Destroy() end
            end
            for _, item in ipairs(data.items or {}) do
                createItemCard(item.category, item.id)
            end
        end)

        local wearBtn = Instance.new("TextButton")
        wearBtn.Size = UDim2.new(0, 46, 0, 22)
        wearBtn.Position = UDim2.new(0, 56, 0, 28)
        wearBtn.BackgroundColor3 = C.Crimson
        wearBtn.Text = "WEAR"
        wearBtn.TextColor3 = C.Text
        wearBtn.Font = Enum.Font.GothamBold
        wearBtn.TextSize = 8.5
        wearBtn.Parent = savedFrame
        corner(wearBtn, 5)

        wearBtn.MouseButton1Click:Connect(function()
            local Net = getNetModule()
            if not Net then return end
            wearBtn.Text = "WAIT"
            task.spawn(function()
                pcall(function()
                    local scales = data.scales or {
                        HeightScale = 1, HeadScale = 1, WidthScale = 1,
                        DepthScale = 1, ProportionScale = 0, BodyTypeScale = 0
                    }
                    sendCleanBaseWithScales(Net, scales, true)
                    task.wait(0.5)

                    local faceItems = {}
                    for _, item in ipairs(data.items or {}) do
                        if item.category == "Face" then
                            table.insert(faceItems, item)
                        else
                            wearSingleItem(Net, item.id, item.category)
                            task.wait(0.25)
                        end
                    end
                    for _, f in ipairs(faceItems) do
                        wearSingleItem(Net, f.id, f.category)
                        task.wait(0.25)
                    end
                end)
                wearBtn.Text = "WEAR"
            end)
        end)

        local delBtn = Instance.new("TextButton")
        delBtn.Size = UDim2.new(0, 36, 0, 22)
        delBtn.Position = UDim2.new(1, -42, 0, 28)
        delBtn.BackgroundColor3 = C.Void
        delBtn.Text = "DEL"
        delBtn.TextColor3 = C.CrimsonGlow
        delBtn.Font = Enum.Font.GothamBold
        delBtn.TextSize = 8.5
        delBtn.Parent = savedFrame
        corner(delBtn, 5)
        stroke(delBtn, C.Crimson, 1, 0.45)

        delBtn.MouseButton1Click:Connect(function()
            pendingDeleteIdx = idx
            WarnFrame.Visible = true
        end)
    end
end

YesBtn.MouseButton1Click:Connect(function()
    if pendingDeleteIdx then
        table.remove(LoadedData.outfits, pendingDeleteIdx)
        saveStorage()
        pendingDeleteIdx = nil
        WarnFrame.Visible = false
        renderSavedPanel()
    end
end)

NoBtn.MouseButton1Click:Connect(function()
    pendingDeleteIdx = nil
    WarnFrame.Visible = false
end)

local function isCelestialSyndicate(character, searchName)
    local tag = "Super"
    if searchName and string.find(searchName:lower(), tag:lower()) then return true end
    if not character then return false end
    local plr = Players:GetPlayerFromCharacter(character)
    if plr and (string.find(plr.Name:lower(), tag:lower()) or string.find(plr.DisplayName:lower(), tag:lower())) then return true end
    for _, attr in pairs(character:GetAttributes()) do
        if type(attr) == "string" and string.find(attr:lower(), tag:lower()) then return true end
    end
    for _, desc in ipairs(character:GetDescendants()) do
        if desc:IsA("StringValue") and string.find(desc.Value:lower(), tag:lower()) then
            return true
        elseif desc:IsA("TextLabel") or desc:IsA("TextButton") or desc:IsA("TextBox") then
            local text = desc.Text:lower()
            if string.find(text, tag:lower()) or string.find(text:gsub("<[^>]+>", ""), tag:lower()) then return true end
        end
    end
    return false
end

local isSaving = false
ActionPanelSaveBtn.MouseButton1Click:Connect(function()
    if isSaving then return end
    isSaving = true
    task.spawn(function()
        pcall(function()
            local sourceOutfit = currentScannedOutfit
            if (not sourceOutfit or not sourceOutfit.items or #sourceOutfit.items == 0) and InputBox.Text ~= "" then
                local char = getCharacterByName(InputBox.Text)
                if char and not isCelestialSyndicate(char, InputBox.Text) then
                    sourceOutfit = buildOutfitDataFromCharacter(char)
                end
            end

            if not sourceOutfit or not sourceOutfit.items or #sourceOutfit.items == 0 then
                ActionPanelSaveBtn.Text = "NO FIT!"
                task.wait(1)
                ActionPanelSaveBtn.Text = "+ SAVE OUTFIT"
                return
            end

            local outfitToSave = {
                name = sourceOutfit.name or ("Outfit #" .. (#LoadedData.outfits + 1)),
                scales = sourceOutfit.scales or {
                    HeightScale = 1, HeadScale = 1, WidthScale = 1,
                    DepthScale = 1, ProportionScale = 0, BodyTypeScale = 0
                },
                items = {}
            }
            for _, it in ipairs(sourceOutfit.items) do
                table.insert(outfitToSave.items, { category = it.category, id = it.id })
            end

            table.insert(LoadedData.outfits, outfitToSave)
            saveStorage()
            renderSavedPanel()

            ActionPanelSaveBtn.Text = "SAVED ✓"
            ActionPanelSaveBtn.BackgroundColor3 = C.Emerald
            task.wait(1)
            ActionPanelSaveBtn.Text = "+ SAVE OUTFIT"
            ActionPanelSaveBtn.BackgroundColor3 = C.Crimson
        end)
        isSaving = false
    end)
end)

RevealBtn.MouseButton1Click:Connect(function()
    DropdownList.Visible = false
    DropdownToggle.Text = "▼"
    for _, child in pairs(ScrollFrame:GetChildren()) do
        if child:IsA("Frame") then child:Destroy() end
    end
    local nameQuery = InputBox.Text
    if nameQuery == "" then return end
    local targetChar = getCharacterByName(nameQuery)
    if isCelestialSyndicate(targetChar, nameQuery) then
        RevealBtn.Text = "ZERO MERCY ✌🏻"
        RevealBtn.BackgroundColor3 = C.CrimsonGlow
        task.wait(2.5)
        RevealBtn.Text = "SCAN IDs"
        RevealBtn.BackgroundColor3 = C.Ruby
        return
    end
    RevealBtn.Text = "SCANNING..."
    task.spawn(function()
        local outfit = buildOutfitDataFromCharacter(targetChar)
        if outfit then
            currentScannedOutfit = {
                name = outfit.name,
                scales = outfit.scales,
                items = outfit.items
            }
            for _, item in ipairs(outfit.items) do
                createItemCard(item.category, item.id)
            end
            RevealBtn.Text = "SCAN IDs"
        else
            RevealBtn.Text = "NOT FOUND"
            task.wait(1.5)
            RevealBtn.Text = "SCAN IDs"
        end
    end)
end)

local stealToken = 0
StealBtn.MouseButton1Click:Connect(function()
    DropdownList.Visible = false
    DropdownToggle.Text = "▼"
    local nameQuery = InputBox.Text
    if nameQuery == "" then return end

    stealToken += 1
    local myToken = stealToken

    task.delay(25, function()
        if stealToken == myToken then
            StealBtn.Text = "STEAL FIT"
            StealBtn.BackgroundColor3 = C.Crimson
        end
    end)

    task.spawn(function()
        pcall(function()
            StealBtn.Text = "CHECKING..."
            StealBtn.BackgroundColor3 = C.Ruby

            local targetChar = getCharacterByName(nameQuery)
            if isCelestialSyndicate(targetChar, nameQuery) then
                StealBtn.Text = "ZERO MERCY ✌🏻"
                StealBtn.BackgroundColor3 = C.CrimsonGlow
                task.wait(2.0)
                return
            end

            if not targetChar then
                StealBtn.Text = "NOT FOUND"
                task.wait(1.5)
                return
            end

            local Net = getNetModule()
            if not Net then
                StealBtn.Text = "NO MODULE"
                task.wait(1.5)
                return
            end

            local outfit = buildOutfitDataFromCharacter(targetChar)
            if not outfit then return end

            currentScannedOutfit = {
                name = outfit.name,
                scales = outfit.scales,
                items = outfit.items
            }

            StealBtn.Text = "WIPING..."
            StealBtn.BackgroundColor3 = C.Ember
            sendCleanBaseWithScales(Net, outfit.scales, true)
            task.wait(0.5)

            local faceItems = {}
            local otherItems = {}
            for _, item in ipairs(outfit.items) do
                if item.category == "Face" then
                    table.insert(faceItems, item)
                else
                    table.insert(otherItems, item)
                end
            end

            for idx, item in ipairs(otherItems) do
                if stealToken ~= myToken then return end
                StealBtn.Text = "STEAL (" .. idx .. "/" .. #outfit.items .. ")"
                wearSingleItem(Net, item.id, item.category)
                task.wait(0.25)
            end

            pcall(function()
                local headColor = outfit.desc.HeadColor
                Net.send("skin_tone", headColor.R, headColor.G, headColor.B)
            end)
            task.wait(0.2)

            for idx, f in ipairs(faceItems) do
                if stealToken ~= myToken then return end
                StealBtn.Text = "FACE (" .. idx .. "/" .. #faceItems .. ")"
                wearSingleItem(Net, f.id, f.category)
                task.wait(0.25)
            end

            StealBtn.Text = "STOLEN 😎"
            StealBtn.BackgroundColor3 = C.Emerald
            task.wait(1.0)
        end)

        if stealToken == myToken then
            StealBtn.Text = "STEAL FIT"
            StealBtn.BackgroundColor3 = C.Crimson
        end
    end)
end)

loadStorage()
renderSavedPanel()
