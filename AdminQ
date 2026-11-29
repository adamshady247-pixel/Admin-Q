-- LocalScript يوضع داخل StarterPlayerScripts

-- الخدمات الأساسية في Roblox
local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local UIS = game:GetService("UserInputService")
local Lighting = game:GetService("Lighting")
local RunService = game:GetService("RunService")
local Debris = game:GetService("Debris")
local TweenService = game:GetService("TweenService")
local VirtualUser = game:GetService("VirtualUser")
local CoreGui = game:GetService("CoreGui")
local Camera = workspace.CurrentCamera

-- واجهة اللاعب الخاصة بـ LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")

-- ========== إعداد صورة زر الإعدادات ==========
-- استبدل الرقم بأي Asset ID صورة إعدادات مرفوع على Roblox إذا أردت
local SETTINGS_ICON_ASSET_ID = "rbxassetid://3274432757"

-- ========== الحالة العامة للواجهة والنظام ==========
local baseTextSizes = {} -- حفظ الأحجام الأصلية للنصوص لتطبيق التكبير/التصغير بدقة
local currentTextScale = 1.0 -- معامل تكبير النصوص الحالي
local uiLocked = false -- حالة قفل سحب النوافذ والأزرار
local antiAfkEnabled = false -- حالة منع الطرد بسبب الخمول
local antiAfkConn = nil -- مرجع اتصال حدث الخمول Idled

local draggableObjects = {} -- قائمة العناصر القابلة للسحب
local commandButtonsList = {} -- قائمة أزرار الأوامر داخل نافذة الأوامر

-- تسجيل عنصر نصي لحفظ حجمه الأصلي وتطبيق التكبير الحالي عليه
local function registerTextObject(obj)
	if not obj then return end
	if obj:IsA("TextLabel") or obj:IsA("TextButton") or obj:IsA("TextBox") then
		if not baseTextSizes[obj] then
			baseTextSizes[obj] = obj.TextSize
		end
		obj.TextSize = math.clamp(math.floor((baseTextSizes[obj] * currentTextScale) + 0.5), 8, 140)
	end
end

-- تطبيق معامل تكبير/تصغير على جميع النصوص المسجلة
local function applyTextScale(scaleMultiplier)
	local num = tonumber(scaleMultiplier)
	if not num or num <= 0 then return end
	currentTextScale = math.clamp(num, 0.5, 3.0)

	for obj, origSize in pairs(baseTextSizes) do
		if obj and obj.Parent then
			obj.TextSize = math.clamp(math.floor((origSize * currentTextScale) + 0.5), 8, 140)
		end
	end
end

-- تفعيل أو تعطيل إمكانية سحب النوافذ والأزرار
local function setUiLocked(locked)
	uiLocked = locked
	for _, item in ipairs(draggableObjects) do
		if item and item.Parent then
			item.Draggable = not locked
		end
	end
end

-- تفعيل أو إيقاف نظام Anti-AFK لمنع فصل اللاعب عند الخمول
local function setAntiAfk(enabled)
	antiAfkEnabled = enabled
	if antiAfkConn then
		antiAfkConn:Disconnect()
		antiAfkConn = nil
	end
	if enabled then
		antiAfkConn = LocalPlayer.Idled:Connect(function()
			pcall(function()
				VirtualUser:CaptureController()
				VirtualUser:ClickButton2(Vector2.new())
			end)
		end)
	end
end

-- ========== دوال التأثيرات البصرية والحركة ==========
-- إضافة توهج وحركة تدرج لوني حول نص العنوان
local function addNameGlow(label, baseThickness)
	if not label or not label:IsA("TextLabel") then return end
	local thick = baseThickness or 2.5

	label.RichText = true
	label.TextStrokeTransparency = 0.15
	label.TextStrokeColor3 = Color3.fromRGB(255, 255, 255)

	for _, name in ipairs({ "AdminQ_GlowStroke", "AdminQ_GlowGrad" }) do
		local old = label:FindFirstChild(name)
		if old then old:Destroy() end
	end

	local stroke = Instance.new("UIStroke")
	stroke.Name = "AdminQ_GlowStroke"
	stroke.Thickness = thick
	stroke.Transparency = 0.1
	stroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Contextual
	stroke.Color = Color3.fromRGB(220, 235, 255)
	stroke.Parent = label

	local grad = Instance.new("UIGradient")
	grad.Name = "AdminQ_GlowGrad"
	grad.Color = ColorSequence.new({
		ColorSequenceKeypoint.new(0, Color3.fromRGB(185, 210, 255)),
		ColorSequenceKeypoint.new(0.5, Color3.fromRGB(255, 255, 255)),
		ColorSequenceKeypoint.new(1, Color3.fromRGB(200, 220, 255)),
	})
	grad.Parent = label

	task.spawn(function()
		local angle = 0
		while label and label.Parent do
			angle = (angle + 2.5) % 360
			grad.Rotation = angle
			local wave = (math.sin(os.clock() * 4) + 1) * 0.5
			stroke.Transparency = 0.08 + (wave * 0.42)
			stroke.Thickness = (thick * 0.85) + (wave * (thick * 0.45))
			task.wait(0.03)
		end
	end)
end

-- حركة فتح وإغلاق النوافذ مع منع تداخل الحركات أثناء التشغيل
local function animatePanelToggle(frameObj, scaleObj, showState, lockFlagSetter, targetBgTransparency)
	if not frameObj or not scaleObj then return end
	lockFlagSetter(true)

	local activeBg = targetBgTransparency or 0.05
	frameObj.Rotation = 0
	frameObj.ClipsDescendants = true
	local basePos = frameObj.Position

	if showState then
		frameObj.Visible = true
		frameObj.BackgroundTransparency = 0.85
		frameObj.Position = basePos + UDim2.new(0, 0, 0.03, 0)
		scaleObj.Scale = 0.85

		local tPos = TweenService:Create(
			frameObj,
			TweenInfo.new(0.26, Enum.EasingStyle.Quint, Enum.EasingDirection.Out),
			{ Position = basePos, BackgroundTransparency = activeBg }
		)
		local tScale = TweenService:Create(
			scaleObj,
			TweenInfo.new(0.26, Enum.EasingStyle.Quint, Enum.EasingDirection.Out),
			{ Scale = 1 }
		)
		tPos:Play()
		tScale:Play()
		tScale.Completed:Once(function()
			frameObj.Position = basePos
			scaleObj.Scale = 1
			lockFlagSetter(false)
		end)
	else
		local tPos = TweenService:Create(
			frameObj,
			TweenInfo.new(0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.In),
			{ Position = basePos + UDim2.new(0, 0, 0.025, 0), BackgroundTransparency = 0.9 }
		)
		local tScale = TweenService:Create(
			scaleObj,
			TweenInfo.new(0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.In),
			{ Scale = 0.88 }
		)
		tPos:Play()
		tScale:Play()
		tScale.Completed:Once(function()
			frameObj.Visible = false
			frameObj.Position = basePos
			frameObj.BackgroundTransparency = activeBg
			scaleObj.Scale = 0.88
			lockFlagSetter(false)
		end)
	end
end

-- ========== نافذة الإعدادات المنفصلة (ScreenGui مستقل) ==========
local settingsGui = Instance.new("ScreenGui")
settingsGui.Name = "AdminQSettingsGui"
settingsGui.ResetOnSpawn = false
settingsGui.IgnoreGuiInset = true
settingsGui.DisplayOrder = 1050
settingsGui.Parent = PlayerGui

local settingsWindow = Instance.new("Frame")
settingsWindow.Name = "IsolatedSettingsWindow"
settingsWindow.Size = UDim2.new(0, 410, 0, 390)
settingsWindow.Position = UDim2.new(0.5, -205, 0.5, -195)
settingsWindow.BackgroundColor3 = Color3.fromRGB(22, 24, 28)
settingsWindow.BackgroundTransparency = 0.08
settingsWindow.BorderSizePixel = 0
settingsWindow.Visible = false
settingsWindow.Active = true
settingsWindow.Draggable = true
settingsWindow.ClipsDescendants = true
settingsWindow.Parent = settingsGui

table.insert(draggableObjects, settingsWindow)

local swCorner = Instance.new("UICorner")
swCorner.CornerRadius = UDim.new(0, 12)
swCorner.Parent = settingsWindow

local swStroke = Instance.new("UIStroke")
swStroke.Color = Color3.fromRGB(220, 225, 235)
swStroke.Thickness = 1.4
swStroke.Transparency = 0.4
swStroke.Parent = settingsWindow

local swScale = Instance.new("UIScale")
swScale.Scale = 0.85
swScale.Parent = settingsWindow

local swTitle = Instance.new("TextLabel")
swTitle.Size = UDim2.new(1, -50, 0, 34)
swTitle.Position = UDim2.new(0, 12, 0, 4)
swTitle.BackgroundTransparency = 1
swTitle.Text = "AdminQ - Settings"
swTitle.TextColor3 = Color3.fromRGB(255, 255, 255)
swTitle.Font = Enum.Font.Code
swTitle.TextSize = 18
swTitle.TextXAlignment = Enum.TextXAlignment.Left
swTitle.ClipsDescendants = true
swTitle.Parent = settingsWindow
registerTextObject(swTitle)

local swClose = Instance.new("TextButton")
swClose.Size = UDim2.new(0, 28, 0, 28)
swClose.Position = UDim2.new(1, -36, 0, 7)
swClose.BackgroundColor3 = Color3.fromRGB(180, 40, 40)
swClose.TextColor3 = Color3.fromRGB(255, 255, 255)
swClose.Font = Enum.Font.Code
swClose.TextSize = 15
swClose.Text = "X"
swClose.ClipsDescendants = true
swClose.Parent = settingsWindow
registerTextObject(swClose)

local swCloseCorner = Instance.new("UICorner")
swCloseCorner.CornerRadius = UDim.new(0, 6)
swCloseCorner.Parent = swClose

local swScroll = Instance.new("ScrollingFrame")
swScroll.Size = UDim2.new(1, -20, 1, -48)
swScroll.Position = UDim2.new(0, 10, 0, 42)
swScroll.BackgroundColor3 = Color3.fromRGB(14, 15, 18)
swScroll.BackgroundTransparency = 0.25
swScroll.BorderSizePixel = 0
swScroll.ScrollBarThickness = 5
swScroll.CanvasSize = UDim2.new(0, 0, 0, 0)
swScroll.AutomaticCanvasSize = Enum.AutomaticSize.Y
swScroll.ClipsDescendants = true
swScroll.Parent = settingsWindow

local swScrollCorner = Instance.new("UICorner")
swScrollCorner.CornerRadius = UDim.new(0, 8)
swScrollCorner.Parent = swScroll

local swList = Instance.new("UIListLayout")
swList.Padding = UDim.new(0, 8)
swList.SortOrder = Enum.SortOrder.LayoutOrder
swList.Parent = swScroll

local swPad = Instance.new("UIPadding")
swPad.PaddingTop = UDim.new(0, 8)
swPad.PaddingBottom = UDim.new(0, 10)
swPad.PaddingLeft = UDim.new(0, 8)
swPad.PaddingRight = UDim.new(0, 8)
swPad.Parent = swScroll

-- 1) زر تبديل منع الخمول Anti-AFK
local antiAfkBtn = Instance.new("TextButton")
antiAfkBtn.Size = UDim2.new(1, 0, 0, 36)
antiAfkBtn.BackgroundColor3 = Color3.fromRGB(32, 35, 42)
antiAfkBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
antiAfkBtn.Font = Enum.Font.Code
antiAfkBtn.TextSize = 14
antiAfkBtn.Text = "Anti-AFK (Idle Kick): OFF"
antiAfkBtn.ClipsDescendants = true
antiAfkBtn.LayoutOrder = 1
antiAfkBtn.Parent = swScroll
registerTextObject(antiAfkBtn)

Instance.new("UICorner", antiAfkBtn).CornerRadius = UDim.new(0, 6)

antiAfkBtn.MouseButton1Click:Connect(function()
	setAntiAfk(not antiAfkEnabled)
	antiAfkBtn.Text = antiAfkEnabled and "Anti-AFK (Idle Kick): ON" or "Anti-AFK (Idle Kick): OFF"
	antiAfkBtn.BackgroundColor3 = antiAfkEnabled and Color3.fromRGB(28, 125, 72) or Color3.fromRGB(32, 35, 42)
end)

-- 2) زر قفل مواقع النوافذ والأزرار
local lockUiBtn = Instance.new("TextButton")
lockUiBtn.Size = UDim2.new(1, 0, 0, 36)
lockUiBtn.BackgroundColor3 = Color3.fromRGB(32, 35, 42)
lockUiBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
lockUiBtn.Font = Enum.Font.Code
lockUiBtn.TextSize = 14
lockUiBtn.Text = "Lock UI Positions: OFF"
lockUiBtn.ClipsDescendants = true
lockUiBtn.LayoutOrder = 2
lockUiBtn.Parent = swScroll
registerTextObject(lockUiBtn)

Instance.new("UICorner", lockUiBtn).CornerRadius = UDim.new(0, 6)

lockUiBtn.MouseButton1Click:Connect(function()
	setUiLocked(not uiLocked)
	lockUiBtn.Text = uiLocked and "Lock UI Positions: ON" or "Lock UI Positions: OFF"
	lockUiBtn.BackgroundColor3 = uiLocked and Color3.fromRGB(150, 95, 25) or Color3.fromRGB(32, 35, 42)
end)

-- 3) قسم تلوين أزرار قائمة الأوامر
local colorSecFrame = Instance.new("Frame")
colorSecFrame.Size = UDim2.new(1, 0, 0, 74)
colorSecFrame.BackgroundColor3 = Color3.fromRGB(24, 27, 33)
colorSecFrame.BorderSizePixel = 0
colorSecFrame.ClipsDescendants = true
colorSecFrame.LayoutOrder = 3
colorSecFrame.Parent = swScroll

Instance.new("UICorner", colorSecFrame).CornerRadius = UDim.new(0, 8)

local colorSecLabel = Instance.new("TextLabel")
colorSecLabel.Size = UDim2.new(1, -16, 0, 24)
colorSecLabel.Position = UDim2.new(0, 8, 0, 4)
colorSecLabel.BackgroundTransparency = 1
colorSecLabel.Text = "Color Command List Buttons:"
colorSecLabel.TextColor3 = Color3.fromRGB(240, 244, 250)
colorSecLabel.Font = Enum.Font.Code
colorSecLabel.TextSize = 13
colorSecLabel.TextXAlignment = Enum.TextXAlignment.Left
colorSecLabel.ClipsDescendants = true
colorSecLabel.Parent = colorSecFrame
registerTextObject(colorSecLabel)

local swatchRow = Instance.new("Frame")
swatchRow.Size = UDim2.new(1, -16, 0, 32)
swatchRow.Position = UDim2.new(0, 8, 0, 34)
swatchRow.BackgroundTransparency = 1
swatchRow.ClipsDescendants = true
swatchRow.Parent = colorSecFrame

local swatchLayout = Instance.new("UIListLayout")
swatchLayout.FillDirection = Enum.FillDirection.Horizontal
swatchLayout.Padding = UDim.new(0, 6)
swatchLayout.SortOrder = Enum.SortOrder.LayoutOrder
swatchLayout.Parent = swatchRow

-- تطبيق اللون المختار على أزرار قائمة الأوامر
local function applyColorToTarget(col)
	for _, cBtn in ipairs(commandButtonsList) do
		if cBtn and cBtn.Parent then
			cBtn.BackgroundColor3 = col
		end
	end
end

local btnSwatches = {
	{ label = "Green", col = Color3.fromRGB(32, 145, 82) },
	{ label = "Blue", col = Color3.fromRGB(35, 105, 195) },
	{ label = "Red", col = Color3.fromRGB(185, 42, 42) },
	{ label = "Gold", col = Color3.fromRGB(185, 140, 28) },
	{ label = "Default", col = Color3.fromRGB(28, 28, 30) },
}

for i, sw in ipairs(btnSwatches) do
	local sb = Instance.new("TextButton")
	sb.Size = UDim2.new(0, 68, 1, 0)
	sb.BackgroundColor3 = sw.col
	sb.TextColor3 = Color3.fromRGB(255, 255, 255)
	sb.Font = Enum.Font.Code
	sb.TextSize = 12
	sb.Text = sw.label
	sb.ClipsDescendants = true
	sb.LayoutOrder = i
	sb.Parent = swatchRow
	registerTextObject(sb)
	Instance.new("UICorner", sb).CornerRadius = UDim.new(0, 6)

	sb.MouseButton1Click:Connect(function()
		applyColorToTarget(sw.col)
	end)
end

-- 4) قسم تخصيص إزاحة موقع زر Admin CC (X, Y)
local posSecFrame = Instance.new("Frame")
posSecFrame.Size = UDim2.new(1, 0, 0, 76)
posSecFrame.BackgroundColor3 = Color3.fromRGB(24, 27, 33)
posSecFrame.BorderSizePixel = 0
posSecFrame.ClipsDescendants = true
posSecFrame.LayoutOrder = 4
posSecFrame.Parent = swScroll

Instance.new("UICorner", posSecFrame).CornerRadius = UDim.new(0, 8)

local posSecLabel = Instance.new("TextLabel")
posSecLabel.Size = UDim2.new(1, -16, 0, 24)
posSecLabel.Position = UDim2.new(0, 8, 0, 4)
posSecLabel.BackgroundTransparency = 1
posSecLabel.Text = "Admin CC Button Offset (X, Y):"
posSecLabel.TextColor3 = Color3.fromRGB(240, 244, 250)
posSecLabel.Font = Enum.Font.Code
posSecLabel.TextSize = 13
posSecLabel.TextXAlignment = Enum.TextXAlignment.Left
posSecLabel.ClipsDescendants = true
posSecLabel.Parent = posSecFrame
registerTextObject(posSecLabel)

local posXInput = Instance.new("TextBox")
posXInput.Size = UDim2.new(0, 84, 0, 32)
posXInput.Position = UDim2.new(0, 8, 0, 34)
posXInput.BackgroundColor3 = Color3.fromRGB(16, 18, 22)
posXInput.TextColor3 = Color3.fromRGB(255, 255, 255)
posXInput.PlaceholderText = ""
posXInput.Font = Enum.Font.Code
posXInput.TextSize = 13
posXInput.Text = "0"
posXInput.ClearTextOnFocus = true
posXInput.ClipsDescendants = true
posXInput.Parent = posSecFrame
registerTextObject(posXInput)
Instance.new("UICorner", posXInput).CornerRadius = UDim.new(0, 6)

local posYInput = Instance.new("TextBox")
posYInput.Size = UDim2.new(0, 84, 0, 32)
posYInput.Position = UDim2.new(0, 98, 0, 34)
posYInput.BackgroundColor3 = Color3.fromRGB(16, 18, 22)
posYInput.TextColor3 = Color3.fromRGB(255, 255, 255)
posYInput.PlaceholderText = ""
posYInput.Font = Enum.Font.Code
posYInput.TextSize = 13
posYInput.Text = "0"
posYInput.ClearTextOnFocus = true
posYInput.ClipsDescendants = true
posYInput.Parent = posSecFrame
registerTextObject(posYInput)
Instance.new("UICorner", posYInput).CornerRadius = UDim.new(0, 6)

local applyPosBtn = Instance.new("TextButton")
applyPosBtn.Size = UDim2.new(0, 96, 0, 32)
applyPosBtn.Position = UDim2.new(0, 188, 0, 34)
applyPosBtn.BackgroundColor3 = Color3.fromRGB(35, 115, 195)
applyPosBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
applyPosBtn.Font = Enum.Font.Code
applyPosBtn.TextSize = 12
applyPosBtn.Text = "Set Pos"
applyPosBtn.ClipsDescendants = true
applyPosBtn.Parent = posSecFrame
registerTextObject(applyPosBtn)
Instance.new("UICorner", applyPosBtn).CornerRadius = UDim.new(0, 6)

local resetPosBtn = Instance.new("TextButton")
resetPosBtn.Size = UDim2.new(0, 74, 0, 32)
resetPosBtn.Position = UDim2.new(0, 290, 0, 34)
resetPosBtn.BackgroundColor3 = Color3.fromRGB(95, 55, 55)
resetPosBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
resetPosBtn.Font = Enum.Font.Code
resetPosBtn.TextSize = 12
resetPosBtn.Text = "Reset"
resetPosBtn.ClipsDescendants = true
resetPosBtn.Parent = posSecFrame
registerTextObject(resetPosBtn)
Instance.new("UICorner", resetPosBtn).CornerRadius = UDim.new(0, 6)

local function applyCustomPos()
	local ox = tonumber(posXInput.Text) or 0
	local oy = tonumber(posYInput.Text) or 0
	if ccButton and ccButton.Parent then
		ccButton.Position = UDim2.new(0.5, ox - 60, 0, oy + 10)
	end
end

local function resetCustomPos()
	posXInput.Text = "0"
	posYInput.Text = "0"
	if ccButton and ccButton.Parent then
		ccButton.Position = UDim2.new(0.5, -60, 0, 10)
	end
end

applyPosBtn.MouseButton1Click:Connect(applyCustomPos)
resetPosBtn.MouseButton1Click:Connect(resetCustomPos)

-- 5) قسم تكبير وتصغير الخطوط
local scaleSecFrame = Instance.new("Frame")
scaleSecFrame.Size = UDim2.new(1, 0, 0, 72)
scaleSecFrame.BackgroundColor3 = Color3.fromRGB(24, 27, 33)
scaleSecFrame.BorderSizePixel = 0
scaleSecFrame.ClipsDescendants = true
scaleSecFrame.LayoutOrder = 5
scaleSecFrame.Parent = swScroll

Instance.new("UICorner", scaleSecFrame).CornerRadius = UDim.new(0, 8)

local scaleLabel = Instance.new("TextLabel")
scaleLabel.Size = UDim2.new(1, -16, 0, 24)
scaleLabel.Position = UDim2.new(0, 8, 0, 4)
scaleLabel.BackgroundTransparency = 1
scaleLabel.Text = "Text Zoom (e.g. 1.25):"
scaleLabel.TextColor3 = Color3.fromRGB(240, 244, 250)
scaleLabel.Font = Enum.Font.Code
scaleLabel.TextSize = 13
scaleLabel.TextXAlignment = Enum.TextXAlignment.Left
scaleLabel.ClipsDescendants = true
scaleLabel.Parent = scaleSecFrame
registerTextObject(scaleLabel)

local scaleInput = Instance.new("TextBox")
scaleInput.Size = UDim2.new(0, 130, 0, 32)
scaleInput.Position = UDim2.new(0, 8, 0, 32)
scaleInput.BackgroundColor3 = Color3.fromRGB(16, 18, 22)
scaleInput.TextColor3 = Color3.fromRGB(255, 255, 255)
scaleInput.PlaceholderText = ""
scaleInput.Font = Enum.Font.Code
scaleInput.TextSize = 14
scaleInput.Text = "1.0"
scaleInput.ClearTextOnFocus = true
scaleInput.ClipsDescendants = true
scaleInput.Parent = scaleSecFrame
registerTextObject(scaleInput)
Instance.new("UICorner", scaleInput).CornerRadius = UDim.new(0, 6)

local applyScaleBtn = Instance.new("TextButton")
applyScaleBtn.Size = UDim2.new(0, 120, 0, 32)
applyScaleBtn.Position = UDim2.new(0, 146, 0, 32)
applyScaleBtn.BackgroundColor3 = Color3.fromRGB(35, 115, 195)
applyScaleBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
applyScaleBtn.Font = Enum.Font.Code
applyScaleBtn.TextSize = 13
applyScaleBtn.Text = "Apply Zoom"
applyScaleBtn.ClipsDescendants = true
applyScaleBtn.Parent = scaleSecFrame
registerTextObject(applyScaleBtn)
Instance.new("UICorner", applyScaleBtn).CornerRadius = UDim.new(0, 6)

local settingsOpen = false
local settingsAnimating = false
local splashPausedBySettings = false

-- فتح/إغلاق نافذة الإعدادات وإيقاف مؤقت شاشة البداية أثناء فتحها
local function toggleSettingsWindow(forceState)
	if settingsAnimating then return end
	local target = (forceState ~= nil) and forceState or (not settingsOpen)
	settingsOpen = target
	if target then
		splashPausedBySettings = true
	end
	animatePanelToggle(settingsWindow, swScale, target, function(v) settingsAnimating = v end, 0.08)
	if not target then
		splashPausedBySettings = false
	end
end

swClose.MouseButton1Click:Connect(function()
	toggleSettingsWindow(false)
end)

applyScaleBtn.MouseButton1Click:Connect(function()
	local val = tonumber(scaleInput.Text)
	if val then
		applyTextScale(val)
		scaleInput.Text = tostring(currentTextScale)
	end
end)

scaleInput.FocusLost:Connect(function(enter)
	if enter then
		local val = tonumber(scaleInput.Text)
		if val then
			applyTextScale(val)
			scaleInput.Text = tostring(currentTextScale)
		end
	end
end)

-- ========== شاشة البداية "AdminQ" ومؤشر التحميل المخصص ==========
local splashGui = Instance.new("ScreenGui")
splashGui.Name = "AdminQSplash"
splashGui.ResetOnSpawn = false
splashGui.IgnoreGuiInset = true
splashGui.DisplayOrder = 1000
splashGui.Parent = PlayerGui

local splashCard = Instance.new("Frame")
splashCard.Name = "SplashCard"
splashCard.Size = UDim2.new(0, 580, 0, 220)
splashCard.Position = UDim2.new(0.5, -290, 0.5, -110)
splashCard.BackgroundColor3 = Color3.fromRGB(45, 48, 54)
splashCard.BackgroundTransparency = 1
splashCard.BorderSizePixel = 0
splashCard.ClipsDescendants = true
splashCard.Parent = splashGui

local splashCorner = Instance.new("UICorner")
splashCorner.CornerRadius = UDim.new(0, 16)
splashCorner.Parent = splashCard

local splashStroke = Instance.new("UIStroke")
splashStroke.Color = Color3.fromRGB(220, 225, 235)
splashStroke.Thickness = 1.5
splashStroke.Transparency = 1
splashStroke.Parent = splashCard

local splashScale = Instance.new("UIScale")
splashScale.Scale = 0.9
splashScale.Parent = splashCard

local splashGearBtn = Instance.new("ImageButton")
splashGearBtn.Name = "SplashSettingsGear"
splashGearBtn.Size = UDim2.new(0, 40, 0, 40)
splashGearBtn.Position = UDim2.new(1, -52, 0, 12)
splashGearBtn.BackgroundColor3 = Color3.fromRGB(22, 24, 28)
splashGearBtn.BackgroundTransparency = 0.2
splashGearBtn.Image = SETTINGS_ICON_ASSET_ID
splashGearBtn.ImageColor3 = Color3.fromRGB(255, 255, 255)
splashGearBtn.ImageTransparency = 1
splashGearBtn.ScaleType = Enum.ScaleType.Fit
splashGearBtn.ClipsDescendants = true
splashGearBtn.Parent = splashCard

local gearPad = Instance.new("UIPadding")
gearPad.PaddingTop = UDim.new(0, 6)
gearPad.PaddingBottom = UDim.new(0, 6)
gearPad.PaddingLeft = UDim.new(0, 6)
gearPad.PaddingRight = UDim.new(0, 6)
gearPad.Parent = splashGearBtn

local gearCorner = Instance.new("UICorner")
gearCorner.CornerRadius = UDim.new(0, 8)
gearCorner.Parent = splashGearBtn

local gearStroke = Instance.new("UIStroke")
gearStroke.Color = Color3.fromRGB(255, 255, 255)
gearStroke.Thickness = 1.1
gearStroke.Transparency = 0.45
gearStroke.Parent = splashGearBtn

splashGearBtn.MouseButton1Click:Connect(function()
	toggleSettingsWindow(true)
end)

local splashTitle = Instance.new("TextLabel")
splashTitle.Name = "SplashTitle"
splashTitle.Size = UDim2.new(0, 250, 0, 76)
splashTitle.Position = UDim2.new(0, 18, 0, 18)
splashTitle.BackgroundTransparency = 1
splashTitle.Text = "AdminQ"
splashTitle.TextColor3 = Color3.fromRGB(255, 255, 255)
splashTitle.Font = Enum.Font.Code
splashTitle.TextSize = 60
splashTitle.TextXAlignment = Enum.TextXAlignment.Left
splashTitle.TextTransparency = 1
splashTitle.Parent = splashCard
registerTextObject(splashTitle)

addNameGlow(splashTitle, 3.0)

-- مؤشر التحميل بجانب الاسم: حلقة كبيرة ينقصها جزء صغير وكرة صغيرة تدور على المسار
local loaderHolder = Instance.new("Frame")
loaderHolder.Name = "CustomGapOrbLoader"
loaderHolder.Size = UDim2.new(0, 56, 0, 56)
loaderHolder.Position = UDim2.new(0, 272, 0, 28)
loaderHolder.BackgroundTransparency = 1
loaderHolder.ClipsDescendants = false
loaderHolder.Parent = splashCard

local ringFrame = Instance.new("Frame")
ringFrame.Name = "BigRing"
ringFrame.Size = UDim2.new(1, 0, 1, 0)
ringFrame.BackgroundTransparency = 1
ringFrame.Parent = loaderHolder

local ringCorner = Instance.new("UICorner")
ringCorner.CornerRadius = UDim.new(1, 0)
ringCorner.Parent = ringFrame

local ringStroke = Instance.new("UIStroke")
ringStroke.Color = Color3.fromRGB(245, 248, 255)
ringStroke.Thickness = 3
ringStroke.Transparency = 1
ringStroke.Parent = ringFrame

local ringGrad = Instance.new("UIGradient")
ringGrad.Color = ColorSequence.new({
	ColorSequenceKeypoint.new(0, Color3.fromRGB(255, 255, 255)),
	ColorSequenceKeypoint.new(0.65, Color3.fromRGB(185, 210, 255)),
	ColorSequenceKeypoint.new(1, Color3.fromRGB(255, 255, 255)),
})
ringGrad.Parent = ringStroke

local gapCutout = Instance.new("Frame")
gapCutout.Name = "SingleGapCutout"
gapCutout.AnchorPoint = Vector2.new(0.5, 0.5)
gapCutout.Size = UDim2.new(0, 11, 0, 5)
gapCutout.Position = UDim2.new(1, 0, 0.5, 0)
gapCutout.BackgroundColor3 = Color3.fromRGB(45, 48, 54)
gapCutout.BackgroundTransparency = 1
gapCutout.BorderSizePixel = 0
gapCutout.ZIndex = 3
gapCutout.Parent = ringFrame

local runnerOrb = Instance.new("Frame")
runnerOrb.Name = "RunnerMiniOrb"
runnerOrb.AnchorPoint = Vector2.new(0.5, 0.5)
runnerOrb.Size = UDim2.new(0, 9, 0, 9)
runnerOrb.Position = UDim2.new(1, 0, 0.5, 0)
runnerOrb.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
runnerOrb.BackgroundTransparency = 1
runnerOrb.BorderSizePixel = 0
runnerOrb.ZIndex = 4
runnerOrb.Parent = loaderHolder

local orbCorner = Instance.new("UICorner")
orbCorner.CornerRadius = UDim.new(1, 0)
orbCorner.Parent = runnerOrb

local orbGlow = Instance.new("UIStroke")
orbGlow.Color = Color3.fromRGB(190, 220, 255)
orbGlow.Thickness = 2
orbGlow.Transparency = 0.25
orbGlow.Parent = runnerOrb

local splashSub = Instance.new("TextLabel")
splashSub.Name = "SplashSub"
splashSub.Size = UDim2.new(1, -36, 0, 86)
splashSub.Position = UDim2.new(0, 18, 0, 108)
splashSub.BackgroundTransparency = 1
splashSub.Text = "Freedom with admin cmds: btools, kick all — works in free admin exploit maps, not strong protected games. Enjoy AdminQ."
splashSub.TextColor3 = Color3.fromRGB(225, 230, 238)
splashSub.Font = Enum.Font.Code
splashSub.TextSize = 15
splashSub.TextWrapped = true
splashSub.TextTransparency = 1
splashSub.Parent = splashCard
registerTextObject(splashSub)

-- إظهار بطاقة البداية تدريجياً
TweenService:Create(splashCard, TweenInfo.new(0.5, Enum.EasingStyle.Quint, Enum.EasingDirection.Out), {
	BackgroundTransparency = 0.25
}):Play()

TweenService:Create(splashStroke, TweenInfo.new(0.5, Enum.EasingStyle.Quint, Enum.EasingDirection.Out), {
	Transparency = 0.45
}):Play()

TweenService:Create(splashScale, TweenInfo.new(0.5, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {
	Scale = 1
}):Play()

TweenService:Create(splashTitle, TweenInfo.new(0.5, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
	TextTransparency = 0
}):Play()

TweenService:Create(ringStroke, TweenInfo.new(0.5, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
	Transparency = 0.1
}):Play()

TweenService:Create(gapCutout, TweenInfo.new(0.5, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
	BackgroundTransparency = 0.25
}):Play()

TweenService:Create(runnerOrb, TweenInfo.new(0.5, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
	BackgroundTransparency = 0
}):Play()

TweenService:Create(splashSub, TweenInfo.new(0.65, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
	TextTransparency = 0.08
}):Play()

TweenService:Create(splashGearBtn, TweenInfo.new(0.5, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
	ImageTransparency = 0
}):Play()

-- تحريك الكرة الصغيرة والتدرج أثناء عرض شاشة البداية
local splashActive = true
task.spawn(function()
	local angle = 0
	local radius = 28
	while splashActive and loaderHolder.Parent do
		local dt = RunService.RenderStepped:Wait()
		if not (splashPausedBySettings or settingsOpen) then
			angle = (angle + dt * 4.2) % (math.pi * 2)
			local x = math.cos(angle) * radius
			local y = math.sin(angle) * radius
			runnerOrb.Position = UDim2.new(0.5, x, 0.5, y)
			ringGrad.Rotation = math.deg(angle)
		end
	end
end)

-- انتظار مدة عرض شاشة البداية مع إمكانية الإيقاف المؤقت عند فتح الإعدادات
local elapsedSplash = 0
while elapsedSplash < 2.6 do
	if splashPausedBySettings or settingsOpen then
		task.wait(0.1)
	else
		task.wait(0.1)
		elapsedSplash = elapsedSplash + 0.1
	end
end

splashActive = false

-- إخفاء شاشة البداية ثم إزالتها
TweenService:Create(splashCard, TweenInfo.new(0.45, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {
	BackgroundTransparency = 1
}):Play()

TweenService:Create(splashStroke, TweenInfo.new(0.45, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {
	Transparency = 1
}):Play()

TweenService:Create(splashScale, TweenInfo.new(0.45, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {
	Scale = 0.92
}):Play()

TweenService:Create(splashTitle, TweenInfo.new(0.45, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {
	TextTransparency = 1
}):Play()

TweenService:Create(ringStroke, TweenInfo.new(0.45, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {
	Transparency = 1
}):Play()

TweenService:Create(gapCutout, TweenInfo.new(0.45, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {
	BackgroundTransparency = 1
}):Play()

TweenService:Create(runnerOrb, TweenInfo.new(0.45, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {
	BackgroundTransparency = 1
}):Play()

TweenService:Create(splashSub, TweenInfo.new(0.45, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {
	TextTransparency = 1
}):Play()

TweenService:Create(splashGearBtn, TweenInfo.new(0.45, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {
	ImageTransparency = 1
}):Play()

task.wait(0.45)
splashGui:Destroy()

-- ========== الواجهة الرئيسية وشريط الأوامر ==========
local gui = Instance.new("ScreenGui")
gui.Name = "AdminQGui"
gui.ResetOnSpawn = false
gui.IgnoreGuiInset = true
gui.DisplayOrder = 999
gui.Parent = PlayerGui

local main = Instance.new("Frame")
main.Name = "CommandBar"
main.Size = UDim2.new(0, 520, 0, 44)
main.Position = UDim2.new(0.5, -260, 0.5, -22)
main.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
main.BackgroundTransparency = 0.05
main.BorderSizePixel = 0
main.Active = true
main.Draggable = true
main.ClipsDescendants = true
main.Visible = true
main.Parent = gui

table.insert(draggableObjects, main)

local mainScale = Instance.new("UIScale")
mainScale.Scale = 1
mainScale.Parent = main

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 8)
corner.Parent = main

local stroke = Instance.new("UIStroke")
stroke.Color = Color3.fromRGB(255, 255, 255)
stroke.Thickness = 1.2
stroke.Transparency = 0.7
stroke.Parent = main

local tickerHolder = Instance.new("Frame")
tickerHolder.Name = "TickerHolder"
tickerHolder.Size = UDim2.new(1, -16, 1, 0)
tickerHolder.Position = UDim2.new(0, 8, 0, 0)
tickerHolder.BackgroundTransparency = 1
tickerHolder.BorderSizePixel = 0
tickerHolder.ClipsDescendants = true
tickerHolder.Parent = main

local TICKER_BASE_TEXT = "  >> QAdmin  >> by hauy577  >> Admin abuse  >> fly  •  noclip  •  btools  •  tp all  •  freeze all  >> "

local ticker = Instance.new("TextLabel")
ticker.Size = UDim2.new(0, 0, 1, 0)
ticker.AutomaticSize = Enum.AutomaticSize.X
ticker.Position = UDim2.new(0, 0, 0, 0)
ticker.BackgroundTransparency = 1
ticker.TextColor3 = Color3.fromRGB(255, 255, 255)
ticker.Font = Enum.Font.Code
ticker.TextSize = 16
ticker.TextXAlignment = Enum.TextXAlignment.Left
ticker.Text = TICKER_BASE_TEXT
ticker.Parent = tickerHolder
registerTextObject(ticker)

local function refreshTickerText()
	ticker.Text = TICKER_BASE_TEXT
end

-- تحريك الشريط النصي المتحرك أفقياً
local offset = 0
RunService.RenderStepped:Connect(function(dt)
	if not ticker.Visible or not tickerHolder.Visible then return end
	if ticker.Text ~= TICKER_BASE_TEXT then
		ticker.Text = TICKER_BASE_TEXT
	end
	local holderW = math.max(120, tickerHolder.AbsoluteSize.X)
	local textW = math.max(240, ticker.TextBounds.X + 30)

	offset = offset + dt * 55
	if offset > textW then
		offset = -holderW
	end
	ticker.Position = UDim2.new(0, -offset, 0, 0)
end)

local input = Instance.new("TextBox")
input.Size = UDim2.new(1, -16, 1, -8)
input.Position = UDim2.new(0, 8, 0, 4)
input.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
input.BackgroundTransparency = 0.2
input.TextColor3 = Color3.fromRGB(255, 255, 255)
input.PlaceholderText = ""
input.Font = Enum.Font.Code
input.TextSize = 16
input.TextXAlignment = Enum.TextXAlignment.Left
input.ClearTextOnFocus = true
input.ClipsDescendants = true
input.Visible = false
input.Parent = main
registerTextObject(input)

-- التبديل بين وضع عرض الشريط المتحرك ووضع إدخال الأمر
local function setTypingMode(isTyping)
	if isTyping then
		ticker.Visible = false
		tickerHolder.Visible = false
		input.Text = ""
		input.Visible = true
	else
		input.Text = ""
		input.Visible = false
		refreshTickerText()
		tickerHolder.Visible = true
		ticker.Visible = true
	end
end

main.InputBegan:Connect(function(inp)
	if inp.UserInputType == Enum.UserInputType.MouseButton1 or inp.UserInputType == Enum.UserInputType.Touch then
		if not input.Visible then
			setTypingMode(true)
			input:CaptureFocus()
		end
	end
end)

input.Focused:Connect(function()
	setTypingMode(true)
end)

input:GetPropertyChangedSignal("Text"):Connect(function()
	if input.Visible and #input.Text > 0 then
		ticker.Visible = false
		tickerHolder.Visible = false
	end
end)

input.FocusLost:Connect(function(enter)
	if enter then
		local cmd = input.Text:lower():gsub("^%s+", ""):gsub("%s+$", "")
		if cmd ~= "" then
			executeCommand(cmd)
		end
	end
	setTypingMode(false)
end)

-- ========== نافذة سوداء صغيرة لجميع الأوامر (تظهر عند كتابة cmds) ==========
local cmdsWindow = Instance.new("Frame")
cmdsWindow.Name = "AllCommandsWindow"
cmdsWindow.Size = UDim2.new(0, 320, 0, 230)
cmdsWindow.Position = UDim2.new(0.5, -160, 0.5, 34)
cmdsWindow.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
cmdsWindow.BackgroundTransparency = 0.04
cmdsWindow.BorderSizePixel = 0
cmdsWindow.Visible = false
cmdsWindow.Active = true
cmdsWindow.Draggable = true
cmdsWindow.ClipsDescendants = true
cmdsWindow.Parent = gui

table.insert(draggableObjects, cmdsWindow)

local cwCorner = Instance.new("UICorner")
cwCorner.CornerRadius = UDim.new(0, 10)
cwCorner.Parent = cmdsWindow

local cwStroke = Instance.new("UIStroke")
cwStroke.Color = Color3.fromRGB(255, 255, 255)
cwStroke.Thickness = 1.2
cwStroke.Transparency = 0.65
cwStroke.Parent = cmdsWindow

local cwScale = Instance.new("UIScale")
cwScale.Scale = 0.85
cwScale.Parent = cmdsWindow

local cwTitle = Instance.new("TextLabel")
cwTitle.Size = UDim2.new(1, -44, 0, 32)
cwTitle.Position = UDim2.new(0, 10, 0, 2)
cwTitle.BackgroundTransparency = 1
cwTitle.Text = "QAdmin - Commands"
cwTitle.TextColor3 = Color3.fromRGB(255, 255, 255)
cwTitle.Font = Enum.Font.Code
cwTitle.TextSize = 15
cwTitle.TextXAlignment = Enum.TextXAlignment.Left
cwTitle.Parent = cmdsWindow
registerTextObject(cwTitle)

addNameGlow(cwTitle, 1.8)

local cwClose = Instance.new("TextButton")
cwClose.Size = UDim2.new(0, 24, 0, 24)
cwClose.Position = UDim2.new(1, -30, 0, 6)
cwClose.BackgroundColor3 = Color3.fromRGB(180, 40, 40)
cwClose.TextColor3 = Color3.fromRGB(255, 255, 255)
cwClose.Font = Enum.Font.Code
cwClose.TextSize = 13
cwClose.Text = "X"
cwClose.Parent = cmdsWindow
registerTextObject(cwClose)

local cwCloseCorner = Instance.new("UICorner")
cwCloseCorner.CornerRadius = UDim.new(0, 6)
cwCloseCorner.Parent = cwClose

local cwScroll = Instance.new("ScrollingFrame")
cwScroll.Size = UDim2.new(1, -16, 1, -44)
cwScroll.Position = UDim2.new(0, 8, 0, 36)
cwScroll.BackgroundColor3 = Color3.fromRGB(10, 10, 10)
cwScroll.BorderSizePixel = 0
cwScroll.ScrollBarThickness = 4
cwScroll.CanvasSize = UDim2.new(0, 0, 0, 0)
cwScroll.AutomaticCanvasSize = Enum.AutomaticSize.Y
cwScroll.ClipsDescendants = true
cwScroll.Parent = cmdsWindow

local cwScrollCorner = Instance.new("UICorner")
cwScrollCorner.CornerRadius = UDim.new(0, 6)
cwScrollCorner.Parent = cwScroll

local cwGrid = Instance.new("UIGridLayout")
cwGrid.CellSize = UDim2.new(0, 94, 0, 30)
cwGrid.CellPadding = UDim2.new(0, 5, 0, 5)
cwGrid.SortOrder = Enum.SortOrder.LayoutOrder
cwGrid.Parent = cwScroll

local cwPad = Instance.new("UIPadding")
cwPad.PaddingTop = UDim.new(0, 5)
cwPad.PaddingBottom = UDim.new(0, 5)
cwPad.PaddingLeft = UDim.new(0, 5)
cwPad.PaddingRight = UDim.new(0, 5)
cwPad.Parent = cwScroll

local barOpen = true
local barAnimating = false
local cmdsWinOpen = false
local cmdsWinAnimating = false

local function toggleCommandBar(forceState)
	if barAnimating then return end
	local target = (forceState ~= nil) and forceState or (not barOpen)
	barOpen = target
	if not target then
		setTypingMode(false)
	end
	animatePanelToggle(main, mainScale, target, function(v) barAnimating = v end, 0.05)
end

local function toggleCmdsWindow(forceState)
	if cmdsWinAnimating then return end
	local target = (forceState ~= nil) and forceState or (not cmdsWinOpen)
	cmdsWinOpen = target
	animatePanelToggle(cmdsWindow, cwScale, target, function(v) cmdsWinAnimating = v end, 0.04)
end

cwClose.MouseButton1Click:Connect(function()
	toggleCmdsWindow(false)
end)

-- ========== قائمة أحداث Admin Abuse ==========
local eventMenu = Instance.new("Frame")
eventMenu.Size = UDim2.new(0, 560, 0, 420)
eventMenu.Position = UDim2.new(0.5, -280, 0.5, -210)
eventMenu.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
eventMenu.BackgroundTransparency = 0.05
eventMenu.BorderSizePixel = 0
eventMenu.Visible = false
eventMenu.Active = true
eventMenu.Draggable = true
eventMenu.ClipsDescendants = true
eventMenu.Parent = gui

table.insert(draggableObjects, eventMenu)

local evCorner = Instance.new("UICorner")
evCorner.CornerRadius = UDim.new(0, 10)
evCorner.Parent = eventMenu

local evStroke = Instance.new("UIStroke")
evStroke.Color = Color3.fromRGB(60, 60, 60)
evStroke.Thickness = 2
evStroke.Parent = eventMenu

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -48, 0, 40)
title.Position = UDim2.new(0, 12, 0, 0)
title.BackgroundTransparency = 1
title.Text = "Admin Q - Events"
title.TextColor3 = Color3.fromRGB(255, 255, 255)
title.Font = Enum.Font.Code
title.TextSize = 20
title.TextXAlignment = Enum.TextXAlignment.Left
title.Parent = eventMenu
registerTextObject(title)

addNameGlow(title, 2.0)

local closeBtn = Instance.new("TextButton")
closeBtn.Size = UDim2.new(0, 30, 0, 30)
closeBtn.Position = UDim2.new(1, -35, 0, 5)
closeBtn.BackgroundColor3 = Color3.fromRGB(180, 40, 40)
closeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
closeBtn.Text = "X"
closeBtn.Font = Enum.Font.Code
closeBtn.TextSize = 16
closeBtn.Parent = eventMenu
closeBtn.MouseButton1Click:Connect(function() eventMenu.Visible = false end)
registerTextObject(closeBtn)

local scroll = Instance.new("ScrollingFrame")
scroll.Size = UDim2.new(1, -20, 1, -100)
scroll.Position = UDim2.new(0, 10, 0, 45)
scroll.BackgroundTransparency = 1
scroll.BorderSizePixel = 0
scroll.ScrollBarThickness = 6
scroll.CanvasSize = UDim2.new(0, 0, 0, 0)
scroll.AutomaticCanvasSize = Enum.AutomaticSize.Y
scroll.ClipsDescendants = true
scroll.Parent = eventMenu

local layout = Instance.new("UIGridLayout")
layout.CellSize = UDim2.new(0, 170, 0, 40)
layout.CellPadding = UDim2.new(0, 8, 0, 8)
layout.SortOrder = Enum.SortOrder.LayoutOrder
layout.Parent = scroll

local autoBtn = Instance.new("TextButton")
autoBtn.Size = UDim2.new(1, -20, 0, 40)
autoBtn.Position = UDim2.new(0, 10, 1, -48)
autoBtn.BackgroundColor3 = Color3.fromRGB(40, 120, 200)
autoBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
autoBtn.Text = "Run All Events"
autoBtn.Font = Enum.Font.Code
autoBtn.TextSize = 16
autoBtn.Parent = eventMenu
registerTextObject(autoBtn)

local running = false

-- ========== تعريف الأحداث ==========
local events = {}

events["🔥 Burn Map"] = function()
	Lighting.Brightness = 1
	Lighting.Ambient = Color3.fromRGB(80, 20, 0)
	Lighting.FogColor = Color3.fromRGB(60, 10, 0)
	Lighting.FogEnd = 300
	for _, obj in pairs(workspace:GetDescendants()) do
		if obj:IsA("BasePart") and obj.Material ~= Enum.Material.Water then
			pcall(function()
				obj.Material = Enum.Material.CorrodedMetal
				obj.Color = Color3.fromRGB(80, 20, 0)
			end)
		end
	end
	for i = 1, 20 do
		local part = Instance.new("Part")
		part.Anchored = true; part.CanCollide = false; part.Transparency = 1
		part.Size = Vector3.new(1, 1, 1)
		part.Position = Vector3.new(math.random(-200, 200), math.random(0, 50), math.random(-200, 200))
		part.Parent = workspace
		local fire = Instance.new("Fire")
		fire.Size = 10; fire.Heat = 20; fire.Parent = part
		Debris:AddItem(part, 15)
	end
end

events["🎆 Fireworks"] = function()
	for i = 1, 30 do
		task.spawn(function()
			task.wait(math.random() * 3)
			local part = Instance.new("Part")
			part.Anchored = true; part.CanCollide = false; part.Transparency = 1
			part.Size = Vector3.new(1, 1, 1)
			part.Position = Vector3.new(math.random(-100, 100), math.random(30, 80), math.random(-100, 100))
			part.Parent = workspace
			local emitter = Instance.new("ParticleEmitter")
			emitter.Texture = "rbxassetid://241876428"
			emitter.Rate = 0; emitter.Lifetime = NumberRange.new(0.5, 1.2)
			emitter.Speed = NumberRange.new(20, 40); emitter.SpreadAngle = Vector2.new(180, 180)
			emitter.Color = ColorSequence.new(Color3.fromRGB(math.random(100, 255), math.random(100, 255), math.random(100, 255)))
			emitter.Size = NumberSequence.new(0.6)
			emitter:Emit(60); emitter.Parent = part
			local s = Instance.new("Sound")
			s.SoundId = "rbxassetid://131961136"; s.Volume = 0.6
			s.Parent = part; s:Play()
			Debris:AddItem(part, 2)
		end)
	end
end

events["🎵 Calm Music"] = function()
	local s = Instance.new("Sound")
	s.SoundId = "rbxassetid://9046995841"
	s.Volume = 0.4; s.Looped = true
	s.Parent = workspace; s:Play()
	Debris:AddItem(s, 30)
end

events["🌧️ Rain"] = function()
	for i = 1, 100 do
		local part = Instance.new("Part")
		part.Anchored = true; part.CanCollide = false; part.Transparency = 1
		part.Size = Vector3.new(1, 1, 1)
		part.Position = Vector3.new(math.random(-150, 150), math.random(50, 150), math.random(-150, 150))
		part.Parent = workspace
		local emitter = Instance.new("ParticleEmitter")
		emitter.Texture = "rbxassetid://241876428"
		emitter.Rate = 20; emitter.Lifetime = NumberRange.new(1, 2)
		emitter.Speed = NumberRange.new(30, 50); emitter.SpreadAngle = Vector2.new(0, 0)
		emitter.Color = ColorSequence.new(Color3.fromRGB(150, 200, 255))
		emitter.Size = NumberSequence.new(0.3)
		emitter.Parent = part
		Debris:AddItem(part, 10)
	end
end

events["❄️ Snow"] = function()
	Lighting.Brightness = 3
	Lighting.Ambient = Color3.fromRGB(200, 220, 255)
	Lighting.FogColor = Color3.fromRGB(220, 240, 255)
	Lighting.FogEnd = 200
	for i = 1, 80 do
		local part = Instance.new("Part")
		part.Anchored = true; part.CanCollide = false; part.Transparency = 1
		part.Size = Vector3.new(1, 1, 1)
		part.Position = Vector3.new(math.random(-150, 150), math.random(50, 150), math.random(-150, 150))
		part.Parent = workspace
		local emitter = Instance.new("ParticleEmitter")
		emitter.Texture = "rbxassetid://241876428"
		emitter.Rate = 10; emitter.Lifetime = NumberRange.new(2, 4)
		emitter.Speed = NumberRange.new(2, 5); emitter.SpreadAngle = Vector2.new(180, 180)
		emitter.Color = ColorSequence.new(Color3.fromRGB(255, 255, 255))
		emitter.Size = NumberSequence.new(0.5)
		emitter.Parent = part
		Debris:AddItem(part, 15)
	end
end

events["🌫️ Fog"] = function()
	Lighting.FogColor = Color3.fromRGB(200, 200, 200)
	Lighting.FogEnd = 50
	Lighting.FogStart = 0
end

events["🌙 Night"] = function()
	Lighting.ClockTime = 0
	Lighting.Brightness = 0.3
	Lighting.Ambient = Color3.fromRGB(30, 30, 60)
end

events["☀️ Day"] = function()
	Lighting.ClockTime = 14
	Lighting.Brightness = 3
	Lighting.Ambient = Color3.fromRGB(140, 140, 140)
end

events["⚡ Lightning"] = function()
	task.spawn(function()
		for i = 1, 10 do
			Lighting.Brightness = 10
			task.wait(0.1)
			Lighting.Brightness = 1
			task.wait(math.random() * 2)
		end
	end)
end

events["🏚️ Earthquake"] = function()
	local cam = workspace.CurrentCamera
	task.spawn(function()
		local start = tick()
		while tick() - start < 8 do
			cam.CFrame = cam.CFrame * CFrame.new(math.random(-10, 10) / 100, math.random(-10, 10) / 100, 0)
			task.wait(0.03)
		end
	end)
end

events["🌈 Random Colors"] = function()
	for _, obj in pairs(workspace:GetDescendants()) do
		if obj:IsA("BasePart") then
			pcall(function()
				obj.Color = Color3.fromRGB(math.random(0, 255), math.random(0, 255), math.random(0, 255))
			end)
		end
	end
end

events["💥 Explosions"] = function()
	for i = 1, 15 do
		task.spawn(function()
			task.wait(math.random() * 3)
			local e = Instance.new("Explosion")
			e.Position = Vector3.new(math.random(-100, 100), math.random(0, 50), math.random(-100, 100))
			e.BlastRadius = 20; e.BlastPressure = 0
			e.Parent = workspace
		end)
	end
end

events["🔄 Reverse Gravity"] = function()
	local gravity = workspace.Gravity
	workspace.Gravity = -gravity
	task.delay(6, function() workspace.Gravity = gravity end)
end

events["🐢 Slow"] = function()
	local char = LocalPlayer.Character
	if char then
		local hum = char:FindFirstChildOfClass("Humanoid")
		if hum then hum.WalkSpeed = 5; hum.JumpPower = 20 end
	end
	workspace.Gravity = 50
end

events["⚡ Fast"] = function()
	local char = LocalPlayer.Character
	if char then
		local hum = char:FindFirstChildOfClass("Humanoid")
		if hum then hum.WalkSpeed = 200; hum.JumpPower = 300 end
	end
	workspace.Gravity = 196
end

events["🌅 Rainbow Sky"] = function()
	task.spawn(function()
		local start = tick()
		while tick() - start < 10 do
			Lighting.Ambient = Color3.fromHSV((tick() % 5) / 5, 1, 1)
			task.wait(0.1)
		end
	end)
end

events["🌟 Sun Explosion"] = function()
	Lighting.Brightness = 20
	Lighting.ClockTime = 12
	task.delay(3, function() Lighting.Brightness = 2 end)
end

events["🧊 Freeze World"] = function()
	for _, plr in pairs(Players:GetPlayers()) do
		if plr.Character then
			local hum = plr.Character:FindFirstChildOfClass("Humanoid")
			if hum then hum.WalkSpeed = 0; hum.JumpPower = 0 end
		end
	end
	task.delay(5, function()
		for _, plr in pairs(Players:GetPlayers()) do
			if plr.Character then
				local hum = plr.Character:FindFirstChildOfClass("Humanoid")
				if hum then hum.WalkSpeed = 16; hum.JumpPower = 50 end
			end
		end
	end)
end

-- إنشاء أزرار الأحداث داخل قائمة الأحداث
local order = 0
for name, fn in pairs(events) do
	order = order + 1
	local btn = Instance.new("TextButton")
	btn.Size = UDim2.new(0, 170, 0, 40)
	btn.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
	btn.TextColor3 = Color3.fromRGB(255, 255, 255)
	btn.Font = Enum.Font.Code
	btn.TextSize = 14
	btn.Text = name
	btn.ClipsDescendants = true
	btn.LayoutOrder = order
	btn.Parent = scroll
	registerTextObject(btn)
	btn.MouseButton1Click:Connect(function()
		btn.BackgroundColor3 = Color3.fromRGB(0, 200, 100)
		task.delay(0.3, function() btn.BackgroundColor3 = Color3.fromRGB(30, 30, 30) end)
		pcall(fn)
	end)
end

autoBtn.MouseButton1Click:Connect(function()
	if running then return end
	running = true
	autoBtn.Text = "Running..."
	autoBtn.BackgroundColor3 = Color3.fromRGB(200, 120, 40)
	for _, fn in pairs(events) do
		if not running then break end
		pcall(fn)
		task.wait(1.5)
	end
	running = false
	autoBtn.Text = "Run All Events"
	autoBtn.BackgroundColor3 = Color3.fromRGB(40, 120, 200)
end)

-- ========== نظام الإعلانات Admin CC ==========
ccButton = Instance.new("TextButton")
ccButton.Size = UDim2.new(0, 120, 0, 40)
ccButton.Position = UDim2.new(0.5, -60, 0, 10)
ccButton.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
ccButton.TextColor3 = Color3.fromRGB(255, 255, 255)
ccButton.Font = Enum.Font.Code
ccButton.TextSize = 14
ccButton.Text = "Admin CC"
ccButton.ClipsDescendants = true
ccButton.Visible = false
ccButton.Parent = gui
registerTextObject(ccButton)

local ccMenu = Instance.new("Frame")
ccMenu.Size = UDim2.new(0, 400, 0, 120)
ccMenu.Position = UDim2.new(0.5, -200, 0.5, -60)
ccMenu.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
ccMenu.BackgroundTransparency = 0.05
ccMenu.BorderSizePixel = 0
ccMenu.Visible = false
ccMenu.Active = true
ccMenu.Draggable = true
ccMenu.ClipsDescendants = true
ccMenu.Parent = gui

table.insert(draggableObjects, ccMenu)

local ccCorner = Instance.new("UICorner")
ccCorner.CornerRadius = UDim.new(0, 10)
ccCorner.Parent = ccMenu

local ccStroke = Instance.new("UIStroke")
ccStroke.Color = Color3.fromRGB(60, 60, 60)
ccStroke.Thickness = 2
ccStroke.Parent = ccMenu

local ccTitle = Instance.new("TextLabel")
ccTitle.Size = UDim2.new(1, -20, 0, 30)
ccTitle.Position = UDim2.new(0, 10, 0, 0)
ccTitle.BackgroundTransparency = 1
ccTitle.Text = "Announcement"
ccTitle.TextColor3 = Color3.fromRGB(255, 255, 255)
ccTitle.Font = Enum.Font.Code
ccTitle.TextSize = 16
ccTitle.Parent = ccMenu
registerTextObject(ccTitle)

local ccInput = Instance.new("TextBox")
ccInput.Size = UDim2.new(1, -20, 0, 40)
ccInput.Position = UDim2.new(0, 10, 0, 35)
ccInput.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
ccInput.BackgroundTransparency = 0.2
ccInput.TextColor3 = Color3.fromRGB(255, 255, 255)
ccInput.PlaceholderText = ""
ccInput.Font = Enum.Font.Code
ccInput.TextSize = 14
ccInput.ClearTextOnFocus = true
ccInput.ClipsDescendants = true
ccInput.Parent = ccMenu
registerTextObject(ccInput)

local ccSend = Instance.new("TextButton")
ccSend.Size = UDim2.new(0, 100, 0, 30)
ccSend.Position = UDim2.new(0.5, -50, 1, -35)
ccSend.BackgroundColor3 = Color3.fromRGB(40, 120, 200)
ccSend.TextColor3 = Color3.fromRGB(255, 255, 255)
ccSend.Font = Enum.Font.Code
ccSend.TextSize = 14
ccSend.Text = "Announce"
ccSend.Parent = ccMenu
registerTextObject(ccSend)

local announceDisplay = Instance.new("TextLabel")
announceDisplay.Size = UDim2.new(0, 500, 0, 50)
announceDisplay.Position = UDim2.new(0.5, -250, 0, -60)
announceDisplay.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
announceDisplay.BackgroundTransparency = 0.3
announceDisplay.TextColor3 = Color3.fromRGB(255, 255, 255)
announceDisplay.Font = Enum.Font.Code
announceDisplay.TextSize = 20
announceDisplay.ClipsDescendants = true
announceDisplay.Text = ""
announceDisplay.Visible = false
announceDisplay.Parent = gui
registerTextObject(announceDisplay)

ccButton.MouseButton1Click:Connect(function()
	ccMenu.Visible = not ccMenu.Visible
end)

ccSend.MouseButton1Click:Connect(function()
	local msg = ccInput.Text
	if msg ~= "" then
		announceDisplay.Text = msg
		announceDisplay.Position = UDim2.new(0.5, -250, 0, -60)
		announceDisplay.Visible = true
		TweenService:Create(announceDisplay, TweenInfo.new(0.5, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {
			Position = UDim2.new(0.5, -250, 0, 20)
		}):Play()
		task.delay(3, function()
			TweenService:Create(announceDisplay, TweenInfo.new(0.5, Enum.EasingStyle.Back, Enum.EasingDirection.In), {
				Position = UDim2.new(0.5, -250, 0, -60)
			}):Play()
			task.delay(0.5, function()
				announceDisplay.Visible = false
			end)
		end)
	end
	ccInput.Text = ""
	ccMenu.Visible = false
end)

-- ========== دوال مساعدة للاعبين والواجهات المحلية ==========
local function getPlayers() return Players:GetPlayers() end

local kickedActive = false
local hiddenPlayers = {}
local trackedConnections = {}

-- مطابقة نص أو اسم مع لاعب آخر غير اللاعب المحلي
local function matchesOtherPlayer(str, plr)
	if type(str) ~= "string" or str == "" or not plr or plr == LocalPlayer then
		return false
	end
	local sLower = str:lower()
	local nameLower = plr.Name:lower()
	if sLower == nameLower or sLower:find(nameLower, 1, true) then
		return true
	end
	if plr.DisplayName and plr.DisplayName ~= "" then
		local dispLower = plr.DisplayName:lower()
		if sLower == dispLower or sLower:find(dispLower, 1, true) then
			return true
		end
	end
	local uidStr = tostring(plr.UserId)
	if uidStr ~= "" and sLower:find(uidStr, 1, true) then
		return true
	end
	return false
end

-- التحقق مما إذا كان العنصر زر خروج أو تحكم في القائمة لحمايته
local function isExitOrMenuControl(obj)
	if not obj then return false end
	local n = obj.Name:lower()
	if n:find("leave") or n:find("resume") or n:find("reset") or n:find("exit") or n:find("settings") or n:find("help") or n:find("close") then
		return true
	end
	if obj:IsA("TextButton") or obj:IsA("ImageButton") then
		local t = obj:IsA("TextButton") and obj.Text:lower() or ""
		if t:find("leave") or t:find("resume") or t:find("reset") or t:find("exit") then
			return true
		end
	end
	return false
end

-- حماية العناصر الأساسية والواجهات المهمة من الحذف المحلي
local function isProtectedRoot(obj, rootGui)
	if not obj or not obj.Parent then return true end
	if obj == gui or obj:IsDescendantOf(gui) or obj == settingsGui or obj:IsDescendantOf(settingsGui) then return true end
	if rootGui and obj == rootGui then return true end
	if obj:IsA("ScreenGui") or obj:IsA("LayerCollector") or obj:IsA("ScrollingFrame") then
		return true
	end
	if isExitOrMenuControl(obj) then
		return true
	end
	if LocalPlayer.Character and (obj == LocalPlayer.Character or obj:IsDescendantOf(LocalPlayer.Character)) then
		return true
	end
	return false
end

-- التحقق مما إذا كانت الحاوية تحتوي على بيانات اللاعب المحلي
local function containsLocalPlayer(container)
	if not container then return false end
	for _, desc in ipairs(container:GetDescendants()) do
		if (desc:IsA("TextLabel") or desc:IsA("TextButton") or desc:IsA("TextBox")) and desc.Text ~= "" then
			local tLower = desc.Text:lower()
			if tLower:find(LocalPlayer.Name:lower(), 1, true) then
				return true
			end
			if LocalPlayer.DisplayName and LocalPlayer.DisplayName ~= "" and tLower:find(LocalPlayer.DisplayName:lower(), 1, true) then
				return true
			end
		end
		if (desc:IsA("ImageLabel") or desc:IsA("ImageButton")) and desc.Image ~= "" then
			if desc.Image:find(tostring(LocalPlayer.UserId), 1, true) then
				return true
			end
		end
	end
	return false
end

local function findPlayerSlotToRemove(obj, rootGui)
	local current = obj
	local bestSlot = nil
	for _ = 1, 8 do
		if not current or isProtectedRoot(current, rootGui) then
			break
		end
		if current:IsA("GuiObject") or current:IsA("BillboardGui") or current:IsA("SurfaceGui") then
			if containsLocalPlayer(current) or isExitOrMenuControl(current) then
				break
			end
			bestSlot = current
			local parent = current.Parent
			if parent and (parent:IsA("ScrollingFrame") or parent:FindFirstChildOfClass("UIListLayout") or parent:FindFirstChildOfClass("UIGridLayout") or parent:FindFirstChildOfClass("UITableLayout") or parent:FindFirstChildOfClass("UIPageLayout")) then
				return current
			end
		end
		current = current.Parent
	end
	return bestSlot
end

local function destroyPlayerSlotForObj(obj, plr, rootGui)
	if not obj or not obj.Parent or isProtectedRoot(obj, rootGui) then
		return
	end

	local matched = false
	if (obj:IsA("TextLabel") or obj:IsA("TextButton") or obj:IsA("TextBox")) and matchesOtherPlayer(obj.Text, plr) then
		matched = true
	elseif (obj:IsA("ImageLabel") or obj:IsA("ImageButton")) and matchesOtherPlayer(obj.Image, plr) then
		matched = true
	elseif matchesOtherPlayer(obj.Name, plr) then
		matched = true
	end

	if matched then
		local slot = findPlayerSlotToRemove(obj, rootGui)
		if slot and not isProtectedRoot(slot, rootGui) and not containsLocalPlayer(slot) then
			pcall(function() slot:Destroy() end)
		elseif not isProtectedRoot(obj, rootGui) and not containsLocalPlayer(obj) then
			pcall(function() obj:Destroy() end)
		end
	elseif obj:IsA("BillboardGui") or obj:IsA("SurfaceGui") then
		for _, child in ipairs(obj:GetDescendants()) do
			if ((child:IsA("TextLabel") or child:IsA("TextButton")) and matchesOtherPlayer(child.Text, plr))
				or ((child:IsA("ImageLabel") or child:IsA("ImageButton")) and matchesOtherPlayer(child.Image, plr))
				or matchesOtherPlayer(child.Name, plr) then
				if not containsLocalPlayer(obj) then
					pcall(function() obj:Destroy() end)
				end
				break
			end
		end
	end
end

-- إخفاء شخصية لاعب آخر محلياً وتعطيل تصادمها
local function hidePlayerCharacterLocally(plr)
	if not plr or plr == LocalPlayer or not plr.Character then
		return
	end
	for _, part in ipairs(plr.Character:GetDescendants()) do
		if part:IsA("BasePart") then
			part.LocalTransparencyModifier = 1
			part.CanCollide = false
		elseif part:IsA("Decal") or part:IsA("Texture") then
			part.Transparency = 1
		elseif part:IsA("BillboardGui") or part:IsA("SurfaceGui") then
			part.Enabled = false
		end
	end
end

-- إزالة عناصر الواجهة المرتبطة بلاعب آخر محلياً
local function removeOtherPlayerSlotsFromUIs(plr)
	if not plr or plr == LocalPlayer then
		return
	end
	local pg = LocalPlayer:FindFirstChildOfClass("PlayerGui")
	if pg then
		for _, obj in ipairs(pg:GetDescendants()) do
			destroyPlayerSlotForObj(obj, plr, pg)
		end
	end
	pcall(function()
		for _, obj in ipairs(CoreGui:GetDescendants()) do
			destroyPlayerSlotForObj(obj, plr, CoreGui)
		end
	end)
end

-- تطبيق الإخفاء المحلي على جميع اللاعبين الآخرين
local function applyLocalHideAll()
	kickedActive = true
	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= LocalPlayer then
			hiddenPlayers[plr] = true
			hidePlayerCharacterLocally(plr)
			removeOtherPlayerSlotsFromUIs(plr)
		end
	end
end

if not trackedConnections.playerAdded then
	trackedConnections.playerAdded = Players.PlayerAdded:Connect(function(plr)
		if kickedActive and plr ~= LocalPlayer then
			hiddenPlayers[plr] = true
			plr.CharacterAdded:Connect(function()
				task.wait(0.1)
				if kickedActive and hiddenPlayers[plr] then
					hidePlayerCharacterLocally(plr)
				end
			end)
			removeOtherPlayerSlotsFromUIs(plr)
		end
	end)
end

local pgRef = LocalPlayer:FindFirstChildOfClass("PlayerGui")
if pgRef and not trackedConnections.pgAdded then
	trackedConnections.pgAdded = pgRef.DescendantAdded:Connect(function(desc)
		if not kickedActive then return end
		for plr in pairs(hiddenPlayers) do
			if plr and plr.Parent then
				destroyPlayerSlotForObj(desc, plr, pgRef)
			end
		end
	end)
end

-- تأثير الجسيمات والصوت عند تنفيذ kill أو explode
local function sliceEffect(plr)
	if not plr.Character then return end
	local root = plr.Character:FindFirstChild("HumanoidRootPart")
	if not root then return end
	local part = Instance.new("Part")
	part.Anchored = true; part.CanCollide = false; part.Transparency = 1
	part.Size = Vector3.new(1, 1, 1); part.CFrame = CFrame.new(root.Position)
	part.Parent = workspace
	local emitter = Instance.new("ParticleEmitter")
	emitter.Texture = "rbxassetid://241876428"
	emitter.Rate = 0; emitter.Lifetime = NumberRange.new(0.4, 0.9)
	emitter.Speed = NumberRange.new(15, 30); emitter.SpreadAngle = Vector2.new(180, 180)
	emitter.Color = ColorSequence.new(Color3.fromRGB(180, 0, 0))
	emitter.Size = NumberSequence.new(0.6)
	emitter:Emit(80); emitter.Parent = part
	Debris:AddItem(part, 1)
	local s = Instance.new("Sound")
	s.SoundId = "rbxassetid://131961136"; s.Volume = 1
	s.Parent = workspace; s:Play(); Debris:AddItem(s, 2)
end

-- اهتزاز خفيف للكاميرا
local function shakeCamera()
	local cam = workspace.CurrentCamera
	local orig = cam.CFrame
	for i = 1, 10 do
		cam.CFrame = orig * CFrame.new(math.random(-6, 6) / 100, math.random(-6, 6) / 100, 0)
		task.wait(0.02)
	end
	cam.CFrame = orig
end

-- ========== نظام الطيران Fly ==========
local flying = false
local flyConn = nil
local flyBV = nil
local flyBG = nil

local function startFly()
	local char = LocalPlayer.Character
	if not char then return end
	local root = char:FindFirstChild("HumanoidRootPart")
	if not root then return end
	flying = true

	flyBV = Instance.new("BodyVelocity")
	flyBV.MaxForce = Vector3.new(1e5, 1e5, 1e5)
	flyBV.Velocity = Vector3.zero
	flyBV.Parent = root

	flyBG = Instance.new("BodyGyro")
	flyBG.MaxTorque = Vector3.new(1e5, 1e5, 1e5)
	flyBG.P = 1000
	flyBG.Parent = root

	flyConn = RunService.Heartbeat:Connect(function()
		if not root or not root.Parent then
			if flyConn then flyConn:Disconnect() end
			flying = false
			return
		end
		local camCF = Camera.CFrame
		flyBV.Velocity = camCF.LookVector * 50
		flyBG.CFrame = camCF
	end)
end

local function stopFly()
	flying = false
	if flyConn then flyConn:Disconnect() flyConn = nil end
	if flyBV then flyBV:Destroy() flyBV = nil end
	if flyBG then flyBG:Destroy() flyBG = nil end
end

-- ========== نظام اختراق الجدران Noclip ==========
local noclipping = false
local noclipConn = nil
local savedPartCollide = {}

local function setCharacterNoclip(char, enabled)
	if not char then return end
	for _, part in ipairs(char:GetDescendants()) do
		if part:IsA("BasePart") then
			if enabled then
				if savedPartCollide[part] == nil then
					savedPartCollide[part] = part.CanCollide
				end
				part.CanCollide = false
			else
				if savedPartCollide[part] ~= nil then
					part.CanCollide = savedPartCollide[part]
				end
			end
		end
	end
end

local function startNoclip()
	if noclipping then return end
	noclipping = true
	setCharacterNoclip(LocalPlayer.Character, true)

	if noclipConn then
		noclipConn:Disconnect()
		noclipConn = nil
	end

	noclipConn = RunService.Stepped:Connect(function()
		if not noclipping then return end
		setCharacterNoclip(LocalPlayer.Character, true)
	end)
end

local function stopNoclip()
	noclipping = false
	if noclipConn then
		noclipConn:Disconnect()
		noclipConn = nil
	end
	setCharacterNoclip(LocalPlayer.Character, false)
	savedPartCollide = {}
end

LocalPlayer.CharacterAdded:Connect(function(newChar)
	if noclipping then
		savedPartCollide = {}
		task.wait(0.1)
		setCharacterNoclip(newChar, true)
	end
end)

-- ========== جدول الأوامر المتاحة ==========
local commands = {}

commands["kill all"] = function()
	shakeCamera()
	for _, plr in pairs(getPlayers()) do
		if plr ~= LocalPlayer then
			sliceEffect(plr)
			hiddenPlayers[plr] = true
			hidePlayerCharacterLocally(plr)
			removeOtherPlayerSlotsFromUIs(plr)
		end
	end
end
commands["kill"] = commands["kill all"]

commands["kick all"] = function()
	applyLocalHideAll()
end

commands["tp all"] = function()
	if not LocalPlayer.Character then return end
	local myRoot = LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
	if not myRoot then return end
	for _, plr in pairs(getPlayers()) do
		if plr ~= LocalPlayer and plr.Character then
			local root = plr.Character:FindFirstChild("HumanoidRootPart")
			if root then
				local cf = myRoot.CFrame * CFrame.new(math.random(-5, 5), 0, math.random(-8, -4))
				local conn; local t = tick()
				conn = RunService.Heartbeat:Connect(function()
					if not root.Parent or tick() - t > 1.5 then conn:Disconnect() return end
					root.CFrame = cf
				end)
			end
		end
	end
end
commands["bring all"] = commands["tp all"]

commands["freeze all"] = function()
	for _, plr in pairs(getPlayers()) do
		if plr ~= LocalPlayer and plr.Character then
			local root = plr.Character:FindFirstChild("HumanoidRootPart")
			if root then
				local cf = root.CFrame
				local conn
				conn = RunService.Heartbeat:Connect(function()
					if not root.Parent then conn:Disconnect() return end
					root.CFrame = cf
				end)
				task.delay(5, function() if conn then conn:Disconnect() end end)
			end
		end
	end
end

commands["explode all"] = function()
	shakeCamera()
	for _, plr in pairs(getPlayers()) do
		if plr ~= LocalPlayer then sliceEffect(plr) end
	end
end

commands["admin abuse"] = function()
	eventMenu.Visible = not eventMenu.Visible
end

commands["admin cc"] = function()
	ccButton.Visible = not ccButton.Visible
	if ccButton.Visible then
		ccButton.Text = "Admin CC"
		ccButton.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
	end
end

commands["cmds"] = function()
	toggleCmdsWindow()
end

commands["settings"] = function()
	toggleSettingsWindow()
end

commands["unban all"] = function()
	kickedActive = false
	for plr in pairs(hiddenPlayers) do
		if plr and plr.Character then
			for _, part in ipairs(plr.Character:GetDescendants()) do
				if part:IsA("BasePart") then
					part.LocalTransparencyModifier = 0
				elseif part:IsA("Decal") or part:IsA("Texture") then
					part.Transparency = 0
				end
			end
		end
	end
	hiddenPlayers = {}
end

commands["fly"] = function()
	if flying then
		stopFly()
	else
		startFly()
	end
end

commands["noclip"] = function()
	if noclipping then
		stopNoclip()
	else
		startNoclip()
	end
end

-- ========== أداة btools المحلية ==========
local btoolsInputConn = nil

local function dropPlayersStandingOnPart(part)
	if not part or not part:IsA("BasePart") then return end
	local topY = part.Position.Y + (part.Size.Y * 0.5)
	for _, plr in pairs(Players:GetPlayers()) do
		if plr ~= LocalPlayer and plr.Character then
			local root = plr.Character:FindFirstChild("HumanoidRootPart")
			local hum = plr.Character:FindFirstChildOfClass("Humanoid")
			if root then
				local dx = math.abs(root.Position.X - part.Position.X)
				local dz = math.abs(root.Position.Z - part.Position.Z)
				local halfX = (part.Size.X * 0.5) + 2.5
				local halfZ = (part.Size.Z * 0.5) + 2.5
				local dy = root.Position.Y - topY
				if dx <= halfX and dz <= halfZ and dy >= -4 and dy <= 10 then
					if hum then
						hum.Sit = false
						hum.Jump = true
						hum:ChangeState(Enum.HumanoidStateType.Freefall)
					end
					pcall(function()
						root.AssemblyLinearVelocity = Vector3.new(0, -45, 0)
						root.CFrame = root.CFrame - Vector3.new(0, math.max(1.5, part.Size.Y + 0.5), 0)
					end)
				end
			end
		end
	end
end

commands["btools"] = function()
	local backpack = LocalPlayer:FindFirstChildOfClass("Backpack")
	if not backpack then return end

	for _, item in ipairs(backpack:GetChildren()) do
		if item:IsA("Tool") and (item.Name == "btools" or item.Name == "Delete" or item.Name == "Map Eraser") then
			item:Destroy()
		end
	end
	if LocalPlayer.Character then
		for _, item in ipairs(LocalPlayer.Character:GetChildren()) do
			if item:IsA("Tool") and (item.Name == "btools" or item.Name == "Delete" or item.Name == "Map Eraser") then
				item:Destroy()
			end
		end
	end

	local btoolsTool = Instance.new("Tool")
	btoolsTool.Name = "btools"
	btoolsTool.RequiresHandle = false
	btoolsTool.CanBeDropped = false
	btoolsTool.TextureId = "rbxassetid://131887145641307"
	btoolsTool.Parent = backpack

	local equipped = false
	btoolsTool.Equipped:Connect(function() equipped = true end)
	btoolsTool.Unequipped:Connect(function() equipped = false end)

	if btoolsInputConn then
		btoolsInputConn:Disconnect()
		btoolsInputConn = nil
	end

	btoolsInputConn = UIS.InputBegan:Connect(function(inp, gp)
		if gp or not equipped then return end
		if inp.UserInputType == Enum.UserInputType.MouseButton1 or inp.UserInputType == Enum.UserInputType.Touch then
			local mousePos = UIS:GetMouseLocation()
			local ray = Camera:ViewportPointToRay(mousePos.X, mousePos.Y)
			local params = RaycastParams.new()
			params.FilterType = Enum.RaycastFilterType.Exclude
			params.FilterDescendantsInstances = { LocalPlayer.Character }
			local result = workspace:Raycast(ray.Origin, ray.Direction * 1000, params)
			if result and result.Instance then
				local target = result.Instance
				if target and target:IsA("BasePart") and not target:IsDescendantOf(LocalPlayer.Character) then
					dropPlayersStandingOnPart(target)
					target.LocalTransparencyModifier = 1
					target.CanCollide = false

					local pg = LocalPlayer:FindFirstChildOfClass("PlayerGui")
					if pg then
						local msg = Instance.new("TextLabel")
						msg.Size = UDim2.new(0, 200, 0, 30)
						msg.Position = UDim2.new(0.5, -100, 0, 20)
						msg.BackgroundColor3 = Color3.fromRGB(180, 40, 40)
						msg.TextColor3 = Color3.fromRGB(255, 255, 255)
						msg.Font = Enum.Font.Code
						msg.TextSize = 14
						msg.Text = "Deleted (local)"
						msg.Parent = pg
						registerTextObject(msg)
						Debris:AddItem(msg, 1)
					end
				end
			end
		end
	end)
end

-- تعبئة نافذة جميع الأوامر تلقائياً من جدول commands
local function populateCommandsWindow()
	commandButtonsList = {}
	for _, child in ipairs(cwScroll:GetChildren()) do
		if child:IsA("TextButton") then
			child:Destroy()
		end
	end

	local sortedNames = {}
	for cmdName in pairs(commands) do
		table.insert(sortedNames, cmdName)
	end
	table.sort(sortedNames)

	for i, cmdName in ipairs(sortedNames) do
		local cBtn = Instance.new("TextButton")
		cBtn.Size = UDim2.new(0, 94, 0, 30)
		cBtn.BackgroundColor3 = Color3.fromRGB(28, 28, 30)
		cBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
		cBtn.Font = Enum.Font.Code
		cBtn.TextSize = 12
		cBtn.Text = cmdName
		cBtn.ClipsDescendants = true
		cBtn.LayoutOrder = i
		cBtn.Parent = cwScroll
		registerTextObject(cBtn)
		table.insert(commandButtonsList, cBtn)

		local cCorner = Instance.new("UICorner")
		cCorner.CornerRadius = UDim.new(0, 6)
		cCorner.Parent = cBtn

		cBtn.MouseButton1Click:Connect(function()
			if not barOpen then
				toggleCommandBar(true)
			end
			setTypingMode(true)
			input.Text = cmdName
			input:CaptureFocus()
		end)
	end
end

populateCommandsWindow()

-- ========== تنفيذ الأوامر ==========
function executeCommand(cmd)
	local clean = cmd:lower():gsub("^%s+", ""):gsub("%s+$", "")
	if commands[clean] then
		commands[clean]()
	else
		commands[clean] = function()
			local s = Instance.new("Sound")
			s.SoundId = "rbxassetid://131961136"; s.Volume = 0.5
			s.Parent = workspace; s:Play(); Debris:AddItem(s, 1)
		end
		commands[clean]()
	end
	refreshTickerText()
end

-- ========== مراقبة الدردشة للأوامر المسبوقة بـ ";" ==========
local function hookChat()
	local chatGui = LocalPlayer.PlayerGui:FindFirstChild("Chat")
	if not chatGui then return end
	chatGui.DescendantAdded:Connect(function(obj)
		if obj:IsA("TextLabel") then
			local text = obj.Text
			if text and text:sub(1, 1) == ";" then
				local cmd = text:sub(2):lower():gsub("^%s+", ""):gsub("%s+$", "")
				if cmd ~= "" then
					executeCommand(cmd)
				end
			end
		end
	end)
end
task.spawn(function()
	local chatGui = LocalPlayer.PlayerGui:WaitForChild("Chat", 5)
	if chatGui then
		hookChat()
	end
end)

-- ========== زخرفة رسائل الدردشة للاعب المحلي ==========
local function decorateChat()
	local chatGui = LocalPlayer.PlayerGui:FindFirstChild("Chat")
	if not chatGui then return end
	for _, msg in pairs(chatGui:GetDescendants()) do
		if msg:IsA("TextLabel") and msg.Text:find(LocalPlayer.Name) and not msg:GetAttribute("Decorated") then
			msg:SetAttribute("Decorated", true)
			local prefix = Instance.new("TextLabel")
			prefix.Text = "[script admin] "
			prefix.TextColor3 = Color3.fromRGB(0, 0, 0)
			prefix.BackgroundTransparency = 1
			prefix.Font = Enum.Font.Code
			prefix.TextSize = msg.TextSize
			prefix.Size = UDim2.new(0, 0, 0, 0)
			prefix.AutomaticSize = Enum.AutomaticSize.X
			prefix.Parent = msg.Parent
		end
	end
end
task.spawn(function()
	local chatGui = LocalPlayer.PlayerGui:WaitForChild("Chat", 5)
	if chatGui then
		chatGui.DescendantAdded:Connect(function() task.wait(0.1); decorateChat() end)
		task.wait(1); decorateChat()
	end
end)
