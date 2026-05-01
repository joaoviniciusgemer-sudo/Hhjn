-- Script Mobile para Delta Executor
local Player = game.Players.LocalPlayer
local PlayerGui = Player:WaitForChild("PlayerGui")

-- Criando a Interface Adaptada para Mobile
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "DeltaMobileTP"
ScreenGui.Parent = PlayerGui
ScreenGui.ResetOnSpawn = false

-- Frame Principal (Tamanho amigável para dedos)
local MainFrame = Instance.new("Frame")
MainFrame.Size = UDim2.new(0, 280, 0, 320)
MainFrame.Position = UDim2.new(0.5, -140, 0.4, -160)
MainFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
MainFrame.BorderSizePixel = 0
MainFrame.Active = true
MainFrame.Draggable = true 
MainFrame.Parent = ScreenGui

-- Arredondar bordas (Opcional, mas melhora o visual no celular)
local UICorner = Instance.new("UICorner")
UICorner.CornerRadius = UDim.new(0, 10)
UICorner.Parent = MainFrame

-- Título
local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, 0, 0, 45)
Title.Text = "TELEPORTE MOBILE"
Title.TextColor3 = Color3.white
Title.Font = Enum.Font.GothamBold
Title.TextSize = 16
Title.BackgroundColor3 = Color3.fromRGB(45, 45, 45)
Title.Parent = MainFrame
Instance.new("UICorner", Title).CornerRadius = UDim.new(0, 10)

-- TextBox: Exibir Coordenadas (Leitura)
local DisplayCoords = Instance.new("TextBox")
DisplayCoords.Size = UDim2.new(0.9, 0, 0, 45)
DisplayCoords.Position = UDim2.new(0.05, 0, 0.2, 0)
DisplayCoords.PlaceholderText = "Coordenadas Atuais"
DisplayCoords.Text = ""
DisplayCoords.TextColor3 = Color3.fromRGB(200, 200, 200)
DisplayCoords.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
DisplayCoords.ClearTextOnFocus = false
DisplayCoords.Parent = MainFrame

-- Botão: Obter Coordenadas
local GetBtn = Instance.new("TextButton")
GetBtn.Size = UDim2.new(0.9, 0, 0, 45)
GetBtn.Position = UDim2.new(0.05, 0, 0.38, 0)
GetBtn.Text = "OBTER POSIÇÃO"
GetBtn.BackgroundColor3 = Color3.fromRGB(60, 120, 255)
GetBtn.TextColor3 = Color3.white
GetBtn.Font = Enum.Font.GothamBold
GetBtn.Parent = MainFrame
Instance.new("UICorner", GetBtn)

-- TextBox: Input (Colar Coordenadas)
local InputCoords = Instance.new("TextBox")
InputCoords.Size = UDim2.new(0.9, 0, 0, 45)
InputCoords.Position = UDim2.new(0.05, 0, 0.58, 0)
InputCoords.PlaceholderText = "Cole aqui: X, Y, Z"
InputCoords.Text = ""
InputCoords.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
InputCoords.TextColor3 = Color3.white
InputCoords.Parent = MainFrame

-- Botão: Teleportar
local TeleBtn = Instance.new("TextButton")
TeleBtn.Size = UDim2.new(0.9, 0, 0, 45)
TeleBtn.Position = UDim2.new(0.05, 0, 0.76, 0)
TeleBtn.Text = "TELEPORTAR AGORA"
TeleBtn.BackgroundColor3 = Color3.fromRGB(40, 180, 100)
TeleBtn.TextColor3 = Color3.white
TeleBtn.Font = Enum.Font.GothamBold
TeleBtn.Parent = MainFrame
Instance.new("UICorner", TeleBtn)

--- Lógica de Funcionamento ---

GetBtn.MouseButton1Click:Connect(function()
    local char = Player.Character
    local root = char and char:FindFirstChild("HumanoidRootPart")
    
    if root then
        local p = root.Position
        -- Formatação com 2 casas decimais para precisão
        local posText = string.format("%.2f, %.2f, %.2f", p.X, p.Y, p.Z)
        DisplayCoords.Text = posText
        
        -- No Mobile, isso abre o teclado e seleciona o texto para copiar
        DisplayCoords:CaptureFocus()
        DisplayCoords.SelectionStart = 1
        DisplayCoords.CursorPosition = #DisplayCoords.Text + 1
    else
        warn("Erro: Personagem não encontrado")
    end
end)

TeleBtn.MouseButton1Click:Connect(function()
    local char = Player.Character
    local root = char and char:FindFirstChild("HumanoidRootPart")
    
    if root then
        local text = InputCoords.Text
        local coords = {}
        
        -- Extrair números da string (ignora espaços e vírgulas)
        for num in string.gmatch(text, "[^,]+") do
            table.insert(coords, tonumber(num))
        end
        
        if #coords >= 3 and coords[1] and coords[2] and coords[3] then
            -- Executa o teleporte
            root.CFrame = CFrame.new(coords[1], coords[2], coords[3])
            print("Teleportado para: " .. text)
        else
            warn("Formato inválido! Use X, Y, Z")
        end
    end
end)

-- Botão de fechar pequeno no canto
local Close = Instance.new("TextButton")
Close.Size = UDim2.new(0, 30, 0, 30)
Close.Position = UDim2.new(1, -35, 0, 5)
Close.Text = "X"
Close.TextColor3 = Color3.white
Close.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
Close.Parent = MainFrame
Instance.new("UICorner", Close)
Close.MouseButton1Click:Connect(function() ScreenGui:Destroy() end)
