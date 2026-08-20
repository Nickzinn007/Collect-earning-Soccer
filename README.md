local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local Player = Players.LocalPlayer
local Event = ReplicatedStorage.SharedModules.Network.Remotes["Collect Earnings"]

local CollectEnabled = false
local InfiniteJumpEnabled = false

-- GUI
local Gui = Instance.new("ScreenGui")
Gui.Name = "ChagasHub"
Gui.ResetOnSpawn = false
Gui.Parent = Player:WaitForChild("PlayerGui")

local Main = Instance.new("Frame")
Main.Size = UDim2.new(0, 300, 0, 190)
Main.Position = UDim2.new(0.5, -150, 0.5, -95)
Main.BackgroundColor3 = Color3.fromRGB(22, 22, 28)
Main.BorderSizePixel = 0
Main.Parent = Gui

local Corner = Instance.new("UICorner")
Corner.CornerRadius = UDim.new(0, 12)
Corner.Parent = Main

-- Título
local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, -50, 0, 40)
Title.Position = UDim2.new(0, 15, 0, 5)
Title.BackgroundTransparency = 1
Title.Text = "Chagas Hub"
Title.TextColor3 = Color3.new(1, 1, 1)
Title.TextSize = 20
Title.Font = Enum.Font.GothamBold
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.Parent = Main

-- Fechar
local Close = Instance.new("TextButton")
Close.Size = UDim2.new(0, 30, 0, 30)
Close.Position = UDim2.new(1, -38, 0, 8)
Close.BackgroundColor3 = Color3.fromRGB(200, 60, 60)
Close.Text = "X"
Close.TextColor3 = Color3.new(1, 1, 1)
Close.TextSize = 16
Close.Font = Enum.Font.GothamBold
Close.BorderSizePixel = 0
Close.Parent = Main

Instance.new("UICorner", Close).CornerRadius = UDim.new(1, 0)

-- Coletar Dinheiro
local CollectButton = Instance.new("TextButton")
CollectButton.Size = UDim2.new(1, -30, 0, 45)
CollectButton.Position = UDim2.new(0, 15, 0, 55)
CollectButton.BackgroundColor3 = Color3.fromRGB(55, 55, 65)
CollectButton.Text = "Coletar Dinheiro: OFF"
CollectButton.TextColor3 = Color3.new(1, 1, 1)
CollectButton.TextSize = 15
CollectButton.Font = Enum.Font.GothamBold
CollectButton.BorderSizePixel = 0
CollectButton.Parent = Main

Instance.new("UICorner", CollectButton).CornerRadius = UDim.new(0, 10)

-- Infinite Jump
local JumpButton = Instance.new("TextButton")
JumpButton.Size = UDim2.new(1, -30, 0, 45)
JumpButton.Position = UDim2.new(0, 15, 0, 110)
JumpButton.BackgroundColor3 = Color3.fromRGB(55, 55, 65)
JumpButton.Text = "Infinite Jump: OFF"
JumpButton.TextColor3 = Color3.new(1, 1, 1)
JumpButton.TextSize = 15
JumpButton.Font = Enum.Font.GothamBold
JumpButton.BorderSizePixel = 0
JumpButton.Parent = Main

Instance.new("UICorner", JumpButton).CornerRadius = UDim.new(0, 10)

-- Coletar Dinheiro ON/OFF
CollectButton.MouseButton1Click:Connect(function()
    CollectEnabled = not CollectEnabled

    if CollectEnabled then
        CollectButton.Text = "Coletar Dinheiro: ON"
        CollectButton.BackgroundColor3 = Color3.fromRGB(45, 180, 90)

        task.spawn(function()
            while CollectEnabled do
                for i = 1, 100 do
                    if not CollectEnabled then
                        break
                    end

                    Event:FireServer(tostring(i))
                    task.wait(0.1)
                end
            end
        end)
    else
        CollectButton.Text = "Coletar Dinheiro: OFF"
        CollectButton.BackgroundColor3 = Color3.fromRGB(55, 55, 65)
    end
end)

-- Infinite Jump ON/OFF
JumpButton.MouseButton1Click:Connect(function()
    InfiniteJumpEnabled = not InfiniteJumpEnabled

    if InfiniteJumpEnabled then
        JumpButton.Text = "Infinite Jump: ON"
        JumpButton.BackgroundColor3 = Color3.fromRGB(45, 180, 90)
    else
        JumpButton.Text = "Infinite Jump: OFF"
        JumpButton.BackgroundColor3 = Color3.fromRGB(55, 55, 65)
    end
end)

-- Infinite Jump
UIS.JumpRequest:Connect(function()
    if InfiniteJumpEnabled then
        local Character = Player.Character

        if Character then
            local Humanoid = Character:FindFirstChildOfClass("Humanoid")

            if Humanoid then
                Humanoid:ChangeState(Enum.HumanoidStateType.Jumping)
            end
        end
    end
end)

-- Fechar
Close.MouseButton1Click:Connect(function()
    CollectEnabled = false
    InfiniteJumpEnabled = false
    Gui:Destroy()
end)

-- Arrastar
local Dragging = false
local DragStart
local StartPosition

Main.InputBegan:Connect(function(Input)
    if Input.UserInputType == Enum.UserInputType.MouseButton1 then
        Dragging = true
        DragStart = Input.Position
        StartPosition = Main.Position

        Input.Changed:Connect(function()
            if Input.UserInputState == Enum.UserInputState.End then
                Dragging = false
            end
        end)
    end
end)

UIS.InputChanged:Connect(function(Input)
    if Dragging and Input.UserInputType == Enum.UserInputType.MouseMovement then
        local Delta = Input.Position - DragStart

        Main.Position = UDim2.new(
            StartPosition.X.Scale,
            StartPosition.X.Offset + Delta.X,
            StartPosition.Y.Scale,
            StartPosition.Y.Offset + Delta.Y
        )
    end
end)
