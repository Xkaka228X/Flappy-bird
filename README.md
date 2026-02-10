-- Flappy Bird: Balanced Physics Edition
local Player = game.Players.LocalPlayer
local PlayerGui = Player:WaitForChild("PlayerGui")

if PlayerGui:FindFirstChild("FlappyBalanced") then PlayerGui.FlappyBalanced:Destroy() end

local ScreenGui = Instance.new("ScreenGui", PlayerGui)
ScreenGui.Name = "FlappyBalanced"

-- Компактное окно
local MainFrame = Instance.new("Frame", ScreenGui)
MainFrame.Size = UDim2.new(0, 300, 0, 420)
MainFrame.Position = UDim2.new(0.5, -150, 0.5, -210)
MainFrame.BackgroundColor3 = Color3.fromRGB(113, 197, 207)
MainFrame.Active = true
MainFrame.Draggable = true
Instance.new("UICorner", MainFrame)

-- Верхняя панель
local TopBar = Instance.new("Frame", MainFrame)
TopBar.Size = UDim2.new(1, 0, 0, 35)
TopBar.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
Instance.new("UICorner", TopBar)

local CloseBtn = Instance.new("TextButton", TopBar)
CloseBtn.Size = UDim2.new(0, 35, 1, 0); CloseBtn.Position = UDim2.new(1, -35, 0, 0)
CloseBtn.Text = "X"; CloseBtn.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
CloseBtn.TextColor3 = Color3.new(1, 1, 1); CloseBtn.Font = "GothamBold"
CloseBtn.MouseButton1Click:Connect(function() ScreenGui:Destroy() end)

local RestartBtn = Instance.new("TextButton", TopBar)
RestartBtn.Size = UDim2.new(0, 80, 0, 25); RestartBtn.Position = UDim2.new(0, 5, 0, 5)
RestartBtn.Text = "RESTART"; RestartBtn.BackgroundColor3 = Color3.fromRGB(0, 150, 200)
RestartBtn.TextColor3 = Color3.new(1, 1, 1); RestartBtn.TextSize = 12; RestartBtn.Font = "GothamBold"

_G.FlappyBest = _G.FlappyBest or 0
local BestLabel = Instance.new("TextLabel", TopBar)
BestLabel.Size = UDim2.new(0, 80, 1, 0); BestLabel.Position = UDim2.new(0, 90, 0, 0)
BestLabel.Text = "BEST: " .. _G.FlappyBest; BestLabel.TextColor3 = Color3.fromRGB(255, 215, 0)
BestLabel.BackgroundTransparency = 1; BestLabel.Font = "GothamBold"; BestLabel.TextSize = 14

-- Поле
local GameBoard = Instance.new("Frame", MainFrame)
GameBoard.Size = UDim2.new(1, -10, 1, -120); GameBoard.Position = UDim2.new(0, 5, 0, 45)
GameBoard.BackgroundTransparency = 0.9; GameBoard.ClipsDescendants = true

local bird = Instance.new("Frame", GameBoard)
bird.Size = UDim2.new(0, 26, 0, 20); bird.BackgroundColor3 = Color3.fromRGB(255, 230, 0)
Instance.new("UICorner", bird)

local ScoreLabel = Instance.new("TextLabel", GameBoard)
ScoreLabel.Size = UDim2.new(1, 0, 0, 40); ScoreLabel.Text = "0"
ScoreLabel.TextColor3 = Color3.new(1,1,1); ScoreLabel.TextSize = 30; ScoreLabel.BackgroundTransparency = 1; ScoreLabel.Font = "GothamBold"

-- Кнопка UP
local UpBtn = Instance.new("TextButton", MainFrame)
UpBtn.Size = UDim2.new(1, -20, 0, 60); UpBtn.Position = UDim2.new(0, 10, 1, -70)
UpBtn.Text = "JUMP ↑"; UpBtn.BackgroundColor3 = Color3.fromRGB(50, 180, 50)
UpBtn.TextColor3 = Color3.new(1, 1, 1); UpBtn.Font = "GothamBold"; UpBtn.TextSize = 25
Instance.new("UICorner", UpBtn)

-- НАСТРОЙКИ ФИЗИКИ (Мягче)
local velocity = 0
local gravity = 0.35 -- Было 0.5, теперь падает медленнее
local flapPower = -5.5 -- Было -7, теперь прыжок не такой резкий
local pipes = {}
local playing = true
local score = 0

local function reset()
    for _, p in pairs(pipes) do p.top:Destroy(); p.bot:Destroy() end
    pipes = {}; score = 0; velocity = 0; playing = true
    bird.Position = UDim2.new(0, 40, 0.4, 0)
    ScoreLabel.Text = "0"
    BestLabel.Text = "BEST: " .. _G.FlappyBest
end

RestartBtn.MouseButton1Click:Connect(reset)
UpBtn.MouseButton1Click:Connect(function() if playing then velocity = flapPower end end)

local function spawnPipe()
    local gapY = math.random(30, 170)
    local gapSize = 100 -- Чуть увеличил проход
    local topP = Instance.new("Frame", GameBoard)
    topP.Size = UDim2.new(0, 50, 0, gapY); topP.Position = UDim2.new(1, 0, 0, 0); topP.BackgroundColor3 = Color3.fromRGB(40, 120, 40)
    local botP = Instance.new("Frame", GameBoard)
    botP.Size = UDim2.new(0, 50, 1, -(gapY + gapSize)); botP.Position = UDim2.new(1, 0, 0, gapY + gapSize); botP.BackgroundColor3 = Color3.fromRGB(40, 120, 40)
    table.insert(pipes, {top = topP, bot = botP, x = 300, passed = false})
end

reset()

task.spawn(function()
    local timer = 0
    while ScreenGui.Parent do
        if playing then
            timer = timer + 1
            if timer >= 80 then spawnPipe(); timer = 0 end
            
            velocity = velocity + gravity
            bird.Position = UDim2.new(0, 40, 0, bird.Position.Y.Offset + velocity)
            
            if bird.Position.Y.Offset < -20 or bird.Position.Y.Offset > GameBoard.AbsoluteSize.Y then playing = false end
            
            for i = #pipes, 1, -1 do
                local p = pipes[i]
                p.x = p.x - 2.5 -- Замедлил движение труб
                p.top.Position = UDim2.new(0, p.x, 0, 0)
                p.bot.Position = UDim2.new(0, p.x, 0, p.bot.Position.Y.Offset)
                
                if p.x < 66 and p.x > 14 then
                    if bird.Position.Y.Offset < p.top.Size.Y.Offset or bird.Position.Y.Offset + 20 > p.bot.Position.Y.Offset then
                        playing = false
                    end
                end
                
                if not p.passed and p.x < 40 then
                    p.passed = true; score = score + 1; ScoreLabel.Text = score
                end
                
                if p.x < -60 then p.top:Destroy(); p.bot:Destroy(); table.remove(pipes, i) end
            end
            
            if not playing then
                if score > _G.FlappyBest then _G.FlappyBest = score end
                BestLabel.Text = "BEST: " .. _G.FlappyBest
                ScoreLabel.Text = "GAME OVER"
            end
        end
        task.wait(0.016)
    end
end)
