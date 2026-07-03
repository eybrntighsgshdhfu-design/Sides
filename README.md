local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local Camera = workspace.CurrentCamera
local LocalPlayer = Players.LocalPlayer

-- ตารางสำหรับเก็บข้อมูลตอร์ที่สร้างขึ้นเพื่อนำมาอัปเดต
local espCache = {}

-- ฟังก์ชันสร้างเอฟเฟกต์สีรุ้ง (RGB) ตามเวลา
local function getRainbowColor()
	local frequency = 0.5 -- ความเร็วในการเปลี่ยนสี (ยิ่งมากยิ่งไว)
	local gameTime = tick()
	local r = math.sin(frequency * gameTime + 0) * 127 + 128
	local g = math.sin(frequency * gameTime + 2) * 127 + 128
	local b = math.sin(frequency * gameTime + 4) * 127 + 128
	return Color3.fromRGB(r, g, b)
end

-- ฟังก์ชันสร้าง ESP ให้ผู้เล่นคนอื่น
local function createESP(player)
	if player == LocalPlayer then return end -- ไม่ทำ ESP ให้ตัวเอง

	local function onCharacterAdded(char)
		if espCache[player] then return end

		local humanoid = char:WaitForChild("Humanoid", 5)
		local rootPart = char:WaitForChild("HumanoidRootPart", 5)
		if not humanoid or not rootPart then return end

		-- 1. สร้าง ESP Box & Rainbow Effect (ใช้ Highlight เพื่อไม่ให้บังตัวละคร)
		local highlight = Instance.new("Highlight")
		highlight.Name = "ESP_Highlight"
		highlight.FillTransparency = 1 -- ตั้งค่าเป็น 1 เพื่อให้กรอบโปร่งใส ไม่บังตัวละคร
		highlight.OutlineTransparency = 0 -- เห็นเส้นขอบชัดเจน
		highlight.Adornee = char
		highlight.Parent = char

		-- 2. สร้าง ESP Name
		local billboard = Instance.new("BillboardGui")
		billboard.Name = "ESP_Billboard"
		billboard.Size = UDim2.new(0, 200, 0, 50)
		billboard.StudsOffset = Vector3.new(0, 3.5, 0) -- อยู่เหนือหัว
		billboard.AlwaysOnTop = true
		billboard.Adornee = rootPart
		billboard.Parent = rootPart

		local nameLabel = Instance.new("TextLabel")
		nameLabel.Size = UDim2.new(1, 0, 0, 20)
		nameLabel.BackgroundTransparency = 1
		nameLabel.Text = player.Name
		nameLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
		nameLabel.TextStrokeTransparency = 0 -- เงาตัวอักษรสีดำให้เห็นชัดๆ
		nameLabel.TextSize = 14
		nameLabel.Font = Enum.Font.SourceSansBold
		nameLabel.Parent = billboard

		-- 3. สร้าง ESP Health Bar (แถบเลือด)
		local healthBackground = Instance.new("Frame")
		healthBackground.Size = UDim2.new(0, 60, 0, 6)
		healthBackground.Position = UDim2.new(0.5, -30, 0, 22)
		healthBackground.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
		healthBackground.BorderSizePixel = 0
		healthBackground.Parent = billboard

		local healthBar = Instance.new("Frame")
		healthBar.Size = UDim2.new(1, 0, 1, 0)
		healthBar.BorderSizePixel = 0
		healthBar.BackgroundColor3 = Color3.fromRGB(0, 255, 0) -- เริ่มต้นสีเขียว
		healthBar.Parent = healthBackground

		-- 4. สร้าง ESP Tracers (ใช้ Drawing API เพื่อวาดเส้นบนหน้าจอ 2D)
		local tracer = Drawing.new("Line")
		tracer.Visible = false
		tracer.Thickness = 1.5
		tracer.Transparency = 1

		-- บันทึกออบเจกต์ทั้งหมดลงคลังข้อมูลเพื่อคอยอัปเดตตำแหน่งและสี
		espCache[player] = {
			Highlight = highlight,
			Tracer = tracer,
			RootPart = rootPart,
			Humanoid = humanoid,
			HealthBar = healthBar,
			NameLabel = nameLabel
		}
	end

	if player.Character then
		onCharacterAdded(player.Character)
	end
	player.CharacterAdded:Connect(onCharacterAdded)
end

-- ฟังก์ชันลบ ESP เมื่อผู้เล่นออกเกม
local function removeESP(player)
	if espCache[player] then
		if espCache[player].Tracer then
			espCache[player].Tracer:Remove() -- ลบเส้น Tracer ออกจากหน่วยความจำ
		end
		espCache[player] = nil
	end
end

-- ลูปอัปเดตตำแหน่ง เฟรมต่อเฟรม (RenderStepped)
RunService.RenderStepped:Connect(function()
	local rainbow = getRainbowColor()

	for player, esp in pairs(espCache) do
		if esp.RootPart and esp.RootPart.Parent and esp.Humanoid and esp.Humanoid.Health > 0 then
			local pos, onScreen = Camera:WorldToViewportPoint(esp.RootPart.Position)

			-- อัปเดตสีรุ้ง (Rainbow Effect) ให้กรอบและชื่อ
			if esp.Highlight then
				esp.Highlight.OutlineColor = rainbow
			end
			if esp.NameLabel then
				esp.NameLabel.TextColor3 = rainbow
			end

			-- อัปเดตแถบเลือด (Health Bar)
			local healthRatio = esp.Humanoid.Health / esp.Humanoid.MaxHealth
			esp.HealthBar.Size = UDim2.new(healthRatio, 0, 1, 0)
			-- เปลี่ยนสีตามเลือด: เลือดเยอะสีเขียว เลือน้อยสีแดง
			esp.HealthBar.BackgroundColor3 = Color3.fromRGB(255 * (1 - healthRatio), 255 * healthRatio, 0)

			-- อัปเดตและคำนวณเส้น Tracers
			if onScreen then
				esp.Tracer.From = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y) -- เริ่มจากกลางล่างจอ
				esp.Tracer.To = Vector2.new(pos.X, pos.Y)
				esp.Tracer.Color = rainbow
				esp.Tracer.Visible = true
			else
				esp.Tracer.Visible = false
			end
		else
			-- ถ้าตายหรือหายไป ให้ซ่อนเส้นไว้ก่อน
			esp.Tracer.Visible = false
		end
	end
end)

-- รันฟังก์ชันเริ่มต้นสำหรับผู้เล่นทุกคนในเซิร์ฟเวอร์
for _, player in ipairs(Players:GetPlayers()) do
	createESP(player)
end

Players.PlayerAdded:Connect(createESP)
Players.PlayerRemoving:Connect(removeESP)
