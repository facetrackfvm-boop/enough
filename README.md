--[[
    Script Universal com Rayfield
    Funcionalidades: Aimbot, ESP, Hitbox Expander e mais
    Compatível com a maioria dos jogos de tiro (Arsenal, Jailbreak, etc.)
]]

-- Carregar a biblioteca Rayfield
local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

-- Criar a janela principal
local Window = Rayfield:CreateWindow({
    Name = "Enough Bypass",
    LoadingTitle = "Carregando Script...",
    LoadingSubtitle = "by Enough bypass",
    ConfigurationSaving = {
        Enabled = true,
        FolderName = "UniversalScript",
        FileName = "Config"
    },
    Discord = {
        Enabled = false,
        Invite = "",
        RememberJoins = true
    },
    KeySystem = true
})

-- Criar as guias
local RageTab = Window:CreateTab("Rage", nil)
local AntiAimTab = Window:CreateTab("AntiAim", nil)
local LegitTab = Window:CreateTab("Legit", nil)
local VisualsTab = Window:CreateTab("Visuals", nil)
local MiscTab = Window:CreateTab("Misc", nil)
local SettingsTab = Window:CreateTab("Settings", nil)

-- ================================
-- VARIÁVEIS GLOBAIS
-- ================================
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera
local Mouse = LocalPlayer:GetMouse()

-- Estado das funcionalidades
local AimbotEnabled = false
local AimKey = "MouseButton2" -- Tecla padrão (botão direito)
local FOVRadius = 80
local ESPEnabled = false
local ESPKey = "LeftAlt"
local HitboxExpanderEnabled = false
local HitboxSize = 3

-- Variáveis para ESP
local ESPObjects = {}
local IsESPHolding = false

-- Variáveis para Aimbot
local CurrentTarget = nil
local FOVCircle = nil

-- ================================
-- FUNÇÃO PARA ENCONTRAR INIMIGO MAIS PRÓXIMO
-- ================================
local function GetNearestPlayer()
    local ClosestPlayer = nil
    local ShortestDistance = FOVRadius
    local Center = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
    
    for _, Player in ipairs(Players:GetPlayers()) do
        if Player ~= LocalPlayer and Player.Character and Player.Character:FindFirstChild("Humanoid") and Player.Character.Humanoid.Health > 0 then
            -- Verificar se o inimigo está visível
            local Head = Player.Character:FindFirstChild("Head")
            if Head then
                local ScreenPoint, OnScreen = Camera:WorldToViewportPoint(Head.Position)
                if OnScreen then
                    local Distance = (Vector2.new(ScreenPoint.X, ScreenPoint.Y) - Center).Magnitude
                    if Distance < ShortestDistance then
                        ShortestDistance = Distance
                        ClosestPlayer = Player
                    end
                end
            end
        end
    end
    
    return ClosestPlayer
end

-- ================================
-- AIMBOT
-- ================================
local function DoAimbot()
    if not AimbotEnabled then return end
    
    -- Verificar se a tecla está pressionada
    local KeyPressed = false
    
    if AimKey == "MouseButton1" then
        KeyPressed = UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton1)
    elseif AimKey == "MouseButton2" then
        KeyPressed = UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton2)
    else
        KeyPressed = UserInputService:IsKeyDown(Enum.KeyCode[AimKey])
    end
    
    if KeyPressed then
        local Target = GetNearestPlayer()
        if Target and Target.Character and Target.Character:FindFirstChild("Head") then
            local Head = Target.Character.Head
            local ScreenPoint, OnScreen = Camera:WorldToViewportPoint(Head.Position)
            if OnScreen then
                -- Mover o mouse para o alvo
                mousemoverel(ScreenPoint.X - Mouse.X, ScreenPoint.Y - Mouse.Y)
            end
        end
    end
end

-- ================================
-- DESENHAR FOV CIRCLE
-- ================================
local function CreateFOVCircle()
    local DrawingLib = {}
    
    -- Tenta usar Drawing (para executors que suportam)
    if Drawing and Drawing.new then
        local circle = Drawing.new("Circle")
        circle.Visible = false
        circle.Radius = FOVRadius
        circle.Thickness = 1
        circle.Color = Color3.fromRGB(255, 0, 0)
        circle.Filled = false
        circle.NumSides = 64
        circle.Position = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
        
        return circle
    end
    return nil
end

local function UpdateFOVCircle()
    if FOVCircle and AimbotEnabled then
        FOVCircle.Visible = true
        FOVCircle.Radius = FOVRadius
        FOVCircle.Position = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
    elseif FOVCircle then
        FOVCircle.Visible = false
    end
end

-- ================================
-- ESP (Box ESP + Name ESP)
-- ================================
local function CreateESP(Player)
    if ESPObjects[Player] then return end
    
    local PlayerObjects = {}
    
    -- Criar caixa ESP (usando Drawing se disponível)
    if Drawing and Drawing.new then
        local Box = Drawing.new("Square")
        Box.Visible = false
        Box.Thickness = 1.5
        Box.Color = Color3.fromRGB(0, 255, 0)
        Box.Filled = false
        
        local NameText = Drawing.new("Text")
        NameText.Visible = false
        NameText.Size = 14
        NameText.Center = true
        NameText.Color = Color3.fromRGB(255, 255, 255)
        NameText.Outline = true
        NameText.OutlineColor = Color3.fromRGB(0, 0, 0)
        
        PlayerObjects.Box = Box
        PlayerObjects.NameText = NameText
    end
    
    ESPObjects[Player] = PlayerObjects
end

local function UpdateESP()
    if not ESPEnabled then return end
    
    for Player, Objects in pairs(ESPObjects) do
        if Player and Player.Character and Player.Character:FindFirstChild("Humanoid") and Player.Character.Humanoid.Health > 0 then
            local HumanoidRootPart = Player.Character:FindFirstChild("HumanoidRootPart")
            local Head = Player.Character:FindFirstChild("Head")
            
            if HumanoidRootPart and Head then
                -- Calcular posição da caixa
                local RootPos, OnScreen = Camera:WorldToViewportPoint(HumanoidRootPart.Position)
                local HeadPos = Camera:WorldToViewportPoint(Head.Position)
                
                if OnScreen and HeadPos.Z > 0 then
                    local Height = math.abs(HeadPos.Y - RootPos.Y) * 2
                    local Width = Height * 0.7
                    local TopLeft = Vector2.new(RootPos.X - Width/2, HeadPos.Y - Height/4)
                    
                    -- Atualizar Box
                    if Objects.Box then
                        Objects.Box.Visible = true
                        Objects.Box.Size = Vector2.new(Width, Height)
                        Objects.Box.Position = TopLeft
                    end
                    
                    -- Atualizar Nome
                    if Objects.NameText then
                        Objects.NameText.Visible = true
                        Objects.NameText.Text = Player.Name
                        Objects.NameText.Position = Vector2.new(RootPos.X, HeadPos.Y - Height/4 - 15)
                    end
                else
                    if Objects.Box then Objects.Box.Visible = false end
                    if Objects.NameText then Objects.NameText.Visible = false end
                end
            else
                if Objects.Box then Objects.Box.Visible = false end
                if Objects.NameText then Objects.NameText.Visible = false end
            end
        else
            if Objects.Box then Objects.Box.Visible = false end
            if Objects.NameText then Objects.NameText.Visible = false end
        end
    end
end

local function ClearESP()
    for Player, Objects in pairs(ESPObjects) do
        if Objects.Box then Objects.Box:Remove() end
        if Objects.NameText then Objects.NameText:Remove() end
    end
    ESPObjects = {}
end

-- ================================
-- HITBOX EXPANDER
-- ================================
local HitboxConnections = {}
local OriginalHitboxSizes = {}

local function ExpandHitbox(Player)
    if not HitboxExpanderEnabled then return end
    
    local Character = Player.Character
    if not Character then return end
    
    local HumanoidRootPart = Character:FindFirstChild("HumanoidRootPart")
    if not HumanoidRootPart then return end
    
    -- Verificar se já expandiu
    if HitboxConnections[Player] then return end
    
    -- Criar parte de hitbox
    local HitboxPart = Instance.new("Part")
    HitboxPart.Size = Vector3.new(HitboxSize, HitboxSize, HitboxSize)
    HitboxPart.Transparency = 1
    HitboxPart.CanCollide = false
    HitboxPart.Anchored = false
    HitboxPart.Massless = true
    HitboxPart.Name = "ExpandedHitbox"
    
    -- Criar solda
    local Weld = Instance.new("WeldConstraint")
    Weld.Part0 = HumanoidRootPart
    Weld.Part1 = HitboxPart
    Weld.Parent = HitboxPart
    
    HitboxPart.Parent = Character
    
    -- Salvar referências
    HitboxConnections[Player] = {
        Part = HitboxPart,
        Weld = Weld
    }
end

local function RemoveHitboxExpansion(Player)
    if HitboxConnections[Player] then
        if HitboxConnections[Player].Part then
            HitboxConnections[Player].Part:Destroy()
        end
        HitboxConnections[Player] = nil
    end
end

local function UpdateAllHitboxes()
    if HitboxExpanderEnabled then
        for _, Player in ipairs(Players:GetPlayers()) do
            if Player ~= LocalPlayer then
                ExpandHitbox(Player)
            end
        end
    else
        for Player, _ in pairs(HitboxConnections) do
            RemoveHitboxExpansion(Player)
        end
    end
end

local function UpdateHitboxSize()
    for Player, Data in pairs(HitboxConnections) do
        if Data and Data.Part then
            Data.Part.Size = Vector3.new(HitboxSize, HitboxSize, HitboxSize)
        end
    end
end

-- ================================
-- EVENTOS DE JOGADORES
-- ================================
Players.PlayerAdded:Connect(function(Player)
    if HitboxExpanderEnabled and Player ~= LocalPlayer then
        ExpandHitbox(Player)
    end
    
    if ESPEnabled then
        CreateESP(Player)
    end
    
    Player.CharacterAdded:Connect(function(Character)
        if HitboxExpanderEnabled and Player ~= LocalPlayer then
            wait(0.5)
            ExpandHitbox(Player)
        end
    end)
end)

Players.PlayerRemoving:Connect(function(Player)
    RemoveHitboxExpansion(Player)
    if ESPObjects[Player] then
        if ESPObjects[Player].Box then ESPObjects[Player].Box:Remove() end
        if ESPObjects[Player].NameText then ESPObjects[Player].NameText:Remove() end
        ESPObjects[Player] = nil
    end
end)

-- ================================
-- LOOP PRINCIPAL
-- ================================
RunService.RenderStepped:Connect(function()
    -- Aimbot
    DoAimbot()
    
    -- Atualizar FOV Circle
    UpdateFOVCircle()
    
    -- ESP (verificar tecla)
    if ESPEnabled then
        local KeyDown = false
        
        if ESPKey == "LeftAlt" then
            KeyDown = UserInputService:IsKeyDown(Enum.KeyCode.LeftAlt)
        elseif ESPKey == "RightShift" then
            KeyDown = UserInputService:IsKeyDown(Enum.KeyCode.RightShift)
        else
            KeyDown = UserInputService:IsKeyDown(Enum.KeyCode[ESPKey])
        end
        
        IsESPHolding = KeyDown
        
        if IsESPHolding then
            UpdateESP()
        else
            -- Esconder ESP quando não está segurando
            for _, Objects in pairs(ESPObjects) do
                if Objects.Box then Objects.Box.Visible = false end
                if Objects.NameText then Objects.NameText.Visible = false end
            end
        end
    end
end)

-- ================================
-- GUI - GUIA LEGIT
-- ================================
local LegitSection = LegitTab:CreateSection("Aimbot Settings")

-- Checkbox Aimbot
LegitTab:CreateToggle({
    Name = "Aimbot",
    CurrentValue = false,
    Flag = "LegitAimbot",
    Callback = function(Value)
        AimbotEnabled = Value
        
        if Value and not FOVCircle then
            FOVCircle = CreateFOVCircle()
        elseif not Value and FOVCircle then
            FOVCircle.Visible = false
        end
    end
})

-- Dropdown Aim Key
LegitTab:CreateDropdown({
    Name = "Aim Key",
    Options = {"MouseButton1", "MouseButton2", "Q", "E", "F"},
    CurrentOption = "MouseButton2",
    Flag = "AimKey",
    Callback = function(Option)
        AimKey = Option
    end
})

-- Slider FOV
LegitTab:CreateSlider({
    Name = "FOV",
    Range = {0, 200},
    Increment = 1,
    Suffix = "px",
    CurrentValue = 80,
    Flag = "FOVRadius",
    Callback = function(Value)
        FOVRadius = Value
        if FOVCircle then
            FOVCircle.Radius = Value
        end
    end
})

-- ================================
-- GUI - GUIA VISUALS
-- ================================
local VisualsSection = VisualsTab:CreateSection("ESP Settings")

-- Checkbox ESP
VisualsTab:CreateToggle({
    Name = "ESP",
    CurrentValue = false,
    Flag = "VisualsESP",
    Callback = function(Value)
        ESPEnabled = Value
        
        if Value then
            -- Criar ESP para todos os jogadores
            for _, Player in ipairs(Players:GetPlayers()) do
                if Player ~= LocalPlayer then
                    CreateESP(Player)
                end
            end
        else
            ClearESP()
        end
    end
})

-- Dropdown ESP Key
VisualsTab:CreateDropdown({
    Name = "ESP Key",
    Options = {"X", "C", "V", "LeftAlt", "RightShift"},
    CurrentOption = "LeftAlt",
    Flag = "ESPKey",
    Callback = function(Option)
        ESPKey = Option
    end
})

-- Slider Hitbox Expander
VisualsTab:CreateSlider({
    Name = "Hitbox Expander",
    Range = {0, 10},
    Increment = 0.5,
    Suffix = "size",
    CurrentValue = 0,
    Flag = "HitboxSize",
    Callback = function(Value)
        HitboxSize = Value
        HitboxExpanderEnabled = Value > 0
        
        if HitboxExpanderEnabled then
            UpdateAllHitboxes()
            UpdateHitboxSize()
        else
            UpdateAllHitboxes() -- Remove todas as expansões
        end
    end
})

-- ================================
-- GUI - GUIA MISC (Informações)
-- ================================
local MiscSection = MiscTab:CreateSection("Informações")

MiscTab:CreateParagraph({
    Title = "Como usar:",
    Content = "Aimbot: Ative e mantenha a tecla pressionada\nESP: Ative e mantenha a tecla pressionada\nHitbox: Ajuste o slider para aumentar o hitbox"
})

-- ================================
-- GUI - GUIA SETTINGS
-- ================================
local SettingsSection = SettingsTab:CreateSection("Configurações do Rayfield")

-- Botão para mostrar/ocultar UI
SettingsTab:CreateButton({
    Name = "Toggle UI (K)",
    Callback = function()
        Rayfield:Toggle()
    end
})

-- Notificação de script carregado
Rayfield:Notify({
    Title = "Script Carregado",
    Content = "Todas as funcionalidades estão prontas!",
    Duration = 3
})

-- Inicializar FOV Circle quando a câmera estiver pronta
wait(1)
if AimbotEnabled then
    FOVCircle = CreateFOVCircle()
end

-- Ajustar FOV Circle quando a viewport mudar
Camera:GetPropertyChangedSignal("ViewportSize"):Connect(function()
    if FOVCircle then
        FOVCircle.Position = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
    end
end)

print("Script carregado com sucesso!")
