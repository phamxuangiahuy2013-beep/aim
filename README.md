local env = (getgenv and getgenv()) or _G
if env.__ShootAimCleanup then
	pcall(env.__ShootAimCleanup)
end

-- Settings
env.ShootAimHelper = true
env.ShootAimMethod = "HumanoidRoot Lock"
env.SnapDelayTime = 0.85
env.SnapHoldTime = 0.45
env.Mode360 = false
env.OneshotIndicator = true
env.OneshotRange = 90
env.OneshotMaxHeightDiff = 4.0

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local Stats = game:GetService("Stats")
local TweenService = game:GetService("TweenService")
local CoreGui = game:GetService("CoreGui")

local LocalPlayer = Players.LocalPlayer
local clock = os.clock
local abs, clamp = math.abs, math.clamp
local v3, cfLook = Vector3.new, CFrame.lookAt

local COL = {
	Accent = Color3.fromRGB(0, 200, 255),
	AccentOn = Color3.fromRGB(255, 60, 110),
	Bg = Color3.fromRGB(18, 20, 28),
	BgOn = Color3.fromRGB(32, 12, 22),
	Text = Color3.fromRGB(240, 245, 255),
	Dim = Color3.fromRGB(140, 150, 170),
	Green = Color3.fromRGB(50, 255, 140),
	Locked = Color3.fromRGB(255, 40, 90),
}

local loopConns = {}
local tracker = {
	target = nil,
	lastPos = nil,
	vel = Vector3.zero,
	predPos = Vector3.zero,
	valid = false,
}

local isSnapping, isActiveChance = false, false
local savedHum, savedAutoRotate = nil, nil
local pingItem, cachedPing, nextPingAt = nil, 0.06, 0
local modeOn = false
local lastRoleCheck = 0

local function clearConns(tbl)
	for i = #tbl, 1, -1 do
		local c = tbl[i]
		tbl[i] = nil
		if c and c.Connected then
			c:Disconnect()
		end
	end
end

local function restoreAutoRotate()
	if savedHum and savedAutoRotate ~= nil then
		pcall(function()
			if savedHum.Parent then
				savedHum.AutoRotate = savedAutoRotate
			end
		end)
	end
	savedHum, savedAutoRotate = nil, nil
end

local function getPing(now)
	if now < nextPingAt then
		return cachedPing
	end
	nextPingAt = now + 0.5

	if not pingItem then
		local net = Stats:FindFirstChild("Network")
		local ssi = net and net:FindFirstChild("ServerStatsItem")
		pingItem = ssi and ssi:FindFirstChild("Data Ping")
	end

	if pingItem then
		local ok, val = pcall(pingItem.GetValue, pingItem)
		if ok and type(val) == "number" and val > 0 then
			cachedPing = clamp(val * 0.001, 0, 0.25)
			return cachedPing
		end
	end

	local ok, p = pcall(LocalPlayer.GetNetworkPing, LocalPlayer)
	if ok and type(p) == "number" and p > 0 then
		cachedPing = clamp(p, 0, 0.25)
	end
	return cachedPing
end

local function hasChanceAttr(inst)
	if not inst then return false end
	local attrs = {"Character", "Survivor", "EquippedSurvivor", "CharacterName", "Class"}
	for _, a in ipairs(attrs) do
		local v = inst:GetAttribute(a)
		if type(v) == "string" and string.find(string.lower(v), "chance", 1, true) then
			return true
		end
	end
	return false
end

local function isChanceSurvivor()
	local char = LocalPlayer.Character
	local hum = char and char:FindFirstChildOfClass("Humanoid")
	if not (char and hum and hum.Health > 0 and char:FindFirstChild("HumanoidRootPart")) then
		return false
	end

	local pf = workspace:FindFirstChild("Players")
	local sf = pf and pf:FindFirstChild("Survivors")
	local kf = pf and pf:FindFirstChild("Killers")

	if kf and char:IsDescendantOf(kf) then
		return false
	end
	if sf and not char:IsDescendantOf(sf) then
		return false
	end

	if string.find(string.lower(char.Name), "chance", 1, true) or hasChanceAttr(char) or hasChanceAttr(LocalPlayer) then
		return true
	end

	local pd = LocalPlayer:FindFirstChild("PlayerData")
	local eq = pd and pd:FindFirstChild("Equipped")
	local sv = eq and eq:FindFirstChild("Survivor")
	if sv and sv:IsA("StringValue") and string.find(string.lower(sv.Value), "chance", 1, true) then
		return true
	end

	local pg = LocalPlayer:FindFirstChildOfClass("PlayerGui")
	local ui = pg and pg:FindFirstChild("MainUI")
	local ac = ui and ui:FindFirstChild("AbilityContainer")
	if ac then
		for _, c in ipairs(ac:GetChildren()) do
			local n = string.lower(c.Name)
			if string.find(n, "oneshot") or string.find(n, "coinflip") or string.find(n, "hattrick") or string.find(n, "reroll") then
				return true
			end
		end
	end

	local bp = LocalPlayer:FindFirstChildOfClass("Backpack")
	for _, box in ipairs({char, bp}) do
		if box then
			for _, it in ipairs(box:GetChildren()) do
				local n = string.lower(it.Name)
				if string.find(n, "flintlock") or string.find(n, "oneshot") or string.find(n, "coinflip") then
					return true
				end
			end
		end
	end

	return false
end

-- Compact UI
local guiParent = (gethui and gethui()) or CoreGui
local old = guiParent:FindFirstChild("ShootAimCompact")
if old then
	old:Destroy()
end

local sg = Instance.new("ScreenGui")
sg.Name = "ShootAimCompact"
sg.ResetOnSpawn = false
sg.IgnoreGuiInset = true
sg.Enabled = false
sg.Parent = guiParent

local main = Instance.new("Frame")
main.Size = UDim2.fromOffset(168, 36)
main.Position = UDim2.new(0.5, -84, 0.07, 0)
main.BackgroundColor3 = COL.Bg
main.BackgroundTransparency = 0.12
main.BorderSizePixel = 0
main.Parent = sg
Instance.new("UICorner", main).CornerRadius = UDim.new(1, 0)

local stroke = Instance.new("UIStroke")
stroke.Thickness = 1.5
stroke.Color = COL.Accent
stroke.Transparency = 0.35
stroke.Parent = main

local accentBar = Instance.new("Frame")
accentBar.Size = UDim2.new(0, 4, 1, -8)
accentBar.Position = UDim2.new(0, 4, 0, 4)
accentBar.BackgroundColor3 = COL.Accent
accentBar.BorderSizePixel = 0
accentBar.Parent = main
Instance.new("UICorner", accentBar).CornerRadius = UDim.new(1, 0)

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -70, 0, 18)
title.Position = UDim2.new(0, 14, 0, 3)
title.BackgroundTransparency = 1
title.Font = Enum.Font.GothamBold
title.TextSize = 13
title.TextXAlignment = Enum.TextXAlignment.Left
title.TextColor3 = COL.Text
title.Text = "NORMAL"
title.Parent = main

local sub = Instance.new("TextLabel")
sub.Size = UDim2.new(1, -70, 0, 12)
sub.Position = UDim2.new(0, 14, 0, 19)
sub.BackgroundTransparency = 1
sub.Font = Enum.Font.Gotham
sub.TextSize = 10
sub.TextXAlignment = Enum.TextXAlignment.Left
sub.TextColor3 = COL.Dim
sub.Text = "Legit Mode"
sub.Parent = main

local track = Instance.new("Frame")
track.Size = UDim2.fromOffset(36, 18)
track.Position = UDim2.new(1, -44, 0.5, -9)
track.BackgroundColor3 = Color3.fromRGB(40, 45, 58)
track.BorderSizePixel = 0
track.Parent = main
Instance.new("UICorner", track).CornerRadius = UDim.new(1, 0)

local knob = Instance.new("Frame")
knob.Size = UDim2.fromOffset(14, 14)
knob.Position = UDim2.new(0, 2, 0.5, -7)
knob.BackgroundColor3 = Color3.fromRGB(220, 225, 235)
knob.BorderSizePixel = 0
knob.Parent = track
Instance.new("UICorner", knob).CornerRadius = UDim.new(1, 0)

local btn = Instance.new("TextButton")
btn.Size = UDim2.fromScale(1, 1)
btn.BackgroundTransparency = 1
btn.Text = ""
btn.Parent = main

local statusDot = Instance.new("Frame")
statusDot.Size = UDim2.fromOffset(6, 6)
statusDot.Position = UDim2.new(1, -12, 0, 6)
statusDot.BackgroundColor3 = COL.Green
statusDot.BorderSizePixel = 0
statusDot.Visible = false
statusDot.Parent = main
Instance.new("UICorner", statusDot).CornerRadius = UDim.new(1, 0)

local function setMode(on)
	modeOn = on
	local ti = TweenInfo.new(0.22, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)

	TweenService:Create(knob, ti, {
		Position = on and UDim2.new(1, -16, 0.5, -7) or UDim2.new(0, 2, 0.5, -7),
		BackgroundColor3 = on and Color3.fromRGB(255, 255, 255) or Color3.fromRGB(220, 225, 235)
	}):Play()

	TweenService:Create(track, ti, {
		BackgroundColor3 = on and COL.AccentOn or Color3.fromRGB(40, 45, 58)
	}):Play()

	TweenService:Create(accentBar, ti, {
		BackgroundColor3 = on and COL.AccentOn or COL.Accent
	}):Play()

	TweenService:Create(stroke, ti, {
		Color = on and COL.AccentOn or COL.Accent
	}):Play()

	TweenService:Create(main, ti, {
		BackgroundColor3 = on and COL.BgOn or COL.Bg
	}):Play()

	title.Text = on and "SNAP" or "NORMAL"
	title.TextColor3 = on and COL.AccentOn or COL.Text
	sub.Text = on and "Aggressive" or "Legit Mode"
	sub.TextColor3 = on and COL.AccentOn or COL.Dim
end

btn.MouseButton1Click:Connect(function()
	setMode(not modeOn)
end)

local function getClosestTarget()
	local closest, closestDist = nil, env.OneshotRange or 90
	local myRoot = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
	if not myRoot then return nil end

	local pf = workspace:FindFirstChild("Players")
	local killers = pf and pf:FindFirstChild("Killers")
	if not killers then return nil end

	for _, killer in ipairs(killers:GetChildren()) do
		local hrp = killer:FindFirstChild("HumanoidRootPart")
		local hum = killer:FindFirstChildOfClass("Humanoid")
		if hrp and hum and hum.Health > 0 then
			local dist = (hrp.Position - myRoot.Position).Magnitude
			local heightDiff = abs(hrp.Position.Y - myRoot.Position.Y)
			if dist < closestDist and heightDiff <= (env.OneshotMaxHeightDiff or 4) then
				closestDist = dist
				closest = killer
			end
		end
	end
	return closest
end

local function updateTracker(target)
	if not target then
		tracker.valid = false
		tracker.target = nil
		return
	end

	local hrp = target:FindFirstChild("HumanoidRootPart")
	if not hrp then
		tracker.valid = false
		return
	end

	local now = clock()
	local pos = hrp.Position

	if tracker.target == target and tracker.lastPos then
		local newVel = (pos - tracker.lastPos) / 0.016
		tracker.vel = tracker.vel:Lerp(newVel, 0.35)
	else
		tracker.vel = Vector3.zero
	end

	tracker.target = target
	tracker.lastPos = pos
	tracker.predPos = pos + tracker.vel * (getPing(now) + 0.05)
	tracker.valid = true
end

table.insert(loopConns, RunService.RenderStepped:Connect(function()
	if not isActiveChance then return end

	local target = getClosestTarget()
	updateTracker(target)

	if modeOn and tracker.valid and tracker.target then
		local myChar = LocalPlayer.Character
		local myHum = myChar and myChar:FindFirstChildOfClass("Humanoid")
		local myRoot = myChar and myChar:FindFirstChild("HumanoidRootPart")

		if myHum and myRoot then
			if not savedHum then
				savedHum = myHum
				savedAutoRotate = myHum.AutoRotate
				myHum.AutoRotate = false
			end

			local lookPos = tracker.predPos
			myRoot.CFrame = cfLook(myRoot.Position, v3(lookPos.X, myRoot.Position.Y, lookPos.Z))
			isSnapping = true
			statusDot.Visible = true
			statusDot.BackgroundColor3 = COL.Locked
		end
	else
		if isSnapping then
			restoreAutoRotate()
			isSnapping = false
		end
		statusDot.Visible = tracker.valid
		statusDot.BackgroundColor3 = tracker.valid and COL.Green or COL.Dim
	end
end))

table.insert(loopConns, RunService.Heartbeat:Connect(function()
	local now = clock()
	if now - lastRoleCheck < 0.8 then return end
	lastRoleCheck = now

	local active = isChanceSurvivor()
	if active ~= isActiveChance then
		isActiveChance = active
		sg.Enabled = active
		if not active then
			restoreAutoRotate()
			isSnapping = false
			setMode(false)
		end
	end
end))

env.__ShootAimCleanup = function()
	clearConns(loopConns)
	restoreAutoRotate()
	if sg and sg.Parent then
		sg:Destroy()
	end
	env.ShootAimHelper = nil
	env.__ShootAimCleanup = nil
end

print("[ShootAim] Compact UI loaded successfully")
# aim
aim bot by fish(work for chance)
