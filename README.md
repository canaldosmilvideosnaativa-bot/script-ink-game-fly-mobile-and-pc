-- LocalScript no StarterPlayerScripts
local player = game.Players.LocalPlayer
local runService = game:GetService("RunService")

local flying = false
local speed = 50
local keysDown = {}

-- GUI
local screenGui = Instance.new("ScreenGui", player:WaitForChild("PlayerGui"))

local frame = Instance.new("Frame")
frame.Size = UDim2.new(0,200,0,150)
frame.Position = UDim2.new(0.4,0,0.4,0)
frame.BackgroundColor3 = Color3.fromRGB(50,50,50)
frame.Active = true
frame.Draggable = true
frame.Parent = screenGui

local flyButton = Instance.new("TextButton", frame)
flyButton.Size = UDim2.new(0,180,0,40)
flyButton.Position = UDim2.new(0,10,0,5)
flyButton.Text = "VOAR"

-- Criação de botões de controle (para celular)
local controls = {
    {name="Frente", pos=UDim2.new(0,60,0,50), dir=Vector3.new(0,0,-1)},
    {name="Trás", pos=UDim2.new(0,60,0,100), dir=Vector3.new(0,0,1)},
    {name="Esquerda", pos=UDim2.new(0,10,0,75), dir=Vector3.new(-1,0,0)},
    {name="Direita", pos=UDim2.new(0,110,0,75), dir=Vector3.new(1,0,0)},
    {name="Subir", pos=UDim2.new(0,10,0,5), dir=Vector3.new(0,1,0)},
    {name="Descer", pos=UDim2.new(0,110,0,5), dir=Vector3.new(0,-1,0)},
}

for _,c in pairs(controls) do
    local btn = Instance.new("TextButton", frame)
    btn.Size = UDim2.new(0,50,0,40)
    btn.Position = c.pos
    btn.Text = c.name
    btn.BackgroundColor3 = Color3.fromRGB(80,80,80)

    btn.MouseButton1Down:Connect(function()
        keysDown[c.name] = true
    end)
    btn.MouseButton1Up:Connect(function()
        keysDown[c.name] = false
    end)
    btn.TouchEnded:Connect(function()
        keysDown[c.name] = false
    end)
end

-- Alternar voo
flyButton.MouseButton1Click:Connect(function()
    flying = not flying
    local character = player.Character
    if character and character:FindFirstChild("Humanoid") then
        character.Humanoid.PlatformStand = flying
        if flying then
            if not character.HumanoidRootPart:FindFirstChild("AntiGravity") then
                local antiGrav = Instance.new("BodyVelocity")
                antiGrav.Name = "AntiGravity"
                antiGrav.MaxForce = Vector3.new(0, math.huge, 0)
                antiGrav.Velocity = Vector3.new(0,0,0)
                antiGrav.Parent = character.HumanoidRootPart
            end
        else
            local antiGrav = character.HumanoidRootPart:FindFirstChild("AntiGravity")
            if antiGrav then antiGrav:Destroy() end
        end
    end
end)

-- Loop de voo
runService.RenderStepped:Connect(function(delta)
    if flying then
        local character = player.Character
        if character and character:FindFirstChild("HumanoidRootPart") then
            local hrp = character.HumanoidRootPart
            local camCF = workspace.CurrentCamera.CFrame
            local direction = Vector3.new(0,0,0)

            if keysDown["Frente"] then direction = direction + camCF.LookVector end
            if keysDown["Trás"] then direction = direction - camCF.LookVector end
            if keysDown["Esquerda"] then direction = direction - camCF.RightVector end
            if keysDown["Direita"] then direction = direction + camCF.RightVector end
            if keysDown["Subir"] then direction = direction + Vector3.new(0,1,0) end
            if keysDown["Descer"] then direction = direction + Vector3.new(0,-1,0) end

            if direction.Magnitude > 0 then
                hrp.CFrame = hrp.CFrame + direction.Unit * speed * delta
            end
        end
    end
end)
