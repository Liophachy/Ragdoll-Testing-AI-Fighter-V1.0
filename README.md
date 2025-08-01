local runService = game:GetService("RunService")
local userInputService = game:GetService("UserInputService")
local players = game:GetService("Players")

local player = players.LocalPlayer

local enabled = false
local c = {}
local playerObjects = {}

local punchTool, yeetTool

local leftSwingAnimId = "rbxassetid://7218622714"
local rightSwingAnimId = "rbxassetid://7218624486"

local aggroOffsetMultiplier = 1.5
local defOffsetMultiplier = 10
local attackRange = 66 
local retreatDistance = 10

local playerDataClass = {
	char = nil,
	humanoidRootPart = nil,
	humanoid = nil,
	bodyGyro = nil,
	alive = false,
	player = nil,
	attackDirection = "None",
	focusPart = nil,
	offsetMultiplier = aggroOffsetMultiplier,
	c = {},
}

local playerData
local targetData

local active = true
local runtime = {
	states = {}
}

-- Create GUI
local screenGui = Instance.new("ScreenGui")
screenGui.Parent = player.PlayerGui
screenGui.Name = "CombatGui"

local toggleButton = Instance.new("TextButton")
toggleButton.Size = UDim2.new(0, 150, 0, 50)
toggleButton.Position = UDim2.new(0, 10, 0, 10)
toggleButton.Text = "Enable Combat"
toggleButton.BackgroundColor3 = Color3.fromRGB(100, 100, 100)
toggleButton.TextColor3 = Color3.fromRGB(255, 255, 255)
toggleButton.Parent = screenGui

local function CopyTable(target, destination, references)
	references = references or {}
	local copy = destination and CopyTable(destination) or {}
	references[target] = copy

	for k, v in pairs(target) do
		if type(v) == "table" then
			copy[k] = references[v] or CopyTable(v, nil, references)
		else
			copy[k] = v
		end
	end

	return copy
end

function playerDataClass:GetPosition()
	return self.humanoidRootPart.Position
end

function playerDataClass:GetCFrame()
	return self.humanoidRootPart.CFrame
end

function playerDataClass:GetDistance(point)
	return (self:GetPosition() - point).Magnitude
end

function playerDataClass:LookAt(point, aimFocus)
	self.bodyGyro.CFrame = CFrame.new(aimFocus and self:GetFocusPoint() or self:GetPosition(), point)
end

function playerDataClass:new(player)
	self = CopyTable(self)
	self.player = player
	
	if player.Character then
		self:OnCharacterAdded(player.Character)
	end
	
	c[#c + 1] = player.CharacterAdded:Connect(function(char)
		self:OnCharacterAdded(char)
	end)

	playerObjects[player] = self
	
	return self
end

function playerDataClass:remove()
	for _, connection in ipairs(self.c) do
		connection:Disconnect()
	end
	
	if self.bodyGyro then
		self.bodyGyro:Destroy()
	end
end

function playerDataClass:OnToolAdded(instance)
	if instance:IsA("Tool") == false then
		return
	end

	if instance.Name == "Yeet" then
		yeetTool = instance
	elseif instance.Name == "Punch" then
		punchTool = instance
	end
end

function playerDataClass:UpdateFocus(point)
	local bodyParts = {self.leftHand, self.rightHand, self.humanoidRootPart}
	local closestData = {distance = math.huge}

	for _, part in ipairs(bodyParts) do
		local distance = (point - part.Position).Magnitude

		if distance < closestData.distance then
			closestData.part = part
			closestData.distance = distance
		end
	end

	self.focusPart = closestData.part
end

function playerDataClass:UpdateAnimations()
	for _, instance in ipairs(self.animator:GetPlayingAnimationTracks()) do
		if instance.Animation.AnimationId == leftSwingAnimId or instance.Animation.AnimationId == rightSwingAnimId then
			self.attackDirection = (instance.Animation.AnimationId == leftSwingAnimId and "Left") or (instance.Animation.AnimationId == rightSwingAnimId and "Right")

			if self.player == players.LocalPlayer then
				return
			end

			self.offsetMultiplier = defOffsetMultiplier
			return
		end
	end

	self.attackDirection = "None"

	if self.player == players.LocalPlayer then
		return
	end

	self.offsetMultiplier = aggroOffsetMultiplier
end

function playerDataClass:GetFocusPoint()
	return self.focusPart.Position
end

function playerDataClass:OnCharacterAdded(char)
	self.char = char
	self.humanoidRootPart = self.char:FindFirstChild("HumanoidRootPart")
	self.humanoid = self.char:FindFirstChild("Humanoid")
	self.animator = self.humanoid:WaitForChild("Animator")
	self.leftHand = self.char:WaitForChild("LeftHand")
	self.rightHand = self.char:WaitForChild("RightHand")
	self.focusPart = self.humanoidRootPart
	
	if self.player == players.LocalPlayer then
		self.bodyGyro = Instance.new("BodyGyro")
		self.bodyGyro.P = 0
		self.bodyGyro.D = 100
		self.bodyGyro.MaxTorque = Vector3.new(0, 10000000, 0)
		self.bodyGyro.Parent = self.humanoidRootPart

		c[#c + 1] = char.ChildAdded:Connect(function(child)
			self:OnToolAdded(child)
		end)

		self:OnToolAdded(self.char:FindFirstChildOfClass("Tool") or workspace)

		c[#c + 1] = self.humanoid.Died:Connect(function()
			self.alive = false
		end)
	end
	
	self.alive = true
end

playerData = CopyTable(playerDataClass)

local function errorHandler(err)
	warn(err .. "\n" .. debug.traceback())
end

function runtime:DisableState(stateName)
	runtime.states[stateName].active = false

	while runtime.states[stateName].tasks ~= 0 do
		task.wait()
	end
end

function runtime:DisableStates()
	for stateName, state in pairs(runtime.states) do
		if stateName ~= "Default" and state.active then
			runtime:DisableState(stateName)
		end
	end
end

function runtime:EnableState(stateName)
	if runtime.states[stateName].active then
		return
	end

	local state = runtime.states[stateName]
	local dt = 0

	state.tasks = 0
	state.active = true

	for _, func in pairs(state.functions) do
		state.tasks = state.tasks + 1

		task.spawn(function()
			while active and state.active do
				dt = runService.Heartbeat:Wait()

				xpcall(function()
					func(state, dt)
				end, errorHandler)
			end

			state.tasks = state.tasks - 1
		end)
	end
end

function runtime:SwitchState(stateName)
	runtime:DisableStates()
	runtime:EnableState(stateName)
end

function runtime:NewState(stateName)
	local data = {
		functions = {},
		tasks = 0,
		active = false,
	}

	runtime.states[stateName] = data

	return data
end

runtime:NewState("Default")
runtime:NewState("Attack")

local function ScanPlayers()
	local closestPlayerData = {
		distance = math.huge,
	}
	
	for _, targetPlayer in ipairs(players:GetChildren()) do
		if targetPlayer == players.LocalPlayer then
			continue
		end
		
		local targetChar = targetPlayer.Character
		if not targetChar then
			continue
		end
		
		local humanoidRootPart = targetChar:FindFirstChild("HumanoidRootPart")
		local humanoid = targetChar:FindFirstChild("Humanoid")
		
		if not humanoidRootPart or not humanoid or humanoid.Health == 0 or humanoidRootPart.AssemblyMass < playerData.humanoidRootPart.AssemblyMass - 70000 then
			continue
		end
		
		local distance = playerData:GetDistance(humanoidRootPart.Position)
		
		if distance < closestPlayerData.distance then
			closestPlayerData = {
				["distance"] = distance,
				["player"] = targetPlayer,
			}
		end
	end
	
	if closestPlayerData.player then
		targetData = playerObjects[closestPlayerData.player]
		targetData:UpdateAnimations()
		targetData:UpdateFocus(playerData.focusPart.Position)
		playerData:UpdateFocus(targetData.focusPart.Position)
	else
		if targetData then
			targetData:remove()
		end
		
		targetData = nil
	end
	
	task.wait(0.1)
end

local function TrackCharacters()
	if not targetData or not targetData.alive then
		playerData.bodyGyro.P = 0
		return
	end

	playerData.bodyGyro.P = 1000000

	local xz = Vector3.new(1, 0, 1)

	local playerPos = playerData:GetFocusPoint()
	local targetPos = targetData:GetFocusPoint()

	local lookVector = (targetPos - (targetData:GetCFrame() * CFrame.new(1, 0, 0)).p).unit
	local vector = (targetPos - playerPos) * xz

	local lookDirection = targetData:GetCFrame().lookVector
	local movementAngle = math.acos(vector:Dot(lookDirection) / vector.magnitude)
	local targetAngle = math.asin(vector:Dot(lookVector) / vector.magnitude)

	local rotDirection = 0

	if math.deg(movementAngle) >= 1 then
		rotDirection = -math.sign(targetAngle) * math.max(1, vector.magnitude / 3)
	end

	local aggroOffset = playerData.humanoidRootPart.Size.X / 2 + targetData.humanoidRootPart.Size.X / 2
	local defOffset = aggroOffset * (targetData.offsetMultiplier - (playerData.offsetMultiplier == defOffsetMultiplier and aggroOffsetMultiplier or 0))
	local myLookDirection = playerData:GetCFrame().lookVector
	local offset = defOffset + (aggroOffset - defOffset) * (myLookDirection:Dot(lookDirection) + 1) / 2
	local movePoint = (CFrame.new(playerPos * xz, targetPos * xz) * CFrame.new(rotDirection, 0, offset - vector.magnitude)).Position

	local distanceToTarget = (targetPos - playerPos).Magnitude
	if distanceToTarget > attackRange then
		playerData.humanoid:MoveTo(movePoint)
	elseif distanceToTarget < attackRange then
		playerData.humanoid:MoveTo(playerPos - myLookDirection * retreatDistance)
	else
		playerData.humanoid:MoveTo(movePoint)
	end

	playerData:LookAt(targetPos, true)
end

local function UseTool(tool)
	if not tool or not tool.Parent then
		return
	end

	if tool.Parent == player.Backpack then
		playerData.humanoid:EquipTool(tool)
	end

	tool:Activate()
end

local function Attack()
	UseTool(punchTool)

	if yeetTool then
		task.delay(0.3)
		playerData.offsetMultiplier = aggroOffsetMultiplier
		task.wait(0.2)
		playerData.offsetMultiplier = defOffsetMultiplier
		task.wait(math.random(0, 100) * 0.01)
	end

	UseTool(yeetTool)

	if punchTool then
		task.delay(0.3)
		playerData.offsetMultiplier = aggroOffsetMultiplier
		task.wait(0.2)
		playerData.offsetMultiplier = defOffsetMultiplier
		task.wait(math.random(0, 100) * 0.01)
	end
end

local function onToolAdded(instance)
	if instance:IsA("Tool") == false then
		return
	end

	if instance.Name == "Yeet" then
		yeetTool = instance
	elseif instance.Name == "Punch" then
		punchTool = instance
	end
end

-- GUI Toggle Functionality
c[#c + 1] = toggleButton.MouseButton1Click:Connect(function()
	if enabled then
		enabled = false
		toggleButton.Text = "Enable Combat"
		toggleButton.BackgroundColor3 = Color3.fromRGB(100, 100, 100)
		runtime:DisableState("Attack")
	else
		enabled = true
		toggleButton.Text = "Disable Combat"
		toggleButton.BackgroundColor3 = Color3.fromRGB(0, 200, 0)
		runtime:EnableState("Attack")
	end
end)

-- End key still used to completely disable script
c[#c + 1] = userInputService.InputBegan:Connect(function(input)
	if input.KeyCode == Enum.KeyCode.End then
		for _, connection in ipairs(c) do
			connection:Disconnect()
		end
		screenGui:Destroy()
		active = false
		runtime:DisableStates()
		playerData:remove()
	end
end)

playerData = playerDataClass:new(player)

for _, player in ipairs(players:GetChildren()) do
	if player == players.LocalPlayer then
		continue
	end

	playerDataClass:new(player)
end

c[#c + 1] = players.PlayerAdded:Connect(function(player)
	playerDataClass:new(player)
end)

runtime.states.Default.functions[ScanPlayers] = ScanPlayers
runtime.states.Attack.functions[TrackCharacters] = TrackCharacters
runtime.states.Attack.functions[Attack] = Attack

runtime:EnableState("Default")
