local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local Player = Players.LocalPlayer
local Event = ReplicatedStorage.SharedModules.Network.Remotes["Collect Earnings"]

-- GUI
local Gui = Instance.new("ScreenGui", Player.PlayerGui)
Gui.Name = "CollectHub"
Gui.ResetOnSpawn = false

local Main = Instance.new("Frame", Gui)
Main.Size = UDim2.new(0, 280, 0, 160)
Main.Position = UDim2.new(0.5, -140, 0.5, -80)
Main.BackgroundColor3 = Color3.fromRGB(22,22,28)
Main.BorderSizePixel = 0
Instance.new("UICorner", Main).CornerRadius = UDim.new(0,12)

-- Título
local Title = Instance.new("TextLabel", Main)
Title.Size = UDim2.new(1, -40, 0, 35)
Title.Position = UDim2.new(0,10,0,5)
Title.BackgroundTransparency = 1
Title.Font = Enum.Font.GothamBold
Title.Text = "Collect Earnings"
Title.TextSize = 18
Title.TextColor3 = Color3.new(1,1,1)
Title.TextXAlignment = Enum.TextXAlignment.Left

-- Fechar
local Close = Instance.new("TextButton", Main)
Close.Size = UDim2.new(0,28,0,28)
Close.Position = UDim2.new(1,-34,0,6)
Close.BackgroundColor3 = Color3.fromRGB(200,60,60)
Close.Text = "X"
Close.Font = Enum.Font.GothamBold
Close.TextColor3 = Color3.new(1,1,1)
Close.TextSize = 16
Close.BorderSizePixel = 0
Instance.new("UICorner", Close).CornerRadius = UDim.new(1,0)

-- Status
local Status = Instance.new("TextLabel", Main)
Status.Size = UDim2.new(1,-20,0,22)
Status.Position = UDim2.new(0,10,0,45)
Status.BackgroundTransparency = 1
Status.Font = Enum.Font.Gotham
Status.Text = "Status: OFF"
Status.TextSize = 14
Status.TextColor3 = Color3.fromRGB(255,80,80)

-- Toggle
local Toggle = Instance.new("TextButton", Main)
Toggle.Size = UDim2.new(0,220,0,45)
Toggle.Position = UDim2.new(0.5,-110,0,90)
Toggle.BackgroundColor3 = Color3.fromRGB(55,55,65)
Toggle.BorderSizePixel = 0
Toggle.Font = Enum.Font.GothamBold
Toggle.Text = "OFF"
Toggle.TextSize = 17
Toggle.TextColor3 = Color3.new(1,1,1)
Instance.new("UICorner", Toggle).CornerRadius = UDim.new(0,10)

-- Função
local Enabled = false

Toggle.MouseButton1Click:Connect(function()
    Enabled = not Enabled

    if Enabled then
        Toggle.Text = "ON"
        Toggle.BackgroundColor3 = Color3.fromRGB(45,180,90)
        Status.Text = "Status: ON"
        Status.TextColor3 = Color3.fromRGB(80,255,120)

        task.spawn(function()
            while Enabled do
                for i = 1,100 do
                    if not Enabled then break end
                    Event:FireServer(tostring(i))
                    task.wait(0.1)
                end
            end
        end)
    else
        Toggle.Text = "OFF"
        Toggle.BackgroundColor3 = Color3.fromRGB(55,55,65)
        Status.Text = "Status: OFF"
        Status.TextColor3 = Color3.fromRGB(255,80,80)
    end
end)

-- Fechar GUI
Close.MouseButton1Click:Connect(function()
    Enabled = false
    Gui:Destroy()
end)

-- Arrastar
local dragging, dragStart, startPos

Main.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = true
        dragStart = input.Position
        startPos = Main.Position

        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                dragging = false
            end
        end)
    end
end)

UIS.InputChanged:Connect(function(input)
    if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
        local delta = input.Position - dragStart
        Main.Position = UDim2.new(
            startPos.X.Scale,
            startPos.X.Offset + delta.X,
            startPos.Y.Scale,
            startPos.Y.Offset + delta.Y
        )
    end
end)
