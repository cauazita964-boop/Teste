local Players = game:GetService("Players")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer
local gui = Instance.new("ScreenGui")
gui.Name = "FPSPanel"
gui.ResetOnSpawn = false

pcall(function()
    gui.Parent = game:GetService("CoreGui")
end)

if not gui.Parent then
    gui.Parent = player:WaitForChild("PlayerGui")
end

local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 240, 0, 270)
frame.Position = UDim2.new(0.5, -120, 0.3, 0)
frame.BackgroundColor3 = Color3.fromRGB(12, 12, 12)
frame.Parent = gui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 10)
corner.Parent = frame

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 40)
title.BackgroundColor3 = Color3.fromRGB(150, 0, 0)
title.Text = "FPS PANEL"
title.TextColor3 = Color3.new(1, 1, 1)
title.TextSize = 20
title.Parent = frame

local fps = Instance.new("TextLabel")
fps.Size = UDim2.new(1, 0, 0, 30)
fps.Position = UDim2.new(0, 0, 0, 45)
fps.BackgroundTransparency = 1
fps.TextColor3 = Color3.new(1, 1, 1)
fps.Text = "FPS: --"
fps.Parent = frame

local function createButton(name, y)
    local enabled = false

    local button = Instance.new("TextButton")
    button.Size = UDim2.new(0.85, 0, 0, 35)
    button.Position = UDim2.new(0.075, 0, 0, y)
    button.BackgroundColor3 = Color3.fromRGB(55, 55, 55)
    button.TextColor3 = Color3.new(1, 1, 1)
    button.TextSize = 15
    button.Parent = frame

    local function update()
        button.Text = name .. ": " ..
            (enabled and "ON" or "OFF")
        button.BackgroundColor3 = enabled
            and Color3.fromRGB(160, 0, 0)
            or Color3.fromRGB(55, 55, 55)
    end

    button.MouseButton1Click:Connect(function()
        enabled = not enabled
        update()
    end)

    update()
    return button
end

createButton("AIM HEAD", 85)
createButton("ESP BOX", 130)
createButton("ESP NAME", 175)
createButton("ESP LINE", 220)

local frames = 0
local elapsed = 0

RunService.RenderStepped:Connect(function(dt)
    frames += 1
    elapsed += dt

    if elapsed >= 1 then
        fps.Text = "FPS: " .. frames
        frames = 0
        elapsed = 0
    end
end)
