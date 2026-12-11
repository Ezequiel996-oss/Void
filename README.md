-- SERVICIOS Y VARIABLES GLOBALES
local Plrs = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local Run = game:GetService("RunService")
local CG = game:GetService("CoreGui")

local LP = Plrs.LocalPlayer
local Char = LP.Character or LP.CharacterAdded:Wait()
LP.CharacterAdded:Connect(function(c) Char = c end)

local scriptCorriendo = true
local golpesActivos = false
local DISTANCIA_TP = -500

-- CREACIÓN DE LA INTERFAZ (COMPACTA)
local targetParent = pcall(function() local t = CG.Name end) and CG or LP:WaitForChild("PlayerGui", 10)
if targetParent:FindFirstChild("MenuGolpesTP") then targetParent.MenuGolpesTP:Destroy() end

local SG = Instance.new("ScreenGui")
SG.Name = "MenuGolpesTP"
SG.Parent = targetParent
SG.ResetOnSpawn = false

local Main = Instance.new("Frame")
Main.Size = UDim2.new(0, 175, 0, 98)
Main.Position = UDim2.new(0.1, 0, 0.25, 0)
Main.BackgroundColor3 = Color3.fromRGB(25, 25, 35)
Main.BorderSizePixel = 0
Main.Active = true
Main.Parent = SG
Instance.new("UICorner", Main).CornerRadius = UDim.new(0, 8)

-- BARRA SUPERIOR
local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, -50, 0, 24)
Title.BackgroundColor3 = Color3.fromRGB(40, 40, 55)
Title.Text = "  Golpes & TP (-500)"
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.TextSize = 12
Title.Font = Enum.Font.SourceSansBold
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.Parent = Main
Instance.new("UICorner", Title).CornerRadius = UDim.new(0, 8)

local MinB = Instance.new("TextButton")
MinB.Position = UDim2.new(1, -50, 0, 0)
MinB.Size = UDim2.new(0, 25, 0, 24)
MinB.BackgroundColor3 = Color3.fromRGB(50, 50, 65)
MinB.Text = "-"
MinB.TextColor3 = Color3.fromRGB(255, 255, 255)
MinB.TextSize = 15
MinB.Font = Enum.Font.SourceSansBold
MinB.Parent = Main
Instance.new("UICorner", MinB).CornerRadius = UDim.new(0, 8)

local CloseB = Instance.new("TextButton")
CloseB.Position = UDim2.new(1, -25, 0, 0)
CloseB.Size = UDim2.new(0, 25, 0, 24)
CloseB.BackgroundColor3 = Color3.fromRGB(60, 40, 40)
CloseB.Text = "X"
CloseB.TextColor3 = Color3.fromRGB(255, 80, 80)
CloseB.TextSize = 13
CloseB.Font = Enum.Font.SourceSansBold
CloseB.Parent = Main
Instance.new("UICorner", CloseB).CornerRadius = UDim.new(0, 8)

local Content = Instance.new("Frame")
Content.Position = UDim2.new(0, 0, 0, 24)
Content.Size = UDim2.new(1, 0, 1, -24)
Content.BackgroundTransparency = 1
Content.Parent = Main

-- BOTÓN 1: RÁFAGA DE GOLPES
local BtnGolpes = Instance.new("TextButton")
BtnGolpes.Position = UDim2.new(0.05, 0, 0.08, 0)
BtnGolpes.Size = UDim2.new(0.9, 0, 0, 28)
BtnGolpes.BackgroundColor3 = Color3.fromRGB(200, 0, 0)
BtnGolpes.Text = "GOLPES: OFF"
BtnGolpes.TextColor3 = Color3.fromRGB(255, 255, 255)
BtnGolpes.Font = Enum.Font.SourceSansBold
BtnGolpes.TextSize = 13
BtnGolpes.Parent = Content
Instance.new("UICorner", BtnGolpes).CornerRadius = UDim.new(0, 5)

-- BOTÓN 2: TELEPORTAR DIRECTO AL VACÍO (-500)
local BtnEjecutarTP = Instance.new("TextButton")
BtnEjecutarTP.Position = UDim2.new(0.05, 0, 0.52, 0)
BtnEjecutarTP.Size = UDim2.new(0.9, 0, 0, 28)
BtnEjecutarTP.BackgroundColor3 = Color3.fromRGB(0, 110, 220)
BtnEjecutarTP.Text = "TELEPORTAR (-500)"
BtnEjecutarTP.TextColor3 = Color3.fromRGB(255, 255, 255)
BtnEjecutarTP.Font = Enum.Font.SourceSansBold
BtnEjecutarTP.TextSize = 13
BtnEjecutarTP.Parent = Content
Instance.new("UICorner", BtnEjecutarTP).CornerRadius = UDim.new(0, 5)

-- ARRASTRE SUAVE (PC Y MÓVIL)
local dragStart, startPos, dragging
Title.InputBegan:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        dragging, dragStart, startPos = true, i.Position, Main.Position
    end
end)
UIS.InputChanged:Connect(function(i)
    if dragging and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
        local d = i.Position - dragStart
        Main.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X, startPos.Y.Scale, startPos.Y.Offset + d.Y)
    end
end)
UIS.InputEnded:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        dragging = false
    end
end)

-- LÓGICA: RÁFAGA DE GOLPES
BtnGolpes.MouseButton1Click:Connect(function()
    if not scriptCorriendo then return end
    golpesActivos = not golpesActivos
    BtnGolpes.Text = golpesActivos and "GOLPES: ULTRA SÓNICO" or "GOLPES: OFF"
    BtnGolpes.BackgroundColor3 = golpesActivos and Color3.fromRGB(0, 200, 0) or Color3.fromRGB(200, 0, 0)

    if golpesActivos then
        task.spawn(function()
            local stepWait = Run.Stepped
            while golpesActivos and scriptCorriendo do
                local tool = Char and Char:FindFirstChildOfClass("Tool")
                if tool then
                    tool:Activate()
                    tool:Activate()
                end
                stepWait:Wait()
            end
        end)
    end
end)

-- LÓGICA: TELEPORTAR DIRECTO (-500)
BtnEjecutarTP.MouseButton1Click:Connect(function()
    if not scriptCorriendo or not Char then return end
    local root = Char:FindFirstChild("HumanoidRootPart")
    if root then
        local nuevaPosicion = root.Position + Vector3.new(0, DISTANCIA_TP, 0)
        Char:PivotTo(CFrame.new(nuevaPosicion))
        
        BtnEjecutarTP.Text = "✅ ¡TP EJECUTADO!"
        BtnEjecutarTP.BackgroundColor3 = Color3.fromRGB(0, 180, 70)
        task.delay(0.8, function()
            if scriptCorriendo then
                BtnEjecutarTP.Text = "TELEPORTAR (-500)"
                BtnEjecutarTP.BackgroundColor3 = Color3.fromRGB(0, 110, 220)
            end
        end)
    end
end)

-- MINIMIZAR Y CERRAR
local minimizado = false
MinB.MouseButton1Click:Connect(function()
    minimizado = not minimizado
    Content.Visible = not minimizado
    Main.Size = minimizado and UDim2.new(0, 175, 0, 24) or UDim2.new(0, 175, 0, 98)
    MinB.Text = minimizado and "+" or "-"
end)

CloseB.MouseButton1Click:Connect(function()
    scriptCorriendo = false
    golpesActivos = false
    SG:Destroy()
end)
