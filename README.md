-- ============================================
-- ZZZ v4 - Professional Panel Script
-- Laboratorio Brainrot Game Enhancement
-- Pronto para Executor
-- ============================================

-- Detectar ambiente (Roblox ou outro)
local isRoblox = pcall(function() return game end)

if isRoblox then
    -- ==================== VERSÃO ROBLOX ====================
    local Players = game:GetService("Players")
    local UserInputService = game:GetService("UserInputService")
    local RunService = game:GetService("RunService")
    
    local player = Players.LocalPlayer
    local playerGui = player:WaitForChild("PlayerGui")
    local camera = workspace.CurrentCamera
    
    -- Color Scheme
    local colors = {
        primary = Color3.fromRGB(51, 76, 127),      -- Azul profissional
        secondary = Color3.fromRGB(25, 25, 25),     -- Preto
        accent = Color3.fromRGB(0, 255, 179),       -- Ciano/Verde
        text = Color3.fromRGB(255, 255, 255),       -- Branco
        danger = Color3.fromRGB(255, 51, 51)        -- Vermelho
    }
    
    -- Panel Configuration
    local panelConfig = {
        width = 280,
        height = 400,
        minWidth = 60,
        minHeight = 60,
        cornerRadius = 12,
        animationDuration = 0.4
    }
    
    -- Global Variables
    local mainPanel = nil
    local isMinimized = false
    local panelButtons = {}
    
    -- ============================================
    -- FUNÇÕES AUXILIARES
    -- ============================================
    
    local function createButton(parent, position, size, label, callback)
        local button = Instance.new("TextButton")
        button.Parent = parent
        button.Position = position
        button.Size = size
        button.Text = label
        button.Font = Enum.Font.GothamBold
        button.TextSize = 14
        button.TextColor3 = colors.secondary
        button.BackgroundColor3 = colors.accent
        button.BackgroundTransparency = 0
        button.BorderSizePixel = 0
        
        -- Efeito de hover
        local originalColor = colors.accent
        button.MouseEnter:Connect(function()
            button.BackgroundColor3 = Color3.fromRGB(0, 200, 150)
        end)
        
        button.MouseLeave:Connect(function()
            button.BackgroundColor3 = originalColor
        end)
        
        -- Corner radius
        local corner = Instance.new("UICorner")
        corner.CornerRadius = UDim.new(0, 8)
        corner.Parent = button
        
        -- Callback
        button.MouseButton1Click:Connect(function()
            if callback then callback() end
        end)
        
        table.insert(panelButtons, button)
        return button
    end
    
    local function animatePanel(panel, properties, duration)
        local startTime = tick()
        local startProperties = {}
        
        for prop, endValue in pairs(properties) do
            startProperties[prop] = panel[prop]
        end
        
        local connection
        connection = RunService.RenderStepped:Connect(function()
            local elapsed = tick() - startTime
            local progress = math.min(elapsed / duration, 1)
            
            for prop, endValue in pairs(properties) do
                if typeof(endValue) == "UDim2" then
                    local startVal = startProperties[prop]
                    panel[prop] = UDim2.new(
                        startVal.X.Scale + (endValue.X.Scale - startVal.X.Scale) * progress,
                        startVal.X.Offset + (endValue.X.Offset - startVal.X.Offset) * progress,
                        startVal.Y.Scale + (endValue.Y.Scale - startVal.Y.Scale) * progress,
                        startVal.Y.Offset + (endValue.Y.Offset - startVal.Y.Offset) * progress
                    )
                elseif typeof(endValue) == "number" then
                    panel[prop] = startProperties[prop] + (endValue - startProperties[prop]) * progress
                end
            end
            
            if progress >= 1 then
                connection:Disconnect()
            end
        end)
    end
    
    -- ============================================
    -- SISTEMA DE PAINEL
    -- ============================================
    
    local function createMainPanel()
        -- Main Frame
        mainPanel = Instance.new("Frame")
        mainPanel.Parent = playerGui
        mainPanel.Name = "ZzzPanel"
        mainPanel.Size = UDim2.new(0, panelConfig.width, 0, panelConfig.height)
        mainPanel.Position = UDim2.new(0, 20, 0, 20)
        mainPanel.BackgroundColor3 = colors.primary
        mainPanel.BorderSizePixel = 0
        mainPanel.Draggable = true
        mainPanel.Active = true
        
        -- Corner radius
        local corner = Instance.new("UICorner")
        corner.CornerRadius = UDim.new(0, 12)
        corner.Parent = mainPanel
        
        -- Stroke/Border
        local stroke = Instance.new("UIStroke")
        stroke.Color = colors.accent
        stroke.Thickness = 2
        stroke.Parent = mainPanel
        
        -- ========== HEADER ==========
        local header = Instance.new("Frame")
        header.Parent = mainPanel
        header.Name = "Header"
        header.Size = UDim2.new(1, 0, 0, 40)
        header.Position = UDim2.new(0, 0, 0, 0)
        header.BackgroundColor3 = colors.accent
        header.BorderSizePixel = 0
        
        local headerCorner = Instance.new("UICorner")
        headerCorner.CornerRadius = UDim.new(0, 12)
        headerCorner.Parent = header
        
        -- Header Text
        local headerText = Instance.new("TextLabel")
        headerText.Parent = header
        headerText.Size = UDim2.new(0.7, 0, 1, 0)
        headerText.Position = UDim2.new(0.05, 0, 0, 0)
        headerText.Text = "ZZZ Panel v4"
        headerText.Font = Enum.Font.GothamBold
        headerText.TextSize = 16
        headerText.TextColor3 = colors.secondary
        headerText.BackgroundTransparency = 1
        headerText.TextXAlignment = Enum.TextXAlignment.Left
        
        -- Minimize Button
        local minimizeBtn = Instance.new("TextButton")
        minimizeBtn.Parent = header
        minimizeBtn.Name = "MinimizeBtn"
        minimizeBtn.Size = UDim2.new(0.2, -5, 1, -5)
        minimizeBtn.Position = UDim2.new(0.8, 5, 0, 2.5)
        minimizeBtn.Text = "−"
        minimizeBtn.Font = Enum.Font.GothamBold
        minimizeBtn.TextSize = 20
        minimizeBtn.TextColor3 = colors.text
        minimizeBtn.BackgroundColor3 = colors.danger
        minimizeBtn.BorderSizePixel = 0
        
        local btnCorner = Instance.new("UICorner")
        btnCorner.CornerRadius = UDim.new(0, 5)
        btnCorner.Parent = minimizeBtn
        
        minimizeBtn.MouseButton1Click:Connect(function()
            toggleMinimize()
        end)
        
        -- ========== CONTENT CONTAINER ==========
        local contentContainer = Instance.new("Frame")
        contentContainer.Parent = mainPanel
        contentContainer.Name = "ContentContainer"
        contentContainer.Size = UDim2.new(1, -20, 1, -60)
        contentContainer.Position = UDim2.new(0, 10, 0, 50)
        contentContainer.BackgroundTransparency = 1
        contentContainer.BorderSizePixel = 0
        
        -- UIListLayout para organizar botões
        local listLayout = Instance.new("UIListLayout")
        listLayout.Parent = contentContainer
        listLayout.Padding = UDim.new(0, 8)
        listLayout.FillDirection = Enum.FillDirection.Vertical
        listLayout.SortOrder = Enum.SortOrder.LayoutOrder
        
        -- ========== BOTÕES ==========
        local buttons = {
            {label = "🎮 Modo Fácil", callback = function()
                print("Modo Fácil ativado!")
                showNotification("✅ Modo Fácil ativado!", 1.5)
            end},
            {label = "⚡ Modo Difícil", callback = function()
                print("Modo Difícil ativado!")
                showNotification("✅ Modo Difícil ativado!", 1.5)
            end},
            {label = "🏆 Ver Ranking", callback = function()
                print("Abrindo Ranking...")
                showNotification("📊 Abrindo Ranking!", 1.5)
            end},
            {label = "⚙️ Configurações", callback = function()
                print("Abrindo Configurações...")
                showNotification("⚙️ Abrindo Configurações!", 1.5)
            end},
            {label = "❌ Sair", callback = function()
                print("Saindo do jogo...")
                showNotification("👋 Saindo!", 1.5)
            end}
        }
        
        for i, btnData in ipairs(buttons) do
            local btn = Instance.new("TextButton")
            btn.Parent = contentContainer
            btn.Name = "Btn" .. i
            btn.Size = UDim2.new(1, 0, 0, 35)
            btn.Text = btnData.label
            btn.Font = Enum.Font.Gotham
            btn.TextSize = 13
            btn.TextColor3 = colors.secondary
            btn.BackgroundColor3 = colors.accent
            btn.BorderSizePixel = 0
            btn.LayoutOrder = i
            
            local btnCorner = Instance.new("UICorner")
            btnCorner.CornerRadius = UDim.new(0, 8)
            btnCorner.Parent = btn
            
            -- Hover effect
            btn.MouseEnter:Connect(function()
                btn.BackgroundColor3 = Color3.fromRGB(0, 200, 150)
            end)
            
            btn.MouseLeave:Connect(function()
                btn.BackgroundColor3 = colors.accent
            end)
            
            btn.MouseButton1Click:Connect(btnData.callback)
            table.insert(panelButtons, btn)
        end
        
        -- Animação de entrada
        mainPanel.Position = UDim2.new(0, 20, 0, -panelConfig.height)
        animatePanel(mainPanel, {Position = UDim2.new(0, 20, 0, 20)}, panelConfig.animationDuration)
    end
    
    -- ============================================
    -- FUNÇÕES DE CONTROLE
    -- ============================================
    
    function toggleMinimize()
        isMinimized = not isMinimized
        
        if isMinimized then
            animatePanel(mainPanel, {
                Size = UDim2.new(0, panelConfig.minWidth, 0, panelConfig.minHeight)
            }, panelConfig.animationDuration)
            
            for i, button in ipairs(panelButtons) do
                button.Visible = false
            end
            mainPanel:FindFirstChild("Header").Visible = false
        else
            animatePanel(mainPanel, {
                Size = UDim2.new(0, panelConfig.width, 0, panelConfig.height)
            }, panelConfig.animationDuration)
            
            for i, button in ipairs(panelButtons) do
                button.Visible = true
            end
            mainPanel:FindFirstChild("Header").Visible = true
        end
    end
    
    function showNotification(message, duration)
        duration = duration or 2
        
        local notification = Instance.new("TextLabel")
        notification.Parent = playerGui
        notification.Name = "Notification"
        notification.Size = UDim2.new(0, 300, 0, 50)
        notification.Position = UDim2.new(0.5, -150, 0, 100)
        notification.Text = message
        notification.Font = Enum.Font.Gotham
        notification.TextSize = 14
        notification.TextColor3 = colors.accent
        notification.BackgroundColor3 = colors.primary
        notification.BorderSizePixel = 0
        
        local corner = Instance.new("UICorner")
        corner.CornerRadius = UDim.new(0, 8)
        corner.Parent = notification
        
        local stroke = Instance.new("UIStroke")
        stroke.Color = colors.accent
        stroke.Thickness = 1
        stroke.Parent = notification
        
        game:GetService("Debris"):AddItem(notification, duration)
    end
    
    -- ============================================
    -- INICIALIZAÇÃO
    -- ============================================
    
    print("🚀 ZZZ Panel v4 carregado com sucesso!")
    showNotification("✨ ZZZ Panel v4 carregado!", 2)
    createMainPanel()

else
    -- ==================== VERSÃO GENÉRICA ====================
    print("⚠️ Script não detectou ambiente Roblox. Certifique-se de executar em Roblox!")
end
