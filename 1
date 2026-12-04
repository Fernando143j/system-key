local Library = {
    Flags = {},
    Theme = {
        MainBG = Color3.fromRGB(25, 25, 25),
        Border = Color3.fromRGB(45, 45, 45),
        Accent = Color3.fromRGB(40, 100, 255),
        Text = Color3.fromRGB(210, 210, 210),
        DarkBG = Color3.fromRGB(20, 20, 20),
        ItemBG = Color3.fromRGB(30, 30, 30)
    },
    Watermark = nil,
    KeybindList = nil
}

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local TextService = game:GetService("TextService")

local TargetParent
local success = pcall(function() TargetParent = gethui and gethui() or game:GetService("CoreGui") end)
if not success or not TargetParent then
    TargetParent = Players.LocalPlayer:WaitForChild("PlayerGui")
end

local isMobile = UIS.TouchEnabled and not UIS.MouseEnabled
local ActiveDropdown = nil

for _, v in pairs(TargetParent:GetChildren()) do
    if v.Name == "BymaxUILib" then v:Destroy() end
end

-- ==============================================================================
-- RESPONSIVE CORE
-- ==============================================================================
local function GetViewport()
    local cam = workspace.CurrentCamera
    local vp = cam and cam.ViewportSize or Vector2.new(1280, 720)
    if vp.X < 64 or vp.Y < 64 then vp = Vector2.new(1280, 720) end
    return vp
end

local function FitScale(baseW, baseH, margin, minScale, maxScale)
    local vp = GetViewport()
    local s = math.min((vp.X - margin) / baseW, (vp.Y - margin) / baseH)
    return math.clamp(s, minScale or 0.5, maxScale or 1)
end

-- ==============================================================================
-- SMOOTH NOTIFICATION SYSTEM
-- ==============================================================================
local NotifGui = Instance.new("ScreenGui")
NotifGui.Name = "BymaxNotif"
NotifGui.Parent = TargetParent
NotifGui.ZIndexBehavior = Enum.ZIndexBehavior.Global
NotifGui.IgnoreGuiInset = true
NotifGui.ResetOnSpawn = false

local NotifLayout = Instance.new("Frame")
NotifLayout.BackgroundTransparency = 1
NotifLayout.Parent = NotifGui

local UIListLayoutNotif = Instance.new("UIListLayout")
UIListLayoutNotif.SortOrder = Enum.SortOrder.LayoutOrder
UIListLayoutNotif.VerticalAlignment = Enum.VerticalAlignment.Bottom
UIListLayoutNotif.Padding = UDim.new(0, 10)
UIListLayoutNotif.Parent = NotifLayout

local function UpdateNotifLayout()
    local vp = GetViewport()
    local w = math.clamp(vp.X * 0.55, 190, 250)
    NotifLayout.Size = UDim2.new(0, w, 1, -20)
    NotifLayout.Position = UDim2.new(1, -(w + 10), 0, 10)
end
UpdateNotifLayout()

function Library:Notify(title, text, duration)
    duration = duration or 4

    local NWrapper = Instance.new("Frame")
    NWrapper.Size = UDim2.new(1, 0, 0, 65)
    NWrapper.BackgroundTransparency = 1
    NWrapper.Parent = NotifLayout

    local NContainer = Instance.new("Frame")
    NContainer.Size = UDim2.new(1, 0, 1, 0)
    NContainer.BackgroundColor3 = Library.Theme.DarkBG
    NContainer.BorderSizePixel = 0
    NContainer.Position = UDim2.new(1, 300, 0, 0)
    NContainer.Parent = NWrapper
    Instance.new("UIStroke", NContainer).Color = Library.Theme.Border

    local NTopLine = Instance.new("Frame")
    NTopLine.Size = UDim2.new(1, 0, 0, 2)
    NTopLine.BackgroundColor3 = Library.Theme.Accent
    NTopLine.BorderSizePixel = 0
    NTopLine.Parent = NContainer

    local NTitle = Instance.new("TextLabel")
    NTitle.Size = UDim2.new(1, -30, 0, 20)
    NTitle.Position = UDim2.new(0, 10, 0, 5)
    NTitle.BackgroundTransparency = 1
    NTitle.Text = title
    NTitle.TextColor3 = Library.Theme.Accent
    NTitle.Font = Enum.Font.Code
    NTitle.TextSize = 13
    NTitle.TextXAlignment = Enum.TextXAlignment.Left
    NTitle.Parent = NContainer

    local CloseBtn = Instance.new("TextButton")
    CloseBtn.Size = UDim2.new(0, 20, 0, 20)
    CloseBtn.Position = UDim2.new(1, -25, 0, 5)
    CloseBtn.BackgroundTransparency = 1
    CloseBtn.Text = "X"
    CloseBtn.TextColor3 = Color3.fromRGB(200, 50, 50)
    CloseBtn.Font = Enum.Font.Code
    CloseBtn.TextSize = 14
    CloseBtn.Parent = NContainer

    local NText = Instance.new("TextLabel")
    NText.Size = UDim2.new(1, -20, 0, 35)
    NText.Position = UDim2.new(0, 10, 0, 25)
    NText.BackgroundTransparency = 1
    NText.Text = text
    NText.TextColor3 = Library.Theme.Text
    NText.Font = Enum.Font.Code
    NText.TextSize = 12
    NText.TextXAlignment = Enum.TextXAlignment.Left
    NText.TextYAlignment = Enum.TextYAlignment.Top
    NText.TextWrapped = true
    NText.Parent = NContainer

    local TweenIn = TweenService:Create(NContainer, TweenInfo.new(0.5, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position = UDim2.new(0, 0, 0, 0)})
    TweenIn:Play()

    local closed = false
    local function CloseNotification()
        if closed then return end
        closed = true
        local TweenOut = TweenService:Create(NContainer, TweenInfo.new(0.4, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {Position = UDim2.new(1, 300, 0, 0)})
        TweenOut:Play()
        TweenOut.Completed:Wait()
        NWrapper:Destroy()
    end

    CloseBtn.Activated:Connect(CloseNotification)

    task.spawn(function()
        task.wait(duration)
        CloseNotification()
    end)
end

-- ==============================================================================
-- MAIN LIBRARY CORE
-- ==============================================================================
function Library:CreateWindow(title, wmText, options)
    options = options or {}
    local WindowData = {}
    WindowData.MenuBind = Enum.KeyCode.RightShift
    WindowData.Tabs = {}

    local ScreenGui = Instance.new("ScreenGui")
    ScreenGui.Name = "BymaxUILib"
    ScreenGui.Parent = TargetParent
    ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Global
    ScreenGui.IgnoreGuiInset = true
    ScreenGui.ResetOnSpawn = false

    function WindowData:Unload()
        ScreenGui:Destroy()
        if NotifGui then NotifGui:Destroy() end
    end

    local BASE_W = isMobile and 380 or 520
    local BASE_H = isMobile and 300 or 480
    local MARGIN = isMobile and 40 or 90

    local MainFrame = Instance.new("Frame")
    MainFrame.Size = UDim2.fromOffset(BASE_W, BASE_H)
    MainFrame.AnchorPoint = Vector2.new(0.5, 0.5)
    MainFrame.Position = UDim2.fromScale(0.5, 0.5)
    MainFrame.BackgroundColor3 = Library.Theme.MainBG
    MainFrame.BorderSizePixel = 0
    MainFrame.ClipsDescendants = false
    MainFrame.Active = true
    MainFrame.Draggable = true
    MainFrame.Parent = ScreenGui
    Instance.new("UIStroke", MainFrame).Color = Library.Theme.Border

    local MainScale = Instance.new("UIScale")
    MainScale.Parent = MainFrame

    local isMinimized = false
    local baseScale = 1

    local function ClampToScreen()
        if not MainFrame.Visible then return end
        local vp = GetViewport()
        local pos, size = MainFrame.AbsolutePosition, MainFrame.AbsoluteSize
        local pad = 6
        local maxX = math.max(pad, vp.X - size.X - pad)
        local maxY = math.max(pad, vp.Y - size.Y - pad)
        local nx = math.clamp(pos.X, pad, maxX)
        local ny = math.clamp(pos.Y, pad, maxY)
        if math.abs(nx - pos.X) > 0.5 or math.abs(ny - pos.Y) > 0.5 then
            MainFrame.Position = UDim2.new(
                MainFrame.Position.X.Scale,
                MainFrame.Position.X.Offset + (nx - pos.X),
                MainFrame.Position.Y.Scale,
                MainFrame.Position.Y.Offset + (ny - pos.Y)
            )
        end
    end

    local function FitWindow()
        baseScale = FitScale(BASE_W, BASE_H, MARGIN, 0.5, 1)
        if not isMinimized then
            MainScale.Scale = baseScale
        end
        ClampToScreen()
    end

    FitWindow()

    local viewportConn
    local function BindCamera()
        if viewportConn then viewportConn:Disconnect() end
        local cam = workspace.CurrentCamera
        if not cam then return end
        viewportConn = cam:GetPropertyChangedSignal("ViewportSize"):Connect(function()
            UpdateNotifLayout()
            FitWindow()
        end)
    end
    BindCamera()
    workspace:GetPropertyChangedSignal("CurrentCamera"):Connect(function()
        BindCamera()
        FitWindow()
    end)

    local clampAccum = 0
    RunService.Heartbeat:Connect(function(dt)
        if not ScreenGui.Parent then return end
        clampAccum = clampAccum + dt
        if clampAccum < 0.1 then return end
        clampAccum = 0
        ClampToScreen()
    end)

    if isMobile then
        local MobileToggleBtn = Instance.new("TextButton")
        MobileToggleBtn.Name = "MobileToggle"
        MobileToggleBtn.Size = UDim2.new(0, 50, 0, 50)
        MobileToggleBtn.Position = UDim2.new(1, -70, 0, 15)
        MobileToggleBtn.BackgroundColor3 = Library.Theme.DarkBG
        MobileToggleBtn.TextColor3 = Library.Theme.Accent
        MobileToggleBtn.Font = Enum.Font.Code
        MobileToggleBtn.TextSize = 13
        MobileToggleBtn.Text = "MENU"
        MobileToggleBtn.Active = true
        MobileToggleBtn.Draggable = true
        MobileToggleBtn.Parent = ScreenGui
        Instance.new("UICorner", MobileToggleBtn).CornerRadius = UDim.new(0, 8)
        Instance.new("UIStroke", MobileToggleBtn).Color = Library.Theme.Border

        MobileToggleBtn.MouseButton1Click:Connect(function()
            WindowData:Toggle()
        end)
    else
        UIS.InputBegan:Connect(function(input, gameProcessed)
            if not gameProcessed and input.KeyCode == WindowData.MenuBind then
                WindowData:Toggle()
            end
        end)
    end

    local WatermarkBG = Instance.new("Frame")
    WatermarkBG.AutomaticSize = Enum.AutomaticSize.X
    WatermarkBG.Size = UDim2.new(0, 0, 0, 20)
    WatermarkBG.Position = UDim2.new(0, 15, 0, tonumber(options.WatermarkY) or 15)
    WatermarkBG.BackgroundColor3 = Library.Theme.DarkBG
    WatermarkBG.BorderSizePixel = 0
    WatermarkBG.Active = true
    WatermarkBG.Draggable = true
    WatermarkBG.Parent = ScreenGui
    Library.Watermark = WatermarkBG
    Instance.new("UIStroke", WatermarkBG).Color = Library.Theme.Border

    local WMTopLine = Instance.new("Frame")
    WMTopLine.Size = UDim2.new(1, 0, 0, 1)
    WMTopLine.BackgroundColor3 = Library.Theme.Accent
    WMTopLine.BorderSizePixel = 0
    WMTopLine.Parent = WatermarkBG

    local WMTextLabel = Instance.new("TextLabel")
    WMTextLabel.AutomaticSize = Enum.AutomaticSize.X
    WMTextLabel.Size = UDim2.new(0, 0, 1, 0)
    WMTextLabel.BackgroundTransparency = 1
    WMTextLabel.Text = wmText or "Bymax UI"
    WMTextLabel.TextColor3 = Library.Theme.Text
    WMTextLabel.Font = Enum.Font.Code
    WMTextLabel.TextSize = 12
    WMTextLabel.Parent = WatermarkBG

    local WMPadding = Instance.new("UIPadding")
    WMPadding.PaddingLeft = UDim.new(0, 6)
    WMPadding.PaddingRight = UDim.new(0, 6)
    WMPadding.Parent = WMTextLabel

    local frames = 0
    RunService.RenderStepped:Connect(function() frames = frames + 1 end)
    task.spawn(function()
        local baseText = wmText or "Bymax UI"
        while task.wait(1) do
            if not ScreenGui.Parent then break end
            local timeStr = os.date("%H:%M:%S")
            WMTextLabel.Text = string.format("%s | %s | %d FPS", baseText, timeStr, frames)
            frames = 0
        end
    end)

    local KeybindListBG = Instance.new("Frame")
    KeybindListBG.Size = UDim2.new(0, 200, 0, 0)
    KeybindListBG.Position = UDim2.new(0, 15, 0.4, 0)
    KeybindListBG.BackgroundColor3 = Library.Theme.DarkBG
    KeybindListBG.BorderSizePixel = 0
    KeybindListBG.AutomaticSize = Enum.AutomaticSize.Y
    KeybindListBG.Active = true
    KeybindListBG.Draggable = true
    KeybindListBG.Visible = not isMobile
    KeybindListBG.Parent = ScreenGui
    Library.KeybindList = KeybindListBG
    Instance.new("UIStroke", KeybindListBG).Color = Library.Theme.Border

    local KLTopLine = Instance.new("Frame")
    KLTopLine.Size = UDim2.new(1, 0, 0, 2)
    KLTopLine.BackgroundColor3 = Library.Theme.Accent
    KLTopLine.BorderSizePixel = 0
    KLTopLine.Parent = KeybindListBG

    local KLTitle = Instance.new("TextLabel")
    KLTitle.Size = UDim2.new(1, 0, 0, 22)
    KLTitle.Position = UDim2.new(0, 0, 0, 2)
    KLTitle.BackgroundTransparency = 1
    KLTitle.Text = "Keybinds"
    KLTitle.TextColor3 = Library.Theme.Text
    KLTitle.Font = Enum.Font.Code
    KLTitle.TextSize = 12
    KLTitle.Parent = KeybindListBG

    local KLDivider = Instance.new("Frame")
    KLDivider.Size = UDim2.new(1, 0, 0, 1)
    KLDivider.Position = UDim2.new(0, 0, 0, 24)
    KLDivider.BackgroundColor3 = Library.Theme.Border
    KLDivider.BorderSizePixel = 0
    KLDivider.Parent = KeybindListBG

    local KLContainer = Instance.new("Frame")
    KLContainer.Size = UDim2.new(1, 0, 0, 0)
    KLContainer.Position = UDim2.new(0, 0, 0, 25)
    KLContainer.BackgroundTransparency = 1
    KLContainer.AutomaticSize = Enum.AutomaticSize.Y
    KLContainer.Parent = KeybindListBG

    local KLLayout = Instance.new("UIListLayout")
    KLLayout.SortOrder = Enum.SortOrder.LayoutOrder
    KLLayout.Padding = UDim.new(0, 2)
    KLLayout.Parent = KLContainer

    local KLPadding = Instance.new("UIPadding")
    KLPadding.PaddingTop = UDim.new(0, 6)
    KLPadding.PaddingBottom = UDim.new(0, 6)
    KLPadding.PaddingLeft = UDim.new(0, 8)
    KLPadding.PaddingRight = UDim.new(0, 8)
    KLPadding.Parent = KLContainer

    local activeKeybinds = {}
    local function UpdateKeybindList(name, key, state)
        if isMobile then return end
        if not key or key == "" then return end
        if not activeKeybinds[name] then
            local item = Instance.new("TextLabel")
            item.Size = UDim2.new(1, 0, 0, 14)
            item.BackgroundTransparency = 1
            item.Font = Enum.Font.Code
            item.TextSize = 11
            item.TextXAlignment = Enum.TextXAlignment.Left
            item.Parent = KLContainer
            activeKeybinds[name] = item
        end
        activeKeybinds[name].Text = string.format("[%s] %s", key, name)
        activeKeybinds[name].TextColor3 = state and Library.Theme.Accent or Color3.fromRGB(110, 110, 110)
    end

    local TitleBar = Instance.new("Frame")
    TitleBar.Size = UDim2.new(1, 0, 0, 25)
    TitleBar.BackgroundColor3 = Library.Theme.MainBG
    TitleBar.BorderSizePixel = 0
    TitleBar.Parent = MainFrame

    local TitleText = Instance.new("TextLabel")
    TitleText.Size = UDim2.new(1, -10, 1, 0)
    TitleText.Position = UDim2.new(0, 10, 0, 0)
    TitleText.BackgroundTransparency = 1
    TitleText.Text = title
    TitleText.TextColor3 = Library.Theme.Text
    TitleText.Font = Enum.Font.Code
    TitleText.TextSize = 12
    TitleText.TextXAlignment = Enum.TextXAlignment.Left
    TitleText.TextTruncate = Enum.TextTruncate.AtEnd
    TitleText.Parent = TitleBar

    -- ==========================================================================
    -- HEADER: avatar circular al centro + link a la derecha
    -- ==========================================================================
    local Header = {
        Padding = 12,                                  -- px entre el link y el borde
        AvatarRatio = 0.80,                            -- fraccion de la altura de la barra
        Avatar = true,
        UserId = Players.LocalPlayer.UserId,
        DiscordText = nil,
        DiscordUrl = nil
    }

    local HeaderAvatar = Instance.new("ImageLabel")
    HeaderAvatar.Name = "HeaderAvatar"
    HeaderAvatar.AnchorPoint = Vector2.new(0.5, 0.5)
    HeaderAvatar.Position = UDim2.new(0.5, 0, 0.5, 0)
    HeaderAvatar.Size = UDim2.fromOffset(20, 20)
    HeaderAvatar.BackgroundColor3 = Library.Theme.ItemBG
    HeaderAvatar.BorderSizePixel = 0
    HeaderAvatar.Image = string.format("rbxthumb://type=AvatarHeadShot&id=%d&w=150&h=150", Header.UserId)
    HeaderAvatar.ScaleType = Enum.ScaleType.Crop
    HeaderAvatar.ZIndex = 4
    HeaderAvatar.Parent = TitleBar
    Instance.new("UICorner", HeaderAvatar).CornerRadius = UDim.new(1, 0)
    local HeaderAvatarStroke = Instance.new("UIStroke", HeaderAvatar)
    HeaderAvatarStroke.Color = Library.Theme.Accent
    HeaderAvatarStroke.Thickness = 1

    local HeaderLink = Instance.new("TextButton")
    HeaderLink.Name = "HeaderLink"
    HeaderLink.AnchorPoint = Vector2.new(1, 0.5)
    HeaderLink.Position = UDim2.new(1, -Header.Padding, 0.5, 0)
    HeaderLink.Size = UDim2.new(0, 0, 1, 0)
    HeaderLink.AutomaticSize = Enum.AutomaticSize.X
    HeaderLink.BackgroundTransparency = 1
    HeaderLink.AutoButtonColor = false
    HeaderLink.Text = ""
    HeaderLink.TextColor3 = Library.Theme.Text
    HeaderLink.Font = Enum.Font.Code
    HeaderLink.TextSize = 12
    HeaderLink.TextXAlignment = Enum.TextXAlignment.Right
    HeaderLink.TextTruncate = Enum.TextTruncate.AtEnd
    HeaderLink.Visible = false
    HeaderLink.ZIndex = 3
    HeaderLink.Parent = TitleBar

    local HeaderLinkPad = Instance.new("UIPadding")
    HeaderLinkPad.PaddingLeft = UDim.new(0, 10)
    HeaderLinkPad.Parent = HeaderLink

    local function HeaderAvatarSize()
        local design = TitleBar.Size.Y.Offset
        if design > 0 and TitleBar.Size.Y.Scale == 0 then
            return math.max(10, math.floor(design * Header.AvatarRatio))
        end
        local h = TitleBar.AbsoluteSize.Y
        if h > 0 then return math.max(10, math.floor(h * Header.AvatarRatio)) end
        return 20
    end

    local function FitHeader()
        local d = HeaderAvatarSize()
        HeaderAvatar.Size = UDim2.fromOffset(d, d)
        HeaderAvatar.Visible = Header.Avatar and true or false

        local barW = TitleBar.AbsoluteSize.X
        if barW <= 0 then barW = 520 end

        local linkW = 0
        if HeaderLink.Visible and Header.DiscordText then
            linkW = HeaderLink.AbsoluteSize.X
            if linkW <= 0 then linkW = (#Header.DiscordText * 8) + 20 end
        end

        local avW = HeaderAvatar.Visible and d or 0
        local leftLimit = (avW > 0) and ((barW * 0.5) - (avW * 0.5) - 8) or barW
        local rightLimit = barW - Header.Padding - linkW - 8
        local w = math.max(30, math.min(leftLimit, rightLimit) - 10)
        TitleText.Size = UDim2.new(0, w, 1, 0)
    end

    local RefreshOpenIcon -- forward: lo define el bloque del boton flotante

    function WindowData:SetDiscord(text, url)
        Header.DiscordText = text
        Header.DiscordUrl = url or text
        HeaderLink.Text = text or ""
        HeaderLink.Visible = text ~= nil
        FitHeader()
        return WindowData
    end

    function WindowData:SetAvatar(userId)
        if userId == false then
            Header.Avatar = false
        else
            Header.Avatar = true
            Header.UserId = tonumber(userId) or Players.LocalPlayer.UserId
            HeaderAvatar.Image = string.format("rbxthumb://type=AvatarHeadShot&id=%d&w=150&h=150", Header.UserId)
        end
        FitHeader()
        if RefreshOpenIcon then RefreshOpenIcon() end
        return WindowData
    end

    HeaderLink.MouseEnter:Connect(function()
        HeaderLink.TextColor3 = Library.Theme.Accent:Lerp(Color3.new(1, 1, 1), 0.35)
    end)
    HeaderLink.MouseLeave:Connect(function()
        HeaderLink.TextColor3 = Library.Theme.Text
    end)
    HeaderLink.Activated:Connect(function()
        if not Header.DiscordUrl then return end
        local ok = pcall(function() setclipboard(Header.DiscordUrl) end)
        if Library.Notify then
            Library:Notify("Discord", ok and ("Copiado: " .. Header.DiscordUrl) or Header.DiscordUrl, 3)
        end
    end)

    HeaderLink:GetPropertyChangedSignal("AbsoluteSize"):Connect(FitHeader)
    TitleBar:GetPropertyChangedSignal("AbsoluteSize"):Connect(FitHeader)
    task.defer(FitHeader)

    -- ==========================================================================
    -- MINIMIZE + BOTON FLOTANTE (estilo windows ui)
    -- ==========================================================================
    local MinBtn = Instance.new("TextButton")
    MinBtn.Name = "MinimizeButton"
    MinBtn.AnchorPoint = Vector2.new(1, 0.5)
    MinBtn.Position = UDim2.new(1, -Header.Padding, 0, 42)
    MinBtn.Size = UDim2.fromOffset(22, 22)
    MinBtn.BackgroundColor3 = Library.Theme.ItemBG
    MinBtn.BorderSizePixel = 0
    MinBtn.AutoButtonColor = false
    MinBtn.Text = ""
    MinBtn.ZIndex = 3
    MinBtn.Parent = MainFrame
    Instance.new("UICorner", MinBtn).CornerRadius = UDim.new(0, 6)
    local MinStroke = Instance.new("UIStroke", MinBtn)
    MinStroke.Color = Library.Theme.Border

    local MinGlyph = Instance.new("Frame")
    MinGlyph.AnchorPoint = Vector2.new(0.5, 0.5)
    MinGlyph.Position = UDim2.new(0.5, 0, 0.5, 0)
    MinGlyph.Size = UDim2.fromOffset(10, 2)
    MinGlyph.BackgroundColor3 = Library.Theme.Text
    MinGlyph.BorderSizePixel = 0
    MinGlyph.ZIndex = 4
    MinGlyph.Parent = MinBtn

    MinBtn.MouseEnter:Connect(function()
        MinStroke.Color = Library.Theme.Accent
        MinGlyph.BackgroundColor3 = Library.Theme.Accent
    end)
    MinBtn.MouseLeave:Connect(function()
        MinStroke.Color = Library.Theme.Border
        MinGlyph.BackgroundColor3 = Library.Theme.Text
    end)

    local OpenButton = Instance.new("TextButton")
    OpenButton.Name = "OpenButton"
    OpenButton.AnchorPoint = Vector2.new(0.5, 1)
    OpenButton.Position = UDim2.new(0.5, 0, 1, -40)
    OpenButton.Size = UDim2.fromOffset(150, 36)
    OpenButton.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    OpenButton.BorderSizePixel = 0
    OpenButton.AutoButtonColor = false
    OpenButton.Text = ""                       -- el nombre va en su propio label, no en el boton
    OpenButton.Visible = false
    OpenButton.Active = true
    OpenButton.Draggable = true
    OpenButton.ZIndex = 10
    OpenButton.Parent = ScreenGui
    Instance.new("UICorner", OpenButton).CornerRadius = UDim.new(1, 0)
    local OpenStroke = Instance.new("UIStroke", OpenButton)
    OpenStroke.Color = Library.Theme.Accent
    OpenStroke.Thickness = 1

    -- medidas del pill: foto a la izquierda, nombre aparte. sin UIPadding,
    -- porque UIPadding tambien desplaza a los hijos y montaba la foto sobre el texto
    local OPEN_ICON_PAD   = 9                          -- margen izquierdo
    local OPEN_ICON_SIZE  = 22                         -- diametro de la foto
    local OPEN_GAP        = 14                         -- aire entre foto y nombre
    local OPEN_RIGHT_PAD  = 18                         -- margen derecho
    local OPEN_TEXT_LEFT  = OPEN_ICON_PAD + OPEN_ICON_SIZE + OPEN_GAP

    local OpenIcon = Instance.new("ImageLabel")
    OpenIcon.Name = "Icon"
    OpenIcon.AnchorPoint = Vector2.new(0, 0.5)
    OpenIcon.Position = UDim2.new(0, OPEN_ICON_PAD, 0.5, 0)
    OpenIcon.Size = UDim2.fromOffset(OPEN_ICON_SIZE, OPEN_ICON_SIZE)
    OpenIcon.BackgroundColor3 = Library.Theme.ItemBG
    OpenIcon.Image = string.format("rbxthumb://type=AvatarHeadShot&id=%d&w=150&h=150", Header.UserId)
    OpenIcon.ScaleType = Enum.ScaleType.Crop
    OpenIcon.ZIndex = 11
    OpenIcon.Parent = OpenButton
    Instance.new("UICorner", OpenIcon).CornerRadius = UDim.new(1, 0)
    local OpenIconStroke = Instance.new("UIStroke", OpenIcon)
    OpenIconStroke.Color = Library.Theme.Accent

    local OpenName = Instance.new("TextLabel")
    OpenName.Name = "Name"
    OpenName.Position = UDim2.new(0, OPEN_TEXT_LEFT, 0, 0)
    OpenName.Size = UDim2.new(1, -(OPEN_TEXT_LEFT + OPEN_RIGHT_PAD), 1, 0)
    OpenName.BackgroundTransparency = 1
    OpenName.Text = tostring(options.OpenText or title)
    OpenName.TextColor3 = Library.Theme.Text
    OpenName.Font = Enum.Font.Code
    OpenName.TextSize = 13
    OpenName.TextXAlignment = Enum.TextXAlignment.Left
    OpenName.TextTruncate = Enum.TextTruncate.AtEnd
    OpenName.ZIndex = 11
    OpenName.Parent = OpenButton

    local OpenScale = Instance.new("UIScale")
    OpenScale.Parent = OpenButton
    OpenScale.Scale = 0.6

    local function UpdateOpenSize()
        local ok, bounds = pcall(function()
            return TextService:GetTextSize(OpenName.Text, OpenName.TextSize, OpenName.Font, Vector2.new(1000, 100))
        end)
        local textW = math.ceil((ok and bounds and bounds.X) or (#OpenName.Text * 7))
        OpenName.Size = UDim2.fromOffset(textW + 6, 36)
        OpenButton.Size = UDim2.fromOffset(textW + 6 + OPEN_TEXT_LEFT + OPEN_RIGHT_PAD, 36)
    end
    UpdateOpenSize()

    RefreshOpenIcon = function()
        OpenIcon.Image = string.format("rbxthumb://type=AvatarHeadShot&id=%d&w=150&h=150", Header.UserId)
    end

    function WindowData:SetOpenText(text)
        OpenName.Text = tostring(text or title)
        UpdateOpenSize()
        return WindowData
    end

    -- fade helper: guarda las transparencias para poder volver exacto
    local function CaptureVisuals()
        local list = {}
        for _, obj in ipairs(MainFrame:GetDescendants()) do
            if obj:IsA("GuiObject") then
                local rec = { obj = obj, bg = obj.BackgroundTransparency }
                if obj:IsA("TextLabel") or obj:IsA("TextButton") or obj:IsA("TextBox") then
                    rec.text = obj.TextTransparency
                end
                if obj:IsA("TextLabel") or obj:IsA("TextButton") then
                    rec.stroke = obj.TextStrokeTransparency
                end
                if obj:IsA("ImageLabel") or obj:IsA("ImageButton") then
                    rec.img = obj.ImageTransparency
                end
                list[#list + 1] = rec
            elseif obj:IsA("UIStroke") then
                list[#list + 1] = { obj = obj, ui = obj.Transparency }
            end
        end
        return list
    end

    local function ApplyFade(list, t)
        for _, rec in ipairs(list) do
            if rec.ui then
                rec.obj.Transparency = rec.ui + (1 - rec.ui) * t
            else
                rec.obj.BackgroundTransparency = rec.bg + (1 - rec.bg) * t
                if rec.text then rec.obj.TextTransparency = rec.text + (1 - rec.text) * t end
                if rec.stroke then rec.obj.TextStrokeTransparency = rec.stroke + (1 - rec.stroke) * t end
                if rec.img then rec.obj.ImageTransparency = rec.img + (1 - rec.img) * t end
            end
        end
    end

    local FadeDriver = Instance.new("NumberValue")

    local function FadeTo(list, from, to, duration, style, dir)
        FadeDriver.Value = from
        local conn = FadeDriver:GetPropertyChangedSignal("Value"):Connect(function()
            ApplyFade(list, FadeDriver.Value)
        end)
        local tw = TweenService:Create(FadeDriver, TweenInfo.new(duration, style, dir), { Value = to })
        tw:Play()
        tw.Completed:Wait()
        conn:Disconnect()
        ApplyFade(list, to)
    end

    local function ShowOpenButton()
        local vp = GetViewport()
        if OpenButton.AbsolutePosition.Y > vp.Y - 10 then
            OpenButton.Position = UDim2.new(0.5, 0, 1, -40)
        end
        OpenButton.Visible = true
        OpenScale.Scale = 0.6
        TweenService:Create(OpenScale, TweenInfo.new(0.28, Enum.EasingStyle.Back, Enum.EasingDirection.Out), { Scale = 1 }):Play()
    end

    local function HideOpenButton()
        local tw = TweenService:Create(OpenScale, TweenInfo.new(0.14, Enum.EasingStyle.Quad, Enum.EasingDirection.In), { Scale = 0.6 })
        tw:Play()
        tw.Completed:Wait()
        OpenButton.Visible = false
    end

    local fadeSnapshot = nil

    function WindowData:Minimize()
        if isMinimized then return end
        if not MainFrame.Visible then return end
        isMinimized = true
        local list = CaptureVisuals()
        fadeSnapshot = list
        task.spawn(function()
            TweenService:Create(MainScale, TweenInfo.new(0.16, Enum.EasingStyle.Quad, Enum.EasingDirection.In), { Scale = MainScale.Scale * 0.9 }):Play()
            FadeTo(list, 0, 1, 0.16, Enum.EasingStyle.Quad, Enum.EasingDirection.In)
            MainFrame.Visible = false
            MainScale.Scale = baseScale
            ApplyFade(list, 0)
            ShowOpenButton()
        end)
    end

    function WindowData:Restore()
        if not isMinimized then
            MainFrame.Visible = true
            return
        end
        isMinimized = false
        local list = fadeSnapshot or CaptureVisuals()
        MainFrame.Visible = true
        ApplyFade(list, 1)
        MainScale.Scale = baseScale * 0.9
        task.spawn(function()
            HideOpenButton()
            TweenService:Create(MainScale, TweenInfo.new(0.24, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), { Scale = baseScale }):Play()
            FadeTo(list, 1, 0, 0.24, Enum.EasingStyle.Quart, Enum.EasingDirection.Out)
            ClampToScreen()
        end)
    end

    function WindowData:Toggle()
        if isMinimized then
            WindowData:Restore()
        else
            WindowData:Minimize()
        end
    end

    MinBtn.Activated:Connect(function() WindowData:Minimize() end)

    -- el pill se puede arrastrar: solo cuenta el movimiento mientras esta apretado
    local pressing = false
    local dragMoved = 0
    local lastOpen = 0

    OpenButton.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            pressing = true
            dragMoved = 0
        end
    end)
    OpenButton.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            pressing = false
        end
    end)
    OpenButton.InputChanged:Connect(function(input)
        if not pressing then return end
        if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
            dragMoved = dragMoved + input.Delta.Magnitude
        end
    end)

    local function TryOpen()
        local moved = dragMoved
        dragMoved = 0
        pressing = false
        if moved > 8 then return end
        local now = os.clock()
        if now - lastOpen < 0.3 then return end
        lastOpen = now
        WindowData:Restore()
    end

    OpenButton.Activated:Connect(TryOpen)
    OpenButton.MouseButton1Click:Connect(TryOpen)

    -- el boton flotante tampoco se sale de la pantalla al arrastrarlo
    local openClampAccum = 0
    RunService.Heartbeat:Connect(function(dt)
        if not OpenButton.Visible then return end
        openClampAccum = openClampAccum + dt
        if openClampAccum < 0.1 then return end
        openClampAccum = 0
        local vp = GetViewport()
        local pos, size = OpenButton.AbsolutePosition, OpenButton.AbsoluteSize
        local pad = 4
        local nx = math.clamp(pos.X, pad, math.max(pad, vp.X - size.X - pad))
        local ny = math.clamp(pos.Y, pad, math.max(pad, vp.Y - size.Y - pad))
        if math.abs(nx - pos.X) > 0.5 or math.abs(ny - pos.Y) > 0.5 then
            OpenButton.Position = UDim2.new(
                OpenButton.Position.X.Scale,
                OpenButton.Position.X.Offset + (nx - pos.X),
                OpenButton.Position.Y.Scale,
                OpenButton.Position.Y.Offset + (ny - pos.Y)
            )
        end
    end)

    local TabBar = Instance.new("ScrollingFrame")
    TabBar.Size = UDim2.new(1, -46, 0, 25)
    TabBar.Position = UDim2.new(0, 10, 0, 30)
    TabBar.BackgroundTransparency = 1
    TabBar.BorderSizePixel = 0
    TabBar.ScrollBarThickness = 0
    TabBar.ScrollBarImageTransparency = 1
    TabBar.ScrollingDirection = Enum.ScrollingDirection.X
    TabBar.CanvasSize = UDim2.new(0, 0, 0, 0)
    TabBar.AutomaticCanvasSize = Enum.AutomaticSize.X
    TabBar.Parent = MainFrame

    local TabLayout = Instance.new("UIListLayout")
    TabLayout.FillDirection = Enum.FillDirection.Horizontal
    TabLayout.SortOrder = Enum.SortOrder.LayoutOrder
    TabLayout.Padding = UDim.new(0, 15)
    TabLayout.Parent = TabBar

    local ContentArea = Instance.new("Frame")
    ContentArea.Size = UDim2.new(1, -20, 1, -70)
    ContentArea.Position = UDim2.new(0, 10, 0, 60)
    ContentArea.BackgroundColor3 = Library.Theme.DarkBG
    ContentArea.BorderSizePixel = 0
    ContentArea.ClipsDescendants = true
    ContentArea.Parent = MainFrame
    Instance.new("UIStroke", ContentArea).Color = Library.Theme.Border

    function WindowData:CreateTab(tabName)
        local TabData = {}

        local TabBtn = Instance.new("TextButton")
        TabBtn.Size = UDim2.new(0, 0, 1, 0)
        TabBtn.AutomaticSize = Enum.AutomaticSize.X
        TabBtn.BackgroundTransparency = 1
        TabBtn.Text = tabName
        TabBtn.TextColor3 = (#self.Tabs == 0) and Library.Theme.Text or Color3.fromRGB(130, 130, 130)
        TabBtn.Font = Enum.Font.Code
        TabBtn.TextSize = 13
        TabBtn.Parent = TabBar

        local TabIndicator = Instance.new("Frame")
        TabIndicator.Size = UDim2.new(1, 0, 0, 2)
        TabIndicator.Position = UDim2.new(0, 0, 1, -2)
        TabIndicator.BackgroundColor3 = Library.Theme.Accent
        TabIndicator.BorderSizePixel = 0
        TabIndicator.Visible = (#self.Tabs == 0)
        TabIndicator.Parent = TabBtn

        local Page = Instance.new("ScrollingFrame")
        Page.Size = UDim2.new(1, -10, 1, -10)
        Page.Position = UDim2.new(0, 5, 0, 5)
        Page.BackgroundTransparency = 1
        Page.BorderSizePixel = 0
        Page.ScrollBarThickness = 2
        Page.CanvasSize = UDim2.new(0, 0, 0, 0)
        Page.Visible = (#self.Tabs == 0)
        Page.Parent = ContentArea

        local LeftColumn = Instance.new("Frame")
        LeftColumn.Size = UDim2.new(0.48, 0, 1, 0)
        LeftColumn.Position = UDim2.new(0.01, 0, 0, 10)
        LeftColumn.BackgroundTransparency = 1
        LeftColumn.Parent = Page

        local LeftLayout = Instance.new("UIListLayout")
        LeftLayout.SortOrder = Enum.SortOrder.LayoutOrder
        LeftLayout.Padding = UDim.new(0, 12)
        LeftLayout.Parent = LeftColumn

        local RightColumn = Instance.new("Frame")
        RightColumn.Size = UDim2.new(0.48, 0, 1, 0)
        RightColumn.Position = UDim2.new(0.51, 0, 0, 10)
        RightColumn.BackgroundTransparency = 1
        RightColumn.Parent = Page

        local RightLayout = Instance.new("UIListLayout")
        RightLayout.SortOrder = Enum.SortOrder.LayoutOrder
        RightLayout.Padding = UDim.new(0, 12)
        RightLayout.Parent = RightColumn

        local function UpdateCanvas()
            local maxY = math.max(LeftLayout.AbsoluteContentSize.Y, RightLayout.AbsoluteContentSize.Y)
            Page.CanvasSize = UDim2.new(0, 0, 0, maxY + 30)
        end
        LeftLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(UpdateCanvas)
        RightLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(UpdateCanvas)

        table.insert(self.Tabs, {Btn = TabBtn, Indicator = TabIndicator, Page = Page})

        TabBtn.MouseButton1Click:Connect(function()
            for _, t in pairs(self.Tabs) do
                t.Page.Visible = false
                t.Btn.TextColor3 = Color3.fromRGB(130, 130, 130)
                t.Indicator.Visible = false
            end
            Page.Visible = true
            TabBtn.TextColor3 = Library.Theme.Text
            TabIndicator.Visible = true
        end)

        function TabData:CreateGroupbox(gbName, side)
            local GBData = {}
            local GroupBox = Instance.new("Frame")
            GroupBox.Size = UDim2.new(1, 0, 0, 0)
            GroupBox.BackgroundColor3 = Library.Theme.DarkBG
            GroupBox.BorderSizePixel = 0
            GroupBox.AutomaticSize = Enum.AutomaticSize.Y
            GroupBox.Parent = (side == "Right") and RightColumn or LeftColumn
            Instance.new("UIStroke", GroupBox).Color = Library.Theme.Border

            local GBLine = Instance.new("Frame")
            GBLine.Size = UDim2.new(1, 0, 0, 1)
            GBLine.BackgroundColor3 = Library.Theme.Accent
            GBLine.BorderSizePixel = 0
            GBLine.Parent = GroupBox

            local TitleCont = Instance.new("Frame")
            TitleCont.AutomaticSize = Enum.AutomaticSize.X
            TitleCont.Size = UDim2.new(0, 0, 0, 14)
            TitleCont.Position = UDim2.new(0, 12, 0, -7)
            TitleCont.BackgroundColor3 = Library.Theme.DarkBG
            TitleCont.BorderSizePixel = 0
            TitleCont.ZIndex = 5
            TitleCont.Parent = GroupBox

            Instance.new("UIPadding", TitleCont).PaddingLeft = UDim.new(0, 4)
            TitleCont.UIPadding.PaddingRight = UDim.new(0, 4)

            local cleanName = gbName
            if #cleanName > 30 then cleanName = cleanName:sub(1, 27) .. "..." end

            local GBTitle = Instance.new("TextLabel")
            GBTitle.Size = UDim2.new(1, 0, 1, 0)
            GBTitle.BackgroundTransparency = 1
            GBTitle.Text = cleanName
            GBTitle.TextColor3 = Library.Theme.Text
            GBTitle.Font = Enum.Font.Code
            GBTitle.TextSize = 12
            GBTitle.TextYAlignment = Enum.TextYAlignment.Center
            GBTitle.ZIndex = 6
            GBTitle.Parent = TitleCont

            local ItemContainer = Instance.new("Frame")
            ItemContainer.Size = UDim2.new(1, 0, 0, 0)
            ItemContainer.Position = UDim2.new(0, 0, 0, 8)
            ItemContainer.BackgroundTransparency = 1
            ItemContainer.AutomaticSize = Enum.AutomaticSize.Y
            ItemContainer.Parent = GroupBox

            Instance.new("UIListLayout", ItemContainer).SortOrder = Enum.SortOrder.LayoutOrder
            ItemContainer.UIListLayout.Padding = UDim.new(0, 6)

            local Padding = Instance.new("UIPadding", ItemContainer)
            Padding.PaddingLeft = UDim.new(0, 10)
            Padding.PaddingRight = UDim.new(0, 10)
            Padding.PaddingBottom = UDim.new(0, 10)
            Padding.PaddingTop = UDim.new(0, 4)

            function GBData:CreateLabel(text)
                local Lbl = Instance.new("TextLabel")
                Lbl.Size = UDim2.new(1, 0, 0, 14)
                Lbl.BackgroundTransparency = 1
                Lbl.Text = text
                Lbl.TextColor3 = Library.Theme.Text
                Lbl.Font = Enum.Font.Code
                Lbl.TextSize = 12
                Lbl.TextXAlignment = Enum.TextXAlignment.Left
                Lbl.TextWrapped = true
                Lbl.Parent = ItemContainer
            end

            function GBData:CreateButton(options)
                local name = options.Name or "Button"
                local callback = options.Callback or function() end

                local Btn = Instance.new("TextButton")
                Btn.Size = UDim2.new(1, 0, 0, 18)
                Btn.BackgroundColor3 = Library.Theme.ItemBG
                Btn.BorderSizePixel = 0
                Btn.Text = name
                Btn.TextColor3 = Library.Theme.Text
                Btn.Font = Enum.Font.Code
                Btn.TextSize = 12
                Btn.Parent = ItemContainer
                Instance.new("UIStroke", Btn).Color = Library.Theme.Border

                Btn.MouseEnter:Connect(function() Btn.TextColor3 = Library.Theme.Accent end)
                Btn.MouseLeave:Connect(function() Btn.TextColor3 = Library.Theme.Text end)
                Btn.Activated:Connect(function() pcall(callback) end)
            end

            function GBData:CreateTextBox(options)
                local name = options.Name or "TextBox"
                local placeholder = options.Placeholder or "Type here..."
                local flag = options.Flag
                local callback = options.Callback or function() end

                local BoxContainer = Instance.new("Frame")
                BoxContainer.Size = UDim2.new(1, 0, 0, 32)
                BoxContainer.BackgroundTransparency = 1
                BoxContainer.Parent = ItemContainer

                local Lbl = Instance.new("TextLabel")
                Lbl.Size = UDim2.new(1, 0, 0, 14)
                Lbl.BackgroundTransparency = 1
                Lbl.Text = name
                Lbl.TextColor3 = Library.Theme.Text
                Lbl.Font = Enum.Font.Code
                Lbl.TextSize = 12
                Lbl.TextXAlignment = Enum.TextXAlignment.Left
                Lbl.Parent = BoxContainer

                local InputBox = Instance.new("TextBox")
                InputBox.Size = UDim2.new(1, 0, 0, 16)
                InputBox.Position = UDim2.new(0, 0, 0, 16)
                InputBox.BackgroundColor3 = Library.Theme.ItemBG
                InputBox.BorderSizePixel = 0
                InputBox.Text = ""
                InputBox.PlaceholderText = placeholder
                InputBox.TextColor3 = Library.Theme.Text
                InputBox.Font = Enum.Font.Code
                InputBox.TextSize = 11
                InputBox.TextXAlignment = Enum.TextXAlignment.Left
                InputBox.Parent = BoxContainer
                Instance.new("UIStroke", InputBox).Color = Library.Theme.Border
                Instance.new("UIPadding", InputBox).PaddingLeft = UDim.new(0, 4)

                if flag then Library.Flags[flag] = { Value = "" } end

                InputBox.FocusLost:Connect(function()
                    if flag then Library.Flags[flag].Value = InputBox.Text end
                    pcall(callback, InputBox.Text)
                end)
            end

            function GBData:CreateToggle(options)
                local name = options.Name or "Toggle"
                local state = options.Default or false
                local bind = options.Keybind
                local isHold = options.Hold or false
                local flag = options.Flag
                local callback = options.Callback or function() end

                local TContainer = Instance.new("Frame")
                TContainer.Size = UDim2.new(1, 0, 0, 14)
                TContainer.BackgroundTransparency = 1
                TContainer.Parent = ItemContainer

                local MainBtn = Instance.new("TextButton")
                MainBtn.Size = (bind and not isMobile) and UDim2.new(1, -40, 1, 0) or UDim2.new(1, 0, 1, 0)
                MainBtn.BackgroundTransparency = 1
                MainBtn.Text = ""
                MainBtn.Parent = TContainer

                local CheckBox = Instance.new("Frame")
                CheckBox.Size = UDim2.new(0, 12, 0, 12)
                CheckBox.Position = UDim2.new(0, 0, 0, 1)
                CheckBox.BackgroundColor3 = state and Library.Theme.Accent or Library.Theme.ItemBG
                CheckBox.BorderSizePixel = 0
                CheckBox.Parent = MainBtn
                Instance.new("UIStroke", CheckBox).Color = Library.Theme.Border

                local Lbl = Instance.new("TextLabel")
                Lbl.Size = UDim2.new(1, -20, 1, 0)
                Lbl.Position = UDim2.new(0, 20, 0, 0)
                Lbl.BackgroundTransparency = 1
                Lbl.Text = name
                Lbl.TextColor3 = Library.Theme.Text
                Lbl.Font = Enum.Font.Code
                Lbl.TextSize = 12
                Lbl.TextXAlignment = Enum.TextXAlignment.Left
                Lbl.Parent = MainBtn

                if flag then Library.Flags[flag] = { Value = state } end

                local function Fire(forceState)
                    if forceState ~= nil then
                        state = forceState
                    else
                        state = not state
                    end
                    if flag then Library.Flags[flag].Value = state end
                    CheckBox.BackgroundColor3 = state and Library.Theme.Accent or Library.Theme.ItemBG
                    if bind then UpdateKeybindList(name, bind, state) end
                    pcall(callback, state)
                end

                if bind then UpdateKeybindList(name, bind, state) end
                if state then pcall(callback, state) end

                MainBtn.Activated:Connect(function()
                    Fire()
                end)

                if bind and not isMobile then
                    local BindBtn = Instance.new("TextButton")
                    BindBtn.Size = UDim2.new(0, 40, 1, 0)
                    BindBtn.Position = UDim2.new(1, -40, 0, 0)
                    BindBtn.BackgroundTransparency = 1
                    BindBtn.Text = "[" .. bind .. "]"
                    BindBtn.TextColor3 = Color3.fromRGB(150, 150, 150)
                    BindBtn.Font = Enum.Font.Code
                    BindBtn.TextSize = 11
                    BindBtn.TextXAlignment = Enum.TextXAlignment.Right
                    BindBtn.Parent = TContainer

                    local isListening = false
                    BindBtn.MouseButton1Click:Connect(function()
                        BindBtn.Text = "[...]"
                        isListening = true
                    end)

                    UIS.InputBegan:Connect(function(input, gameProcessed)
                        if isListening and input.UserInputType == Enum.UserInputType.Keyboard then
                            if input.KeyCode == Enum.KeyCode.Backspace or input.KeyCode == Enum.KeyCode.Escape then
                                bind = nil
                                BindBtn.Text = "[None]"
                            else
                                bind = input.KeyCode.Name
                                BindBtn.Text = "[" .. bind .. "]"
                            end
                            UpdateKeybindList(name, bind, state)
                            isListening = false
                        elseif not gameProcessed and not isListening and bind and input.KeyCode.Name == bind then
                            if isHold then Fire(true) else Fire() end
                        end
                    end)

                    UIS.InputEnded:Connect(function(input, gameProcessed)
                        if not gameProcessed and not isListening and bind and input.KeyCode.Name == bind then
                            if isHold then Fire(false) end
                        end
                    end)
                end
            end

            function GBData:CreateSlider(options)
                local name = options.Name or "Slider"
                local min = options.Min or 0
                local max = options.Max or 100
                local increment = options.Increment or 1
                local current = options.Default or min
                local flag = options.Flag
                local callback = options.Callback or function() end

                local SContainer = Instance.new("Frame")
                SContainer.Size = UDim2.new(1, 0, 0, 28)
                SContainer.BackgroundTransparency = 1
                SContainer.Parent = ItemContainer

                local Lbl = Instance.new("TextLabel")
                Lbl.Size = UDim2.new(1, 0, 0, 14)
                Lbl.BackgroundTransparency = 1
                Lbl.Text = name
                Lbl.TextColor3 = Library.Theme.Text
                Lbl.Font = Enum.Font.Code
                Lbl.TextSize = 12
                Lbl.TextXAlignment = Enum.TextXAlignment.Left
                Lbl.Parent = SContainer

                local BG = Instance.new("TextButton")
                BG.Size = UDim2.new(1, 0, 0, 10)
                BG.Position = UDim2.new(0, 0, 0, 16)
                BG.BackgroundColor3 = Library.Theme.ItemBG
                BG.BorderSizePixel = 0
                BG.Text = ""
                BG.AutoButtonColor = false
                BG.Parent = SContainer
                Instance.new("UIStroke", BG).Color = Library.Theme.Border

                local Fill = Instance.new("Frame")
                Fill.Size = UDim2.new(math.clamp((current - min) / (max - min), 0, 1), 0, 1, 0)
                Fill.BackgroundColor3 = Library.Theme.Accent
                Fill.BorderSizePixel = 0
                Fill.Parent = BG

                local ValLabel = Instance.new("TextLabel")
                ValLabel.Size = UDim2.new(1, 0, 1, 0)
                ValLabel.BackgroundTransparency = 1
                ValLabel.Text = tostring(current) .. "/" .. tostring(max)
                ValLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
                ValLabel.Font = Enum.Font.Code
                ValLabel.TextSize = 10
                ValLabel.Parent = BG

                if flag then Library.Flags[flag] = { Value = current } end

                if current ~= min then pcall(callback, current) end

                local isDragging = false

                BG.InputBegan:Connect(function(input)
                    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                        isDragging = true
                    end
                end)

                UIS.InputEnded:Connect(function(input)
                    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                        isDragging = false
                    end
                end)

                UIS.InputChanged:Connect(function(input)
                    if isDragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
                        local positionX = (input.UserInputType == Enum.UserInputType.Touch) and input.Position.X or UIS:GetMouseLocation().X
                        local sliderPos = BG.AbsolutePosition.X
                        local sliderSize = BG.AbsoluteSize.X
                        local percent = math.clamp((positionX - sliderPos) / sliderSize, 0, 1)

                        local val = min + ((max - min) * percent)
                        val = math.floor((val / increment) + 0.5) * increment
                        val = math.clamp(val, min, max)

                        Fill.Size = UDim2.new((val - min) / (max - min), 0, 1, 0)
                        local formatString = (increment % 1 == 0) and "%d/%d" or "%.1f/%.1f"
                        ValLabel.Text = string.format(formatString, val, max)

                        if flag then Library.Flags[flag].Value = val end
                        pcall(callback, val)
                    end
                end)
            end

            function GBData:CreateDropdown(options)
                local DropData = {}
                local name = options.Name or "Dropdown"
                local list = options.Options or {}
                local flag = options.Flag
                local callback = options.Callback or function() end

                local DropContainer = Instance.new("Frame")
                DropContainer.Size = UDim2.new(1, 0, 0, 35)
                DropContainer.BackgroundTransparency = 1
                DropContainer.ClipsDescendants = false
                DropContainer.ZIndex = 5
                DropContainer.Parent = ItemContainer

                local Lbl = Instance.new("TextLabel")
                Lbl.Size = UDim2.new(1, 0, 0, 14)
                Lbl.BackgroundTransparency = 1
                Lbl.Text = name
                Lbl.TextColor3 = Library.Theme.Text
                Lbl.Font = Enum.Font.Code
                Lbl.TextSize = 12
                Lbl.TextXAlignment = Enum.TextXAlignment.Left
                Lbl.ZIndex = 5
                Lbl.Parent = DropContainer

                local MainBtn = Instance.new("TextButton")
                MainBtn.Size = UDim2.new(1, 0, 0, 18)
                MainBtn.Position = UDim2.new(0, 0, 0, 16)
                MainBtn.BackgroundColor3 = Library.Theme.ItemBG
                MainBtn.BorderSizePixel = 0
                MainBtn.Text = " " .. (list[1] or "...")
                MainBtn.TextColor3 = Library.Theme.Text
                MainBtn.Font = Enum.Font.Code
                MainBtn.TextSize = 12
                MainBtn.TextXAlignment = Enum.TextXAlignment.Left
                MainBtn.ZIndex = 5
                MainBtn.ClipsDescendants = false
                MainBtn.Parent = DropContainer
                Instance.new("UIStroke", MainBtn).Color = Library.Theme.Border

                local Arrow = Instance.new("TextLabel")
                Arrow.Size = UDim2.new(0, 18, 1, 0)
                Arrow.Position = UDim2.new(1, -18, 0, 0)
                Arrow.BackgroundTransparency = 1
                Arrow.Text = "v"
                Arrow.TextColor3 = Library.Theme.Text
                Arrow.TextSize = 11
                Arrow.ZIndex = 5
                Arrow.Parent = MainBtn

                local DropFrame = Instance.new("ScrollingFrame")
                DropFrame.Size = UDim2.new(1, 0, 0, 0)
                DropFrame.Position = UDim2.new(0, 0, 1, 2)
                DropFrame.BackgroundColor3 = Library.Theme.ItemBG
                DropFrame.BorderSizePixel = 0
                DropFrame.Visible = false
                DropFrame.ZIndex = 100
                DropFrame.ScrollBarThickness = 2
                DropFrame.Parent = MainBtn
                Instance.new("UIStroke", DropFrame).Color = Library.Theme.Border

                local DropLayout = Instance.new("UIListLayout")
                DropLayout.Parent = DropFrame

                if flag then Library.Flags[flag] = { Value = list[1] or "" } end

                function DropData:Refresh(newList)
                    for _, child in pairs(DropFrame:GetChildren()) do
                        if child:IsA("TextButton") then child:Destroy() end
                    end

                    local count = #newList
                    DropFrame.Size = UDim2.new(1, 0, 0, math.clamp(count * 18, 0, 108))
                    DropFrame.CanvasSize = UDim2.new(0, 0, 0, count * 18)

                    if not flag or Library.Flags[flag].Value == "" then
                        MainBtn.Text = " " .. (newList[1] or "...")
                    end

                    for _, optionText in pairs(newList) do
                        local OptBtn = Instance.new("TextButton")
                        OptBtn.Size = UDim2.new(1, 0, 0, 18)
                        OptBtn.BackgroundColor3 = Library.Theme.ItemBG
                        OptBtn.BorderSizePixel = 0
                        OptBtn.Text = " " .. optionText
                        OptBtn.TextColor3 = Library.Theme.Text
                        OptBtn.Font = Enum.Font.Code
                        OptBtn.TextSize = 12
                        OptBtn.TextXAlignment = Enum.TextXAlignment.Left
                        OptBtn.ZIndex = 101
                        OptBtn.Parent = DropFrame

                        OptBtn.MouseEnter:Connect(function() OptBtn.TextColor3 = Library.Theme.Accent end)
                        OptBtn.MouseLeave:Connect(function() OptBtn.TextColor3 = Library.Theme.Text end)

                        OptBtn.Activated:Connect(function()
                            MainBtn.Text = " " .. optionText
                            DropFrame.Visible = false
                            DropContainer.ZIndex = 5
                            Arrow.Text = "v"
                            ActiveDropdown = nil

                            if flag then Library.Flags[flag].Value = optionText end
                            pcall(callback, optionText)
                        end)
                    end
                end

                function DropData:Set(newValue)
                    if flag then Library.Flags[flag].Value = newValue end
                    MainBtn.Text = " " .. tostring(newValue)
                    pcall(callback, newValue)
                end

                DropData:Refresh(list)

                MainBtn.Activated:Connect(function()
                    local opening = not DropFrame.Visible
                    if ActiveDropdown and ActiveDropdown ~= DropFrame then
                        ActiveDropdown.Visible = false
                        ActiveDropdown.Parent.Parent.ZIndex = 5
                    end
                    DropFrame.Visible = opening
                    DropContainer.ZIndex = opening and 50 or 5
                    Arrow.Text = opening and "^" or "v"
                    ActiveDropdown = opening and DropFrame or nil
                end)

                return DropData
            end

            function GBData:CreateColorPicker(options)
                local name = options.Name or "Color Picker"
                local defaultColor = options.Default or Color3.fromRGB(255, 255, 255)
                local flag = options.Flag
                local callback = options.Callback or function() end

                local CPContainer = Instance.new("Frame")
                CPContainer.Size = UDim2.new(1, 0, 0, 14)
                CPContainer.BackgroundTransparency = 1
                CPContainer.ClipsDescendants = false
                CPContainer.Parent = ItemContainer

                local Lbl = Instance.new("TextLabel")
                Lbl.Size = UDim2.new(1, -30, 1, 0)
                Lbl.BackgroundTransparency = 1
                Lbl.Text = name
                Lbl.TextColor3 = Library.Theme.Text
                Lbl.Font = Enum.Font.Code
                Lbl.TextSize = 12
                Lbl.TextXAlignment = Enum.TextXAlignment.Left
                Lbl.Parent = CPContainer

                local ColorDisplay = Instance.new("TextButton")
                ColorDisplay.Size = UDim2.new(0, 24, 0, 12)
                ColorDisplay.Position = UDim2.new(1, -24, 0, 1)
                ColorDisplay.BackgroundColor3 = defaultColor
                ColorDisplay.BorderSizePixel = 0
                ColorDisplay.Text = ""
                ColorDisplay.Parent = CPContainer
                Instance.new("UIStroke", ColorDisplay).Color = Library.Theme.Border

                local Popup = Instance.new("Frame")
                Popup.Size = UDim2.new(1, 0, 0, 205)
                Popup.Position = UDim2.new(0, 0, 1, 5)
                Popup.BackgroundColor3 = Library.Theme.ItemBG
                Popup.BorderSizePixel = 0
                Popup.Visible = false
                Popup.ZIndex = 80
                Popup.Parent = CPContainer
                Instance.new("UIStroke", Popup).Color = Library.Theme.Border

                local PopLayout = Instance.new("UIListLayout")
                PopLayout.SortOrder = Enum.SortOrder.LayoutOrder
                PopLayout.Padding = UDim.new(0, 5)
                PopLayout.Parent = Popup

                Instance.new("UIPadding", Popup).PaddingTop = UDim.new(0, 5)
                Instance.new("UIPadding", Popup).PaddingBottom = UDim.new(0, 5)
                Instance.new("UIPadding", Popup).PaddingLeft = UDim.new(0, 5)
                Instance.new("UIPadding", Popup).PaddingRight = UDim.new(0, 5)

                local isOpen = false
                ColorDisplay.Activated:Connect(function()
                    isOpen = not isOpen
                    Popup.Visible = isOpen
                    CPContainer.ZIndex = isOpen and 75 or 1
                    UpdateCanvas()
                end)

                local currentHSV = {Color3.toHSV(defaultColor)}

                local SatValGrid = Instance.new("ImageButton")
                SatValGrid.Size = UDim2.new(1, 0, 1, -45)
                SatValGrid.BackgroundColor3 = Color3.fromHSV(currentHSV[1], 1, 1)
                SatValGrid.Image = "rbxassetid://4155801252"
                SatValGrid.AutoButtonColor = false
                SatValGrid.ZIndex = 81
                SatValGrid.Parent = Popup

                local SVIndicator = Instance.new("Frame")
                SVIndicator.Size = UDim2.new(0, 6, 0, 6)
                SVIndicator.AnchorPoint = Vector2.new(0.5, 0.5)
                SVIndicator.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
                SVIndicator.ZIndex = 82
                SVIndicator.Parent = SatValGrid
                Instance.new("UICorner", SVIndicator).CornerRadius = UDim.new(1, 0)
                Instance.new("UIStroke", SVIndicator).Color = Color3.fromRGB(0, 0, 0)

                local HueBar = Instance.new("TextButton")
                HueBar.Size = UDim2.new(1, 0, 0, 15)
                HueBar.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
                HueBar.Text = ""
                HueBar.AutoButtonColor = false
                HueBar.ZIndex = 81
                HueBar.Parent = Popup

                local Gradient = Instance.new("UIGradient")
                Gradient.Color = ColorSequence.new{
                    ColorSequenceKeypoint.new(0.00, Color3.fromRGB(255, 0, 0)),
                    ColorSequenceKeypoint.new(0.16, Color3.fromRGB(255, 255, 0)),
                    ColorSequenceKeypoint.new(0.33, Color3.fromRGB(0, 255, 0)),
                    ColorSequenceKeypoint.new(0.50, Color3.fromRGB(0, 255, 255)),
                    ColorSequenceKeypoint.new(0.66, Color3.fromRGB(0, 0, 255)),
                    ColorSequenceKeypoint.new(0.83, Color3.fromRGB(255, 0, 255)),
                    ColorSequenceKeypoint.new(1.00, Color3.fromRGB(255, 0, 0))
                }
                Gradient.Parent = HueBar

                local HueIndicator = Instance.new("Frame")
                HueIndicator.Size = UDim2.new(0, 4, 1, 2)
                HueIndicator.AnchorPoint = Vector2.new(0.5, 0.5)
                HueIndicator.Position = UDim2.new(0, 0, 0.5, 0)
                HueIndicator.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
                HueIndicator.ZIndex = 82
                HueIndicator.Parent = HueBar
                Instance.new("UIStroke", HueIndicator).Color = Color3.fromRGB(0, 0, 0)

                local RainbowBtn = Instance.new("TextButton")
                RainbowBtn.Size = UDim2.new(1, 0, 0, 15)
                RainbowBtn.BackgroundColor3 = Library.Theme.DarkBG
                RainbowBtn.BorderSizePixel = 0
                RainbowBtn.Text = "Rainbow: OFF"
                RainbowBtn.TextColor3 = Library.Theme.Text
                RainbowBtn.Font = Enum.Font.Code
                RainbowBtn.TextSize = 11
                RainbowBtn.ZIndex = 81
                RainbowBtn.Parent = Popup
                Instance.new("UIStroke", RainbowBtn).Color = Library.Theme.Border

                local function SetColor()
                    local col = Color3.fromHSV(currentHSV[1], currentHSV[2], currentHSV[3])
                    ColorDisplay.BackgroundColor3 = col
                    SatValGrid.BackgroundColor3 = Color3.fromHSV(currentHSV[1], 1, 1)

                    SVIndicator.Position = UDim2.new(currentHSV[2], 0, 1 - currentHSV[3], 0)
                    HueIndicator.Position = UDim2.new(currentHSV[1], 0, 0.5, 0)

                    if flag then Library.Flags[flag].Value = col end
                    pcall(callback, col)
                end

                if flag then Library.Flags[flag] = { Value = defaultColor } end

                SetColor()

                local isSatValDragging = false
                local isHueDragging = false
                local rainbowConnection = nil

                RainbowBtn.Activated:Connect(function()
                    if rainbowConnection then
                        rainbowConnection:Disconnect()
                        rainbowConnection = nil
                        RainbowBtn.Text = "Rainbow: OFF"
                        RainbowBtn.TextColor3 = Library.Theme.Text
                    else
                        RainbowBtn.Text = "Rainbow: ON"
                        RainbowBtn.TextColor3 = Library.Theme.Accent
                        rainbowConnection = RunService.RenderStepped:Connect(function()
                            currentHSV[1] = (tick() * 0.2) % 1
                            SetColor()
                        end)
                    end
                end)

                local function UpdateSatVal(input)
                    if rainbowConnection then return end
                    local sizeX, sizeY = SatValGrid.AbsoluteSize.X, SatValGrid.AbsoluteSize.Y
                    local posX = math.clamp(input.Position.X - SatValGrid.AbsolutePosition.X, 0, sizeX)
                    local posY = math.clamp(input.Position.Y - SatValGrid.AbsolutePosition.Y, 0, sizeY)
                    currentHSV[2] = posX / sizeX
                    currentHSV[3] = 1 - (posY / sizeY)
                    SetColor()
                end

                SatValGrid.InputBegan:Connect(function(input)
                    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                        isSatValDragging = true; UpdateSatVal(input)
                    end
                end)

                local function UpdateHue(input)
                    if rainbowConnection then return end
                    local sizeX = HueBar.AbsoluteSize.X
                    local posX = math.clamp(input.Position.X - HueBar.AbsolutePosition.X, 0, sizeX)
                    currentHSV[1] = posX / sizeX
                    SetColor()
                end

                HueBar.InputBegan:Connect(function(input)
                    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                        isHueDragging = true; UpdateHue(input)
                    end
                end)

                UIS.InputEnded:Connect(function(input)
                    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                        isSatValDragging = false; isHueDragging = false
                    end
                end)

                UIS.InputChanged:Connect(function(input)
                    if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
                        if isSatValDragging then UpdateSatVal(input)
                        elseif isHueDragging then UpdateHue(input) end
                    end
                end)
            end

            function GBData:CreateKeybind(options)
                if isMobile then
                    options.Default = false
                    return GBData:CreateToggle(options)
                end

                local name = options.Name or "Keybind"
                local bind = options.Default
                local callback = options.Callback or function() end

                local BContainer = Instance.new("Frame")
                BContainer.Size = UDim2.new(1, 0, 0, 14)
                BContainer.BackgroundTransparency = 1
                BContainer.Parent = ItemContainer

                local Lbl = Instance.new("TextLabel")
                Lbl.Size = UDim2.new(1, -40, 1, 0)
                Lbl.BackgroundTransparency = 1
                Lbl.Text = name
                Lbl.TextColor3 = Library.Theme.Text
                Lbl.Font = Enum.Font.Code
                Lbl.TextSize = 12
                Lbl.TextXAlignment = Enum.TextXAlignment.Left
                Lbl.Parent = BContainer

                local BindBtn = Instance.new("TextButton")
                BindBtn.Size = UDim2.new(0, 40, 1, 0)
                BindBtn.Position = UDim2.new(1, -40, 0, 0)
                BindBtn.BackgroundTransparency = 1
                BindBtn.Text = bind and "[" .. bind .. "]" or "[None]"
                BindBtn.TextColor3 = Color3.fromRGB(150, 150, 150)
                BindBtn.Font = Enum.Font.Code
                BindBtn.TextSize = 11
                BindBtn.TextXAlignment = Enum.TextXAlignment.Right
                BindBtn.Parent = BContainer

                local isListening = false
                BindBtn.Activated:Connect(function()
                    BindBtn.Text = "[...]"
                    isListening = true
                end)

                UIS.InputBegan:Connect(function(input, gameProcessed)
                    if isListening and input.UserInputType == Enum.UserInputType.Keyboard then
                        if input.KeyCode == Enum.KeyCode.Backspace or input.KeyCode == Enum.KeyCode.Escape then
                            bind = nil
                            BindBtn.Text = "[None]"
                        else
                            bind = input.KeyCode.Name
                            BindBtn.Text = "[" .. bind .. "]"
                            pcall(callback, bind)
                        end
                        isListening = false
                    elseif not gameProcessed and not isListening and bind and input.KeyCode.Name == bind then
                        pcall(callback, bind)
                    end
                end)
            end

            return GBData
        end
        return TabData
    end

    -- opciones pasadas a CreateWindow
    if options.Avatar ~= nil then WindowData:SetAvatar(options.Avatar) end
    if options.Discord then
        WindowData:SetDiscord(options.DiscordText or options.Discord, options.Discord)
    end

    return WindowData
end

return Library
