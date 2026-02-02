-- LocalScript (colocar em StarterPlayerScripts ou dentro de ScreenGui em StarterGui)
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local TweenService = game:GetService("TweenService")

local player = Players.LocalPlayer
local rsEvent = ReplicatedStorage:WaitForChild("RainHubRemote")

-- cria GUI programaticamente
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "RainHub"
screenGui.ResetOnSpawn = false
screenGui.Parent = player:WaitForChild("PlayerGui")

local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 260, 0, 140)
frame.Position = UDim2.new(0, 20, 0, 80)
frame.BackgroundColor3 = Color3.fromRGB(20, 20, 30)
frame.BorderSizePixel = 0
frame.Parent = screenGui
frame.AnchorPoint = Vector2.new(0,0)
frame.BackgroundTransparency = 0.08
frame.Name = "Main"

local title = Instance.new("Team c00lkidd")
title.Size = UDim2.new(1, 0, 0, 30)
title.BackgroundTransparency = 1
title.Text = "Rain Hub"
title.Font = Enum.Font.GothamBold
title.TextSize = 20
title.TextColor3 = Color3.fromRGB(180, 200, 255)
title.Parent = frame

local function makeButton(text, positionY)
	local btn = Instance.new("TextButton")
	btn.Size = UDim2.new(0, 220, 0, 36)
	btn.Position = UDim2.new(0, 20, 0, positionY)
	btn.BackgroundColor3 = Color3.fromRGB(40, 40, 55)
	btn.BorderSizePixel = 0
	btn.Text = text
	btn.Font = Enum.Font.Gotham
	btn.TextSize = 16
	btn.TextColor3 = Color3.fromRGB(230,230,240)
	btn.Parent = frame
	return btn
end

local trollBtn = makeButton("Troll (CosmÃ©tico)", 40)
local autoBtn = makeButton("Auto Entrega (Dev Only)", 84)

-- FunÃ§Ã£o cosmÃ©tica de trolagem (client-side, segura)
local function doClientTroll()
	local character = player.Character
	if not character then return end
	local hrp = character:FindFirstChild("HumanoidRootPart")
	local humanoid = character:FindFirstChildOfClass("Humanoid")
	-- efeito de mensagem flutuante
	local billboard = Instance.new("BillboardGui")
	billboard.Size = UDim2.new(0,200,0,50)
	billboard.StudsOffset = Vector3.new(0, 3.5, 0)
	billboard.AlwaysOnTop = true
	billboard.Parent = hrp

	local label = Instance.new("TextLabel")
	label.Size = UDim2.new(1,0,1,0)
	label.BackgroundTransparency = 1
	label.Text = "Rain Hub says: Gotcha!"
	label.TextColor3 = Color3.fromRGB(255,180,180)
	label.Font = Enum.Font.GothamBold
	label.TextScaled = true
	label.Parent = billboard

	-- tocar som divertido (se houver)
	local sound = Instance.new("Sound", hrp)
	sound.SoundId = "rbxassetid://184353468" -- curto bip; substitua se quiser
	sound.Volume = 1
	pcall(function() sound:Play() end)

	-- partÃ­culas
	local pts = Instance.new("ParticleEmitter")
	pts.Color = ColorSequence.new{ColorSequenceKeypoint.new(0, Color3.fromRGB(135,206,250)), ColorSequenceKeypoint.new(1, Color3.fromRGB(255,182,193))}
	pts.LightEmission = 0.6
	pts.Size = NumberSequence.new(0.6)
	pts.Rate = 100
	pts.Speed = NumberRange.new(6, 12)
	pts.Lifetime = NumberRange.new(0.6, 1.2)
	pts.Parent = hrp

	-- pulse walkspeed visual (nÃ£o persistente)
	if humanoid then
		local oldWS = humanoid.WalkSpeed
		humanoid.WalkSpeed = math.clamp(oldWS * 1.2, 8, 100)
		delay(1.5, function()
			if humanoid and humanoid.Parent then
				humanoid.WalkSpeed = oldWS
			end
		end)
	end

	delay(1.6, function()
		if pts and pts.Parent then pts.Enabled = false end
		if billboard and billboard.Parent then billboard:Destroy() end
		if sound and sound.Parent then sound:Destroy() end
	end)
end

trollBtn.MouseButton1Click:Connect(function()
	-- aÃ§Ã£o client-side imediata
	doClientTroll()
	-- e notificamos o servidor (opcional) para aÃ§Ãµes dev-only (servidor valida)
	pcall(function() rsEvent:FireServer("Troll") end)
end)

autoBtn.MouseButton1Click:Connect(function()
	-- solicita ao servidor a aÃ§Ã£o AutoDelivery (servidor sÃ³ executa se o jogador for autorizado)
	autoBtn.Text = "Solicitando..."
	autoBtn.Active = false
	local success, err = pcall(function()
		rsEvent:FireServer("AutoDelivery")
	end)
	if not success then
		autoBtn.Text = "Erro: ".. tostring(err)
		wait(2)
		autoBtn.Text = "Auto Entrega (Dev Only)"
		autoBtn.Active = true
	else
		-- aguardar resposta do servidor via evento para feedback
		wait(0.3)
		autoBtn.Text = "Solicitado"
		delay(1.5, function()
			autoBtn.Text = "Auto Entrega (Dev Only)"
			autoBtn.Active = true
		end)
	end
end)

-- receber notificaÃ§Ãµes do servidor (opcional)
rsEvent.OnClientEvent:Connect(function(payload)
	if type(payload) == "table" and payload.type == "Notify" then
		-- mostra mensagem sutil
		local msg = Instance.new("TextLabel")
		msg.Size = UDim2.new(0, 240, 0, 36)
		msg.Position = UDim2.new(0, 10, 1, -60)
		msg.BackgroundTransparency = 0.1
		msg.BackgroundColor3 = Color3.fromRGB(35,35,45)
		msg.TextColor3 = Color3.fromRGB(220,220,255)
		msg.Font = Enum.Font.Gotham
		msg.Text = tostring(payload.text)
		msg.Parent = screenGui
		msg.TextScaled = true
		delay(2.2, function() if msg and msg.Parent then msg:Destroy() end end)
	end
end)
            bottom: 20px;
            color: #333;
            font-size: 0.8rem;
            letter-spacing: 2px;
        }
    </style>
</head>
<body>

    <div id="message" class="shaking">(3x3x3x)</div>
    <div id="click-prompt">CLICK TO INITIALIZE</div>

    <audio id="rain" loop>
        <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" type="audio/mpeg">
        </audio>

    <script>
        const message = document.getElementById('message');
        const rainAudio = document.getElementById('rain');
        const prompt = document.getElementById('click-prompt');

        window.addEventListener('click', () => {
            // Start Audio
            rainAudio.play();
            
            // Hide prompt
            prompt.style.display = 'none';

            // Fullscreen mode (optional for immersion)
            if (document.documentElement.requestFullscreen) {
                document.documentElement.requestFullscreen();
            }

            // Intensity increase over time
            let intensity = 0;
            setInterval(() => {
                intensity += 0.1;
                message.style.textShadow = `0 0 ${20 + intensity}px rgba(255, 0, 0, 0.8)`;
            }, 1000);
        });

        // Random jitter intensity
        setInterval(() => {
            const x = Math.random() * 4 - 2;
            const y = Math.random() * 4 - 2;
            message.style.transform = `translate(${x}px, ${y}px)`;
        }, 50);
    </script>
</body>
</html>
