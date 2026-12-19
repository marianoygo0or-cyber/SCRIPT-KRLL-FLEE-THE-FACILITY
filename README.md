--[[ KRLL X V18.08 - BLOCO 1/10 ]]

local P, R, U, T = game:GetService("Players"), game:GetService("RunService"), game:GetService("UserInputService"), game:GetService("TweenService")
local Lighting = game:GetService("Lighting")
local MarketplaceService = game:GetService("MarketplaceService")
local lp = P.LocalPlayer
local pg = lp:WaitForChild("PlayerGui")

local Conexoes = {}
local rodando = true

local function Conectar(evento, funcao)
    local conn = evento:Connect(funcao)
    table.insert(Conexoes, conn)
    return conn
end

local function LimparConexoes()
    rodando = false
    for _, conn in ipairs(Conexoes) do
        pcall(function()
            if conn and typeof(conn) == "RBXScriptConnection" then
                conn:Disconnect()
            end
        end)
    end
    Conexoes = {}
end

pcall(function()
    if pg:FindFirstChild("KRLLX_UI") then pg.KRLLX_UI:Destroy() end
    local h = gethui and gethui()
    if h and h:FindFirstChild("KRLLX_UI") then h.KRLLX_UI:Destroy() end
end)

local sg = Instance.new("ScreenGui")
sg.Name = "KRLLX_UI"
sg.IgnoreGuiInset = true
sg.ResetOnSpawn = false
sg.DisplayOrder = 100
sg.Parent = pg

local function C(c, p, f)
    local o = Instance.new(c)
    for k, v in pairs(p) do o[k] = v end
    o.Parent = f
    return o
end
--[[ KRLL X V18.08 - BLOCO 2/10 ]]

local TC = Color3.fromRGB(58, 190, 255)
local W = Color3.new(1, 1, 1)
local DB = Color3.fromRGB(20, 20, 20)
local PANEL_GRAY = Color3.fromRGB(30, 30, 34)
local TAB_OFF = Color3.fromRGB(42, 42, 48)
local BOX_BG = Color3.fromRGB(45, 45, 50)

local op = false
local savedMbPos = UDim2.new(0.5, -175, 0, 50)

local exName = "Mobile"
pcall(function()
    local executor = identifyexecutor()
    if type(executor) == "string" and executor ~= "" then
        exName = executor
    end
end)

local mapName = game.Name
local gameId = game.PlaceId
if gameId == 0 then gameId = game.GameId end

local pcallSuccess, gameInfo = pcall(function()
    return MarketplaceService:GetProductInfo(gameId)
end)
if pcallSuccess and gameInfo and gameInfo.Name and gameInfo.Name ~= "" then
    mapName = gameInfo.Name
end

local AI = "rbxthumb://type=Avatar&id="..lp.UserId.."&w=420&h=420"
local POKE_ID = "rbxassetid://81020759420821"

local Lang = "pt"
local L_UI = {
    pt = {
        creditos = "CREDITOS", principal = "PRINCIPAL", esp = "ESP", teleporte = "TELEPORTE", config = "CONFIG",
        vel = "Velocidade", pulo = "Pulo",
        mapa = "MAPA", tempo = "TEMPO DE CRIACAO", desc = "Esse Script foi desenvolvido em 7 ou 8 meses de muito trabalho e dedicacao.", online = "Jogadores online",
        criador = "criador: YGOR", ajudante = "ajudante: Vinicius",
        fechar_titulo = "FECHAR O K R L L X?", sim = "SIM", nao = "NAO",
        loading = "Carregando...",
        puloInf = "PULO INFINITO", puloInfSub = "Pule quantas vezes quiser no ar",
        fullbright = "FULLBRIGHT", fullbrightSub = "Ve no escuro (otimizado)",
        noclip = "NOCLIP", noclipSub = "Atravessa paredes (desativa ao deitar)",
        antiLag = "ANTI-LAG", antiLagSub = "Remove fumaca, luzes, etc.",
        fly = "FLY", flySub = "Voe livremente com WASD + Space/Shift",
        espComp = "ESP COMPUTADORES", espCompSub = "Mostra os PCs no mapa",
        espPlay = "ESP PLAYERS", espPlaySub = "Sobreviventes e Besta",
        espSai = "ESP SAIDA", espSaiSub = "Mostra a porta de saida",
        espCap = "ESP CAPSULAS", espCapSub = "Mostra as capsulas",
        marretao = "MARRETAO", pronto = "PRONTO", saida = "SAIDA", studs = "studs",
        tpBloq = "TELEPORTE BLOQUEADO", tpMsg = "Opcoes de teleporte removidas por seguranca (Anti-Cheat).",
        cfgEmBreve = "CONFIG - Em breve"
    },
    en = {
        creditos = "CREDITS", principal = "MAIN", esp = "ESP", teleporte = "TELEPORT", config = "CONFIG",
        vel = "Speed", pulo = "Jump",
        mapa = "MAP", tempo = "CREATION TIME", desc = "This Script was developed over 7 or 8 months of hard work and dedication.", online = "Players online",
        criador = "creator: YGOR", ajudante = "helper: Vinicius",
        fechar_titulo = "CLOSE K R L L X?", sim = "YES", nao = "NO",
        loading = "Loading...",
        puloInf = "INFINITE JUMP", puloInfSub = "Jump as many times as you want in the air",
        fullbright = "FULLBRIGHT", fullbrightSub = "See in the dark (optimized)",
        noclip = "NOCLIP", noclipSub = "Walk through walls (disables when down)",
        antiLag = "ANTI-LAG", antiLagSub = "Remove smoke, lights, etc.",
        fly = "FLY", flySub = "Fly freely with WASD + Space/Shift",
        espComp = "COMPUTER ESP", espCompSub = "Shows PCs on the map",
        espPlay = "PLAYER ESP", espPlaySub = "Survivors and Beast",
        espSai = "EXIT ESP", espSaiSub = "Shows the exit door",
        espCap = "CAPSULE ESP", espCapSub = "Shows the capsules",
        marretao = "BEAST", pronto = "READY", saida = "EXIT", studs = "studs",
        tpBloq = "TELEPORT BLOCKED", tpMsg = "Teleport options removed for security (Anti-Cheat).",
        cfgEmBreve = "CONFIG - Coming soon"
    }
}

local uiTexts = {}
local function getT(key) return L_UI[Lang][key] or key end

local frames = 0
local lastTime = os.clock()

local currentSpeed = 16
local currentJump = 50
local fullbrightAtivo = false
local fullbrightOrigSalvo = false
local lightingOrig = {}
local antiLagAtivo = false
local efeitosSalvos = {}
local noclipConn = nil
local noclipOriginal = {}
local puloInfinitoAtivo = false
local flyAtivo = false
local flySpeed = 50
local bodyVelocity = nil
local bodyGyro = nil
local flyConn = nil

local antiLagExcecoes = {
    "HackProgress", "HackEffect", "ButtonEffect", "ClickEffect",
    "ComputerEffect", "InteractionEffect", "UIEffect", "PlayerEffect",
    "RagdollEffect", "GetUpEffect", "ReviveEffect"
}
--[[ KRLL X V18.08 - BLOCO 3/10 ]]

-- SPLASH SCREEN
local ig = C("Frame", {Size=UDim2.fromScale(1,1), BackgroundColor3=Color3.new(0,0,0), BackgroundTransparency=1, ZIndex=10000}, sg)

local function makeFullGlow(rot, thickness)
    local f = C("Frame", {Size=UDim2.fromScale(1,1), Position=UDim2.fromScale(0,0), BackgroundColor3=TC, BackgroundTransparency=1, ZIndex=10001, BorderSizePixel=0}, ig)
    local g = Instance.new("UIGradient")
    g.Rotation = rot
    g.Transparency = NumberSequence.new({
        NumberSequenceKeypoint.new(0, 0),
        NumberSequenceKeypoint.new(thickness * 0.4, 0.8),
        NumberSequenceKeypoint.new(thickness, 1),
        NumberSequenceKeypoint.new(1, 1)
    })
    g.Parent = f
    return f
end

local gTop = makeFullGlow(90, 0.04)
local gBot = makeFullGlow(270, 0.04)

local lc = C("Frame", {Size=UDim2.fromOffset(450,170), Position=UDim2.new(0.5, 0, 1.5, 0), AnchorPoint=Vector2.new(0.5,0.5), BackgroundTransparency=1, ZIndex=10002}, ig)
local tvTitle = C("TextLabel", {Size=UDim2.new(1,0,0,105), BackgroundTransparency=1, Text="KRLL X", TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=95, TextXAlignment=Enum.TextXAlignment.Center, ZIndex=10003}, lc)

local tvStroke = C("UIStroke", {Color=Color3.fromRGB(160, 235, 255), Thickness=2, Transparency=1}, tvTitle)
local splashShine = Instance.new("UIGradient")
splashShine.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, TC),
    ColorSequenceKeypoint.new(0.42, TC),
    ColorSequenceKeypoint.new(0.50, Color3.fromRGB(230, 250, 255)),
    ColorSequenceKeypoint.new(0.58, TC),
    ColorSequenceKeypoint.new(1, TC)
})
splashShine.Offset = Vector2.new(-1, 0)
splashShine.Parent = tvTitle

C("TextLabel", {Size=UDim2.new(1,0,0,60), Position=UDim2.new(0,0,0,95), BackgroundTransparency=1, Text="V18.08", TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=55, TextXAlignment=Enum.TextXAlignment.Center, ZIndex=10003}, lc)
--[[ KRLL X V18.08 - BLOCO 4/10 ]]

-- FPS + PLAYERS
local fpsBox = C("Frame", {Size=UDim2.fromOffset(115,50), Position=UDim2.new(1,-130,0,10), BackgroundColor3=DB, BackgroundTransparency=0.3, ZIndex=10000}, sg)
C("UICorner", {CornerRadius=UDim.new(0,10)}, fpsBox)

local fpsLabel = C("TextLabel", {Size=UDim2.new(1,-10,1,0), Position=UDim2.fromOffset(10,0), BackgroundTransparency=1, Text="FPS: --\nPLAYERS: --", TextColor3=TC, Font=Enum.Font.GothamBlack, TextSize=12, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=10001}, fpsBox)

local fpsDrag, fpsStart, fpsOrig = false, nil, nil
Conectar(fpsBox.InputBegan, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        fpsDrag = true; fpsStart = i.Position; fpsOrig = fpsBox.Position
    end
end)
Conectar(U.InputChanged, function(i)
    if fpsDrag and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
        local delta = i.Position - fpsStart
        local cam = workspace.CurrentCamera; if not cam then return end
        local vps = cam.ViewportSize
        local scaleX, scaleY = fpsOrig.X.Scale, fpsOrig.Y.Scale
        local absX = (vps.X * scaleX) + fpsOrig.X.Offset + delta.X
        local absY = (vps.Y * scaleY) + fpsOrig.Y.Offset + delta.Y
        local sizeX, sizeY = fpsBox.AbsoluteSize.X, fpsBox.AbsoluteSize.Y
        if vps.X > sizeX then absX = math.clamp(absX, 0, vps.X - sizeX) else absX = 0 end
        if vps.Y > sizeY then absY = math.clamp(absY, 0, vps.Y - sizeY) else absY = 0 end
        fpsBox.Position = UDim2.new(scaleX, absX - (vps.X * scaleX), scaleY, absY - (vps.Y * scaleY))
    end
end)
Conectar(U.InputEnded, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then fpsDrag = false end
end)

Conectar(R.RenderStepped, function()
    if not rodando then return end
    frames = frames + 1
    if os.clock() - lastTime >= 1 then
        fpsLabel.Text = "FPS: "..frames.."\nPLAYERS: "..#P:GetPlayers()
        frames = 0; lastTime = os.clock()
    end
end)

-- BARRA HORIZONTAL
local mb = C("Frame", {Size=UDim2.fromOffset(350,16), Position=savedMbPos, BackgroundColor3=DB, BackgroundTransparency=0.4, Visible=false, ZIndex=999, ClipsDescendants=true}, sg)
C("UICorner", {CornerRadius=UDim.new(0,8)}, mb)

local shine = C("Frame", {Size=UDim2.new(0, 50, 1, 0), Position=UDim2.new(-1, 0, 0, 0), BackgroundColor3=Color3.fromRGB(200, 230, 255), BackgroundTransparency=0.5, ZIndex=998}, mb)
local shGrad = Instance.new("UIGradient")
shGrad.Transparency = NumberSequence.new({NumberSequenceKeypoint.new(0, 1), NumberSequenceKeypoint.new(0.5, 0), NumberSequenceKeypoint.new(1, 1)})
shGrad.Parent = shine

task.spawn(function()
    while rodando and mb.Parent do
        shine.Position = UDim2.new(-1, 0, 0, 0)
        local tw = T:Create(shine, TweenInfo.new(1.5, Enum.EasingStyle.Linear), {Position = UDim2.new(1.5, 0, 0, 0)})
        tw:Play()
        tw.Completed:Wait()
        task.wait(2.5)
    end
end)

C("TextLabel", {Size=UDim2.fromOffset(50,16), Position=UDim2.fromOffset(15,0), BackgroundTransparency=1, Text="V18.08", TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=10, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=1000}, mb)
C("TextLabel", {Size=UDim2.fromScale(1,1), BackgroundTransparency=1, Text="K R L L X", TextColor3=TC, Font=Enum.Font.GothamBlack, TextSize=12, ZIndex=1000}, mb)
local mp = C("TextButton", {Size=UDim2.fromOffset(40,16), Position=UDim2.new(1,-45,0,0), BackgroundTransparency=1, Text="≡", TextColor3=TC, Font=Enum.Font.GothamBlack, TextSize=16, TextXAlignment=Enum.TextXAlignment.Center, TextYAlignment=Enum.TextYAlignment.Center, ZIndex=1001}, mb)

local dM, sM, oM = false, nil, nil
Conectar(mb.InputBegan, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        local mouse = i.Position; local mpPos = mp.AbsolutePosition; local mpSize = mp.AbsoluteSize
        if mouse.X >= mpPos.X and mouse.X <= mpPos.X + mpSize.X and mouse.Y >= mpPos.Y and mouse.Y <= mpPos.Y + mpSize.Y then return end
        dM = true; sM = i.Position; oM = mb.Position
    end
end)
Conectar(U.InputChanged, function(i)
    if dM and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
        local delta = i.Position - sM
        local cam = workspace.CurrentCamera; if not cam then return end
        local vps = cam.ViewportSize; local scaleX, scaleY = oM.X.Scale, oM.Y.Scale
        local absX = (vps.X * scaleX) + oM.X.Offset + delta.X; local absY = (vps.Y * scaleY) + oM.Y.Offset + delta.Y
        local sizeX, sizeY = mb.AbsoluteSize.X, mb.AbsoluteSize.Y
        if vps.X > sizeX then absX = math.clamp(absX, 0, vps.X - sizeX) else absX = 0 end
        if vps.Y > sizeY then absY = math.clamp(absY, 36, vps.Y - sizeY) else absY = 36 end
        mb.Position = UDim2.new(scaleX, absX - (vps.X * scaleX), scaleY, absY - (vps.Y * scaleY))
        savedMbPos = mb.Position
    end
end)
Conectar(U.InputEnded, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then dM = false end
end)
--[[ KRLL X V18.08 - BLOCO 5/10 ]]

-- PAINEL PRINCIPAL
local mf = C("Frame", {Size=UDim2.fromOffset(520,310), Position=UDim2.new(.5,-260,.5,-155), BackgroundColor3=PANEL_GRAY, BackgroundTransparency=0.25, Visible=false, ClipsDescendants=true, ZIndex=10}, sg)
C("UICorner", {CornerRadius=UDim.new(0,20)}, mf)

-- CABEÇALHO
local tb = C("Frame", {Size=UDim2.new(1,0,0,60), BackgroundTransparency=1, ZIndex=11}, mf)
C("Frame", {Size=UDim2.fromOffset(180, 2), Position=UDim2.new(0.5, 10, 0, 6), AnchorPoint=Vector2.new(0.5,0), BackgroundColor3=W, BorderSizePixel=0, ZIndex=13}, tb)

-- Pokémon flutuando suavemente
local panelPoke = nil
pcall(function()
    panelPoke = C("ImageLabel", {Size=UDim2.fromOffset(42,42), Position=UDim2.fromOffset(15,9), BackgroundTransparency=1, Image=POKE_ID, ScaleType=Enum.ScaleType.Fit, ZIndex=12}, tb)
end)

if panelPoke then
    task.spawn(function()
        local baseX = 15
        local baseY = 9
        local amplitude = 3.2
        local speed = 2.0
        local startT = os.clock()
        Conectar(R.RenderStepped, function()
            if not rodando or not panelPoke or not panelPoke.Parent then return end
            local offsetY = math.sin((os.clock() - startT) * speed) * amplitude
            panelPoke.Position = UDim2.fromOffset(baseX, baseY + offsetY)
        end)
    end)
end

-- Título com brilho animado
local panelTitle = C("TextLabel", {Size=UDim2.fromOffset(200,25), Position=UDim2.fromOffset(68,16), BackgroundTransparency=1, Text="K R L L X", TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=20, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=12}, tb)
local titleGrad = Instance.new("UIGradient")
titleGrad.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, TC),
    ColorSequenceKeypoint.new(0.45, Color3.fromRGB(180, 240, 255)),
    ColorSequenceKeypoint.new(0.55, W),
    ColorSequenceKeypoint.new(1, TC)
})
titleGrad.Offset = Vector2.new(-1, 0)
titleGrad.Parent = panelTitle

task.spawn(function()
    while rodando and panelTitle.Parent do
        titleGrad.Offset = Vector2.new(-1, 0)
        local tw = T:Create(titleGrad, TweenInfo.new(2.0, Enum.EasingStyle.Linear), {Offset = Vector2.new(1, 0)})
        tw:Play()
        tw.Completed:Wait()
        task.wait(1.5)
    end
end)

local mBtn = C("TextButton", {Size=UDim2.fromOffset(40,40), Position=UDim2.new(1,-85,0,10), BackgroundTransparency=1, Text="-", TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=30, ZIndex=12}, tb)
local cBtn = C("TextButton", {Size=UDim2.fromOffset(40,40), Position=UDim2.new(1,-40,0,10), BackgroundTransparency=1, Text="X", TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=26, ZIndex=12}, tb)
--[[ KRLL X V18.08 - BLOCO 6/10 ]]

-- MENU LATERAL
local sb = C("Frame", {Size=UDim2.new(0,135,1,-80), Position=UDim2.fromOffset(15,68), BackgroundColor3=Color3.fromRGB(24,24,28), BackgroundTransparency=0.35, ZIndex=11}, mf)
C("UICorner", {CornerRadius=UDim.new(0,16)}, sb)

-- DIVISOR CENTRAL RETO
local divHolder = C("Frame", {Size=UDim2.new(0, 6, 1, -80), Position=UDim2.fromOffset(151, 68), BackgroundTransparency=1, ZIndex=12}, mf)
C("Frame", {Size=UDim2.new(0, 4, 1, 0), Position=UDim2.new(0, 1, 0, 0), BackgroundColor3=Color3.new(0,0,0), BorderSizePixel=0, ZIndex=12}, divHolder)
C("Frame", {Size=UDim2.new(0, 2, 1, 0), Position=UDim2.new(0, 2, 0, 0), BackgroundColor3=W, BorderSizePixel=0, ZIndex=13}, divHolder)

-- ÁREA DE CONTEÚDO
local ca = C("Frame", {Size=UDim2.new(1,-173,1,-80), Position=UDim2.fromOffset(158,68), BackgroundColor3=Color3.fromRGB(15,15,18), BackgroundTransparency=0.45, ClipsDescendants=true, ZIndex=11}, mf)
C("UICorner", {CornerRadius=UDim.new(0,16)}, ca)

-- ABAS + ÍCONES
local tabs = {}
local tabIconObjs = {}
local tabIcons = {
    creditos = "rbxassetid://108257502910949",
    principal = "rbxassetid://73672364355291",
    esp = "rbxassetid://109715023501388",
    teleporte = "rbxassetid://112583377525392",
    config = "rbxassetid://109756843849644"
}
local tabNames = {"creditos", "principal", "esp", "teleporte", "config"}

local tabIndicator = C("Frame", {Size=UDim2.new(0, 3, 0, 24), Position=UDim2.new(1, -6, 0, 14), BackgroundColor3=W, BorderSizePixel=0, ZIndex=15}, sb)
C("UICorner", {CornerRadius=UDim.new(0, 3)}, tabIndicator)

for i, key in ipairs(tabNames) do
    local isActive = (i == 1)
    local btn = C("TextButton", {Size=UDim2.new(1,-20,0,32), Position=UDim2.fromOffset(10, 10 + (i-1)*38), BackgroundColor3=isActive and TC or TAB_OFF, Text="         "..getT(key), TextColor3=isActive and DB or W, Font=Enum.Font.GothamBlack, TextSize=12, ZIndex=13, TextXAlignment=Enum.TextXAlignment.Left}, sb)
    C("UICorner", {CornerRadius=UDim.new(0,8)}, btn)

    if tabIcons[key] then
        pcall(function()
            local sz = isActive and 28 or 19
            tabIconObjs[i] = C("ImageLabel", {Size=UDim2.fromOffset(sz, sz), Position=UDim2.fromOffset(17, 16), AnchorPoint=Vector2.new(0.5, 0.5), BackgroundTransparency=1, Image=tabIcons[key], ImageColor3=W, ScaleType=Enum.ScaleType.Fit, ZIndex=14}, btn)
        end)
    end

    tabs[i] = btn
    table.insert(uiTexts, {obj = btn, key = key, type = "Text"})
end

local pages = {}
for i = 1, 5 do
    pages[i] = C("Frame", {Size=UDim2.new(1,0,1,0), BackgroundTransparency=1, Visible=(i==1), ZIndex=12}, ca)
end

local function ChangeTab(index)
    local targetY = 14 + (index - 1) * 38
    T:Create(tabIndicator, TweenInfo.new(0.28, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {
        Position = UDim2.new(1, -6, 0, targetY)
    }):Play()

    for i, btn in ipairs(tabs) do
        local active = (i == index)
        T:Create(btn, TweenInfo.new(0.2), {
            BackgroundColor3 = active and TC or TAB_OFF,
            TextColor3 = active and DB or W
        }):Play()

        if tabIconObjs[i] then
            local sz = active and 28 or 19
            T:Create(tabIconObjs[i], TweenInfo.new(0.4, Enum.EasingStyle.Elastic, Enum.EasingDirection.Out), {
                Size = UDim2.fromOffset(sz, sz)
            }):Play()
        end

        pages[i].Visible = active
    end
end

for i, btn in ipairs(tabs) do
    Conectar(btn.MouseButton1Click, function() ChangeTab(i) end)
end

-- HELPERS
local aS = nil
Conectar(U.InputChanged, function(i)
    if aS and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
        local sx = math.clamp((i.Position.X - aS.b.AbsolutePosition.X) / aS.b.AbsoluteSize.X, 0, 1)
        aS.f.Size = UDim2.new(sx, 0, 1, 0)
        local v = math.floor(aS.m + (aS.x - aS.m) * sx)
        aS.l.Text = aS.t..": "..v
        aS.c(v)
    end
end)
Conectar(U.InputEnded, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then aS = nil end
end)

local function Ctg(p, tKey, dKey, y, cb, defOn)
    local f = C("Frame", {Size=UDim2.new(1,-10,0,45), Position=UDim2.fromOffset(5,y), BackgroundTransparency=1, ZIndex=12}, p)
    local tObj = C("TextLabel", {Size=UDim2.new(1,-50,0,18), Position=UDim2.fromOffset(0,2), BackgroundTransparency=1, Text=getT(tKey), TextColor3=W, Font=Enum.Font.GothamBold, TextSize=12, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=12}, f)
    local dObj = C("TextLabel", {Size=UDim2.new(1,-50,0,14), Position=UDim2.fromOffset(0,20), BackgroundTransparency=1, Text=getT(dKey), TextColor3=Color3.fromRGB(150,150,150), Font=Enum.Font.GothamMedium, TextSize=9, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=12}, f)
    table.insert(uiTexts, {obj = tObj, key = tKey, type = "Text"})
    table.insert(uiTexts, {obj = dObj, key = dKey, type = "Text"})
    local s = C("TextButton", {Size=UDim2.fromOffset(40,20), Position=UDim2.new(1,-45,.5,-10), BackgroundColor3=Color3.fromRGB(60,60,60), Text="", ZIndex=13}, f)
    C("UICorner", {CornerRadius=UDim.new(1,0)}, s)
    local c = C("Frame", {Size=UDim2.fromOffset(16,16), Position=UDim2.new(0,2,.5,-8), BackgroundColor3=W, ZIndex=14}, s)
    C("UICorner", {CornerRadius=UDim.new(1,0)}, c)
    local o = defOn or false
    if o then s.BackgroundColor3 = TC; c.Position = UDim2.new(1,-18,.5,-8) end
    cb(o)
    Conectar(s.MouseButton1Click, function()
        o = not o
        T:Create(s, TweenInfo.new(.2), {BackgroundColor3 = o and TC or Color3.fromRGB(60,60,60)}):Play()
        T:Create(c, TweenInfo.new(.2), {Position = o and UDim2.new(1,-18,.5,-8) or UDim2.new(0,2,.5,-8)}):Play()
        cb(o)
    end)
end

local function Csl(p, tKey, y, mn, mx, df, cb)
    local f = C("Frame", {Size=UDim2.new(1,-10,0,50), Position=UDim2.fromOffset(5,y), BackgroundTransparency=1, ZIndex=12}, p)
    local l = C("TextLabel", {Size=UDim2.new(1,0,0,15), BackgroundTransparency=1, Text=getT(tKey)..": "..df, TextColor3=W, Font=Enum.Font.GothamBold, TextSize=12, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=12}, f)
    table.insert(uiTexts, {obj = l, key = tKey, type = "Slider", val = df})
    local b = C("Frame", {Size=UDim2.new(1,0,0,12), Position=UDim2.fromOffset(0,25), BackgroundColor3=Color3.fromRGB(60,60,60), ZIndex=13}, f)
    C("UICorner", {CornerRadius=UDim.new(1,0)}, b)
    local fl = C("Frame", {Size=UDim2.new((df-mn)/(mx-mn),0,1,0), BackgroundColor3=TC, ZIndex=14}, b)
    C("UICorner", {CornerRadius=UDim.new(1,0)}, fl)
    Conectar(b.InputBegan, function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
            aS = {b=b, f=fl, l=l, m=mn, x=mx, t=getT(tKey), c=cb, key=tKey}
            local sx = math.clamp((i.Position.X - b.AbsolutePosition.X) / b.AbsoluteSize.X, 0, 1)
            fl.Size = UDim2.new(sx, 0, 1, 0)
            local v = math.floor(mn + (mx - mn) * sx)
            l.Text = getT(tKey)..": "..v
            cb(v)
        end
    end)
end

local function getTargetPart(inst)
    if inst:IsA("Model") then return inst.PrimaryPart or inst:FindFirstChildWhichIsA("BasePart")
    elseif inst:IsA("BasePart") then return inst end
    return nil
end
--[[ KRLL X V18.08 - BLOCO 7/10 ]]

-- ABA 1: CRÉDITOS
local p0 = C("ScrollingFrame", {Size=UDim2.new(1,0,1,0), BackgroundTransparency=1, ZIndex=12, ScrollBarThickness=4, ScrollBarImageColor3=TC, CanvasSize=UDim2.new(0, 0, 0, 430)}, pages[1])

local avBox = C("Frame", {Size=UDim2.fromOffset(85,85), Position=UDim2.fromOffset(15,15), BackgroundColor3=W, ZIndex=13}, p0)
C("UICorner", {CornerRadius=UDim.new(0,10)}, avBox)
C("ImageLabel", {Size=UDim2.new(1,-4,1,-4), Position=UDim2.fromOffset(2,2), BackgroundTransparency=1, Image=AI, ZIndex=14}, avBox)

local crdBox = C("Frame", {Size=UDim2.new(1,-120,0,85), Position=UDim2.fromOffset(110,15), BackgroundColor3=BOX_BG, BackgroundTransparency=0.2, ZIndex=13}, p0)
C("UICorner", {CornerRadius=UDim.new(0,10)}, crdBox)

local crdTitle = C("TextLabel", {Size=UDim2.new(1,0,0,20), Position=UDim2.fromOffset(0,12), BackgroundTransparency=1, Text=getT("creditos"), TextColor3=TC, Font=Enum.Font.GothamBlack, TextSize=14, ZIndex=14}, crdBox)
table.insert(uiTexts, {obj = crdTitle, key = "creditos", type = "Text"})
local criadorLabel = C("TextLabel", {Size=UDim2.new(1,0,0,20), Position=UDim2.fromOffset(0,36), BackgroundTransparency=1, Text=getT("criador"), TextColor3=W, Font=Enum.Font.GothamBold, TextSize=12, ZIndex=14}, crdBox)
table.insert(uiTexts, {obj = criadorLabel, key = "criador", type = "Text"})
local ajudanteLabel = C("TextLabel", {Size=UDim2.new(1,0,0,20), Position=UDim2.fromOffset(0,56), BackgroundTransparency=1, Text=getT("ajudante"), TextColor3=W, Font=Enum.Font.GothamBold, TextSize=12, ZIndex=14}, crdBox)
table.insert(uiTexts, {obj = ajudanteLabel, key = "ajudante", type = "Text"})

C("Frame", {Size=UDim2.new(1,-30,0,2), Position=UDim2.new(0.5,0,1,-10), AnchorPoint=Vector2.new(0.5,0), BackgroundColor3=W, BorderSizePixel=0, ZIndex=15}, crdBox)

local mapContainer = C("Frame", {Size=UDim2.new(1,-30,0,185), Position=UDim2.fromOffset(15,110), BackgroundColor3=BOX_BG, BackgroundTransparency=0.2, ZIndex=13}, p0)
C("UICorner", {CornerRadius=UDim.new(0,10)}, mapContainer)

local mapPhotoBox = C("Frame", {Size=UDim2.new(1,-20,0,145), Position=UDim2.fromOffset(10,10), BackgroundTransparency=1, ClipsDescendants=true, ZIndex=14}, mapContainer)
C("UICorner", {CornerRadius=UDim.new(0,8)}, mapPhotoBox)

local loadingTxt = C("TextLabel", {Size=UDim2.new(1,0,1,0), BackgroundTransparency=1, Text=getT("loading"), TextColor3=Color3.fromRGB(150,150,150), Font=Enum.Font.GothamBold, TextSize=12, ZIndex=14}, mapPhotoBox)
table.insert(uiTexts, {obj = loadingTxt, key = "loading", type = "Text"})

local mapImg = C("ImageLabel", {Size=UDim2.new(1,0,1,0), BackgroundTransparency=1, ScaleType=Enum.ScaleType.Crop, ZIndex=15}, mapPhotoBox)

task.spawn(function()
    if pcallSuccess and gameInfo and gameInfo.IconImageAssetId and gameInfo.IconImageAssetId ~= 0 then
        mapImg.Image = "rbxthumb://type=Asset&id="..gameInfo.IconImageAssetId.."&w=420&h=420"
    else
        mapImg.Image = "rbxthumb://type=GameIcon&id="..gameId.."&w=420&h=420"
    end
    task.wait(1)
    if loadingTxt and loadingTxt.Parent then loadingTxt:Destroy() end
end)
task.delay(4, function()
    if loadingTxt and loadingTxt.Parent then loadingTxt:Destroy() end
end)

C("TextLabel", {Size=UDim2.new(1,-20,0,22), Position=UDim2.fromOffset(10,155), BackgroundTransparency=1, Text=mapName, TextColor3=W, Font=Enum.Font.GothamBold, TextSize=13, TextXAlignment=Enum.TextXAlignment.Left, TextTruncate=Enum.TextTruncate.AtEnd, ZIndex=14}, mapContainer)

local jogadoresLabel = C("TextLabel", {Size=UDim2.new(1,-20,0,18), Position=UDim2.fromOffset(10,175), BackgroundTransparency=1, Text=#P:GetPlayers().." "..getT("online"), TextColor3=TC, Font=Enum.Font.GothamMedium, TextSize=11, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=14}, mapContainer)
table.insert(uiTexts, {obj = jogadoresLabel, key = "online", type = "Players"})

local tmpBox = C("Frame", {Size=UDim2.new(1,-30,0,70), Position=UDim2.fromOffset(15,305), BackgroundColor3=BOX_BG, BackgroundTransparency=0.2, ZIndex=13}, p0)
C("UICorner", {CornerRadius=UDim.new(0,10)}, tmpBox)
local tmpTitle = C("TextLabel", {Size=UDim2.new(1,0,0,18), Position=UDim2.fromOffset(0,6), BackgroundTransparency=1, Text=getT("tempo"), TextColor3=TC, Font=Enum.Font.GothamBlack, TextSize=11, ZIndex=14}, tmpBox)
table.insert(uiTexts, {obj = tmpTitle, key = "tempo", type = "Text"})
local tmpDesc = C("TextLabel", {Size=UDim2.new(1,-16,0,38), Position=UDim2.fromOffset(8,24), BackgroundTransparency=1, Text=getT("desc"), TextColor3=W, Font=Enum.Font.GothamBold, TextSize=9, TextWrapped=true, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=14}, tmpBox)
table.insert(uiTexts, {obj = tmpDesc, key = "desc", type = "Text"})
--[[ KRLL X V18.08 - BLOCO 8/10 ]]

-- ABA 2: PRINCIPAL
local p1 = C("ScrollingFrame", {Size=UDim2.new(1,0,1,0), BackgroundTransparency=1, ZIndex=12, ScrollBarThickness=4, ScrollBarImageColor3=TC, CanvasSize=UDim2.fromOffset(0,400)}, pages[2])

Csl(p1, "vel", 10, 16, 200, 16, function(v) 
    currentSpeed = v
    local char = lp.Character
    if char then
        local hum = char:FindFirstChildOfClass("Humanoid")
        if hum and hum.Health > 0 then
            hum.WalkSpeed = v
        end
    end
end)

Csl(p1, "pulo", 65, 50, 300, 50, function(v) 
    currentJump = v
    local char = lp.Character
    if char then
        local hum = char:FindFirstChildOfClass("Humanoid")
        if hum and hum.Health > 0 then
            hum.UseJumpPower = true
            hum.JumpPower = v
        end
    end
end)

-- Loop otimizado (só Fullbright)
task.spawn(function()
    local lastFullbright = 0
    while rodando do
        task.wait(0.3)
        
        if fullbrightAtivo and os.clock() - lastFullbright >= 1.0 then
            lastFullbright = os.clock()
            
            local function needsUpdate(current, target, tolerance)
                tolerance = tolerance or 0.01
                return math.abs(current - target) > tolerance
            end
            
            local function colorNeedsUpdate(current, target)
                return math.abs(current.R - target.R) > 0.01 or 
                       math.abs(current.G - target.G) > 0.01 or 
                       math.abs(current.B - target.B) > 0.01
            end
            
            if needsUpdate(Lighting.Brightness, 2) then Lighting.Brightness = 2 end
            if needsUpdate(Lighting.ClockTime, 12) then Lighting.ClockTime = 12 end
            if needsUpdate(Lighting.FogEnd, 100000) then Lighting.FogEnd = 100000 end
            if needsUpdate(Lighting.FogStart, 0) then Lighting.FogStart = 0 end
            if Lighting.GlobalShadows ~= false then Lighting.GlobalShadows = false end
            
            local targetAmbient = Color3.fromRGB(200, 200, 200)
            if colorNeedsUpdate(Lighting.Ambient, targetAmbient) then Lighting.Ambient = targetAmbient end
            if colorNeedsUpdate(Lighting.OutdoorAmbient, targetAmbient) then Lighting.OutdoorAmbient = targetAmbient end
            
            local atm = Lighting:FindFirstChildOfClass("Atmosphere")
            if atm and needsUpdate(atm.Density, 0) then atm.Density = 0 end
            
            for _, obj in ipairs(Lighting:GetChildren()) do
                if obj:IsA("ColorCorrectionEffect") then
                    local name = obj.Name:lower()
                    if not (name:find("ui") or name:find("hack") or name:find("computer") or 
                            name:find("button") or name:find("interaction") or name:find("screen") or
                            name:find("monitor") or name:find("display")) then
                        if needsUpdate(obj.Brightness, 0) then obj.Brightness = 0 end
                        if needsUpdate(obj.Contrast, 0) then obj.Contrast = 0 end
                        local white = Color3.new(1, 1, 1)
                        if colorNeedsUpdate(obj.TintColor, white) then obj.TintColor = white end
                    end
                end
            end
        end
    end
end)

-- FLY (WASD + Space/Shift)
Ctg(p1, "fly", "flySub", 120, function(ativo)
    flyAtivo = ativo
    
    if ativo then
        local char = lp.Character
        if not char then return end
        local hrp = char:FindFirstChild("HumanoidRootPart")
        if not hrp then return end
        
        local hum = char:FindFirstChildOfClass("Humanoid")
        if hum then
            hum.PlatformStand = true
        end
        
        bodyVelocity = Instance.new("BodyVelocity")
        bodyVelocity.MaxForce = Vector3.new(9e9, 9e9, 9e9)
        bodyVelocity.Velocity = Vector3.new(0, 0, 0)
        bodyVelocity.Parent = hrp
        
        bodyGyro = Instance.new("BodyGyro")
        bodyGyro.MaxTorque = Vector3.new(9e9, 9e9, 9e9)
        bodyGyro.P = 9e4
        bodyGyro.D = 500
        bodyGyro.Parent = hrp
        
        flyConn = R.RenderStepped:Connect(function()
            if not flyAtivo or not rodando then return end
            
            local character = lp.Character
            if not character then return end
            local root = character:FindFirstChild("HumanoidRootPart")
            if not root then return end
            
            local camera = workspace.CurrentCamera
            if not camera then return end
            
            local moveVector = Vector3.new(0, 0, 0)
            
            if U:IsKeyDown(Enum.KeyCode.W) then
                moveVector = moveVector + camera.CFrame.LookVector
            end
            if U:IsKeyDown(Enum.KeyCode.S) then
                moveVector = moveVector - camera.CFrame.LookVector
            end
            if U:IsKeyDown(Enum.KeyCode.A) then
                moveVector = moveVector - camera.CFrame.RightVector
            end
            if U:IsKeyDown(Enum.KeyCode.D) then
                moveVector = moveVector + camera.CFrame.RightVector
            end
            
            if U:IsKeyDown(Enum.KeyCode.Space) then
                moveVector = moveVector + Vector3.new(0, 1, 0)
            end
            if U:IsKeyDown(Enum.KeyCode.LeftShift) or U:IsKeyDown(Enum.KeyCode.RightShift) then
                moveVector = moveVector - Vector3.new(0, 1, 0)
            end
            
            if moveVector.Magnitude > 0 then
                moveVector = moveVector.Unit
            end
            
            bodyVelocity.Velocity = moveVector * flySpeed
            bodyGyro.CFrame = camera.CFrame
        end)
        
    else
        if flyConn then
            flyConn:Disconnect()
            flyConn = nil
        end
        
        if bodyVelocity then
            bodyVelocity:Destroy()
            bodyVelocity = nil
        end
        
        if bodyGyro then
            bodyGyro:Destroy()
            bodyGyro = nil
        end
        
        local char = lp.Character
        if char then
            local hum = char:FindFirstChildOfClass("Humanoid")
            if hum then
                hum.PlatformStand = false
            end
        end
    end
end, false)

Ctg(p1, "puloInf", "puloInfSub", 170, function(ativo) puloInfinitoAtivo = ativo end, false)
Conectar(U.JumpRequest, function()
    if not puloInfinitoAtivo then return end
    local char = lp.Character
    if not char then return end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if hum and hum.Health > 0 then hum:ChangeState(Enum.HumanoidStateType.Jumping) end
end)

Ctg(p1, "fullbright", "fullbrightSub", 220, function(ativo)
    fullbrightAtivo = ativo
    if ativo and not fullbrightOrigSalvo then
        lightingOrig = {Brightness = Lighting.Brightness, ClockTime = Lighting.ClockTime, Ambient = Lighting.Ambient, OutdoorAmbient = Lighting.OutdoorAmbient, FogEnd = Lighting.FogEnd, FogStart = Lighting.FogStart, GlobalShadows = Lighting.GlobalShadows}
        fullbrightOrigSalvo = true
    elseif not ativo and fullbrightOrigSalvo then
        for k, v in pairs(lightingOrig) do pcall(function() Lighting[k] = v end) end
        fullbrightOrigSalvo = false
    end
end, false)

Ctg(p1, "noclip", "noclipSub", 270, function(ativo)
    if noclipConn then pcall(function() noclipConn:Disconnect() end); noclipConn = nil end
    if ativo then
        noclipOriginal = {}
        noclipConn = R.Stepped:Connect(function()
            local char = lp.Character
            if char then 
                local hum = char:FindFirstChildOfClass("Humanoid")
                if hum then
                    local state = hum:GetState()
                    if state == Enum.HumanoidStateType.Ragdoll or 
                       state == Enum.HumanoidStateType.Seated or 
                       state == Enum.HumanoidStateType.Dead or
                       state == Enum.HumanoidStateType.Physics then
                        for part, originalValue in pairs(noclipOriginal) do
                            if part and part.Parent then
                                pcall(function() part.CanCollide = originalValue end)
                            end
                        end
                        return
                    end
                end
                for _, v in ipairs(char:GetDescendants()) do 
                    if v:IsA("BasePart") then
                        if noclipOriginal[v] == nil then noclipOriginal[v] = v.CanCollide end
                        if v.CanCollide then v.CanCollide = false end
                    end 
                end 
            end
        end)
        table.insert(Conexoes, noclipConn)
    else
        for part, originalValue in pairs(noclipOriginal) do
            if part and part.Parent then pcall(function() part.CanCollide = originalValue end) end
        end
        noclipOriginal = {}
    end
end, false)

Ctg(p1, "antiLag", "antiLagSub", 320, function(ativo)
    antiLagAtivo = ativo
    if ativo then
        for _, obj in ipairs(workspace:GetDescendants()) do
            if obj:IsA("ParticleEmitter") or obj:IsA("Fire") or obj:IsA("Smoke") or obj:IsA("Sparkles") or obj:IsA("Light") then
                local isExcecao = false
                for _, exc in ipairs(antiLagExcecoes) do if obj.Name:lower():find(exc:lower()) then isExcecao = true; break end end
                local parent = obj.Parent
                while parent and parent ~= workspace do
                    if parent.Name and (parent.Name:lower():find("computer") or parent.Name:lower():find("hack") or parent.Name:lower():find("button") or parent.Name:lower():find("ui")) then isExcecao = true; break end
                    parent = parent.Parent
                end
                if not isExcecao and obj.Enabled then obj.Enabled = false; table.insert(efeitosSalvos, obj) end
            end
        end
    else
        for _, obj in ipairs(efeitosSalvos) do if obj and obj.Parent then pcall(function() obj.Enabled = true end) end end
        efeitosSalvos = {}
    end
end, false)
--[[ KRLL X V18.08 - BLOCO 9/10 ]]

-- ABA 3: ESP (ULTRA-OTIMIZADO)
local p2 = C("ScrollingFrame", {Size=UDim2.new(1,0,1,0), BackgroundTransparency=1, ZIndex=12, ScrollBarThickness=4, ScrollBarImageColor3=TC, CanvasSize=UDim2.fromOffset(0,250)}, pages[3])

local espConfig = { computers = false, players = false, exit = false, capsules = false }
local espAtivos = {} 
local espRunning = false
local espLastScan = 0
local cacheObjetos = { computers = {}, exits = {}, capsules = {} }
local cacheAtualizado = false

local function computadorPronto(inst)
    local screen = inst:FindFirstChild("Screen")
    if screen and screen:IsA("BasePart") then
        local c = screen.Color
        if c.G > 0.3 and c.G > c.R + 0.1 and c.G > c.B + 0.1 then return true end
    end
    return false
end

local function isBeast(char)
    if not char then return false end
    if char:FindFirstChild("Hammer") then return true end
    if char:FindFirstChild("Beast") or char:FindFirstChild("BeastPowers") then return true end
    local plr = P:GetPlayerFromCharacter(char)
    if plr then
        local status = plr:GetAttribute("Status") or plr:GetAttribute("Role") or plr:GetAttribute("RoleName")
        if status and (string.find(string.lower(tostring(status)), "beast") or string.find(string.lower(tostring(status)), "marret")) then return true end
        if plr.Team and string.find(string.lower(plr.Team.Name), "beast") then return true end
    end
    return false
end

local function criarESP(inst, cor, texto, tipo)
    if not inst or not inst.Parent then return end
    
    if espAtivos[inst] and espAtivos[inst].tipo == tipo then
        local data = espAtivos[inst]
        if data.cor ~= cor or data.baseText ~= texto then
            data.cor = cor
            data.baseText = texto
            data.highlight.FillColor = cor
            data.highlight.OutlineColor = cor
            data.label.TextColor3 = cor
        end
        return 
    end
    
    if espAtivos[inst] then
        pcall(function() espAtivos[inst].highlight:Destroy() end)
        pcall(function() espAtivos[inst].billboard:Destroy() end)
        espAtivos[inst] = nil
    end
    
    local targetPart = getTargetPart(inst)
    if not targetPart then return end
    
    local h = Instance.new("Highlight")
    h.FillColor = cor; h.FillTransparency = 0.5; h.OutlineColor = cor; h.OutlineTransparency = 0
    h.Adornee = inst; h.Parent = sg
    
    local bb = Instance.new("BillboardGui")
    bb.Size = UDim2.new(0, 150, 0, 40); bb.StudsOffset = Vector3.new(0, 2, 0)
    bb.AlwaysOnTop = true; bb.Adornee = targetPart; bb.MaxDistance = 1000; bb.Parent = targetPart
    
    local tl = Instance.new("TextLabel")
    tl.Size = UDim2.new(1, 0, 1, 0); tl.BackgroundTransparency = 1; tl.TextColor3 = cor
    tl.TextStrokeTransparency = 0; tl.Font = Enum.Font.GothamBlack; tl.TextSize = 14; tl.Text = texto; tl.Parent = bb
    
    espAtivos[inst] = {highlight = h, billboard = bb, label = tl, tipo = tipo, baseText = texto, cor = cor, targetPart = targetPart}
end

local function limparESPTipo(tipo)
    for inst, data in pairs(espAtivos) do
        if data.tipo == tipo then
            pcall(function() data.highlight:Destroy() end); pcall(function() data.billboard:Destroy() end)
            espAtivos[inst] = nil
        end
    end
end

local function limparTodosESP()
    for inst, data in pairs(espAtivos) do
        pcall(function() data.highlight:Destroy() end); pcall(function() data.billboard:Destroy() end)
        espAtivos[inst] = nil
    end
end

local function scanObjetos()
    if not (espConfig.computers or espConfig.exit or espConfig.capsules) then return end
    
    local agora = os.clock()
    if cacheAtualizado and (agora - espLastScan) < 10.0 then
        return
    end
    
    espLastScan = agora
    cacheAtualizado = true
    
    cacheObjetos.computers = {}
    cacheObjetos.exits = {}
    cacheObjetos.capsules = {}
    
    for _, obj in ipairs(workspace:GetDescendants()) do
        if obj:IsA("Model") or obj:IsA("BasePart") then
            local n = obj.Name
            
            if espConfig.computers and n == "ComputerTable" then
                table.insert(cacheObjetos.computers, obj)
            end
            
            if espConfig.exit then
                if n == "Exit" or n == "ExitDoor" or n == "Escape" or n == "Saida" or n == "Saída" then
                    table.insert(cacheObjetos.exits, obj)
                end
            end
            
            if espConfig.capsules then
                if n == "Capsule" or n == "Pod" or n == "FreezePod" or n == "Contain" then
                    table.insert(cacheObjetos.capsules, obj)
                end
            end
        end
    end
    
    if espConfig.computers then
        for _, obj in ipairs(cacheObjetos.computers) do
            if not espAtivos[obj] then
                local pronto = computadorPronto(obj)
                local cor = pronto and Color3.fromRGB(0, 150, 0) or Color3.fromRGB(0, 100, 255)
                criarESP(obj, cor, pronto and getT("pronto") or "", "computers")
            end
        end
    end
    
    if espConfig.exit then
        for _, obj in ipairs(cacheObjetos.exits) do
            if not espAtivos[obj] then
                criarESP(obj, Color3.fromRGB(255, 255, 0), getT("saida"), "exit")
            end
        end
    end
    
    if espConfig.capsules then
        for _, obj in ipairs(cacheObjetos.capsules) do
            if not espAtivos[obj] then
                criarESP(obj, Color3.fromRGB(173, 216, 230), "", "capsules")
            end
        end
    end
end

local function scanPlayers()
    if not espConfig.players then return end
    
    for _, plr in ipairs(P:GetPlayers()) do
        if plr ~= lp and plr.Character and plr.Character.Parent then
            if not espAtivos[plr.Character] then
                local isB = isBeast(plr.Character)
                local cor = isB and Color3.fromRGB(255, 0, 0) or Color3.fromRGB(0, 255, 0)
                local txt = isB and getT("marretao") or plr.Name
                criarESP(plr.Character, cor, txt, "players")
            end
        end
    end
end

local function atualizarESP()
    local char = lp.Character
    local hrp = char and char:FindFirstChild("HumanoidRootPart")
    if not hrp then return end
    
    for inst, data in pairs(espAtivos) do
        if not inst or not inst.Parent then
            pcall(function() data.highlight:Destroy() end); pcall(function() data.billboard:Destroy() end)
            espAtivos[inst] = nil
        else
            if data.tipo == "players" then
                local pChar = P:GetPlayerFromCharacter(inst)
                if pChar and pChar.Character then
                    data.targetPart = pChar.Character:FindFirstChild("HumanoidRootPart") or data.targetPart
                end
            end
            
            local pos = data.targetPart and data.targetPart.Position or Vector3.new()
            local dist = math.floor((hrp.Position - pos).Magnitude)
            local studsText = " [" .. dist .. " " .. getT("studs") .. "]"
            
            if data.tipo == "computers" then
                local pronto = computadorPronto(inst)
                local cor = pronto and Color3.fromRGB(0, 150, 0) or Color3.fromRGB(0, 100, 255)
                local novoTexto = pronto and getT("pronto") or ""
                
                if data.baseText ~= novoTexto or data.cor ~= cor then
                    data.baseText = novoTexto
                    data.cor = cor
                    data.highlight.FillColor = cor
                    data.highlight.OutlineColor = cor
                    data.label.TextColor3 = cor
                end
            elseif data.tipo == "players" then
                local plr = P:GetPlayerFromCharacter(inst)
                if plr then
                    local isB = isBeast(inst)
                    local cor = isB and Color3.fromRGB(255, 0, 0) or Color3.fromRGB(0, 255, 0)
                    local txt = isB and getT("marretao") or plr.Name
                    
                    if data.baseText ~= txt or data.cor ~= cor then
                        data.baseText = txt
                        data.cor = cor
                        data.highlight.FillColor = cor
                        data.highlight.OutlineColor = cor
                        data.label.TextColor3 = cor
                    end
                end
            elseif data.tipo == "exit" then
                if data.baseText ~= getT("saida") then
                    data.baseText = getT("saida")
                end
            end
            
            if data.baseText and data.baseText ~= "" then
                data.label.Text = data.baseText .. studsText
            else
                data.label.Text = studsText
            end
        end
    end
end

local function iniciarLoopESP()
    if espRunning then return end
    espRunning = true
    cacheAtualizado = false
    
    task.spawn(function()
        pcall(scanPlayers)
        pcall(scanObjetos)
        
        while espRunning and rodando do
            task.wait(0.5)
            pcall(atualizarESP)
            
            espLastScan = espLastScan + 0.5
            
            if espLastScan >= 2.0 then
                pcall(scanPlayers)
            end
            
            if espLastScan >= 10.0 then
                pcall(scanObjetos)
                espLastScan = 0
            end
            
            if not (espConfig.computers or espConfig.players or espConfig.exit or espConfig.capsules) then
                espRunning = false
                limparTodosESP()
                cacheObjetos = { computers = {}, exits = {}, capsules = {} }
                cacheAtualizado = false
                break
            end
        end
    end)
end

local function toggleESP(tipo, ativo)
    espConfig[tipo] = ativo
    if ativo then
        cacheAtualizado = false
        if tipo == "players" then 
            pcall(scanPlayers) 
        else 
            pcall(scanObjetos) 
        end
        iniciarLoopESP()
    else
        limparESPTipo(tipo)
    end
end

Ctg(p2, "espComp", "espCompSub", 10, function(a) toggleESP("computers", a) end, false)
Ctg(p2, "espPlay", "espPlaySub", 60, function(a) toggleESP("players", a) end, false)
Ctg(p2, "espSai", "espSaiSub", 110, function(a) toggleESP("exit", a) end, false)
Ctg(p2, "espCap", "espCapSub", 160, function(a) toggleESP("capsules", a) end, false)

-- ABA 4: TELEPORTE (BLOQUEADO)
local p3 = pages[4]
C("TextLabel", {Size=UDim2.new(1,-40,0,60), Position=UDim2.fromOffset(20,20), BackgroundTransparency=1, Text=getT("tpBloq"), TextColor3=TC, Font=Enum.Font.GothamBlack, TextSize=16, TextXAlignment=Enum.TextXAlignment.Center, TextYAlignment=Enum.TextYAlignment.Center}, p3)
C("TextLabel", {Size=UDim2.new(1,-40,0,40), Position=UDim2.fromOffset(20,80), BackgroundTransparency=1, Text=getT("tpMsg"), TextColor3=Color3.fromRGB(150,150,150), Font=Enum.Font.GothamBold, TextSize=12, TextXAlignment=Enum.TextXAlignment.Center, TextYAlignment=Enum.TextYAlignment.Center, TextWrapped=true}, p3)

-- ABA 5: CONFIG (VAZIA)
local p4 = pages[5]
C("TextLabel", {Size=UDim2.new(1,-40,0,30), Position=UDim2.fromOffset(20,20), BackgroundTransparency=1, Text=getT("cfgEmBreve"), TextColor3=Color3.fromRGB(150,150,150), Font=Enum.Font.GothamBold, TextSize=14, TextXAlignment=Enum.TextXAlignment.Center, TextYAlignment=Enum.TextYAlignment.Center}, p4)
--[[ KRLL X V18.08 - BLOCO 10/10 ]]

-- LÓGICA DE ABRIR/FECHAR
local function TUI()
    op = not op
    if op then
        T:Create(mb, TweenInfo.new(0.35, Enum.EasingStyle.Quart, Enum.EasingDirection.InOut), {
            BackgroundTransparency = 1,
            Position = UDim2.new(savedMbPos.X.Scale, savedMbPos.X.Offset, savedMbPos.Y.Scale - 0.08, savedMbPos.Y.Offset)
        }):Play()
        task.delay(0.35, function()
            if mb and mb.Parent then mb.Visible = false; mb.BackgroundTransparency = 0.4 end
        end)
        mf.Visible = true
        mf.Position = UDim2.new(0.5, -260, 1.2, 0)
        mf.BackgroundTransparency = 0.25
        T:Create(mf, TweenInfo.new(0.5, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position = UDim2.new(0.5, -260, 0.5, -155)}):Play()
    else
        local cT = T:Create(mf, TweenInfo.new(0.4, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {Position = UDim2.new(0.5, -260, 1.2, 0)})
        cT:Play()
        cT.Completed:Connect(function()
            if mf and mf.Parent then mf.Visible = false end
            if mb and mb.Parent then
                mb.Visible = true
                mb.BackgroundTransparency = 1
                mb.Position = UDim2.new(savedMbPos.X.Scale, savedMbPos.X.Offset, savedMbPos.Y.Scale - 0.08, savedMbPos.Y.Offset)
                T:Create(mb, TweenInfo.new(0.4, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {
                    Position = savedMbPos, BackgroundTransparency = 0.4
                }):Play()
            end
        end)
    end
end

Conectar(mp.MouseButton1Click, function() TUI() end)
Conectar(mBtn.MouseButton1Click, function() TUI() end)

-- ARRASTAR PAINEL
local dr, ds2, dp = false, nil, nil
Conectar(tb.InputBegan, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        local pos = i.Position
        if pos.X > mBtn.AbsolutePosition.X then return end
        dr = true; ds2 = i.Position; dp = Vector2.new(mf.AbsolutePosition.X, mf.AbsolutePosition.Y)
    end
end)
Conectar(U.InputChanged, function(i)
    if dr and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
        local cam = workspace.CurrentCamera; if not cam then return end
        local vps = cam.ViewportSize
        local newX = dp.X + (i.Position.X - ds2.X)
        local newY = dp.Y + (i.Position.Y - ds2.Y)
        local sizeX, sizeY = mf.AbsoluteSize.X, mf.AbsoluteSize.Y
        newX = math.clamp(newX, 0, math.max(0, vps.X - sizeX))
        newY = math.clamp(newY, 0, math.max(0, vps.Y - sizeY))
        mf.Position = UDim2.fromOffset(newX, newY)
    end
end)
Conectar(U.InputEnded, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then dr = false end
end)

-- CONFIRMAÇÃO DE FECHAMENTO
local cG2 = C("Frame", {Size=UDim2.fromOffset(300,180), Position=UDim2.new(.5,-150,.5,-90), BackgroundColor3=DB, BackgroundTransparency=0.1, Visible=false, ZIndex=10000}, sg)
C("UICorner", {CornerRadius=UDim.new(0,16)}, cG2)
C("UIStroke", {Color=TC, Thickness=1.5}, cG2)

local fecharTitle = C("TextLabel", {Size=UDim2.new(1,-20,0,60), Position=UDim2.fromOffset(10,10), BackgroundTransparency=1, Text=getT("fechar_titulo"), TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=15, TextWrapped=true, ZIndex=10001, TextXAlignment=Enum.TextXAlignment.Center}, cG2)
table.insert(uiTexts, {obj = fecharTitle, key = "fechar_titulo", type = "Text"})
local yB = C("TextButton", {Size=UDim2.fromOffset(110,35), Position=UDim2.new(0,20,1,-50), BackgroundTransparency=1, Text=getT("sim"), TextColor3=TC, Font=Enum.Font.GothamBlack, TextSize=16, ZIndex=10001}, cG2)
table.insert(uiTexts, {obj = yB, key = "sim", type = "Text"})
local nB = C("TextButton", {Size=UDim2.fromOffset(110,35), Position=UDim2.new(1,-130,1,-50), BackgroundTransparency=1, Text=getT("nao"), TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=16, ZIndex=10001}, cG2)
table.insert(uiTexts, {obj = nB, key = "nao", type = "Text"})

Conectar(cBtn.MouseButton1Click, function()
    cG2.Visible = true
    cG2.Position = UDim2.new(0.5, -150, 1.2, 0)
    T:Create(cG2, TweenInfo.new(0.4, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Position=UDim2.new(0.5, -150, 0.5, -90)}):Play()
end)
Conectar(nB.MouseButton1Click, function()
    local cT = T:Create(cG2, TweenInfo.new(0.2), {Position=UDim2.new(0.5, -150, 1.2, 0)})
    cT:Play()
    cT.Completed:Connect(function() if cG2 and cG2.Parent then cG2.Visible = false end end)
end)
Conectar(yB.MouseButton1Click, function()
    LimparConexoes()
    if noclipConn then pcall(function() noclipConn:Disconnect() end); noclipConn = nil end
    noclipOriginal = {}
    limparTodosESP()
    efeitosSalvos = {}
    if flyConn then flyConn:Disconnect(); flyConn = nil end
    if bodyVelocity then bodyVelocity:Destroy(); bodyVelocity = nil end
    if bodyGyro then bodyGyro:Destroy(); bodyGyro = nil end
    flyAtivo = false
    if sg and sg.Parent then sg:Destroy() end
end)

-- SEQUÊNCIA DE ANIMAÇÃO DA TELA DE CARREGAMENTO
task.delay(25, function()
    pcall(function() if ig and ig.Parent then ig:Destroy() end end)
end)

task.spawn(function()
    local splashActive = true
    pcall(function()
        T:Create(ig, TweenInfo.new(1.5), {BackgroundTransparency=0.3}):Play(); task.wait(1.5)
        T:Create(gTop, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.2}):Play()
        T:Create(gBot, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.2}):Play()
        task.wait(2.0)

        task.spawn(function()
            while rodando and ig and ig.Parent and splashActive do
                T:Create(gTop, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.6}):Play()
                T:Create(gBot, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.6}):Play()
                task.wait(1.5)
                if not splashActive then break end
                T:Create(gTop, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.2}):Play()
                T:Create(gBot, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.2}):Play()
                task.wait(1.5)
            end
        end)

        local tw1 = T:Create(lc, TweenInfo.new(1.2, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position=UDim2.new(0.5, 0, 0.5, 0)})
        tw1:Play(); tw1.Completed:Wait()

        local twShine = T:Create(splashShine, TweenInfo.new(0.9, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Offset = Vector2.new(1, 0)})
        twShine:Play()

        local twGlowIn = T:Create(tvStroke, TweenInfo.new(0.3, Enum.EasingStyle.Sine), {Transparency = 0, Thickness = 5})
        twGlowIn:Play()

        local twScaleUp = T:Create(tvTitle, TweenInfo.new(0.3, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {TextSize = 105})
        twScaleUp:Play()

        task.delay(0.35, function()
            if tvStroke and tvStroke.Parent then
                T:Create(tvStroke, TweenInfo.new(0.8, Enum.EasingStyle.Sine), {Transparency = 1, Thickness = 2}):Play()
            end
            if tvTitle and tvTitle.Parent then
                T:Create(tvTitle, TweenInfo.new(0.5, Enum.EasingStyle.Sine), {TextSize = 95}):Play()
            end
        end)

        task.wait(1.1)

        local tw2 = T:Create(lc, TweenInfo.new(1.0, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position=UDim2.new(0.25, 0, 0.5, 0)})
        tw2:Play(); tw2.Completed:Wait(); task.wait(0.5)

        pcall(function()
            local pokeImg = C("ImageLabel", {Size=UDim2.fromOffset(360,360), Position=UDim2.new(0.85, 0, 1.5, 0), AnchorPoint=Vector2.new(0.5,0.5), BackgroundTransparency=1, Image=POKE_ID, ScaleType=Enum.ScaleType.Fit, ZIndex=10003}, ig)
            T:Create(pokeImg, TweenInfo.new(1.0, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position=UDim2.new(0.85, 0, 0.5, 0)}):Play()
            task.wait(3.0)
            T:Create(pokeImg, TweenInfo.new(1.0, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {Position=UDim2.new(0.85, 0, 1.5, 0)}):Play()
            task.wait(1)
            if pokeImg and pokeImg.Parent then pokeImg:Destroy() end
        end)

        local tw3 = T:Create(lc, TweenInfo.new(1.2, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position=UDim2.new(0.5, 0, 0.5, 0)})
        tw3:Play(); tw3.Completed:Wait(); task.wait(1.0)

        splashActive = false; task.wait(0.1)
        T:Create(gTop, TweenInfo.new(1.5), {BackgroundTransparency=1}):Play()
        T:Create(gBot, TweenInfo.new(1.5), {BackgroundTransparency=1}):Play()
        T:Create(ig, TweenInfo.new(1.5), {BackgroundTransparency=1}):Play()
        local tw4 = T:Create(lc, TweenInfo.new(1.2, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {Position=UDim2.new(0.5, 0, -0.5, 0)})
        tw4:Play(); task.wait(1.2)

        if ig and ig.Parent then ig:Destroy() end
    end)

    pcall(function() if ig and ig.Parent then ig:Destroy() end end)
    if mf and mf.Parent and not mf.Visible then TUI() end
end)
