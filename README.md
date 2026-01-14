--====================================================
-- hog blue | TEST PANEL (VISUAL + EFEITOS)
--====================================================

local Players = game:GetService("Players")
local CollectionService = game:GetService("CollectionService")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer

--================ CONFIG ================
local STATE = {
	Invisible = false,
	ShowPlayers = false,
	ShowBrainrots = false,
	Xray = false
}

--================ CORES =================
local YELLOW = Color3.fromRGB(255,204,0)
local BLACK  = Color3.fromRGB(20,22,25)
local DARK1  = Color3.fromRGB(40,45,50)
local DARK2  = Color3.fromRGB(18,20,22)
local RED    = Color3.fromRGB(255,0,0)
local WHITE  = Color3.fromRGB(255,255,255)

--================ GUI ===================
local gui = Instance.new("ScreenGui", player.PlayerGui)
gui.Name = "hog_blue_gui"
gui.ResetOnSpawn = false

-- 🔘 BOLINHA
local ball = Instance.new("TextButton", gui)
ball.Size = UDim2.fromOffset(60,60)
ball.Position = UDim2.fromScale(0.88,0.75)
ball.Text = ""
ball.BackgroundColor3 = YELLOW
ball.BorderSizePixel = 0
ball.Active = true
ball.Draggable = true
Instance.new("UICorner", ball).CornerRadius = UDim.new(1,0)

-- PAINEL
local panel = Instance.new("Frame", gui)
panel.Size = UDim2.fromScale(0.6,0.6)
panel.Position = UDim2.fromScale(0.2,0.2)
panel.Visible = false
panel.BackgroundColor3 = BLACK
panel.BorderSizePixel = 0
Instance.new("UICorner", panel).CornerRadius = UDim.new(0.05,0)

-- DEGRADÊ
local grad = Instance.new("UIGradient", panel)
grad.Color = ColorSequence.new{
	ColorSequenceKeypoint.new(0, DARK1),
	ColorSequenceKeypoint.new(1, DARK2)
}
grad.Rotation = 90

-- BORDA
local stroke = Instance.new("UIStroke", panel)
stroke.Color = YELLOW
stroke.Thickness = 3

-- TOPO
local top = Instance.new("TextLabel", panel)
top.Size = UDim2.fromScale(1,0.15)
top.Text = "hog blue"
top.TextScaled = true
top.Font = Enum.Font.GothamBlack
top.TextColor3 = Color3.fromRGB(30,30,30)
top.BackgroundColor3 = YELLOW
top.BorderSizePixel = 0

-- LISTA
local list = Instance.new("Frame", panel)
list.Position = UDim2.fromScale(0,0.16)
list.Size = UDim2.fromScale(1,0.84)
list.BackgroundTransparency = 1

local layout = Instance.new("UIListLayout", list)
layout.Padding = UDim.new(0,8)
layout.HorizontalAlignment = Enum.HorizontalAlignment.Center

--================ BOTÃO =================
local function Toggle(text, callback)
	local b = Instance.new("TextButton", list)
	b.Size = UDim2.fromScale(0.9,0.12)
	b.Text = text .. " [OFF]"
	b.TextScaled = true
	b.Font = Enum.Font.Gotham
	b.BackgroundColor3 = Color3.fromRGB(30,30,30)
	b.TextColor3 = YELLOW
	b.BorderSizePixel = 1
	b.BorderColor3 = YELLOW
	Instance.new("UICorner", b).CornerRadius = UDim.new(0.15,0)

	local on = false
	b.MouseButton1Click:Connect(function()
		on = not on
		b.Text = text .. (on and " [ON]" or " [OFF]")
		callback(on)
	end)
end

--================ FUNÇÕES ================

-- INVISÍVEL (VISUAL)
Toggle("Ficar invisível", function(v)
	STATE.Invisible = v
	if player.Character then
		for _,p in ipairs(player.Character:GetDescendants()) do
			if p:IsA("BasePart") then
				p.LocalTransparencyModifier = v and 1 or 0
			end
		end
	end
end)

-- NOMES DOS PLAYERS (VERMELHO)
Toggle("Nome dos players", function(v)
	STATE.ShowPlayers = v
	for _,plr in ipairs(Players:GetPlayers()) do
		if plr ~= player and plr.Character and plr.Character:FindFirstChild("Head") then
			local guiN = plr.Character.Head:FindFirstChild("NameESP")
			if not guiN then
				guiN = Instance.new("BillboardGui", plr.Character.Head)
				guiN.Name = "NameESP"
				guiN.Size = UDim2.fromOffset(120,30)
				guiN.AlwaysOnTop = true
				local lbl = Instance.new("TextLabel", guiN)
				lbl.Size = UDim2.fromScale(1,1)
				lbl.BackgroundTransparency = 1
				lbl.TextScaled = true
				lbl.TextColor3 = RED
				lbl.Text = plr.Name
			end
			guiN.Enabled = v
		end
	end
end)

-- BRAINROT + VALOR (BRANCO)
Toggle("Brainrot + valor", function(v)
	STATE.ShowBrainrots = v
	for _,obj in ipairs(CollectionService:GetTagged("Brainrot")) do
		if obj:IsA("Model") and obj:FindFirstChild("Head") then
			local guiB = obj.Head:FindFirstChild("BrainESP")
			if not guiB then
				guiB = Instance.new("BillboardGui", obj.Head)
				guiB.Name = "BrainESP"
				guiB.Size = UDim2.fromOffset(160,35)
				guiB.AlwaysOnTop = true
				local lbl = Instance.new("TextLabel", guiB)
				lbl.Size = UDim2.fromScale(1,1)
				lbl.BackgroundTransparency = 1
				lbl.TextScaled = true
				lbl.TextColor3 = WHITE

				local val = obj:FindFirstChild("Value")
				lbl.Text = obj.Name .. "  $" .. (val and val.Value or "?")
			end
			guiB.Enabled = v
		end
	end
end)

-- XRAY (VISUAL)
Toggle("Xray base", function(v)
	STATE.Xray = v
	for _,p in ipairs(workspace:GetDescendants()) do
		if p:IsA("BasePart") and p.Name == "BaseWall" then
			p.LocalTransparencyModifier = v and 0.6 or 0
		end
	end
end)

--================ ABRIR / FECHAR ==========
ball.MouseButton1Click:Connect(function()
	panel.Visible = not panel.Visible
end)
