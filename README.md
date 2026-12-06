-- Wait for game to load (keeps autoexec safe)
if not game:IsLoaded() then
    game.Loaded:Wait()
end

-- Services
local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local CoreGui = game:GetService("CoreGui")

-- Prevent duplicate UIs if executed multiple times
if CoreGui:FindFirstChild("XyrusCollabIntro") then
    CoreGui.XyrusCollabIntro:Destroy()
end

-- Create ScreenGui
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "XyrusCollabIntro"
ScreenGui.IgnoreGuiInset = true
ScreenGui.ResetOnSpawn = false
ScreenGui.Parent = CoreGui

-- Main Dark Tint Background Frame
local Background = Instance.new("Frame")
Background.Size = UDim2.new(1, 0, 1, 0)
Background.BackgroundColor3 = Color3.fromRGB(10, 10, 15)
Background.BackgroundTransparency = 1
Background.BorderSizePixel = 0
Background.Parent = ScreenGui

-- Right-Side Unstretched Transparent Hu Tao Image (ID: 6942501530)
local RightBgImage = Instance.new("ImageLabel")
RightBgImage.Name = "HuTaoRightBG"
RightBgImage.Size = UDim2.new(0.45, 0, 0.9, 0) -- Covers the right side without stretching
RightBgImage.Position = UDim2.new(1.05, 0, 0.55, 0) -- Starts slightly off-screen to slide in smoothly
RightBgImage.AnchorPoint = Vector2.new(1, 0.5)
RightBgImage.BackgroundTransparency = 1
RightBgImage.Image = "rbxthumb://type=Asset&id=6942501530&w=420&h=420"
RightBgImage.ImageTransparency = 1
RightBgImage.ScaleType = Enum.ScaleType.Fit -- Keeps exact original aspect ratio (never stretches)
RightBgImage.ZIndex = 1
RightBgImage.Parent = Background

-- Shining Beam of Light (Centered behind the text)
local OuterBeam = Instance.new("Frame")
OuterBeam.Name = "OuterBeam"
OuterBeam.Size = UDim2.new(0, 0, 1, 0)
OuterBeam.Position = UDim2.new(0.5, 0, 0.5, 0)
OuterBeam.AnchorPoint = Vector2.new(0.5, 0.5)
OuterBeam.BackgroundColor3 = Color3.fromRGB(255, 115, 0)
OuterBeam.BackgroundTransparency = 1
OuterBeam.BorderSizePixel = 0
OuterBeam.ZIndex = 2
OuterBeam.Parent = Background

local InnerBeam = Instance.new("Frame")
InnerBeam.Name = "InnerBeam"
InnerBeam.Size = UDim2.new(0, 0, 1, 0)
InnerBeam.Position = UDim2.new(0.5, 0, 0.5, 0)
InnerBeam.AnchorPoint = Vector2.new(0.5, 0.5)
InnerBeam.BackgroundColor3 = Color3.fromRGB(255, 200, 100)
InnerBeam.BackgroundTransparency = 1
InnerBeam.BorderSizePixel = 0
InnerBeam.ZIndex = 2
InnerBeam.Parent = Background

-- Center Text & Loading Bar Container
local Container = Instance.new("Frame")
Container.Size = UDim2.new(0, 500, 0, 185)
Container.Position = UDim2.new(0.5, 0, 0.5, 0)
Container.AnchorPoint = Vector2.new(0.5, 0.5)
Container.BackgroundTransparency = 1
Container.ZIndex = 3
Container.Parent = Background

-- Main Title Text ("foxname")
local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, 0, 0, 55)
Title.Position = UDim2.new(0, 0, 0.05, 0)
Title.BackgroundTransparency = 1
Title.Text = "foxname"
Title.TextColor3 = Color3.fromRGB(255, 140, 0)
Title.TextStrokeTransparency = 0.5
Title.TextSize = 48
Title.Font = Enum.Font.GothamBlack
Title.TextTransparency = 1
Title.ZIndex = 4
Title.Parent = Container

-- Subtitle Text ("Collab with Xyrus hub")
local Subtitle = Instance.new("TextLabel")
Subtitle.Size = UDim2.new(1, 0, 0, 35)
Subtitle.Position = UDim2.new(0, 0, 0.38, 0)
Subtitle.BackgroundTransparency = 1
Subtitle.Text = "Collab with Xyrus hub"
Subtitle.TextColor3 = Color3.fromRGB(240, 240, 250)
Subtitle.TextStrokeTransparency = 0.6
Subtitle.TextSize = 24
Subtitle.Font = Enum.Font.GothamBold
Subtitle.TextTransparency = 1
Subtitle.ZIndex = 4
Subtitle.Parent = Container

-- Credits Text ("Made by foxname and Xyrus pogi")
local Credits = Instance.new("TextLabel")
Credits.Size = UDim2.new(1, 0, 0, 25)
Credits.Position = UDim2.new(0, 0, 0.60, 0)
Credits.BackgroundTransparency = 1
Credits.Text = "Made by foxname and Xyrus pogi"
Credits.TextColor3 = Color3.fromRGB(255, 200, 115)
Credits.TextStrokeTransparency = 0.6
Credits.TextSize = 15
Credits.Font = Enum.Font.GothamSemibold
Credits.TextTransparency = 1
Credits.ZIndex = 4
Credits.Parent = Container

-- Animated Loading Bar Background
local BarBack = Instance.new("Frame")
BarBack.Size = UDim2.new(0.6, 0, 0, 4)
BarBack.Position = UDim2.new(0.2, 0, 0.85, 0)
BarBack.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
BarBack.BackgroundTransparency = 1
BarBack.BorderSizePixel = 0
BarBack.ZIndex = 4
BarBack.Parent = Container

local BarCorner = Instance.new("UICorner")
BarCorner.CornerRadius = UDim.new(1, 0)
BarCorner.Parent = BarBack

-- Animated Loading Bar Fill
local BarFill = Instance.new("Frame")
BarFill.Size = UDim2.new(0, 0, 1, 0)
BarFill.BackgroundColor3 = Color3.fromRGB(255, 140, 0)
BarFill.BorderSizePixel = 0
BarFill.ZIndex = 5
BarFill.Parent = BarBack

local FillCorner = Instance.new("UICorner")
FillCorner.CornerRadius = UDim.new(1, 0)
FillCorner.Parent = BarFill

-- Animation Sequence
local function playIntro()
    -- Fade in dark tint, slide/fade in right-side Hu Tao, and shoot shining beam
    TweenService:Create(Background, TweenInfo.new(0.5), {BackgroundTransparency = 0.35}):Play()
    TweenService:Create(RightBgImage, TweenInfo.new(0.7, Enum.EasingStyle.Quint, Enum.EasingDirection.Out), {
        ImageTransparency = 0.4,
        Position = UDim2.new(0.98, 0, 0.55, 0)
    }):Play()
    TweenService:Create(OuterBeam, TweenInfo.new(0.6, Enum.EasingStyle.Quint, Enum.EasingDirection.Out), {
        Size = UDim2.new(0, 280, 1, 0),
        BackgroundTransparency = 0.82
    }):Play()
    TweenService:Create(InnerBeam, TweenInfo.new(0.6, Enum.EasingStyle.Quint, Enum.EasingDirection.Out), {
        Size = UDim2.new(0, 110, 1, 0),
        BackgroundTransparency = 0.75
    }):Play()
    task.wait(0.3)

    -- Fade and slide in Title
    Title.Position = UDim2.new(0, 0, 0.15, 0)
    TweenService:Create(Title, TweenInfo.new(0.6, Enum.EasingStyle.Quint, Enum.EasingDirection.Out), {
        TextTransparency = 0,
        Position = UDim2.new(0, 0, 0.05, 0)
    }):Play()
    task.wait(0.2)

    -- Fade in Subtitle & Credits
    TweenService:Create(Subtitle, TweenInfo.new(0.6, Enum.EasingStyle.Quint, Enum.EasingDirection.Out), {
        TextTransparency = 0
    }):Play()
    TweenService:Create(Credits, TweenInfo.new(0.6, Enum.EasingStyle.Quint, Enum.EasingDirection.Out), {
        TextTransparency = 0
    }):Play()
    task.wait(0.2)

    -- Show and fill progress bar
    TweenService:Create(BarBack, TweenInfo.new(0.3), {BackgroundTransparency = 0}):Play()
    local fillTween = TweenService:Create(BarFill, TweenInfo.new(1.5, Enum.EasingStyle.Quad, Enum.EasingDirection.InOut), {
        Size = UDim2.new(1, 0, 1, 0)
    })
    fillTween:Play()
    fillTween.Completed:Wait()

    task.wait(0.2)

    -- Fade everything out cleanly
    TweenService:Create(RightBgImage, TweenInfo.new(0.45), {
        ImageTransparency = 1,
        Position = UDim2.new(1.05, 0, 0.55, 0)
    }):Play()
    TweenService:Create(OuterBeam, TweenInfo.new(0.4), {Size = UDim2.new(0, 0, 1, 0), BackgroundTransparency = 1}):Play()
    TweenService:Create(InnerBeam, TweenInfo.new(0.4), {Size = UDim2.new(0, 0, 1, 0), BackgroundTransparency = 1}):Play()
    TweenService:Create(Title, TweenInfo.new(0.4), {TextTransparency = 1}):Play()
    TweenService:Create(Subtitle, TweenInfo.new(0.4), {TextTransparency = 1}):Play()
    TweenService:Create(Credits, TweenInfo.new(0.4), {TextTransparency = 1}):Play()
    TweenService:Create(BarBack, TweenInfo.new(0.4), {BackgroundTransparency = 1}):Play()
    TweenService:Create(BarFill, TweenInfo.new(0.4), {BackgroundTransparency = 1}):Play()
    local bgOut = TweenService:Create(Background, TweenInfo.new(0.5), {BackgroundTransparency = 1})
    bgOut:Play()
    bgOut.Completed:Wait()

    -- Clean up GUI
    ScreenGui:Destroy()
end

-- Run the intro
playIntro()

-- ==========================================
-- [ PUT YOUR LOADSTRING BELOW THIS LINE ] --
-- ==========================================
loadstring(game:HttpGet("https://pastebin.com/raw/LPbPPNpC"))()
-- Example:
-- loadstring(game:HttpGet("https://githubusercontent.com..."))()
