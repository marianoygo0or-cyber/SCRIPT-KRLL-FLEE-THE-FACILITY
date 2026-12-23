--[[ KRLL X V18.25 - BLOCO 1/12 ]]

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
        pcall(function() if conn and typeof(conn) == "RBXScriptConnection" then conn:Disconnect() end end)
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
pcall(function() sg.ScreenInsets = Enum.ScreenInsets.None; sg.ClipToDeviceSafeArea = false end)
sg.Parent = pg

local function C(c, p, f)
    local o = Instance.new(c)
    for k, v in pairs(p) do o[k] = v end
    o.Parent = f
    return o
end
--[[ KRLL X V18.25 - BLOCO 2/12 ]]

local TC = Color3.fromRGB(140, 75, 255)
local TC_LIGHT = Color3.fromRGB(210, 185, 255)
local TC_GLOW = Color3.fromRGB(175, 95, 255)
local W = Color3.new(1, 1, 1)
local DB = Color3.fromRGB(8, 5, 14)
local PANEL_GRAY = Color3.fromRGB(12, 8, 22)
local TAB_OFF = Color3.fromRGB(20, 15, 32)
local BOX_BG = Color3.fromRGB(24, 18, 38)
local VERMELHO = Color3.fromRGB(255, 80, 80)
local VERDE = Color3.fromRGB(80, 255, 120)
local AMARELO = Color3.fromRGB(255, 220, 50)

local op = false
local savedMbPos = UDim2.new(0.5, -175, 0, 50)
local mfTween = nil
local radialMenu = nil
local radialItems = {}
local radialStartT = 0
local radialAnimando = false

local CONFIG_FILE = "krllx_config.txt"
local mostrarNomesAbas = false
pcall(function()
    if isfile and isfile(CONFIG_FILE) then
        local content = readfile(CONFIG_FILE)
        if content == "true" then mostrarNomesAbas = true
        elseif content == "false" then mostrarNomesAbas = false end
    end
end)

local function SalvarConfigNomes(val)
    pcall(function() if writefile then writefile(CONFIG_FILE, tostring(val)) end end)
end

local exName = "Mobile"
pcall(function()
    local executor = identifyexecutor()
    if type(executor) == "string" and executor ~= "" then exName = executor end
end)

local mapName = game.Name
local gameId = game.PlaceId
if gameId == 0 then gameId = game.GameId end

local pcallSuccess, gameInfo = pcall(function() return MarketplaceService:GetProductInfo(gameId) end)
if pcallSuccess and gameInfo and gameInfo.Name and gameInfo.Name ~= "" then mapName = gameInfo.Name end

local AI = "rbxthumb://type=Avatar&id="..lp.UserId.."&w=420&h=420"
local POKE_ID = "rbxassetid://130448597748330"
local BANNER_ID = "rbxassetid://111845728244483"
local TOP_PANEL_ID = "rbxassetid://114859229892990"
local BOT_PANEL_ID = "rbxassetid://100138237680155"

local Lang = "pt"
local L_UI = {
    pt = {
        creditos = "CREDITOS", principal = "PRINCIPAL", esp = "ESP", teleporte = "TELEPORTE", config = "CONFIG",
        vel = "Velocidade", pulo = "Pulo",
        tempo = "INFORMACOES",
        desc = "Esse Script e um hub pra varios mapas. Bem vindo a KRLL X",
        online = "Jogadores online",
        criador = "CRIADOR: KRLL X",
        ajudante1 = "AJUDANTE: DEVR 777",
        ajudante2 = "AJUDANTE: KRHG SCRIPTS",
        fechar_titulo = "FECHAR O K R L L X?", sim = "SIM", nao = "NAO",
        loading = "Carregando...",
        mostrarNomes = "COLOCAR NOMES NAS ABAS",
        mostrarNomesDesc = "Mostra os nomes ao lado dos icones",
        puloInf = "PULO INFINITO", puloInfSub = "Pule quantas vezes quiser no ar",
        fullbright = "FULLBRIGHT", fullbrightSub = "Ve no escuro (otimizado)",
        noclip = "NOCLIP", noclipSub = "Atravessa paredes (desativa ao deitar)",
        antiLag = "ANTI-LAG", antiLagSub = "Remove fumaca, luzes, etc.",
        alertaBesta = "ALERTA BESTA", alertaBestaDesc = "Avisa quando a besta esta perto",
        espComp = "ESP COMPUTADORES", espCompSub = "Mostra os PCs no mapa",
        espPlay = "ESP PLAYERS", espPlaySub = "Sobreviventes e Besta",
        espSai = "ESP SAIDA", espSaiSub = "Mostra a porta de saida",
        espCap = "ESP CAPSULAS", espCapSub = "Mostra as capsulas",
        marretao = "MARRETAO", pronto = "PRONTO", saida = "SAIDA", studs = "studs",
        tpPC = "IR AO PC SEGURO", tpPCDesc = "Vai ao PC mais proximo longe da besta",
        tpCapsula = "IR A CAPSULA", tpCapsulaDesc = "Vai ate o player preso na capsula",
        tpSaida = "IR A SAIDA SEGURA", tpSaidaDesc = "Vai ate a saida mais longe da besta",
        tpAndando = "Andando...", tpChegou = "Chegou!", tpCancelado = "Cancelado",
        tpBloqueado = "Bloqueado - voce esta deitado", tpNaoEncontrado = "Alvo nao encontrado",
        tpBestaPerto = "Besta perto!", alertaBestaMsg = "BESTA PERTO!",
        tpNoclip = "Atravessando...", tpNormal = "Andando..."
    },
    en = {
        creditos = "CREDITS", principal = "MAIN", esp = "ESP", teleporte = "TELEPORT", config = "CONFIG",
        vel = "Speed", pulo = "Jump",
        tempo = "INFORMATION",
        desc = "This Script is a hub for multiple maps. Welcome to KRLL X",
        online = "Players online",
        criador = "CREATOR: KRLL X",
        ajudante1 = "HELPER: DEVR 777",
        ajudante2 = "HELPER: KRHG SCRIPTS",
        fechar_titulo = "CLOSE K R L L X?", sim = "YES", nao = "NO",
        loading = "Loading...",
        mostrarNomes = "SHOW TAB NAMES",
        mostrarNomesDesc = "Shows text names next to icons",
        puloInf = "INFINITE JUMP", puloInfSub = "Jump infinitely",
        fullbright = "FULLBRIGHT", fullbrightSub = "See in the dark",
        noclip = "NOCLIP", noclipSub = "Walk through walls",
        antiLag = "ANTI-LAG", antiLagSub = "Remove effects",
        alertaBesta = "BEAST ALERT", alertaBestaDesc = "Alerts when beast is near",
        espComp = "COMPUTER ESP", espCompSub = "Shows PCs",
        espPlay = "PLAYER ESP", espPlaySub = "Survivors and Beast",
        espSai = "EXIT ESP", espSaiSub = "Shows exit",
        espCap = "CAPSULE ESP", espCapSub = "Shows capsules",
        marretao = "BEAST", pronto = "READY", saida = "EXIT", studs = "studs",
        tpPC = "GO TO SAFE PC", tpPCDesc = "Go to nearest PC far from beast",
        tpCapsula = "GO TO CAPSULE", tpCapsulaDesc = "Go to trapped player",
        tpSaida = "GO TO SAFE EXIT", tpSaidaDesc = "Go to exit farthest from beast",
        tpAndando = "Walking...", tpChegou = "Arrived!", tpCancelado = "Cancelled",
        tpBloqueado = "Blocked - you are down", tpNaoEncontrado = "Target not found",
        tpBestaPerto = "Beast near!", alertaBestaMsg = "BEAST NEARBY!",
        tpNoclip = "Phasing...", tpNormal = "Walking..."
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
local alertaBestaAtivo = false

local antiLagExcecoes = {
    "HackProgress", "HackEffect", "ButtonEffect", "ClickEffect",
    "ComputerEffect", "InteractionEffect", "UIEffect", "PlayerEffect",
    "RagdollEffect", "GetUpEffect", "ReviveEffect"
}

local tabIcons = {
    creditos = "rbxassetid://108257502910949",
    principal = "rbxassetid://73672364355291",
    esp = "rbxassetid://109715023501388",
    teleporte = "rbxassetid://112583377525392",
    config = "rbxassetid://109756843849644"
}
local tabNames = {"creditos", "principal", "esp", "teleporte", "config"}
--[[ KRLL X V18.25 - BLOCO 3/12 ]]

-- SPLASH SCREEN
local ig = C("Frame", {Size=UDim2.fromScale(1,1), BackgroundColor3=Color3.fromRGB(28, 10, 55), BackgroundTransparency=1, ZIndex=10000}, sg)

local function makeEdgeGlow(rot, height, isBottom)
    local f = C("Frame", {
        Size = UDim2.new(1, 0, 0, height),
        Position = isBottom and UDim2.new(0, 0, 1, 0) or UDim2.new(0, 0, 0, 0),
        AnchorPoint = isBottom and Vector2.new(0, 1) or Vector2.new(0, 0),
        BackgroundColor3 = W,
        BackgroundTransparency = 1,
        BorderSizePixel = 0,
        ZIndex = 10001
    }, ig)
    local g = Instance.new("UIGradient")
    g.Rotation = rot
    g.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, TC_LIGHT),
        ColorSequenceKeypoint.new(0.45, TC),
        ColorSequenceKeypoint.new(1, TC_GLOW)
    })
    g.Transparency = NumberSequence.new({
        NumberSequenceKeypoint.new(0, 0),
        NumberSequenceKeypoint.new(0.35, 0.45),
        NumberSequenceKeypoint.new(1, 1)
    })
    g.Parent = f
    local core = C("Frame", {
        Size = UDim2.new(1, 0, 0, 4),
        Position = isBottom and UDim2.new(0, 0, 1, -4) or UDim2.new(0, 0, 0, 0),
        BackgroundColor3 = TC_LIGHT,
        BackgroundTransparency = 0.25,
        BorderSizePixel = 0,
        ZIndex = 10002
    }, f)
    return f, core
end

local auraTop, coreTop = makeEdgeGlow(90, 100, false)
local auraBot, coreBot = makeEdgeGlow(270, 100, true)

local panelSize = UDim2.fromOffset(350, 190)
local topTargetPos = UDim2.new(0.24, 0, 0.28, 0)
local botTargetPos = UDim2.new(0.76, 0, 0.72, 0)

local topPanelImg = C("ImageLabel", {Size=panelSize, Position=UDim2.new(0.24, 0, 2.5, 0), AnchorPoint=Vector2.new(0.5, 0.5), BackgroundTransparency=1, Image=TOP_PANEL_ID, ScaleType=Enum.ScaleType.Fit, ZIndex=10001}, ig)
local botPanelImg = C("ImageLabel", {Size=panelSize, Position=UDim2.new(0.76, 0, 2.8, 0), AnchorPoint=Vector2.new(0.5, 0.5), BackgroundTransparency=1, Image=BOT_PANEL_ID, ScaleType=Enum.ScaleType.Fit, ZIndex=10001}, ig)

local lc = C("Frame", {Size=UDim2.fromOffset(450,170), Position=UDim2.new(0.5, 0, 2.2, 0), AnchorPoint=Vector2.new(0.5,0.5), BackgroundTransparency=1, ZIndex=10002}, ig)
local tvTitle = C("TextLabel", {Size=UDim2.new(1,0,0,105), BackgroundTransparency=1, Text="KRLL X", TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=95, TextXAlignment=Enum.TextXAlignment.Center, ZIndex=10003}, lc)

local tvStroke = C("UIStroke", {Color=TC_LIGHT, Thickness=2, Transparency=1}, tvTitle)
local splashShine = Instance.new("UIGradient")
splashShine.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, TC), ColorSequenceKeypoint.new(0.42, TC),
    ColorSequenceKeypoint.new(0.50, W), ColorSequenceKeypoint.new(0.58, TC),
    ColorSequenceKeypoint.new(1, TC)
})
splashShine.Offset = Vector2.new(-1, 0)
splashShine.Parent = tvTitle

C("TextLabel", {Size=UDim2.new(1,0,0,60), Position=UDim2.new(0,0,0,95), BackgroundTransparency=1, Text="V18.25", TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=55, TextXAlignment=Enum.TextXAlignment.Center, ZIndex=10003}, lc)
--[[ KRLL X V18.25 - BLOCO 4/12 ]]

-- BOTÃO FLUTUANTE
local FLOAT_SIZE = 46
local FLOAT_HALF = 23

local pokeFloatBtn = C("ImageButton", {Size=UDim2.fromOffset(FLOAT_SIZE, FLOAT_SIZE), Position=UDim2.new(0, 12, 0.5, -FLOAT_HALF), BackgroundTransparency=1, Image=POKE_ID, ScaleType=Enum.ScaleType.Fit, ImageColor3=W, ZIndex=500, AutoButtonColor=false, Visible=false}, sg)

local function FecharMenuRadial()
    if not radialMenu or not radialMenu.Parent then return end
    local rm = radialMenu
    radialAnimando = true
    radialMenu = nil; radialItems = {}
    for _, ch in ipairs(rm:GetChildren()) do
        if ch:IsA("TextButton") then
            T:Create(ch, TweenInfo.new(0.24, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {Position=UDim2.fromOffset(0,0), Size=UDim2.fromOffset(8,8), BackgroundTransparency=1}):Play()
        end
    end
    task.delay(0.26, function() radialAnimando=false; if rm and rm.Parent then rm:Destroy() end end)
end

local function CriarQuadradoRadial(container, iconId, targetOffsetX, targetOffsetY, tabIndex, phase)
    local btn = C("TextButton", {Size=UDim2.fromOffset(8,8), Position=UDim2.fromOffset(0,0), AnchorPoint=Vector2.new(0.5,0.5), BackgroundColor3=Color3.fromRGB(85, 75, 105), BackgroundTransparency=1, Text="", AutoButtonColor=false, ZIndex=601}, container)
    C("UICorner", {CornerRadius=UDim.new(0,12)}, btn)
    local strokeBlack = C("UIStroke", {Color=Color3.fromRGB(15,10,25), Thickness=2, Transparency=1}, btn)
    for _, pos in ipairs({{UDim2.fromOffset(10,2),UDim2.fromOffset(4,6)},{UDim2.fromOffset(2,10),UDim2.fromOffset(4,6)},{UDim2.fromOffset(10,2),UDim2.new(1,-14,0,6)},{UDim2.fromOffset(2,10),UDim2.new(1,-6,0,6)},{UDim2.fromOffset(10,2),UDim2.new(0,4,1,-8)},{UDim2.fromOffset(2,10),UDim2.new(0,4,1,-16)},{UDim2.fromOffset(10,2),UDim2.new(1,-14,1,-8)},{UDim2.fromOffset(2,10),UDim2.new(1,-6,1,-16)}}) do
        C("Frame", {Size=pos[1], Position=pos[2], BackgroundColor3=TC, BackgroundTransparency=0.15, BorderSizePixel=0, ZIndex=602}, btn)
    end
    C("ImageLabel", {Size=UDim2.fromOffset(30,30), Position=UDim2.new(0.5,0,0.5,0), AnchorPoint=Vector2.new(0.5,0.5), BackgroundTransparency=1, Image=iconId, ImageColor3=Color3.fromRGB(20,15,30), ImageTransparency=0.15, ScaleType=Enum.ScaleType.Fit, ZIndex=603}, btn)
    local itemData = {obj=btn, baseX=targetOffsetX, baseY=targetOffsetY, phase=phase or 0, aberto=false}
    table.insert(radialItems, itemData)
    task.delay(0.02, function()
        if not btn or not btn.Parent then return end
        local twOpen = T:Create(btn, TweenInfo.new(0.38, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Position=UDim2.fromOffset(targetOffsetX,targetOffsetY), Size=UDim2.fromOffset(56,56), BackgroundTransparency=0.3})
        twOpen:Play()
        T:Create(strokeBlack, TweenInfo.new(0.3), {Transparency=0.2}):Play()
        twOpen.Completed:Connect(function() itemData.aberto=true end)
    end)
    Conectar(btn.MouseButton1Click, function() FecharMenuRadial(); if _G_KrllxAbrirNaAba then _G_KrllxAbrirNaAba(tabIndex) end end)
    return btn
end

local function AbrirMenuRadial()
    if radialMenu and radialMenu.Parent then FecharMenuRadial(); return end
    radialItems = {}; radialAnimando = true; radialStartT = os.clock()
    radialMenu = C("Frame", {Size=UDim2.fromOffset(0,0), Position=UDim2.new(pokeFloatBtn.Position.X.Scale, pokeFloatBtn.Position.X.Offset+FLOAT_HALF, pokeFloatBtn.Position.Y.Scale, pokeFloatBtn.Position.Y.Offset+FLOAT_HALF), BackgroundTransparency=1, ZIndex=600}, sg)
    CriarQuadradoRadial(radialMenu, tabIcons.esp, 0, -84, 3, 0)
    CriarQuadradoRadial(radialMenu, tabIcons.teleporte, -84, 0, 4, 1.2)
    CriarQuadradoRadial(radialMenu, tabIcons.principal, 84, 0, 2, 2.4)
    CriarQuadradoRadial(radialMenu, tabIcons.config, 0, 84, 5, 3.6)
    task.delay(0.4, function() radialAnimando=false end)
end

task.spawn(function()
    while rodando do
        if radialMenu and radialMenu.Parent then
            radialMenu.Position = UDim2.new(pokeFloatBtn.Position.X.Scale, pokeFloatBtn.Position.X.Offset+FLOAT_HALF, pokeFloatBtn.Position.Y.Scale, pokeFloatBtn.Position.Y.Offset+FLOAT_HALF)
            if not radialAnimando then
                local elapsed = os.clock() - radialStartT
                for _, item in ipairs(radialItems) do
                    if item.aberto and item.obj and item.obj.Parent then
                        item.obj.Position = UDim2.fromOffset(item.baseX, item.baseY + math.sin(elapsed*2.8+item.phase)*3.5)
                    end
                end
            end
        end
        task.wait(0.016)
    end
end)
--[[ KRLL X V18.25 - BLOCO 5/12 ]]

local pokeBtnDrag, pokeBtnStart, pokeBtnOrig, pokeBtnMoved = false, nil, nil, false
local pokeHoldToken = 0
local pokeHoldDisparado = false

Conectar(pokeFloatBtn.InputBegan, function(i)
    if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then
        pokeBtnDrag=true; pokeBtnMoved=false; pokeHoldDisparado=false
        pokeBtnStart=i.Position; pokeBtnOrig=pokeFloatBtn.Position
        T:Create(pokeFloatBtn, TweenInfo.new(0.1, Enum.EasingStyle.Sine), {Size=UDim2.fromOffset(FLOAT_SIZE-6,FLOAT_SIZE-6), ImageColor3=TC_LIGHT}):Play()
        pokeHoldToken=pokeHoldToken+1; local myToken=pokeHoldToken
        task.delay(0.35, function() if pokeBtnDrag and not pokeBtnMoved and not pokeHoldDisparado and myToken==pokeHoldToken and not op then pokeHoldDisparado=true; AbrirMenuRadial() end end)
    end
end)

Conectar(U.InputChanged, function(i)
    if pokeBtnDrag and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then
        local delta=i.Position-pokeBtnStart
        if delta.Magnitude>6 then pokeBtnMoved=true end
        if pokeBtnMoved then
            local cam=workspace.CurrentCamera; if not cam then return end
            local vps=cam.ViewportSize; local sx,sy=pokeBtnOrig.X.Scale,pokeBtnOrig.Y.Scale
            local ax=(vps.X*sx)+pokeBtnOrig.X.Offset+delta.X; local ay=(vps.Y*sy)+pokeBtnOrig.Y.Offset+delta.Y
            ax=math.clamp(ax,0,math.max(0,vps.X-FLOAT_SIZE)); ay=math.clamp(ay,0,math.max(0,vps.Y-FLOAT_SIZE))
            pokeFloatBtn.Position=UDim2.new(sx,ax-(vps.X*sx),sy,ay-(vps.Y*sy))
        end
    end
end)

Conectar(U.InputEnded, function(i)
    if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then
        if pokeBtnDrag then
            pokeBtnDrag=false
            T:Create(pokeFloatBtn, TweenInfo.new(0.22, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Size=UDim2.fromOffset(FLOAT_SIZE,FLOAT_SIZE), ImageColor3=W}):Play()
            if not pokeBtnMoved and not pokeHoldDisparado then FecharMenuRadial(); if _G_KrllxTogglePainel then _G_KrllxTogglePainel() end end
        end
    end
end)
--[[ KRLL X V18.25 - BLOCO 6/12 ]]

-- FPS
local fpsBox = C("Frame", {Size=UDim2.fromOffset(115,50), Position=UDim2.new(1,-130,0,10), BackgroundColor3=DB, BackgroundTransparency=0.22, ZIndex=10000}, sg)
C("UICorner", {CornerRadius=UDim.new(0,10)}, fpsBox)
C("UIStroke", {Color=TC, Thickness=1, Transparency=0.65}, fpsBox)
local fpsLabel = C("TextLabel", {Size=UDim2.new(1,-10,1,0), Position=UDim2.fromOffset(10,0), BackgroundTransparency=1, Text="FPS: --\nPLAYERS: --", TextColor3=TC, Font=Enum.Font.GothamBlack, TextSize=12, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=10001}, fpsBox)

local fpsDrag, fpsStart, fpsOrig = false, nil, nil
Conectar(fpsBox.InputBegan, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then fpsDrag=true; fpsStart=i.Position; fpsOrig=fpsBox.Position end end)
Conectar(U.InputChanged, function(i) if fpsDrag and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then local delta=i.Position-fpsStart; local cam=workspace.CurrentCamera; if not cam then return end; local vps=cam.ViewportSize; local sx,sy=fpsOrig.X.Scale,fpsOrig.Y.Scale; local ax=(vps.X*sx)+fpsOrig.X.Offset+delta.X; local ay=(vps.Y*sy)+fpsOrig.Y.Offset+delta.Y; local szx,szy=fpsBox.AbsoluteSize.X,fpsBox.AbsoluteSize.Y; if vps.X>szx then ax=math.clamp(ax,0,vps.X-szx) else ax=0 end; if vps.Y>szy then ay=math.clamp(ay,0,vps.Y-szy) else ay=0 end; fpsBox.Position=UDim2.new(sx,ax-(vps.X*sx),sy,ay-(vps.Y*sy)) end end)
Conectar(U.InputEnded, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then fpsDrag=false end end)
Conectar(R.RenderStepped, function() if not rodando then return end; frames=frames+1; if os.clock()-lastTime>=1 then fpsLabel.Text="FPS: "..frames.."\nPLAYERS: "..#P:GetPlayers(); frames=0; lastTime=os.clock() end end)

-- MENU BAR
local mb = C("Frame", {Size=UDim2.fromOffset(350,16), Position=savedMbPos, BackgroundColor3=DB, BackgroundTransparency=0.35, Visible=false, ZIndex=999, ClipsDescendants=true}, sg)
C("UICorner", {CornerRadius=UDim.new(0,8)}, mb)
local shine = C("Frame", {Size=UDim2.new(0,80,1,0), Position=UDim2.new(-1,0,0,0), BackgroundColor3=TC_LIGHT, BackgroundTransparency=0.35, ZIndex=998}, mb)
local shGrad = Instance.new("UIGradient"); shGrad.Transparency=NumberSequence.new({NumberSequenceKeypoint.new(0,1),NumberSequenceKeypoint.new(0.5,0),NumberSequenceKeypoint.new(1,1)}); shGrad.Parent=shine
task.spawn(function() while rodando and mb.Parent do shine.Position=UDim2.new(-0.5,0,0,0); local tw=T:Create(shine,TweenInfo.new(1.8,Enum.EasingStyle.Sine,Enum.EasingDirection.InOut),{Position=UDim2.new(1.2,0,0,0)}); tw:Play(); tw.Completed:Wait(); task.wait(0.6) end end)

C("TextLabel", {Size=UDim2.fromOffset(50,16), Position=UDim2.fromOffset(15,0), BackgroundTransparency=1, Text="V18.25", TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=10, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=1000}, mb)
local mbl = C("TextLabel", {Size=UDim2.fromScale(1,1), BackgroundTransparency=1, Text="K R L L X", TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=12, ZIndex=1000}, mb)
local mblGrad = Instance.new("UIGradient"); mblGrad.Color=ColorSequence.new({ColorSequenceKeypoint.new(0,TC),ColorSequenceKeypoint.new(0.40,TC),ColorSequenceKeypoint.new(0.50,W),ColorSequenceKeypoint.new(0.60,TC),ColorSequenceKeypoint.new(1,TC)}); mblGrad.Offset=Vector2.new(-1,0); mblGrad.Parent=mbl
task.spawn(function() while rodando and mbl.Parent do mblGrad.Offset=Vector2.new(-1,0); local tw=T:Create(mblGrad,TweenInfo.new(1.5,Enum.EasingStyle.Sine,Enum.EasingDirection.InOut),{Offset=Vector2.new(1,0)}); tw:Play(); tw.Completed:Wait(); task.wait(0.3) end end)

local mp = C("TextButton", {Size=UDim2.fromOffset(40,16), Position=UDim2.new(1,-45,0,0), BackgroundTransparency=1, Text="≡", TextColor3=TC, Font=Enum.Font.GothamBlack, TextSize=16, TextXAlignment=Enum.TextXAlignment.Center, TextYAlignment=Enum.TextYAlignment.Center, ZIndex=1001}, mb)

local dM, sM, oM = false, nil, nil
Conectar(mb.InputBegan, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then local m=i.Position; local mpP=mp.AbsolutePosition; local mpS=mp.AbsoluteSize; if m.X>=mpP.X and m.X<=mpP.X+mpS.X and m.Y>=mpP.Y and m.Y<=mpP.Y+mpS.Y then return end; dM=true; sM=i.Position; oM=mb.Position end end)
Conectar(U.InputChanged, function(i) if dM and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then local d=i.Position-sM; local cam=workspace.CurrentCamera; if not cam then return end; local vps=cam.ViewportSize; local sx,sy=oM.X.Scale,oM.Y.Scale; local ax=(vps.X*sx)+oM.X.Offset+d.X; local ay=(vps.Y*sy)+oM.Y.Offset+d.Y; local szx,szy=mb.AbsoluteSize.X,mb.AbsoluteSize.Y; if vps.X>szx then ax=math.clamp(ax,0,vps.X-szx) else ax=0 end; if vps.Y>szy then ay=math.clamp(ay,0,vps.Y-szy) else ay=0 end; mb.Position=UDim2.new(sx,ax-(vps.X*sx),sy,ay-(vps.Y*sy)); savedMbPos=mb.Position end end)
Conectar(U.InputEnded, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then dM=false end end)
--[[ KRLL X V18.25 - BLOCO 7/12 ]]

-- PAINEL
local mf = C("Frame", {Size=UDim2.fromOffset(520,320), Position=UDim2.new(.5,-260,.5,-160), BackgroundColor3=PANEL_GRAY, BackgroundTransparency=0.08, Visible=false, ClipsDescendants=false, ZIndex=10}, sg)
C("UICorner", {CornerRadius=UDim.new(0,20)}, mf)

local mfScale = Instance.new("UIScale")
mfScale.Scale = 1
mfScale.Parent = mf

local estadoTela = 1
local escalaAtual = 1

local tb = C("Frame", {Size=UDim2.new(1,0,0,60), BackgroundTransparency=1, ZIndex=11}, mf)
local topHandleHit = C("TextButton", {Size=UDim2.fromOffset(180,22), Position=UDim2.new(0.5,0,0,0), AnchorPoint=Vector2.new(0.5,0), BackgroundTransparency=1, Text="", AutoButtonColor=false, ZIndex=21}, tb)
local topHandle = C("Frame", {Size=UDim2.fromOffset(140,5), Position=UDim2.new(0.5,0,0,9), AnchorPoint=Vector2.new(0.5,0.5), BackgroundColor3=W, BackgroundTransparency=0.2, BorderSizePixel=0, ZIndex=22}, topHandleHit)
C("UICorner", {CornerRadius=UDim.new(1,0)}, topHandle)

local topHandlePressionado = false
local function AtivarHandleVisual() if topHandlePressionado or not topHandle or not topHandle.Parent then return end; topHandlePressionado=true; T:Create(topHandle, TweenInfo.new(0.18, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), {Size=UDim2.fromOffset(162,8), BackgroundTransparency=0, BackgroundColor3=TC_LIGHT}):Play() end
local function SoltarHandleVisual() if not topHandlePressionado then return end; topHandlePressionado=false; if topHandle and topHandle.Parent then T:Create(topHandle, TweenInfo.new(0.25, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), {Size=UDim2.fromOffset(140,5), BackgroundTransparency=0.2, BackgroundColor3=W}):Play() end end

local dr, ds2, dp = false, nil, nil
local swayX, swayY = 0, 0
local dragVelX = 0

Conectar(topHandleHit.InputBegan, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then AtivarHandleVisual(); dr=true; ds2=i.Position; dp=Vector2.new(mf.Position.X.Offset,mf.Position.Y.Offset); if mfTween then pcall(function() mfTween:Cancel() end); mfTween=nil end end end)
Conectar(U.InputChanged, function(i) if dr and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then local cam=workspace.CurrentCamera; if not cam then return end; local vps=cam.ViewportSize; local dX=i.Position.X-ds2.X; local dY=i.Position.Y-ds2.Y; dragVelX=dragVelX*0.7+dX*0.3; local nX=dp.X+dX; local nY=dp.Y+dY; local w=520*mfScale.Scale; local h=320*mfScale.Scale; nX=math.clamp(nX,0,math.max(0,vps.X-w)); nY=math.clamp(nY,0,math.max(0,vps.Y-h)); mf.Position=UDim2.fromOffset(nX,nY) end end)
Conectar(U.InputEnded, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then if dr then dr=false end; SoltarHandleVisual() end end)

-- POKÉMON
local panelPoke = nil; local panelPokeGlow = nil
local pokeDropVal = Instance.new("NumberValue"); pokeDropVal.Value = 0
local POKE_BTN_SIZE = 28

pcall(function()
    panelPokeGlow = C("ImageLabel", {Size=UDim2.fromOffset(POKE_BTN_SIZE,POKE_BTN_SIZE), Position=UDim2.fromOffset(16,16), BackgroundTransparency=1, Image=POKE_ID, ImageColor3=TC_GLOW, ImageTransparency=1, ScaleType=Enum.ScaleType.Fit, ZIndex=11}, tb)
    panelPoke = C("ImageButton", {Size=UDim2.fromOffset(POKE_BTN_SIZE,POKE_BTN_SIZE), Position=UDim2.fromOffset(16,16), BackgroundTransparency=1, Image=POKE_ID, ImageColor3=W, ScaleType=Enum.ScaleType.Fit, AutoButtonColor=false, ZIndex=12}, tb)
end)

if panelPoke then
    local pokePressing = false
    Conectar(panelPoke.InputBegan, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then pokePressing=true; T:Create(panelPoke, TweenInfo.new(0.12, Enum.EasingStyle.Sine), {Size=UDim2.fromOffset(POKE_BTN_SIZE-6,POKE_BTN_SIZE-6), ImageColor3=TC_LIGHT}):Play(); if panelPokeGlow and panelPokeGlow.Parent then panelPokeGlow.Size=UDim2.fromOffset(POKE_BTN_SIZE,POKE_BTN_SIZE); panelPokeGlow.ImageTransparency=0.15; T:Create(panelPokeGlow, TweenInfo.new(0.45, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Size=UDim2.fromOffset(POKE_BTN_SIZE+14,POKE_BTN_SIZE+14), ImageTransparency=1}):Play() end end end)
    Conectar(panelPoke.InputEnded, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then if pokePressing then pokePressing=false; T:Create(panelPoke, TweenInfo.new(0.25, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Size=UDim2.fromOffset(POKE_BTN_SIZE,POKE_BTN_SIZE), ImageColor3=W}):Play(); if panelPokeGlow and panelPokeGlow.Parent then panelPokeGlow.Size=UDim2.fromOffset(POKE_BTN_SIZE,POKE_BTN_SIZE); panelPokeGlow.ImageTransparency=0.1; T:Create(panelPokeGlow, TweenInfo.new(0.55, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Size=UDim2.fromOffset(POKE_BTN_SIZE+20,POKE_BTN_SIZE+20), ImageTransparency=1}):Play() end end end end)
    task.spawn(function() local baseX,baseY=16,16; local amplitude=2.0; local speed=2.0; local startT=os.clock(); Conectar(R.RenderStepped, function() if not rodando or not panelPoke or not panelPoke.Parent then return end; local offsetY=math.sin((os.clock()-startT)*speed)*amplitude; local pos=UDim2.fromOffset(baseX+swayX*0.2,baseY+offsetY+pokeDropVal.Value); panelPoke.Position=pos; if panelPokeGlow and panelPokeGlow.Parent then panelPokeGlow.Position=pos end end) end)
end

-- MARCA
local brandOrigPos = UDim2.fromOffset(50, 14)
local brandDropVal = Instance.new("NumberValue"); brandDropVal.Value = 0
local brandBox = C("Frame", {Size=UDim2.fromOffset(150,30), Position=brandOrigPos, BackgroundTransparency=1, ZIndex=12}, tb)
local brandKrll = C("TextLabel", {Size=UDim2.fromOffset(120,30), Position=UDim2.fromOffset(-75,0), BackgroundTransparency=1, Text="KRLL ", TextColor3=TC, Font=Enum.Font.GothamBlack, TextSize=24, TextXAlignment=Enum.TextXAlignment.Left, TextTransparency=1, ZIndex=11}, brandBox)
local brandShineKrll = Instance.new("UIGradient"); brandShineKrll.Color=ColorSequence.new({ColorSequenceKeypoint.new(0,TC),ColorSequenceKeypoint.new(0.38,TC),ColorSequenceKeypoint.new(0.50,W),ColorSequenceKeypoint.new(0.62,TC),ColorSequenceKeypoint.new(1,TC)}); brandShineKrll.Offset=Vector2.new(-1,0); brandShineKrll.Parent=brandKrll
local brandX = C("TextLabel", {Size=UDim2.fromOffset(30,30), Position=UDim2.fromOffset(0,0), BackgroundTransparency=1, Text="X", TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=24, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=12}, brandBox)
local brandShineX = Instance.new("UIGradient"); brandShineX.Color=ColorSequence.new({ColorSequenceKeypoint.new(0,W),ColorSequenceKeypoint.new(0.40,TC_LIGHT),ColorSequenceKeypoint.new(0.50,W),ColorSequenceKeypoint.new(0.60,TC_LIGHT),ColorSequenceKeypoint.new(1,W)}); brandShineX.Offset=Vector2.new(-1,0); brandShineX.Parent=brandX

local brandLoopAtivo = false
task.spawn(function() while rodando and brandBox.Parent do if brandLoopAtivo then brandShineKrll.Offset=Vector2.new(-1,0); brandShineX.Offset=Vector2.new(-1,0); T:Create(brandShineKrll, TweenInfo.new(1.4, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {Offset=Vector2.new(1,0)}):Play(); T:Create(brandShineX, TweenInfo.new(1.4, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {Offset=Vector2.new(1,0)}):Play(); task.wait(1.5) else task.wait(0.15) end end end)
task.spawn(function() while rodando and brandBox.Parent do brandBox.Position=UDim2.fromOffset(brandOrigPos.X.Offset+swayX*0.35,brandOrigPos.Y.Offset+brandDropVal.Value); task.wait(0.016) end end)

local primeiraAberturaPainel = true
local mBtn = C("TextButton", {Size=UDim2.fromOffset(40,40), Position=UDim2.new(1,-125,0,10), BackgroundTransparency=1, Text="-", TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=30, ZIndex=12}, tb)
local maxBtn = C("TextButton", {Size=UDim2.fromOffset(36,36), Position=UDim2.new(1,-85,0,12), BackgroundTransparency=1, Text="", AutoButtonColor=false, ZIndex=12}, tb)
local maxSquare = C("Frame", {Size=UDim2.fromOffset(17,17), Position=UDim2.new(0.5,0,0.5,0), AnchorPoint=Vector2.new(0.5,0.5), BackgroundTransparency=1, BorderSizePixel=0, ZIndex=13}, maxBtn)
C("UICorner", {CornerRadius=UDim.new(0,3)}, maxSquare)
C("UIStroke", {Color=W, Thickness=2.5}, maxSquare)
local cBtn = C("TextButton", {Size=UDim2.fromOffset(40,40), Position=UDim2.new(1,-40,0,10), BackgroundTransparency=1, Text="X", TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=26, ZIndex=12}, tb)
--[[ KRLL X V18.25 - BLOCO 8/12 ]]

local sbWInicial = mostrarNomesAbas and 140 or 70
local sb = C("Frame", {Size=UDim2.new(0,sbWInicial,1,-80), Position=UDim2.fromOffset(15,68), BackgroundColor3=DB, BackgroundTransparency=0.2, ClipsDescendants=true, ZIndex=11}, mf)
C("UICorner", {CornerRadius=UDim.new(0,16)}, sb)
local tabsLayer = C("Frame", {Size=UDim2.fromScale(1,1), Position=UDim2.fromOffset(0,0), BackgroundTransparency=1, ZIndex=12}, sb)

task.spawn(function() while rodando do local dt=task.wait(); local targetSway=0; if dr then targetSway=math.clamp(-dragVelX*0.03,-5,5) end; swayX=swayX+(targetSway-swayX)*math.clamp(dt*10,0,1); if tb and tb.Parent then tb.Position=UDim2.fromOffset(swayX*0.5,0) end; if tabsLayer and tabsLayer.Parent then tabsLayer.Position=UDim2.fromOffset(swayX,0) end end end)

local divXInicial = mostrarNomesAbas and 161 or 91
local caXInicial = mostrarNomesAbas and 168 or 98
local caOffsetLargura = -(caXInicial + 15)
local divHolder = C("Frame", {Size=UDim2.new(0,6,1,-80), Position=UDim2.fromOffset(divXInicial,68), BackgroundTransparency=1, ZIndex=12}, mf)
C("Frame", {Size=UDim2.new(0,4,1,0), Position=UDim2.new(0,1,0,0), BackgroundColor3=Color3.new(0,0,0), BorderSizePixel=0, ZIndex=12}, divHolder)
local divBtn = C("TextButton", {Size=UDim2.new(0,14,1,0), Position=UDim2.new(0,-4,0,0), BackgroundTransparency=1, Text="", AutoButtonColor=false, ZIndex=16}, divHolder)
local divWhite = C("Frame", {Size=UDim2.new(0,4,1,-12), Position=UDim2.new(0,1,0,6), BackgroundColor3=W, BackgroundTransparency=0.1, BorderSizePixel=0, ZIndex=13}, divHolder)
C("UICorner", {CornerRadius=UDim.new(1,0)}, divWhite)

local divWiggleBusy = false
Conectar(divBtn.MouseButton1Click, function()
    if divWiggleBusy or not divWhite or not divWhite.Parent then return end
    divWiggleBusy=true; local origPos=divWhite.Position
    T:Create(divWhite, TweenInfo.new(0.12, Enum.EasingStyle.Sine), {BackgroundTransparency=0, BackgroundColor3=TC_LIGHT, Position=UDim2.new(0,2.5,0,6)}):Play()
    task.delay(0.14, function() if divWhite and divWhite.Parent then T:Create(divWhite, TweenInfo.new(0.14, Enum.EasingStyle.Sine), {Position=UDim2.new(0,0.2,0,6)}):Play() end end)
    task.delay(0.28, function() if divWhite and divWhite.Parent then T:Create(divWhite, TweenInfo.new(0.22, Enum.EasingStyle.Sine), {Position=origPos}):Play() end end)
    task.delay(1.6, function() if divWhite and divWhite.Parent then T:Create(divWhite, TweenInfo.new(0.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.1, BackgroundColor3=W}):Play() end; divWiggleBusy=false end)
end)

local ca = C("Frame", {Size=UDim2.new(1,caOffsetLargura,1,-80), Position=UDim2.fromOffset(caXInicial,68), BackgroundColor3=Color3.fromRGB(6,4,12), BackgroundTransparency=0.25, ClipsDescendants=true, ZIndex=11}, mf)
C("UICorner", {CornerRadius=UDim.new(0,16)}, ca)

local tabs = {}; local tabIconObjs = {}; local tabTextObjs = {}; local tabOrigPos = {}; local abaAtual = 1
local tabIndicator = C("Frame", {Size=UDim2.new(0,3,0,24), Position=UDim2.new(1,-5,0,14), BackgroundColor3=W, BorderSizePixel=0, ZIndex=15}, tabsLayer)
C("UICorner", {CornerRadius=UDim.new(1,0)}, tabIndicator)

for i, key in ipairs(tabNames) do
    local isActive = (i == 1); local targetY = 10 + (i-1) * 38; tabOrigPos[i] = UDim2.fromOffset(10, targetY)
    local btn = C("TextButton", {Size=UDim2.new(1,-20,0,32), Position=tabOrigPos[i], BackgroundColor3=isActive and TC or TAB_OFF, Text="", ZIndex=13}, tabsLayer)
    C("UICorner", {CornerRadius=UDim.new(0,8)}, btn)
    if tabIcons[key] then pcall(function() local sz=isActive and 28 or 20; local posIcon=mostrarNomesAbas and UDim2.fromOffset(18,16) or UDim2.new(0.5,0,0.5,0); tabIconObjs[i]=C("ImageLabel", {Size=UDim2.fromOffset(sz,sz), Position=posIcon, AnchorPoint=Vector2.new(0.5,0.5), BackgroundTransparency=1, Image=tabIcons[key], ImageColor3=W, ScaleType=Enum.ScaleType.Fit, ZIndex=14}, btn) end) end
    local txt = C("TextLabel", {Size=UDim2.new(1,-40,1,0), Position=UDim2.fromOffset(36,0), BackgroundTransparency=1, Text=getT(key), TextColor3=isActive and DB or W, Font=Enum.Font.GothamBlack, TextSize=12, TextXAlignment=Enum.TextXAlignment.Left, TextTransparency=mostrarNomesAbas and 0 or 1, Visible=mostrarNomesAbas, ZIndex=14}, btn)
    tabTextObjs[i] = txt; tabs[i] = btn
end

local nomeAnimGen = 0
local function AplicarNomesAbas(ativar)
    mostrarNomesAbas = ativar; SalvarConfigNomes(ativar); nomeAnimGen = nomeAnimGen + 1; local gen = nomeAnimGen
    if ativar then
        T:Create(sb, TweenInfo.new(0.45, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), {Size=UDim2.new(0,140,1,-80)}):Play()
        T:Create(divHolder, TweenInfo.new(0.45, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), {Position=UDim2.fromOffset(161,68)}):Play()
        T:Create(ca, TweenInfo.new(0.45, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), {Position=UDim2.fromOffset(168,68), Size=UDim2.new(1,-(168+15),1,-80)}):Play()
        for i=1,#tabNames do local icon=tabIconObjs[i]; if icon then T:Create(icon, TweenInfo.new(0.45, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), {Position=UDim2.fromOffset(18,16)}):Play() end end
        task.delay(0.46, function() if gen~=nomeAnimGen then return end; for i=1,#tabNames do local txt=tabTextObjs[i]; if txt and txt.Parent then txt.Visible=true; txt.Position=UDim2.fromOffset(36,-12); txt.TextTransparency=1; T:Create(txt, TweenInfo.new(0.42, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), {Position=UDim2.fromOffset(36,0), TextTransparency=0}):Play() end end end)
    else
        for i=1,#tabNames do local txt=tabTextObjs[i]; if txt and txt.Parent then T:Create(txt, TweenInfo.new(0.28, Enum.EasingStyle.Sine, Enum.EasingDirection.In), {Position=UDim2.fromOffset(36,-12), TextTransparency=1}):Play() end end
        task.delay(0.30, function()
            if gen~=nomeAnimGen then return end
            for i=1,#tabNames do local txt=tabTextObjs[i]; if txt and txt.Parent then txt.Visible=false; txt.Position=UDim2.fromOffset(36,0) end end
            T:Create(sb, TweenInfo.new(0.45, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), {Size=UDim2.new(0,70,1,-80)}):Play()
            T:Create(divHolder, TweenInfo.new(0.45, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), {Position=UDim2.fromOffset(91,68)}):Play()
            T:Create(ca, TweenInfo.new(0.45, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), {Position=UDim2.fromOffset(98,68), Size=UDim2.new(1,-(98+15),1,-80)}):Play()
            for i=1,#tabNames do local icon=tabIconObjs[i]; if icon then T:Create(icon, TweenInfo.new(0.45, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), {Position=UDim2.new(0.5,0,0.5,0)}):Play() end end
        end)
    end
end

local pages = {}
for i=1,5 do pages[i] = C("Frame", {Size=UDim2.new(1,0,1,0), BackgroundTransparency=1, Visible=(i==1), ZIndex=12}, ca) end

local function ChangeTab(index)
    abaAtual = index; local targetY = 14 + (index-1) * 38
    T:Create(tabIndicator, TweenInfo.new(0.38, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), {Position=UDim2.new(1,-5,0,targetY)}):Play()
    for i, btn in ipairs(tabs) do
        local active = (i == index)
        T:Create(btn, TweenInfo.new(0.3, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), {BackgroundColor3=active and TC or TAB_OFF}):Play()
        local txt = tabTextObjs[i]; if txt and txt.Parent then T:Create(txt, TweenInfo.new(0.3, Enum.EasingStyle.Sine), {TextColor3=active and DB or W}):Play() end
        if tabIconObjs[i] then local sz=active and 28 or 20; T:Create(tabIconObjs[i], TweenInfo.new(0.4, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Size=UDim2.fromOffset(sz,sz)}):Play() end
        pages[i].Visible = active
    end
end

for i, btn in ipairs(tabs) do Conectar(btn.MouseButton1Click, function() ChangeTab(i) end) end

local aS = nil
Conectar(U.InputChanged, function(i) if aS and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then local sx=math.clamp((i.Position.X-aS.b.AbsolutePosition.X)/aS.b.AbsoluteSize.X,0,1); aS.f.Size=UDim2.new(sx,0,1,0); local v=math.floor(aS.m+(aS.x-aS.m)*sx); aS.l.Text=aS.t..": "..v; aS.c(v) end end)
Conectar(U.InputEnded, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then aS=nil end end)

local function Ctg(p, tKey, dKey, y, cb, defOn)
    local f = C("Frame", {Size=UDim2.new(1,-10,0,48), Position=UDim2.fromOffset(5,y), BackgroundTransparency=1, ZIndex=12}, p)
    C("TextLabel", {Size=UDim2.new(1,-65,0,18), Position=UDim2.fromOffset(0,2), BackgroundTransparency=1, Text=getT(tKey), TextColor3=W, Font=Enum.Font.GothamBold, TextSize=11, TextXAlignment=Enum.TextXAlignment.Left, TextTruncate=Enum.TextTruncate.AtEnd, ZIndex=12}, f)
    C("TextLabel", {Size=UDim2.new(1,-65,0,24), Position=UDim2.fromOffset(0,20), BackgroundTransparency=1, Text=getT(dKey), TextColor3=Color3.fromRGB(150,150,150), Font=Enum.Font.GothamMedium, TextSize=9, TextWrapped=true, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=12}, f)
    local s = C("TextButton", {Size=UDim2.fromOffset(40,20), Position=UDim2.new(1,-45,0.5,-10), BackgroundColor3=Color3.fromRGB(35,28,50), Text="", ZIndex=13}, f)
    C("UICorner", {CornerRadius=UDim.new(1,0)}, s)
    local c = C("Frame", {Size=UDim2.fromOffset(16,16), Position=UDim2.new(0,2,0.5,-8), BackgroundColor3=W, ZIndex=14}, s)
    C("UICorner", {CornerRadius=UDim.new(1,0)}, c)
    local o = defOn or false
    if o then s.BackgroundColor3=TC; c.Position=UDim2.new(1,-18,0.5,-8) end
    cb(o)
    Conectar(s.MouseButton1Click, function() o=not o; T:Create(s, TweenInfo.new(.25, Enum.EasingStyle.Sine), {BackgroundColor3=o and TC or Color3.fromRGB(35,28,50)}):Play(); T:Create(c, TweenInfo.new(.25, Enum.EasingStyle.Sine), {Position=o and UDim2.new(1,-18,0.5,-8) or UDim2.new(0,2,0.5,-8)}):Play(); cb(o) end)
end

local function Csl(p, tKey, y, mn, mx, df, cb)
    local f = C("Frame", {Size=UDim2.new(1,-10,0,50), Position=UDim2.fromOffset(5,y), BackgroundTransparency=1, ZIndex=12}, p)
    local l = C("TextLabel", {Size=UDim2.new(1,0,0,15), BackgroundTransparency=1, Text=getT(tKey)..": "..df, TextColor3=W, Font=Enum.Font.GothamBold, TextSize=11, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=12}, f)
    local b = C("Frame", {Size=UDim2.new(1,0,0,12), Position=UDim2.fromOffset(0,25), BackgroundColor3=Color3.fromRGB(35,28,50), ZIndex=13}, f)
    C("UICorner", {CornerRadius=UDim.new(1,0)}, b)
    local fl = C("Frame", {Size=UDim2.new((df-mn)/(mx-mn),0,1,0), BackgroundColor3=TC, ZIndex=14}, b)
    C("UICorner", {CornerRadius=UDim.new(1,0)}, fl)
    Conectar(b.InputBegan, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then aS={b=b,f=fl,l=l,m=mn,x=mx,t=getT(tKey),c=cb,key=tKey}; local sx=math.clamp((i.Position.X-b.AbsolutePosition.X)/b.AbsoluteSize.X,0,1); fl.Size=UDim2.new(sx,0,1,0); local v=math.floor(mn+(mx-mn)*sx); l.Text=getT(tKey)..": "..v; cb(v) end end)
end

local function getTargetPart(inst)
    if inst:IsA("Model") then return inst.PrimaryPart or inst:FindFirstChildWhichIsA("BasePart")
    elseif inst:IsA("BasePart") then return inst end
    return nil
end
--[[ KRLL X V18.25 - BLOCO 9/12 ]]

-- CRÉDITOS
local p0 = C("ScrollingFrame", {Size=UDim2.new(1,0,1,0), BackgroundTransparency=1, ZIndex=12, ScrollBarThickness=5, ScrollBarImageColor3=TC, ScrollBarImageTransparency=0.15, CanvasSize=UDim2.new(0,0,0,520), AutomaticCanvasSize=Enum.AutomaticSize.Y, ScrollingDirection=Enum.ScrollingDirection.Y}, pages[1])

local bannerBox = C("Frame", {Size=UDim2.new(1,-20,0,68), Position=UDim2.fromOffset(10,10), BackgroundColor3=Color3.fromRGB(10,6,20), ClipsDescendants=true, ZIndex=13}, p0)
C("UICorner", {CornerRadius=UDim.new(0,10)}, bannerBox); C("UIStroke", {Color=TC, Thickness=1, Transparency=0.45}, bannerBox)
C("ImageLabel", {Size=UDim2.fromScale(1,1), BackgroundTransparency=1, Image=BANNER_ID, ScaleType=Enum.ScaleType.Crop, ZIndex=14}, bannerBox)
local bannerShade = C("Frame", {Size=UDim2.fromScale(1,1), BackgroundColor3=Color3.new(0,0,0), BackgroundTransparency=0.82, BorderSizePixel=0, ZIndex=15}, bannerBox)
C("UICorner", {CornerRadius=UDim.new(0,10)}, bannerShade)

local avBox = C("Frame", {Size=UDim2.fromOffset(78,78), Position=UDim2.fromOffset(10,88), BackgroundColor3=W, ZIndex=13}, p0)
C("UICorner", {CornerRadius=UDim.new(0,10)}, avBox)
C("ImageLabel", {Size=UDim2.new(1,-4,1,-4), Position=UDim2.fromOffset(2,2), BackgroundTransparency=1, Image=AI, ZIndex=14}, avBox)

local crdBox = C("Frame", {Size=UDim2.new(1,-104,0,78), Position=UDim2.fromOffset(96,88), BackgroundColor3=BOX_BG, BackgroundTransparency=0.1, ZIndex=13}, p0)
C("UICorner", {CornerRadius=UDim.new(0,10)}, crdBox)
C("TextLabel", {Size=UDim2.new(1,0,0,16), Position=UDim2.fromOffset(0,6), BackgroundTransparency=1, Text=getT("creditos"), TextColor3=TC, Font=Enum.Font.GothamBlack, TextSize=12, ZIndex=14}, crdBox)
C("TextLabel", {Size=UDim2.new(1,0,0,14), Position=UDim2.fromOffset(0,24), BackgroundTransparency=1, Text=getT("criador"), TextColor3=W, Font=Enum.Font.GothamBold, TextSize=10, ZIndex=14}, crdBox)
C("TextLabel", {Size=UDim2.new(1,0,0,14), Position=UDim2.fromOffset(0,40), BackgroundTransparency=1, Text=getT("ajudante1"), TextColor3=W, Font=Enum.Font.GothamBold, TextSize=10, ZIndex=14}, crdBox)
C("TextLabel", {Size=UDim2.new(1,0,0,14), Position=UDim2.fromOffset(0,56), BackgroundTransparency=1, Text=getT("ajudante2"), TextColor3=W, Font=Enum.Font.GothamBold, TextSize=10, ZIndex=14}, crdBox)
C("Frame", {Size=UDim2.new(1,-20,0,1.5), Position=UDim2.new(0.5,0,1,-3), AnchorPoint=Vector2.new(0.5,0), BackgroundColor3=W, BorderSizePixel=0, ZIndex=15}, crdBox)

local mapContainer = C("Frame", {Size=UDim2.new(1,-20,0,170), Position=UDim2.fromOffset(10,176), BackgroundColor3=BOX_BG, BackgroundTransparency=0.1, ZIndex=13}, p0)
C("UICorner", {CornerRadius=UDim.new(0,10)}, mapContainer)
local mapPhotoBox = C("Frame", {Size=UDim2.new(1,-16,0,112), Position=UDim2.fromOffset(8,8), BackgroundTransparency=1, ClipsDescendants=true, ZIndex=14}, mapContainer)
C("UICorner", {CornerRadius=UDim.new(0,8)}, mapPhotoBox)
local loadingTxt = C("TextLabel", {Size=UDim2.new(1,0,1,0), BackgroundTransparency=1, Text=getT("loading"), TextColor3=Color3.fromRGB(150,150,150), Font=Enum.Font.GothamBold, TextSize=11, ZIndex=14}, mapPhotoBox)
local mapImg = C("ImageLabel", {Size=UDim2.new(1,0,1,0), BackgroundTransparency=1, ScaleType=Enum.ScaleType.Crop, ZIndex=15}, mapPhotoBox)

task.spawn(function()
    if pcallSuccess and gameInfo and gameInfo.IconImageAssetId and gameInfo.IconImageAssetId ~= 0 then mapImg.Image="rbxthumb://type=Asset&id="..gameInfo.IconImageAssetId.."&w=420&h=420" else mapImg.Image="rbxthumb://type=GameIcon&id="..gameId.."&w=420&h=420" end
    task.wait(1); if loadingTxt and loadingTxt.Parent then loadingTxt:Destroy() end
end)
task.delay(4, function() if loadingTxt and loadingTxt.Parent then loadingTxt:Destroy() end end)

C("TextLabel", {Size=UDim2.new(1,-16,0,18), Position=UDim2.fromOffset(8,124), BackgroundTransparency=1, Text=mapName, TextColor3=W, Font=Enum.Font.GothamBold, TextSize=12, TextXAlignment=Enum.TextXAlignment.Left, TextTruncate=Enum.TextTruncate.AtEnd, ZIndex=14}, mapContainer)
C("TextLabel", {Size=UDim2.new(1,-16,0,14), Position=UDim2.fromOffset(8,146), BackgroundTransparency=1, Text=#P:GetPlayers().." "..getT("online"), TextColor3=TC, Font=Enum.Font.GothamMedium, TextSize=10, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=14}, mapContainer)

local tmpBox = C("Frame", {Size=UDim2.new(1,-20,0,115), Position=UDim2.fromOffset(10,356), BackgroundColor3=BOX_BG, BackgroundTransparency=0.1, ZIndex=13}, p0)
C("UICorner", {CornerRadius=UDim.new(0,10)}, tmpBox)
C("TextLabel", {Size=UDim2.new(1,0,0,18), Position=UDim2.fromOffset(0,8), BackgroundTransparency=1, Text=getT("tempo"), TextColor3=TC, Font=Enum.Font.GothamBlack, TextSize=11, ZIndex=14}, tmpBox)
C("TextLabel", {Size=UDim2.new(1,-16,0,82), Position=UDim2.fromOffset(8,28), BackgroundTransparency=1, Text=getT("desc"), TextColor3=W, Font=Enum.Font.GothamBold, TextSize=9, TextWrapped=true, TextXAlignment=Enum.TextXAlignment.Left, TextYAlignment=Enum.TextYAlignment.Top, ZIndex=14}, tmpBox)

-- PRINCIPAL
local scMain = C("ScrollingFrame", {Size=UDim2.new(1,0,1,0), BackgroundTransparency=1, ZIndex=12, ScrollBarThickness=5, ScrollBarImageColor3=TC, CanvasSize=UDim2.new(0,0,0,400), AutomaticCanvasSize=Enum.AutomaticSize.Y}, pages[2])

Csl(scMain, "vel", 10, 16, 200, 16, function(v) currentSpeed=v; local char=lp.Character; if char then local hum=char:FindFirstChildOfClass("Humanoid"); if hum and hum.Health>0 then hum.WalkSpeed=v end end end)
Csl(scMain, "pulo", 65, 50, 300, 50, function(v) currentJump=v; local char=lp.Character; if char then local hum=char:FindFirstChildOfClass("Humanoid"); if hum and hum.Health>0 then hum.UseJumpPower=true; hum.JumpPower=v end end end)

task.spawn(function()
    local lastFullbright = 0
    while rodando do
        task.wait(0.3)
        if fullbrightAtivo and os.clock() - lastFullbright >= 1.0 then
            lastFullbright = os.clock()
            local function needsUpdate(current, target, tolerance) tolerance = tolerance or 0.01; return math.abs(current - target) > tolerance end
            local function colorNeedsUpdate(current, target) return math.abs(current.R-target.R)>0.01 or math.abs(current.G-target.G)>0.01 or math.abs(current.B-target.B)>0.01 end
            if needsUpdate(Lighting.Brightness, 2) then Lighting.Brightness=2 end
            if needsUpdate(Lighting.ClockTime, 12) then Lighting.ClockTime=12 end
            if needsUpdate(Lighting.FogEnd, 100000) then Lighting.FogEnd=100000 end
            if needsUpdate(Lighting.FogStart, 0) then Lighting.FogStart=0 end
            if Lighting.GlobalShadows ~= false then Lighting.GlobalShadows=false end
            local targetAmbient = Color3.fromRGB(200,200,200)
            if colorNeedsUpdate(Lighting.Ambient, targetAmbient) then Lighting.Ambient=targetAmbient end
            if colorNeedsUpdate(Lighting.OutdoorAmbient, targetAmbient) then Lighting.OutdoorAmbient=targetAmbient end
            local atm = Lighting:FindFirstChildOfClass("Atmosphere")
            if atm and needsUpdate(atm.Density, 0) then atm.Density=0 end
            for _, obj in ipairs(Lighting:GetChildren()) do
                if obj:IsA("ColorCorrectionEffect") then
                    local name = obj.Name:lower()
                    if not (name:find("ui") or name:find("hack") or name:find("computer") or name:find("button") or name:find("interaction") or name:find("screen") or name:find("monitor") or name:find("display")) then
                        if needsUpdate(obj.Brightness, 0) then obj.Brightness=0 end
                        if needsUpdate(obj.Contrast, 0) then obj.Contrast=0 end
                        local white = Color3.new(1,1,1)
                        if colorNeedsUpdate(obj.TintColor, white) then obj.TintColor=white end
                    end
                end
            end
        end
    end
end)

Ctg(scMain, "puloInf", "puloInfSub", 120, function(ativo) puloInfinitoAtivo=ativo end, false)
Conectar(U.JumpRequest, function() if not puloInfinitoAtivo then return end; local char=lp.Character; if not char then return end; local hum=char:FindFirstChildOfClass("Humanoid"); if hum and hum.Health>0 then hum:ChangeState(Enum.HumanoidStateType.Jumping) end end)

Ctg(scMain, "fullbright", "fullbrightSub", 170, function(ativo)
    fullbrightAtivo = ativo
    if ativo and not fullbrightOrigSalvo then lightingOrig={Brightness=Lighting.Brightness,ClockTime=Lighting.ClockTime,Ambient=Lighting.Ambient,OutdoorAmbient=Lighting.OutdoorAmbient,FogEnd=Lighting.FogEnd,FogStart=Lighting.FogStart,GlobalShadows=Lighting.GlobalShadows}; fullbrightOrigSalvo=true
    elseif not ativo and fullbrightOrigSalvo then for k,v in pairs(lightingOrig) do pcall(function() Lighting[k]=v end) end; fullbrightOrigSalvo=false end
end, false)

Ctg(scMain, "noclip", "noclipSub", 220, function(ativo)
    if noclipConn then pcall(function() noclipConn:Disconnect() end); noclipConn=nil end
    if ativo then
        noclipOriginal = {}
        noclipConn = R.Stepped:Connect(function()
            local char = lp.Character
            if char then
                local hum = char:FindFirstChildOfClass("Humanoid")
                if hum then
                    local state = hum:GetState()
                    if state==Enum.HumanoidStateType.Ragdoll or state==Enum.HumanoidStateType.Seated or state==Enum.HumanoidStateType.Dead or state==Enum.HumanoidStateType.Physics then
                        for part, originalValue in pairs(noclipOriginal) do if part and part.Parent then pcall(function() part.CanCollide=originalValue end) end end
                        return
                    end
                end
                for _, v in ipairs(char:GetDescendants()) do if v:IsA("BasePart") then if noclipOriginal[v]==nil then noclipOriginal[v]=v.CanCollide end; if v.CanCollide then v.CanCollide=false end end end
            end
        end)
        table.insert(Conexoes, noclipConn)
    else
        for part, originalValue in pairs(noclipOriginal) do if part and part.Parent then pcall(function() part.CanCollide=originalValue end) end end
        noclipOriginal = {}
    end
end, false)

Ctg(scMain, "antiLag", "antiLagSub", 270, function(ativo)
    antiLagAtivo = ativo
    if ativo then
        for _, obj in ipairs(workspace:GetDescendants()) do
            if obj:IsA("ParticleEmitter") or obj:IsA("Fire") or obj:IsA("Smoke") or obj:IsA("Sparkles") or obj:IsA("Light") then
                local isExcecao = false
                for _, exc in ipairs(antiLagExcecoes) do if obj.Name:lower():find(exc:lower()) then isExcecao=true; break end end
                local parent = obj.Parent
                while parent and parent ~= workspace do if parent.Name and (parent.Name:lower():find("computer") or parent.Name:lower():find("hack") or parent.Name:lower():find("button") or parent.Name:lower():find("ui")) then isExcecao=true; break end; parent=parent.Parent end
                if not isExcecao and obj.Enabled then obj.Enabled=false; table.insert(efeitosSalvos, obj) end
            end
        end
    else
        for _, obj in ipairs(efeitosSalvos) do if obj and obj.Parent then pcall(function() obj.Enabled=true end) end end
        efeitosSalvos = {}
    end
end, false)

Ctg(scMain, "alertaBesta", "alertaBestaDesc", 320, function(ativo) alertaBestaAtivo=ativo end, false)
--[[ KRLL X V18.25 - BLOCO 10/12 ]]

-- ESP
local p2 = C("ScrollingFrame", {Size=UDim2.new(1,0,1,0), BackgroundTransparency=1, ZIndex=12, ScrollBarThickness=5, ScrollBarImageColor3=TC, CanvasSize=UDim2.new(0,0,0,300), AutomaticCanvasSize=Enum.AutomaticSize.Y}, pages[3])

local espConfig = { computers=false, players=false, exit=false, capsules=false }
local espAtivos = {}; local espRunning = false; local espLastScan = 0
local cacheObjetos = { computers={}, exits={}, capsules={} }; local cacheAtualizado = false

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

local function getBeastPosition()
    for _, plr in ipairs(P:GetPlayers()) do
        if plr ~= lp and plr.Character and isBeast(plr.Character) then
            local bHrp = plr.Character:FindFirstChild("HumanoidRootPart")
            if bHrp then return bHrp.Position end
        end
    end
    return nil
end

local function criarESP(inst, cor, texto, tipo)
    if not inst or not inst.Parent then return end
    if espAtivos[inst] and espAtivos[inst].tipo == tipo then
        local data = espAtivos[inst]
        if data.cor ~= cor or data.baseText ~= texto then
            data.cor=cor; data.baseText=texto; data.highlight.FillColor=cor; data.highlight.OutlineColor=cor; data.label.TextColor3=cor
        end
        return
    end
    if espAtivos[inst] then pcall(function() espAtivos[inst].highlight:Destroy() end); pcall(function() espAtivos[inst].billboard:Destroy() end); espAtivos[inst]=nil end
    local targetPart = getTargetPart(inst); if not targetPart then return end
    local h = Instance.new("Highlight"); h.FillColor=cor; h.FillTransparency=0.5; h.OutlineColor=cor; h.OutlineTransparency=0; h.Adornee=inst; h.Parent=sg
    local bb = Instance.new("BillboardGui"); bb.Size=UDim2.new(0,150,0,40); bb.StudsOffset=Vector3.new(0,2,0); bb.AlwaysOnTop=true; bb.Adornee=targetPart; bb.MaxDistance=1000; bb.Parent=targetPart
    local tl = Instance.new("TextLabel"); tl.Size=UDim2.new(1,0,1,0); tl.BackgroundTransparency=1; tl.TextColor3=cor; tl.TextStrokeTransparency=0; tl.Font=Enum.Font.GothamBlack; tl.TextSize=14; tl.Text=texto; tl.Parent=bb
    espAtivos[inst] = {highlight=h, billboard=bb, label=tl, tipo=tipo, baseText=texto, cor=cor, targetPart=targetPart}
end

local function limparESPTipo(tipo) for inst, data in pairs(espAtivos) do if data.tipo==tipo then pcall(function() data.highlight:Destroy() end); pcall(function() data.billboard:Destroy() end); espAtivos[inst]=nil end end end
local function limparTodosESP() for inst, data in pairs(espAtivos) do pcall(function() data.highlight:Destroy() end); pcall(function() data.billboard:Destroy() end); espAtivos[inst]=nil end end

local function scanObjetos()
    if not (espConfig.computers or espConfig.exit or espConfig.capsules) then return end
    local agora = os.clock()
    if cacheAtualizado and (agora - espLastScan) < 10.0 then return end
    espLastScan=agora; cacheAtualizado=true; cacheObjetos.computers={}; cacheObjetos.exits={}; cacheObjetos.capsules={}
    for _, obj in ipairs(workspace:GetDescendants()) do
        if obj:IsA("Model") or obj:IsA("BasePart") then
            local n = obj.Name
            if espConfig.computers and n=="ComputerTable" then table.insert(cacheObjetos.computers, obj) end
            if espConfig.exit then if n=="Exit" or n=="ExitDoor" or n=="Escape" or n=="Saida" or n=="Saída" then table.insert(cacheObjetos.exits, obj) end end
            if espConfig.capsules then if n=="Capsule" or n=="Pod" or n=="FreezePod" or n=="Contain" then table.insert(cacheObjetos.capsules, obj) end end
        end
    end
    if espConfig.computers then for _, obj in ipairs(cacheObjetos.computers) do if not espAtivos[obj] then local pronto=computadorPronto(obj); local cor=pronto and Color3.fromRGB(0,150,0) or Color3.fromRGB(0,100,255); criarESP(obj, cor, pronto and getT("pronto") or "", "computers") end end end
    if espConfig.exit then for _, obj in ipairs(cacheObjetos.exits) do if not espAtivos[obj] then criarESP(obj, Color3.fromRGB(255,255,0), getT("saida"), "exit") end end end
    if espConfig.capsules then for _, obj in ipairs(cacheObjetos.capsules) do if not espAtivos[obj] then criarESP(obj, Color3.fromRGB(173,216,230), "", "capsules") end end end
end

local function scanPlayers()
    if not espConfig.players then return end
    for _, plr in ipairs(P:GetPlayers()) do
        if plr ~= lp and plr.Character and plr.Character.Parent then
            if not espAtivos[plr.Character] then
                local isB = isBeast(plr.Character); local cor=isB and Color3.fromRGB(255,0,0) or Color3.fromRGB(0,255,0); local txt=isB and getT("marretao") or plr.Name
                criarESP(plr.Character, cor, txt, "players")
            end
        end
    end
end

local function atualizarESP()
    local char = lp.Character; local hrp = char and char:FindFirstChild("HumanoidRootPart")
    if not hrp then return end
    for inst, data in pairs(espAtivos) do
        if not inst or not inst.Parent then pcall(function() data.highlight:Destroy() end); pcall(function() data.billboard:Destroy() end); espAtivos[inst]=nil
        else
            if data.tipo=="players" then local pChar=P:GetPlayerFromCharacter(inst); if pChar and pChar.Character then data.targetPart=pChar.Character:FindFirstChild("HumanoidRootPart") or data.targetPart end end
            local pos = data.targetPart and data.targetPart.Position or Vector3.new()
            local dist = math.floor((hrp.Position-pos).Magnitude); local studsText=" ["..dist.." "..getT("studs").."]"
            if data.tipo=="computers" then
                local pronto=computadorPronto(inst); local cor=pronto and Color3.fromRGB(0,150,0) or Color3.fromRGB(0,100,255); local novoTexto=pronto and getT("pronto") or ""
                if data.baseText~=novoTexto or data.cor~=cor then data.baseText=novoTexto; data.cor=cor; data.highlight.FillColor=cor; data.highlight.OutlineColor=cor; data.label.TextColor3=cor end
            elseif data.tipo=="players" then
                local plr=P:GetPlayerFromCharacter(inst)
                if plr then local isB=isBeast(inst); local cor=isB and Color3.fromRGB(255,0,0) or Color3.fromRGB(0,255,0); local txt=isB and getT("marretao") or plr.Name; if data.baseText~=txt or data.cor~=cor then data.baseText=txt; data.cor=cor; data.highlight.FillColor=cor; data.highlight.OutlineColor=cor; data.label.TextColor3=cor end end
            elseif data.tipo=="exit" then if data.baseText~=getT("saida") then data.baseText=getT("saida") end end
            if data.baseText and data.baseText~="" then data.label.Text=data.baseText..studsText else data.label.Text=studsText end
        end
    end
end

local function iniciarLoopESP()
    if espRunning then return end
    espRunning=true; cacheAtualizado=false
    task.spawn(function()
        pcall(scanPlayers); pcall(scanObjetos)
        while espRunning and rodando do
            task.wait(0.5); pcall(atualizarESP); espLastScan=espLastScan+0.5
            if espLastScan>=2.0 then pcall(scanPlayers) end
            if espLastScan>=10.0 then pcall(scanObjetos); espLastScan=0 end
            if not (espConfig.computers or espConfig.players or espConfig.exit or espConfig.capsules) then espRunning=false; limparTodosESP(); cacheObjetos={computers={},exits={},capsules={}}; cacheAtualizado=false; break end
        end
    end)
end

local function toggleESP(tipo, ativo)
    espConfig[tipo]=ativo
    if ativo then cacheAtualizado=false; if tipo=="players" then pcall(scanPlayers) else pcall(scanObjetos) end; iniciarLoopESP() else limparESPTipo(tipo) end
end

Ctg(p2, "espComp", "espCompSub", 10, function(a) toggleESP("computers", a) end, false)
Ctg(p2, "espPlay", "espPlaySub", 60, function(a) toggleESP("players", a) end, false)
Ctg(p2, "espSai", "espSaiSub", 110, function(a) toggleESP("exit", a) end, false)
Ctg(p2, "espCap", "espCapSub", 160, function(a) toggleESP("capsules", a) end, false)
--[[ KRLL X V18.25 - BLOCO 11/12 ]]

-- TELEPORTE HÍBRIDO
local scTP = C("ScrollingFrame", {Size=UDim2.new(1,0,1,0), BackgroundTransparency=1, ZIndex=12, ScrollBarThickness=5, ScrollBarImageColor3=TC, CanvasSize=UDim2.new(0,0,0,300), AutomaticCanvasSize=Enum.AutomaticSize.Y}, pages[4])

local tpAtivo = false
local tpConexao = nil
local tpAlvo = nil
local tpStatus = nil
local tpPresoTimer = 0
local tpUltimaPos = nil
local tpVelAtual = 0
local tpParando = false
local tpNoclipAtivo = false
local tpNoclipOriginal = {}

local TP_VELOCIDADE_MAX = 20
local TP_VELOCIDADE_MIN = 10
local TP_DISTANCIA_CHEGOU = 5
local TP_DISTANCIA_DESACELERA = 15
local TP_ALTURA_RAYCAST = 3
local TP_MAX_RAYCAST = 6
local TP_PRESO_TEMPO_LIMITE = 1.2
local TP_PC_DIST_MIN_BESTA = 30
local TP_PC_DIST_MAX_BESTA = 80

local function getHRP() local char=lp.Character; if not char then return nil end; return char:FindFirstChild("HumanoidRootPart") end
local function getHumanoid() local char=lp.Character; if not char then return nil end; return char:FindFirstChildOfClass("Humanoid") end

local function estaDeitado()
    local hum = getHumanoid()
    if not hum then return true end
    local state = hum:GetState()
    return state==Enum.HumanoidStateType.Ragdoll or state==Enum.HumanoidStateType.Seated or state==Enum.HumanoidStateType.Dead or state==Enum.HumanoidStateType.Physics
end

local function temObstaculo(origem, direcao, distancia)
    local params = RaycastParams.new(); params.FilterType=Enum.RaycastFilterType.Exclude
    local char = lp.Character; if char then params.FilterDescendantsInstances={char} end
    params.IgnoreWater = true
    local resultado = workspace:Raycast(origem, direcao*distancia, params)
    return resultado ~= nil, resultado
end

local function ativarNoclipTemporario()
    if tpNoclipAtivo then return end
    tpNoclipAtivo = true
    local char = lp.Character
    if not char then return end
    for _, v in ipairs(char:GetDescendants()) do
        if v:IsA("BasePart") then
            if tpNoclipOriginal[v] == nil then tpNoclipOriginal[v] = v.CanCollide end
            v.CanCollide = false
        end
    end
    if tpStatus then tpStatus.Text = getT("tpNoclip"); tpStatus.TextColor3 = AMARELO end
end

local function desativarNoclipTemporario()
    if not tpNoclipAtivo then return end
    tpNoclipAtivo = false
    for part, originalValue in pairs(tpNoclipOriginal) do
        if part and part.Parent then pcall(function() part.CanCollide = originalValue end) end
    end
    tpNoclipOriginal = {}
    if tpStatus and tpAtivo then tpStatus.Text = getT("tpNormal"); tpStatus.TextColor3 = TC end
end

local function calcularDirecaoSegura(posAtual, posAlvo)
    local direcaoDireta = (posAlvo - posAtual)
    local distancia = direcaoDireta.Magnitude
    if distancia < 0.01 then return Vector3.new(0,0,0), false end
    direcaoDireta = direcaoDireta.Unit
    local origens = {posAtual+Vector3.new(0,1,0), posAtual+Vector3.new(0,TP_ALTURA_RAYCAST,0), posAtual+Vector3.new(0,5,0)}
    local temParede = false
    for _, origem in ipairs(origens) do
        local hit = temObstaculo(origem, direcaoDireta, math.min(distancia, TP_MAX_RAYCAST))
        if hit then temParede = true; break end
    end
    if not temParede then return direcaoDireta, false end
    local direita = direcaoDireta:Cross(Vector3.new(0, 1, 0)).Unit
    local esquerda = -direita
    for _, fator in ipairs({0.8, 0.6, 0.4}) do
        local dirTeste = (direcaoDireta + direita*fator).Unit
        local hit = false
        for _, origem in ipairs(origens) do if temObstaculo(origem, dirTeste, 3) then hit=true; break end end
        if not hit then return dirTeste, true end
    end
    for _, fator in ipairs({0.8, 0.6, 0.4}) do
        local dirTeste = (direcaoDireta + esquerda*fator).Unit
        local hit = false
        for _, origem in ipairs(origens) do if temObstaculo(origem, dirTeste, 3) then hit=true; break end end
        if not hit then return dirTeste, true end
    end
    return direcaoDireta, true
end

local function iniciarMovimentoHibrido(posAlvo, onCompleto)
    if tpAtivo then return end
    if estaDeitado() then
        if tpStatus then tpStatus.Text=getT("tpBloqueado"); tpStatus.TextColor3=VERMELHO end
        return
    end
    tpAtivo = true; tpAlvo = posAlvo; tpPresoTimer = 0; tpUltimaPos = nil
    tpVelAtual = TP_VELOCIDADE_MAX; tpParando = false; tpNoclipAtivo = false; tpNoclipOriginal = {}
    if tpStatus then tpStatus.Text=getT("tpAndando"); tpStatus.TextColor3=TC end
    local hrp = getHRP(); if not hrp then tpAtivo=false; return end
    local hum = getHumanoid(); local velOriginal = hum and hum.WalkSpeed or 16

    tpConexao = R.Heartbeat:Connect(function(dt)
        if not tpAtivo then return end
        local hrpAtual = getHRP()
        if not hrpAtual then pararMovimento(velOriginal); if onCompleto then onCompleto(false) end; return end
        if estaDeitado() then pararMovimento(velOriginal); if tpStatus then tpStatus.Text=getT("tpBloqueado"); tpStatus.TextColor3=VERMELHO end; if onCompleto then onCompleto(false) end; return end

        local posAtual = hrpAtual.Position
        local distancia3D = (tpAlvo - posAtual).Magnitude

        if distancia3D < TP_DISTANCIA_CHEGOU and not tpParando then
            tpParando = true
            hrpAtual.Velocity = Vector3.new(0, 0, 0)
            hrpAtual.RotVelocity = Vector3.new(0, 0, 0)
            tpVelAtual = 0
            desativarNoclipTemporario()
            if tpConexao then tpConexao:Disconnect(); tpConexao=nil end
            tpAtivo = false
            local humAtual = getHumanoid()
            if humAtual and velOriginal then humAtual.WalkSpeed = velOriginal end
            if tpStatus then tpStatus.Text = getT("tpChegou"); tpStatus.TextColor3 = VERDE end
            task.delay(2, function() if tpStatus and tpStatus.Parent and tpStatus.Text == getT("tpChegou") then tpStatus.Text = "Pronto"; tpStatus.TextColor3 = TC end end)
            if onCompleto then onCompleto(true) end
            return
        end

        if tpUltimaPos then
            local movedDist = (posAtual - tpUltimaPos).Magnitude
            if movedDist < 0.5 then
                tpPresoTimer = tpPresoTimer + dt
                if tpPresoTimer > TP_PRESO_TEMPO_LIMITE and not tpNoclipAtivo then ativarNoclipTemporario() end
            else
                tpPresoTimer = 0
                if tpNoclipAtivo then desativarNoclipTemporario() end
            end
        end
        tpUltimaPos = posAtual

        local velocidadeAlvo = TP_VELOCIDADE_MAX
        if distancia3D < TP_DISTANCIA_DESACELERA then
            local fator = distancia3D / TP_DISTANCIA_DESACELERA
            fator = fator * fator
            velocidadeAlvo = TP_VELOCIDADE_MIN + (TP_VELOCIDADE_MAX - TP_VELOCIDADE_MIN) * fator
        end
        tpVelAtual = tpVelAtual + (velocidadeAlvo - tpVelAtual) * math.min(dt * 3, 1)

        local direcaoSegura, temParede = calcularDirecaoSegura(posAtual, tpAlvo)
        if temParede and not tpNoclipAtivo then ativarNoclipTemporario() end
        if not temParede and tpNoclipAtivo then desativarNoclipTemporario() end

        local novoPos = posAtual + direcaoSegura * tpVelAtual * dt
        if not tpNoclipAtivo then
            local paramsChao = RaycastParams.new(); paramsChao.FilterType=Enum.RaycastFilterType.Exclude
            local char = lp.Character; if char then paramsChao.FilterDescendantsInstances={char} end
            local rayChao = workspace:Raycast(novoPos + Vector3.new(0, 5, 0), Vector3.new(0, -20, 0), paramsChao)
            if rayChao then novoPos = Vector3.new(novoPos.X, rayChao.Position.Y + 2.5, novoPos.Z)
            else novoPos = Vector3.new(novoPos.X, posAtual.Y, novoPos.Z) end
        end
        hrpAtual.CFrame = CFrame.new(novoPos) * CFrame.Angles(0, math.atan2(direcaoSegura.X, direcaoSegura.Z), 0)
        hrpAtual.Velocity = direcaoSegura * tpVelAtual
    end)
end

local function pararMovimento(velOriginal)
    tpAtivo = false; tpParando = false
    desativarNoclipTemporario()
    if tpConexao then tpConexao:Disconnect(); tpConexao=nil end
    local hum = getHumanoid()
    if hum and velOriginal then hum.WalkSpeed = velOriginal end
    local hrp = getHRP()
    if hrp then hrp.Velocity=Vector3.new(0,0,0); hrp.RotVelocity=Vector3.new(0,0,0) end
end

local function cancelarMovimento()
    if not tpAtivo then return end
    pararMovimento(16)
    if tpStatus then tpStatus.Text=getT("tpCancelado"); tpStatus.TextColor3=AMARELO end
    task.delay(2, function() if tpStatus and tpStatus.Parent and tpStatus.Text==getT("tpCancelado") then tpStatus.Text="Pronto"; tpStatus.TextColor3=TC end end)
end

-- PC INTELIGENTE
local function encontrarPCMaisProximo()
    local hrp = getHRP()
    if not hrp then return nil end
    local bestaPos = getBeastPosition()
    local pcsCandidatos = {}
    for _, obj in ipairs(workspace:GetDescendants()) do
        if obj.Name == "ComputerTable" then
            local target = obj:IsA("Model") and (obj.PrimaryPart or obj:FindFirstChildWhichIsA("BasePart")) or obj
            if target and target:IsA("BasePart") and not computadorPronto(obj) then
                local distJogador = (hrp.Position - target.Position).Magnitude
                local distBesta = bestaPos and (bestaPos - target.Position).Magnitude or 999
                table.insert(pcsCandidatos, {obj = target, distJogador = distJogador, distBesta = distBesta})
            end
        end
    end
    if #pcsCandidatos == 0 then return nil end
    local pcsSeguros = {}
    for _, pc in ipairs(pcsCandidatos) do
        if pc.distBesta >= TP_PC_DIST_MIN_BESTA and pc.distBesta <= TP_PC_DIST_MAX_BESTA then
            table.insert(pcsSeguros, pc)
        end
    end
    if #pcsSeguros > 0 then
        table.sort(pcsSeguros, function(a, b) return a.distJogador < b.distJogador end)
        return pcsSeguros[1].obj
    end
    local pcsAceitaveis = {}
    for _, pc in ipairs(pcsCandidatos) do
        if pc.distBesta >= 25 then table.insert(pcsAceitaveis, pc) end
    end
    if #pcsAceitaveis > 0 then
        table.sort(pcsAceitaveis, function(a, b) return a.distJogador < b.distJogador end)
        return pcsAceitaveis[1].obj
    end
    local pcsUltimoRecurso = {}
    for _, pc in ipairs(pcsCandidatos) do
        if pc.distBesta >= 15 then table.insert(pcsUltimoRecurso, pc) end
    end
    if #pcsUltimoRecurso > 0 then
        table.sort(pcsUltimoRecurso, function(a, b) return a.distJogador < b.distJogador end)
        return pcsUltimoRecurso[1].obj
    end
    return nil
end

local function encontrarPlayerNaCapsula()
    local hrp = getHRP(); if not hrp then return nil end
    local capsulaMaisProxima = nil; local menorDist = math.huge
    for _, obj in ipairs(workspace:GetDescendants()) do
        if obj.Name=="Capsule" or obj.Name=="Pod" or obj.Name=="FreezePod" or obj.Name=="Contain" then
            local target = obj:IsA("Model") and (obj.PrimaryPart or obj:FindFirstChildWhichIsA("BasePart")) or obj
            if target and target:IsA("BasePart") then
                local temPlayer = false
                for _, plr in ipairs(P:GetPlayers()) do
                    if plr ~= lp and plr.Character then
                        local plrHrp = plr.Character:FindFirstChild("HumanoidRootPart")
                        if plrHrp and (plrHrp.Position - target.Position).Magnitude < 10 then temPlayer=true; break end
                    end
                end
                if temPlayer then
                    local dist = (hrp.Position - target.Position).Magnitude
                    if dist < menorDist then menorDist=dist; capsulaMaisProxima=target end
                end
            end
        end
    end
    return capsulaMaisProxima
end

local function encontrarSaidaSegura()
    local hrp = getHRP(); if not hrp then return nil, 0 end
    local bestaPos = getBeastPosition(); local saidas = {}
    for _, obj in ipairs(workspace:GetDescendants()) do
        if obj.Name=="Exit" or obj.Name=="ExitDoor" or obj.Name=="Escape" or obj.Name=="Saida" or obj.Name=="Saída" then
            local target = obj:IsA("Model") and (obj.PrimaryPart or obj:FindFirstChildWhichIsA("BasePart")) or obj
            if target and target:IsA("BasePart") then table.insert(saidas, target) end
        end
    end
    if #saidas == 0 then return nil, 0 end
    if not bestaPos then
        local saidaMaisProxima=nil; local menorDist=math.huge
        for _, saida in ipairs(saidas) do local dist=(hrp.Position-saida.Position).Magnitude; if dist<menorDist then menorDist=dist; saidaMaisProxima=saida end end
        return saidaMaisProxima and saidaMaisProxima.Position, 0
    end
    local melhorSaida=nil; local maiorDistanciaBesta=0
    for _, saida in ipairs(saidas) do local distBesta=(bestaPos-saida.Position).Magnitude; if distBesta>maiorDistanciaBesta then maiorDistanciaBesta=distBesta; melhorSaida=saida end end
    if melhorSaida then return melhorSaida.Position, maiorDistanciaBesta end
    return nil, 0
end

-- UI do Teleporte
tpStatus = C("TextLabel", {Size=UDim2.new(1,-20,0,24), Position=UDim2.fromOffset(10,10), BackgroundColor3=BOX_BG, BackgroundTransparency=0.15, Text="Pronto", TextColor3=TC, Font=Enum.Font.GothamBold, TextSize=11, TextXAlignment=Enum.TextXAlignment.Center, ZIndex=13}, scTP)
C("UICorner", {CornerRadius=UDim.new(0,8)}, tpStatus)

local btnTP_PC = C("TextButton", {Size=UDim2.new(1,-20,0,50), Position=UDim2.fromOffset(10,44), BackgroundColor3=BOX_BG, BackgroundTransparency=0.15, Text="", ZIndex=13}, scTP)
C("UICorner", {CornerRadius=UDim.new(0,8)}, btnTP_PC)
C("TextLabel", {Size=UDim2.new(1,-20,0,20), Position=UDim2.fromOffset(10,6), BackgroundTransparency=1, Text=getT("tpPC"), TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=12, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=14}, btnTP_PC)
C("TextLabel", {Size=UDim2.new(1,-20,0,20), Position=UDim2.fromOffset(10,26), BackgroundTransparency=1, Text=getT("tpPCDesc"), TextColor3=Color3.fromRGB(150,150,150), Font=Enum.Font.GothamMedium, TextSize=9, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=14}, btnTP_PC)

Conectar(btnTP_PC.MouseButton1Click, function()
    if tpAtivo then cancelarMovimento(); return end
    local alvo = encontrarPCMaisProximo()
    if not alvo then tpStatus.Text=getT("tpNaoEncontrado"); tpStatus.TextColor3=VERMELHO; task.delay(2, function() if tpStatus and tpStatus.Parent then tpStatus.Text="Pronto"; tpStatus.TextColor3=TC end end); return end
    iniciarMovimentoHibrido(alvo.Position, function(chegou) if not chegou then task.wait(2); if tpStatus and tpStatus.Parent and tpStatus.Text==getT("tpAndando") then tpStatus.Text="Pronto"; tpStatus.TextColor3=TC end end end)
end)

local btnTP_Capsula = C("TextButton", {Size=UDim2.new(1,-20,0,50), Position=UDim2.fromOffset(10,104), BackgroundColor3=BOX_BG, BackgroundTransparency=0.15, Text="", ZIndex=13}, scTP)
C("UICorner", {CornerRadius=UDim.new(0,8)}, btnTP_Capsula)
C("TextLabel", {Size=UDim2.new(1,-20,0,20), Position=UDim2.fromOffset(10,6), BackgroundTransparency=1, Text=getT("tpCapsula"), TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=12, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=14}, btnTP_Capsula)
C("TextLabel", {Size=UDim2.new(1,-20,0,20), Position=UDim2.fromOffset(10,26), BackgroundTransparency=1, Text=getT("tpCapsulaDesc"), TextColor3=Color3.fromRGB(150,150,150), Font=Enum.Font.GothamMedium, TextSize=9, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=14}, btnTP_Capsula)

Conectar(btnTP_Capsula.MouseButton1Click, function()
    if tpAtivo then cancelarMovimento(); return end
    local alvo = encontrarPlayerNaCapsula()
    if not alvo then tpStatus.Text=getT("tpNaoEncontrado"); tpStatus.TextColor3=VERMELHO; return end
    iniciarMovimentoHibrido(alvo.Position, function(chegou) if not chegou then task.wait(2); if tpStatus and tpStatus.Parent and tpStatus.Text==getT("tpAndando") then tpStatus.Text="Pronto"; tpStatus.TextColor3=TC end end end)
end)

local btnTP_Saida = C("TextButton", {Size=UDim2.new(1,-20,0,50), Position=UDim2.fromOffset(10,164), BackgroundColor3=BOX_BG, BackgroundTransparency=0.15, Text="", ZIndex=13}, scTP)
C("UICorner", {CornerRadius=UDim.new(0,8)}, btnTP_Saida)
C("TextLabel", {Size=UDim2.new(1,-20,0,20), Position=UDim2.fromOffset(10,6), BackgroundTransparency=1, Text=getT("tpSaida"), TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=12, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=14}, btnTP_Saida)
C("TextLabel", {Size=UDim2.new(1,-20,0,20), Position=UDim2.fromOffset(10,26), BackgroundTransparency=1, Text=getT("tpSaidaDesc"), TextColor3=Color3.fromRGB(150,150,150), Font=Enum.Font.GothamMedium, TextSize=9, TextXAlignment=Enum.TextXAlignment.Left, ZIndex=14}, btnTP_Saida)

Conectar(btnTP_Saida.MouseButton1Click, function()
    if tpAtivo then cancelarMovimento(); return end
    local posSaida, distBesta = encontrarSaidaSegura()
    if not posSaida then tpStatus.Text=getT("tpNaoEncontrado"); tpStatus.TextColor3=VERMELHO; return end
    iniciarMovimentoHibrido(posSaida, function(chegou) if not chegou then task.wait(2); if tpStatus and tpStatus.Parent and tpStatus.Text==getT("tpAndando") then tpStatus.Text="Pronto"; tpStatus.TextColor3=TC end end end)
end)
--[[ KRLL X V18.25 - BLOCO 12/12 ]]

-- CONFIG
local scCfg = C("ScrollingFrame", {Size=UDim2.new(1,0,1,0), BackgroundTransparency=1, ZIndex=12, ScrollBarThickness=5, ScrollBarImageColor3=TC, CanvasSize=UDim2.new(0,0,0,300), AutomaticCanvasSize=Enum.AutomaticSize.Y}, pages[5])

local primeiraChamadaCfg = true
Ctg(scCfg, "mostrarNomes", "mostrarNomesDesc", 10, function(on) if primeiraChamadaCfg then primeiraChamadaCfg=false; return end; AplicarNomesAbas(on) end, mostrarNomesAbas)

-- REDIMENSIONAR
local function RedimensionarPainel(novoEstado, animar)
    estadoTela = novoEstado
    local novaEscala = (estadoTela == 2) and 1.22 or 1
    local escalaAntiga = mfScale.Scale
    local cam = workspace.CurrentCamera
    local vps = cam and cam.ViewportSize or Vector2.new(1280, 720)
    local curX = mf.Position.X.Offset
    local curY = mf.Position.Y.Offset
    local centerX = curX + (520 * escalaAntiga) / 2
    local centerY = curY + (320 * escalaAntiga) / 2
    local novaW = 520 * novaEscala
    local novaH = 320 * novaEscala
    local newX = math.clamp(centerX - novaW / 2, 0, math.max(0, vps.X - novaW))
    local newY = math.clamp(centerY - novaH / 2, 0, math.max(0, vps.Y - novaH))
    if animar then
        T:Create(mfScale, TweenInfo.new(0.32, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), {Scale = novaEscala}):Play()
        if mfTween then pcall(function() mfTween:Cancel() end) end
        mfTween = T:Create(mf, TweenInfo.new(0.32, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), {Position = UDim2.fromOffset(newX, newY)})
        mfTween:Play()
    else
        mfScale.Scale = novaEscala
        mf.Position = UDim2.fromOffset(newX, newY)
    end
    escalaAtual = novaEscala
end

Conectar(maxBtn.MouseButton1Click, function()
    if not op then return end
    local novo = (estadoTela == 1) and 2 or 1
    RedimensionarPainel(novo, true)
end)

-- ABRIR/FECHAR
local function AnimarQuedaAbertura()
    local dropOffset = 120
    pokeDropVal.Value = -dropOffset; brandDropVal.Value = -dropOffset
    for i, btn in ipairs(tabs) do local orig=tabOrigPos[i]; btn.Position=UDim2.fromOffset(orig.X.Offset, orig.Y.Offset-dropOffset) end
    local origInd = UDim2.new(1, -5, 0, 14 + (abaAtual-1) * 38)
    tabIndicator.Position = UDim2.new(1, -5, 0, origInd.Y.Offset-dropOffset)
    task.delay(0.15, function()
        if not op then return end
        T:Create(pokeDropVal, TweenInfo.new(0.72, Enum.EasingStyle.Bounce, Enum.EasingDirection.Out), {Value=0}):Play()
        T:Create(brandDropVal, TweenInfo.new(0.72, Enum.EasingStyle.Bounce, Enum.EasingDirection.Out), {Value=0}):Play()
        for i, btn in ipairs(tabs) do T:Create(btn, TweenInfo.new(0.72+i*0.04, Enum.EasingStyle.Bounce, Enum.EasingDirection.Out), {Position=tabOrigPos[i]}):Play() end
        T:Create(tabIndicator, TweenInfo.new(0.72, Enum.EasingStyle.Bounce, Enum.EasingDirection.Out), {Position=origInd}):Play()
    end)
end

local function AnimarQuedaFechamento()
    local dropOffset = 100
    T:Create(pokeDropVal, TweenInfo.new(0.35, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {Value=dropOffset}):Play()
    T:Create(brandDropVal, TweenInfo.new(0.35, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {Value=dropOffset}):Play()
    for i, btn in ipairs(tabs) do local orig=tabOrigPos[i]; T:Create(btn, TweenInfo.new(0.34, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {Position=UDim2.fromOffset(orig.X.Offset, orig.Y.Offset+dropOffset)}):Play() end
    local origInd = UDim2.new(1, -5, 0, 14 + (abaAtual-1) * 38)
    T:Create(tabIndicator, TweenInfo.new(0.34, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {Position=UDim2.new(1, -5, 0, origInd.Y.Offset+dropOffset)}):Play()
end

local function AbrirPainel(tabIndex)
    if op then return end
    op = true
    if tabIndex and pages[tabIndex] then ChangeTab(tabIndex) end
    T:Create(mb, TweenInfo.new(0.3, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), {BackgroundTransparency=1}):Play()
    task.delay(0.3, function() if mb and mb.Parent and op then mb.Visible=false; mb.BackgroundTransparency=0.35 end end)
    mf.ClipsDescendants=false; mf.Visible=true
    local escalaAbrir = (estadoTela == 2) and 1.22 or 1
    mfScale.Scale = escalaAbrir; escalaAtual = escalaAbrir
    local cam = workspace.CurrentCamera
    local vps = cam and cam.ViewportSize or Vector2.new(1280, 720)
    local w = 520 * escalaAbrir; local h = 320 * escalaAbrir
    local finalX = math.clamp((vps.X - w) / 2, 0, math.max(0, vps.X - w))
    local finalY = math.clamp((vps.Y - h) / 2, 0, math.max(0, vps.Y - h))
    mf.Position = UDim2.fromOffset(finalX, vps.Y + h); mf.BackgroundTransparency = 1
    mfTween = T:Create(mf, TweenInfo.new(0.55, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), {Position=UDim2.fromOffset(finalX, finalY), BackgroundTransparency=0.08})
    mfTween:Play()
    task.delay(0.8, function() if op and mf and mf.Parent then mf.ClipsDescendants=true end end)
    AnimarQuedaAbertura()
    if primeiraAberturaPainel then
        primeiraAberturaPainel = false
        task.delay(1.05, function()
            if not op or not brandKrll or not brandKrll.Parent then return end
            T:Create(brandX, TweenInfo.new(1.2, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), {Position=UDim2.fromOffset(74,0)}):Play()
            T:Create(brandKrll, TweenInfo.new(1.2, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), {Position=UDim2.fromOffset(0,0), TextTransparency=0}):Play()
            task.delay(1.25, function() brandLoopAtivo=true end)
        end)
    end
end

local function FecharPainel()
    if not op then return end
    op = false; mf.ClipsDescendants=false; AnimarQuedaFechamento()
    local cam = workspace.CurrentCamera
    local vps = cam and cam.ViewportSize or Vector2.new(1280, 720)
    local curX = mf.Position.X.Offset; local h = 320 * mfScale.Scale; local targetY = vps.Y + h
    if mfTween then pcall(function() mfTween:Cancel() end) end
    mfTween = T:Create(mf, TweenInfo.new(0.5, Enum.EasingStyle.Sine, Enum.EasingDirection.In), {Position=UDim2.fromOffset(curX, targetY), BackgroundTransparency=1})
    mfTween:Play()
    mfTween.Completed:Connect(function()
        if mf and mf.Parent then mf.Visible=false; mf.ClipsDescendants=true end
        pokeDropVal.Value=0; brandDropVal.Value=0
        for i, btn in ipairs(tabs) do if tabOrigPos[i] then btn.Position=tabOrigPos[i] end end
        tabIndicator.Position = UDim2.new(1, -5, 0, 14 + (abaAtual-1) * 38)
        swayX=0; if tb then tb.Position=UDim2.fromOffset(0,0) end; if tabsLayer then tabsLayer.Position=UDim2.fromOffset(0,0) end
        if mb and mb.Parent then mb.Position=savedMbPos; mb.Visible=true; mb.BackgroundTransparency=1; T:Create(mb, TweenInfo.new(0.5, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), {BackgroundTransparency=0.35}):Play() end
    end)
end

_G_KrllxTogglePainel = function() if op then FecharPainel() else AbrirPainel() end end
_G_KrllxAbrirNaAba = function(tabIndex) AbrirPainel(tabIndex) end

Conectar(mp.MouseButton1Click, function() AbrirPainel() end)
Conectar(mBtn.MouseButton1Click, function() FecharPainel() end)

-- ALERTA DE BESTA
local alertaLabel = nil
task.spawn(function()
    while rodando do
        task.wait(0.5)
        if alertaBestaAtivo then
            local bestaPos = getBeastPosition(); local hrp = getHRP()
            if bestaPos and hrp then
                local dist = (bestaPos - hrp.Position).Magnitude
                if dist < 40 then
                    if not alertaLabel or not alertaLabel.Parent then
                        alertaLabel = C("TextLabel", {Size=UDim2.fromOffset(200,40), Position=UDim2.new(0.5,-100,0,80), BackgroundColor3=VERMELHO, BackgroundTransparency=0.2, Text=getT("alertaBestaMsg"), TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=18, ZIndex=9999}, sg)
                        C("UICorner", {CornerRadius=UDim.new(0,10)}, alertaLabel); C("UIStroke", {Color=VERMELHO, Thickness=2}, alertaLabel)
                    end
                else
                    if alertaLabel and alertaLabel.Parent then alertaLabel:Destroy(); alertaLabel=nil end
                end
            else
                if alertaLabel and alertaLabel.Parent then alertaLabel:Destroy(); alertaLabel=nil end
            end
        else
            if alertaLabel and alertaLabel.Parent then alertaLabel:Destroy(); alertaLabel=nil end
        end
    end
end)

-- CONFIRMAÇÃO DE FECHAMENTO
local cG2 = C("Frame", {Size=UDim2.fromOffset(300,180), Position=UDim2.new(.5,-150,.5,-90), BackgroundColor3=DB, BackgroundTransparency=0.05, Visible=false, ZIndex=10000}, sg)
C("UICorner", {CornerRadius=UDim.new(0,16)}, cG2); C("UIStroke", {Color=TC, Thickness=1.5}, cG2)
C("TextLabel", {Size=UDim2.new(1,-20,0,60), Position=UDim2.fromOffset(10,10), BackgroundTransparency=1, Text=getT("fechar_titulo"), TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=15, TextWrapped=true, ZIndex=10001, TextXAlignment=Enum.TextXAlignment.Center}, cG2)
local yB = C("TextButton", {Size=UDim2.fromOffset(110,35), Position=UDim2.new(0,20,1,-50), BackgroundTransparency=1, Text=getT("sim"), TextColor3=TC, Font=Enum.Font.GothamBlack, TextSize=16, ZIndex=10001}, cG2)
local nB = C("TextButton", {Size=UDim2.fromOffset(110,35), Position=UDim2.new(1,-130,1,-50), BackgroundTransparency=1, Text=getT("nao"), TextColor3=W, Font=Enum.Font.GothamBlack, TextSize=16, ZIndex=10001}, cG2)

Conectar(cBtn.MouseButton1Click, function() cG2.Visible=true; cG2.Position=UDim2.new(0.5,-150,1.2,0); T:Create(cG2, TweenInfo.new(0.45, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), {Position=UDim2.new(0.5,-150,0.5,-90)}):Play() end)
Conectar(nB.MouseButton1Click, function() local cT=T:Create(cG2, TweenInfo.new(0.25, Enum.EasingStyle.Sine, Enum.EasingDirection.In), {Position=UDim2.new(0.5,-150,1.2,0)}); cT:Play(); cT.Completed:Connect(function() if cG2 and cG2.Parent then cG2.Visible=false end end) end)
Conectar(yB.MouseButton1Click, function()
    LimparConexoes()
    if noclipConn then pcall(function() noclipConn:Disconnect() end); noclipConn=nil end
    noclipOriginal = {}; limparTodosESP(); efeitosSalvos = {}
    if tpAtivo then pararMovimento(16) end
    if alertaLabel and alertaLabel.Parent then alertaLabel:Destroy() end
    if sg and sg.Parent then sg:Destroy() end
end)

-- SPLASH ANIMADO
task.delay(28, function() pcall(function() if ig and ig.Parent then ig:Destroy() end end) end)

task.spawn(function()
    local splashActive = true; local topFloating=false; local botFloating=false; local titleFloating=false
    local topFloatStart=0; local botFloatStart=0; local titleFloatStart=0
    Conectar(R.RenderStepped, function()
        if not rodando or not splashActive or not ig or not ig.Parent then return end
        local elapsed = os.clock()
        if topFloating then local dt=elapsed-topFloatStart; local offY=math.sin(dt*1.8)*8; local rot=math.sin(dt*1.4)*1.5; topPanelImg.Position=UDim2.new(topTargetPos.X.Scale, topTargetPos.X.Offset, topTargetPos.Y.Scale, topTargetPos.Y.Offset+offY); topPanelImg.Rotation=rot end
        if botFloating then local dt=elapsed-botFloatStart; local offY=math.sin(dt*1.8+1.2)*8; local rot=math.sin(dt*1.4+0.8)*1.5; botPanelImg.Position=UDim2.new(botTargetPos.X.Scale, botTargetPos.X.Offset, botTargetPos.Y.Scale, botTargetPos.Y.Offset+offY); botPanelImg.Rotation=rot end
        if titleFloating then local dt=elapsed-titleFloatStart; local offY=math.sin(dt*1.8)*7; local rot=math.sin(dt*1.4)*1.2; lc.Position=UDim2.new(0.5,0,0.5,offY); lc.Rotation=rot end
    end)
    pcall(function()
        T:Create(ig, TweenInfo.new(1.4, Enum.EasingStyle.Sine), {BackgroundTransparency=0.30}):Play(); task.wait(1.4)
        T:Create(auraTop, TweenInfo.new(1.4, Enum.EasingStyle.Sine), {BackgroundTransparency=0.1}):Play(); T:Create(auraBot, TweenInfo.new(1.4, Enum.EasingStyle.Sine), {BackgroundTransparency=0.1}):Play(); task.wait(1.0)
        task.spawn(function() while rodando and ig and ig.Parent and splashActive do T:Create(auraTop, TweenInfo.new(1.7, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {BackgroundTransparency=0.35}):Play(); T:Create(auraBot, TweenInfo.new(1.7, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {BackgroundTransparency=0.35}):Play(); task.wait(1.7); if not splashActive then break end; T:Create(auraTop, TweenInfo.new(1.7, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {BackgroundTransparency=0.1}):Play(); T:Create(auraBot, TweenInfo.new(1.7, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {BackgroundTransparency=0.1}):Play(); task.wait(1.7) end end)
        local twTopUp=T:Create(topPanelImg, TweenInfo.new(1.1, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), {Position=topTargetPos}); twTopUp:Play(); twTopUp.Completed:Wait(); topFloating=true; topFloatStart=os.clock(); task.wait(0.15)
        local twBotUp=T:Create(botPanelImg, TweenInfo.new(1.1, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), {Position=botTargetPos}); twBotUp:Play(); twBotUp.Completed:Wait(); botFloating=true; botFloatStart=os.clock(); task.wait(0.3)
        local twTitleIn=T:Create(lc, TweenInfo.new(1.1, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), {Position=UDim2.new(0.5,0,0.5,0)}); twTitleIn:Play(); twTitleIn.Completed:Wait(); titleFloating=true; titleFloatStart=os.clock(); task.wait(0.2)
        local twShine=T:Create(splashShine, TweenInfo.new(1.0, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {Offset=Vector2.new(1,0)}); twShine:Play()
        T:Create(tvStroke, TweenInfo.new(0.4, Enum.EasingStyle.Sine), {Transparency=0, Thickness=5}):Play(); T:Create(tvTitle, TweenInfo.new(0.4, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {TextSize=105}):Play()
        task.delay(0.45, function() if tvStroke and tvStroke.Parent then T:Create(tvStroke, TweenInfo.new(0.8, Enum.EasingStyle.Sine), {Transparency=1, Thickness=2}):Play() end; if tvTitle and tvTitle.Parent then T:Create(tvTitle, TweenInfo.new(0.6, Enum.EasingStyle.Sine), {TextSize=95}):Play() end end)
        task.wait(2.8); topFloating=false; botFloating=false; titleFloating=false
        T:Create(topPanelImg, TweenInfo.new(1.0, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {Position=UDim2.new(0.24,0,2.5,0), Rotation=0}):Play(); task.wait(0.22)
        T:Create(botPanelImg, TweenInfo.new(1.0, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {Position=UDim2.new(0.76,0,2.8,0), Rotation=0}):Play()
        T:Create(lc, TweenInfo.new(1.0, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {Position=UDim2.new(0.5,0,-0.6,0), Rotation=0}):Play(); task.wait(1.0)
        splashActive=false
        T:Create(auraTop, TweenInfo.new(1.2, Enum.EasingStyle.Sine), {BackgroundTransparency=1}):Play(); T:Create(auraBot, TweenInfo.new(1.2, Enum.EasingStyle.Sine), {BackgroundTransparency=1}):Play()
        T:Create(coreTop, TweenInfo.new(1.2, Enum.EasingStyle.Sine), {BackgroundTransparency=1}):Play(); T:Create(coreBot, TweenInfo.new(1.2, Enum.EasingStyle.Sine), {BackgroundTransparency=1}):Play()
        T:Create(ig, TweenInfo.new(1.2, Enum.EasingStyle.Sine), {BackgroundTransparency=1}):Play(); task.wait(1.2)
        if ig and ig.Parent then ig:Destroy() end
    end)
    pcall(function() if ig and ig.Parent then ig:Destroy() end end)
    if pokeFloatBtn and pokeFloatBtn.Parent then pokeFloatBtn.Visible=true end
    if mf and mf.Parent and not mf.Visible then AbrirPainel() end
end)
