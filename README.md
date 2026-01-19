-- LocalScript para StarterGui

local Players = game:GetService("Players")
local player = Players.LocalPlayer
local enemy = workspace:FindFirstChild("Enemy") -- Troque "Enemy" pelo nome do modelo do inimigo
local highlight

-- GUI Setup
local screenGui = Instance.new("ScreenGui", player.PlayerGui)
local onButton = Instance.new("TextButton", screenGui)
onButton.Position = UDim2.new(0, 50, 0, 50)
onButton.Size = UDim2.new(0, 100, 0, 50)
onButton.Text = "On"

local offButton = Instance.new("TextButton", screenGui)
offButton.Position = UDim2.new(0, 160, 0, 50)
offButton.Size = UDim2.new(0, 100, 0, 50)
offButton.Text = "Off"

-- Função para ativar Highlight
local function ativarHighlight()
    if enemy and not highlight then
        highlight = Instance.new("Highlight", enemy)
        highlight.FillColor = Color3.new(1,0,0) -- Vermelho
        highlight.OutlineColor = Color3.new(1,0,0)
    end
end

-- Função para desativar Highlight
local function desativarHighlight()
    if highlight then
        highlight:Destroy()
        highlight = nil
    end
end

onButton.MouseButton1Click:Connect(ativarHighlight)
offButton.MouseButton1Click:Connect(desativarHighlight)
