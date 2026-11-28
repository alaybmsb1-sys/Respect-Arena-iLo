--[[ DELTA HUB v33 : iLo Edition - Restore Night Sky, Smooth Max Performance & Clean Hit/Death Details ]]
local Players = game:GetService("Players")
local UserInput = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")
local Lighting = game:GetService("Lighting")

local LocalPlayer = Players.LocalPlayer or Players:GetPropertyChangedSignal("LocalPlayer"):Wait() and Players.LocalPlayer
local Camera = workspace.CurrentCamera

local CREATOR_NAME = "iLo"
local TIKTOK_HANDLE = "@1ksaa6"
local TIKTOK_URL = "https://www.tiktok.com/@1ksaa6?_r=1&_t=ZS-9BmJFC6ryRL"

local function safeParent()
	if type(gethui) == "function" then
		local ok, hui = pcall(gethui)
		if ok and hui then return hui end
	end
	local ok, cg = pcall(function() return game:GetService("CoreGui") end)
	if ok and cg then return cg end
	return LocalPlayer:WaitForChild("PlayerGui")
end

local parent = safeParent()
for _, c in ipairs(parent:GetChildren()) do
	if c.Name == "DeltaHubGui" then
		pcall(function() c:Destroy() end)
	end
end

local gui = Instance.new("ScreenGui")
gui.Name = "DeltaHubGui"
gui.ResetOnSpawn = false
gui.IgnoreGuiInset = true
gui.DisplayOrder = 999
pcall(function() gui.Parent = parent end)
if not gui.Parent then
	gui.Parent = LocalPlayer:WaitForChild("PlayerGui")
end

local C = {
	Bg = Color3.fromRGB(10, 14, 24),
	Panel = Color3.fromRGB(17, 23, 38),
	PanelAlt = Color3.fromRGB(24, 33, 52),
	Card = Color3.fromRGB(30, 41, 64),
	Stroke = Color3.fromRGB(72, 95, 140),
	Text = Color3.fromRGB(255, 255, 255),
	TextDim = Color3.fromRGB(192, 206, 232),
	Primary = Color3.fromRGB(56, 255, 184),
	PrimaryDim = Color3.fromRGB(22, 138, 102),
	Secondary = Color3.fromRGB(54, 210, 255),
	CoverRed = Color3.fromRGB(255, 58, 78),
	TikTok = Color3.fromRGB(255, 48, 96),
	BgDarker = Color3.fromRGB(6, 9, 16)
}

local FontBold = Enum.Font.GothamBold
local FontMed = Enum.Font.GothamMedium

local function new(cls, props, par)
	local i = Instance.new(cls)
	for k, v in pairs(props or {}) do
		i[k] = v
	end
	if par then i.Parent = par end
	return i
end

local function corner(i, r)
	new("UICorner", { CornerRadius = r or UDim.new(0, 8) }, i)
end

local function stroke(i, c, t, tr)
	new("UIStroke", {
		Color = c or C.Stroke,
		Thickness = t or 1.2,
		Transparency = tr or 0,
		ApplyStrokeMode = Enum.ApplyStrokeMode.Border
	}, i)
end

local function depth3D(i, topColor, bottomColor, angle)
	new("UIGradient", {
		Color = ColorSequence.new({
			ColorSequenceKeypoint.new(0, topColor or Color3.fromRGB(255, 255, 255)),
			ColorSequenceKeypoint.new(1, bottomColor or Color3.fromRGB(175, 188, 212))
		}),
		Rotation = angle or 90
	}, i)
end

local function tween(i, t, p, style, dir)
	pcall(function()
		TweenService:Create(
			i,
			TweenInfo.new(t or 0.16, style or Enum.EasingStyle.Quad, dir or Enum.EasingDirection.Out),
			p
		):Play()
	end)
end

local function label(p)
	return new("TextLabel", {
		BackgroundTransparency = 1,
		Font = p.Font or FontBold,
		Text = p.Text or "",
		TextColor3 = p.Color or C.Text,
		TextSize = p.Size or 14,
		TextXAlignment = p.XAlign or Enum.TextXAlignment.Left,
		TextYAlignment = p.YAlign or Enum.TextYAlignment.Center,
		TextWrapped = p.Wrapped or false,
		RichText = p.Rich or false,
		Size = p.SizeUDim2 or UDim.new(1, 0, 0, 20),
		Position = p.Position or UDim.new(0, 0, 0, 0)
	}, p.Parent)
end

local function copyTikTokLink()
	local clipboardFuncs = {
		setclipboard,
		toclipboard,
		set_clipboard,
		Clipboard and Clipboard.set
	}
	for _, fn in ipairs(clipboardFuncs) do
		if type(fn) == "function" then
			local ok = pcall(fn, TIKTOK_URL)
			if ok then return true end
		end
	end
	return false
end

local function openTikTokLink()
	local openFuncs = {
		openurl,
		OpenUrl,
		open_url
	}
	for _, fn in ipairs(openFuncs) do
		if type(fn) == "function" then
			local ok, res = pcall(fn, TIKTOK_URL)
			if ok and res ~= false then
				return true
			end
		end
	end
	copyTikTokLink()
	return false
end

local toast = new("Frame", {
	BackgroundColor3 = C.PanelAlt,
	BorderSizePixel = 0,
	Size = UDim2.new(0, 326, 0, 38),
	Position = UDim2.new(0.5, -163, 0, 14),
	ZIndex = 240,
	Visible = false
}, gui)
corner(toast, UDim.new(0, 8))
stroke(toast, C.Primary, 1.5)
depth3D(toast, Color3.fromRGB(255, 255, 255), Color3.fromRGB(190, 205, 230), 90)

local toastLbl = label({
	Parent = toast,
	Text = "",
	Font = FontBold,
	Size = 12.5,
	Color = C.Text,
	XAlign = Enum.TextXAlignment.Center,
	SizeUDim2 = UDim2.new(1, -14, 1, 0),
	Position = UDim2.new(0, 7, 0, 0)
})
toastLbl.ZIndex = 241

local toastToken = 0
local function notify(msg, accentColor)
	if not msg or msg == "" then return end
	toastToken += 1
	local currentToken = toastToken
	toastLbl.Text = msg
	toastLbl.TextColor3 = accentColor or C.Primary
	toast.Visible = true
	task.delay(2.5, function()
		if currentToken == toastToken and toast and toast.Parent then
			toast.Visible = false
		end
	end)
end

local introClosed = false
local root = nil

local introScreen = new("Frame", {
	Name = "DeltaIntroScreen",
	BackgroundColor3 = C.BgDarker,
	BackgroundTransparency = 0,
	BorderSizePixel = 0,
	Size = UDim2.new(1, 0, 1, 0),
	Position = UDim2.new(0, 0, 0, 0),
	ZIndex = 180,
	Visible = true
}, gui)

local simpleBox = new("Frame", {
	BackgroundColor3 = C.Panel,
	BorderSizePixel = 0,
	Size = UDim2.new(0, 316, 0, 186),
	AnchorPoint = Vector2.new(0.5, 0.5),
	Position = UDim2.new(0.5, 0, 0.5, 0),
	ZIndex = 181
}, introScreen)
corner(simpleBox, UDim.new(0, 14))
stroke(simpleBox, C.Primary, 1.6)
depth3D(simpleBox, Color3.fromRGB(255, 255, 255), Color3.fromRGB(185, 200, 225), 90)

local simpleLogo = label({
	Parent = simpleBox,
	Text = "▲",
	Font = FontBold,
	Size = 36,
	Color = C.Primary,
	XAlign = Enum.TextXAlignment.Center,
	SizeUDim2 = UDim2.new(1, 0, 0, 42),
	Position = UDim2.new(0, 0, 0, 14)
})
simpleLogo.ZIndex = 182

local simpleTitle = label({
	Parent = simpleBox,
	Text = "دلتا هب برو · " .. CREATOR_NAME,
	Font = FontBold,
	Size = 18.5,
	Color = C.Text,
	XAlign = Enum.TextXAlignment.Center,
	SizeUDim2 = UDim2.new(1, -20, 0, 24),
	Position = UDim2.new(0, 10, 0, 58)
})
simpleTitle.ZIndex = 182

local simpleWelcome = label({
	Parent = simpleBox,
	Text = "أهلاً بك يا " .. LocalPlayer.DisplayName,
	Font = FontBold,
	Size = 13,
	Color = C.Secondary,
	XAlign = Enum.TextXAlignment.Center,
	SizeUDim2 = UDim2.new(1, -20, 0, 20),
	Position = UDim2.new(0, 10, 0, 84)
})
simpleWelcome.ZIndex = 182

local simpleBarBg = new("Frame", {
	BackgroundColor3 = C.Card,
	BorderSizePixel = 0,
	Size = UDim2.new(1, -44, 0, 8),
	Position = UDim2.new(0, 22, 0, 116),
	ZIndex = 182
}, simpleBox)
corner(simpleBarBg, UDim.new(1, 0))

local simpleBarFill = new("Frame", {
	BackgroundColor3 = C.Primary,
	BorderSizePixel = 0,
	Size = UDim2.new(0.25, 0, 1, 0),
	ZIndex = 183
}, simpleBarBg)
corner(simpleBarFill, UDim.new(1, 0))

local skipBtn = new("TextButton", {
	AutoButtonColor = false,
	BackgroundColor3 = C.Card,
	BorderSizePixel = 0,
	Font = FontBold,
	Text = "تخطي ⏭",
	TextColor3 = C.Primary,
	TextSize = 12,
	Size = UDim2.new(0, 96, 0, 28),
	AnchorPoint = Vector2.new(0.5, 0),
	Position = UDim2.new(0.5, 0, 1, -37),
	ZIndex = 183
}, simpleBox)
corner(skipBtn, UDim.new(0, 6))
stroke(skipBtn, C.Primary, 1.2)
depth3D(skipBtn, Color3.fromRGB(255, 255, 255), Color3.fromRGB(185, 200, 225), 90)

local cleanupAllEffects = nil

local function openMainMenu()
	if introClosed then return end
	introClosed = true
	if introScreen and introScreen.Parent then
		pcall(function() introScreen:Destroy() end)
	end
	if root and root.Parent then
		root.Visible = true
	end
	notify("أهلاً بك في سكربت " .. CREATOR_NAME, C.Primary)
end

skipBtn.MouseButton1Click:Connect(openMainMenu)

local W, H = 528, 442
root = new("Frame", {
	BackgroundTransparency = 1,
	Size = UDim2.new(0, W, 0, H),
	Position = UDim2.new(0.5, -W / 2, 0.5, -H / 2),
	Visible = false,
	ZIndex = 5
}, gui)

local panel = new("Frame", {
	BackgroundColor3 = C.Bg,
	BackgroundTransparency = 0,
	BorderSizePixel = 0,
	Size = UDim2.new(1, 0, 1, 0)
}, root)
corner(panel, UDim.new(0, 12))
stroke(panel, C.Stroke, 1.6)
depth3D(panel, Color3.fromRGB(255, 255, 255), Color3.fromRGB(205, 215, 235), 90)

local header = new("Frame", {
	BackgroundColor3 = C.Panel,
	BorderSizePixel = 0,
	Size = UDim2.new(1, 0, 0, 44)
}, panel)
corner(header, UDim.new(0, 12))
depth3D(header, Color3.fromRGB(255, 255, 255), Color3.fromRGB(180, 195, 220), 90)
new("Frame", {
	BackgroundColor3 = C.Primary,
	BorderSizePixel = 0,
	Size = UDim2.new(1, 0, 0, 2),
	Position = UDim2.new(0, 0, 1, -2)
}, header)

label({
	Parent = header,
	Text = "▲",
	Font = FontBold,
	Size = 19,
	Color = C.Primary,
	SizeUDim2 = UDim2.new(0, 24, 0, 24),
	Position = UDim2.new(0, 12, 0.5, -12)
})

label({
	Parent = header,
	Text = "دلتا هب برو  ·  " .. CREATOR_NAME,
	Font = FontBold,
	Size = 15.5,
	Color = C.Text,
	SizeUDim2 = UDim2.new(1, -140, 1, 0),
	Position = UDim2.new(0, 40, 0, 0)
})

local minBtn = new("TextButton", {
	AutoButtonColor = false,
	BackgroundColor3 = C.Card,
	BorderSizePixel = 0,
	Font = FontBold,
	Text = "—",
	TextColor3 = C.Secondary,
	TextSize = 15,
	Size = UDim2.new(0, 26, 0, 26),
	Position = UDim2.new(1, -64, 0.5, -13)
}, header)
corner(minBtn, UDim.new(1, 0))
stroke(minBtn, C.Secondary, 1.2)
depth3D(minBtn, Color3.fromRGB(255, 255, 255), Color3.fromRGB(185, 200, 225), 90)

local closeBtn = new("TextButton", {
	AutoButtonColor = false,
	BackgroundColor3 = C.Card,
	BorderSizePixel = 0,
	Font = FontBold,
	Text = "✕",
	TextColor3 = C.TikTok,
	TextSize = 15,
	Size = UDim2.new(0, 26, 0, 26),
	Position = UDim2.new(1, -34, 0.5, -13)
}, header)
corner(closeBtn, UDim.new(1, 0))
stroke(closeBtn, C.TikTok, 1.2)
depth3D(closeBtn, Color3.fromRGB(255, 255, 255), Color3.fromRGB(185, 200, 225), 90)

local sidebar = new("Frame", {
	BackgroundColor3 = C.Panel,
	BorderSizePixel = 0,
	Size = UDim2.new(0, 132, 1, -102),
	Position = UDim2.new(0, 9, 0, 52)
}, panel)
corner(sidebar, UDim.new(0, 8))
stroke(sidebar, C.Stroke, 1.3)
depth3D(sidebar, Color3.fromRGB(255, 255, 255), Color3.fromRGB(190, 202, 225), 90)

label({
	Parent = sidebar,
	Text = "الأقسام",
	Font = FontBold,
	Size = 13,
	Color = C.Secondary,
	SizeUDim2 = UDim2.new(1, -14, 0, 22),
	Position = UDim2.new(0, 10, 0, 5)
})

local tabHolder = new("ScrollingFrame", {
	BackgroundTransparency = 1,
	BorderSizePixel = 0,
	CanvasSize = UDim2.new(0, 0, 0, 0),
	ScrollBarThickness = 2,
	ScrollBarImageColor3 = C.Secondary,
	Size = UDim2.new(1, -12, 1, -34),
	Position = UDim2.new(0, 6, 0, 28)
}, sidebar)
local tabLayout = new("UIListLayout", { SortOrder = Enum.SortOrder.LayoutOrder, Padding = UDim.new(0, 7), Parent = tabHolder })
tabLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
	tabHolder.CanvasSize = UDim2.new(0, 0, 0, tabLayout.AbsoluteContentSize.Y + 10)
end)

local content = new("Frame", {
	BackgroundColor3 = C.Panel,
	BorderSizePixel = 0,
	Size = UDim2.new(1, -156, 1, -102),
	Position = UDim2.new(0, 147, 0, 52),
	ClipsDescendants = true
}, panel)
corner(content, UDim.new(0, 8))
stroke(content, C.Stroke, 1.3)
depth3D(content, Color3.fromRGB(255, 255, 255), Color3.fromRGB(195, 208, 230), 90)

local scrollBarNav = new("Frame", {
	BackgroundColor3 = C.BgDarker,
	BackgroundTransparency = 0,
	BorderSizePixel = 0,
	Size = UDim2.new(1, -12, 0, 32),
	Position = UDim2.new(0, 6, 1, -38),
	ZIndex = 15
}, content)
corner(scrollBarNav, UDim.new(0, 6))
stroke(scrollBarNav, C.Stroke, 1.1)

local upBtn = new("TextButton", {
	AutoButtonColor = false,
	BackgroundColor3 = C.Card,
	BorderSizePixel = 0,
	Font = FontBold,
	Text = "▲  صعود",
	TextColor3 = C.Primary,
	TextSize = 12,
	Size = UDim2.new(0.48, -3, 1, -6),
	Position = UDim2.new(0, 3, 0, 3),
	ZIndex = 16
}, scrollBarNav)
corner(upBtn, UDim.new(0, 5))
stroke(upBtn, C.Primary, 1.1)
depth3D(upBtn, Color3.fromRGB(255, 255, 255), Color3.fromRGB(185, 200, 225), 90)

local downBtn = new("TextButton", {
	AutoButtonColor = false,
	BackgroundColor3 = C.Card,
	BorderSizePixel = 0,
	Font = FontBold,
	Text = "▼  نزول",
	TextColor3 = C.Secondary,
	TextSize = 12,
	Size = UDim2.new(0.48, -3, 1, -6),
	Position = UDim2.new(0.52, 0, 0, 3),
	ZIndex = 16
}, scrollBarNav)
corner(downBtn, UDim.new(0, 5))
stroke(downBtn, C.Secondary, 1.1)
depth3D(downBtn, Color3.fromRGB(255, 255, 255), Color3.fromRGB(185, 200, 225), 90)

local footer = new("Frame", {
	BackgroundColor3 = C.BgDarker,
	BorderSizePixel = 0,
	Size = UDim2.new(1, 0, 0, 42),
	Position = UDim2.new(0, 0, 1, -42)
}, panel)
corner(footer, UDim.new(0, 12))
new("Frame", {
	BackgroundColor3 = C.BgDarker,
	BorderSizePixel = 0,
	Size = UDim2.new(1, 0, 0, 12),
	Position = UDim2.new(0, 0, 0, 0)
}, footer)

label({
	Parent = footer,
	Text = "حقوق " .. CREATOR_NAME .. " محفوظة",
	Font = FontBold,
	Size = 12.5,
	Color = C.Primary,
	XAlign = Enum.TextXAlignment.Center,
	SizeUDim2 = UDim2.new(1, 0, 0, 16),
	Position = UDim2.new(0, 0, 0, 6)
})

label({
	Parent = footer,
	Text = "تيك توك: " .. TIKTOK_HANDLE,
	Font = FontBold,
	Size = 11.5,
	Color = C.Secondary,
	XAlign = Enum.TextXAlignment.Center,
	SizeUDim2 = UDim2.new(1, 0, 0, 14),
	Position = UDim2.new(0, 0, 0, 22)
})

local pages = {}
local tabs = {}
local currentPageName = "Player"

local function getActivePage()
	return pages[currentPageName]
end

local function scrollActivePageBy(deltaY)
	local p = getActivePage()
	if not p then return end
	local maxY = math.max(0, p.CanvasSize.Y.Offset - p.AbsoluteSize.Y)
	local targetY = math.clamp(p.CanvasPosition.Y + deltaY, 0, maxY)
	p.CanvasPosition = Vector2.new(0, targetY)
end

upBtn.MouseButton1Click:Connect(function()
	scrollActivePageBy(-115)
end)

downBtn.MouseButton1Click:Connect(function()
	scrollActivePageBy(115)
end)

local function switchPage(name)
	currentPageName = name
	for k, p in pairs(pages) do
		p.Visible = (k == name)
	end
	for k, b in pairs(tabs) do
		local active = (k == name)
		b.BackgroundColor3 = active and C.PrimaryDim or C.Card
		b.TextColor3 = active and C.Text or C.TextDim
	end
end

local function createPage(name)
	local f = new("ScrollingFrame", {
		BackgroundTransparency = 1,
		BorderSizePixel = 0,
		CanvasSize = UDim2.new(0, 0, 0, 0),
		Size = UDim2.new(1, -12, 1, -50),
		Position = UDim2.new(0, 6, 0, 6),
		ScrollBarThickness = 3,
		ScrollBarImageColor3 = C.Primary,
		ClipsDescendants = true,
		Visible = false
	}, content)
	local l = new("UIListLayout", {
		SortOrder = Enum.SortOrder.LayoutOrder,
		Padding = UDim.new(0, 8),
		Parent = f
	})
	l:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
		f.CanvasSize = UDim2.new(0, 0, 0, l.AbsoluteContentSize.Y + 14)
	end)
	pages[name] = f
	return f
end

local function createTab(text, targetPage, order)
	local b = new("TextButton", {
		AutoButtonColor = false,
		BackgroundColor3 = C.Card,
		BorderSizePixel = 0,
		Font = FontBold,
		Text = text,
		TextColor3 = C.TextDim,
		TextSize = 13,
		Size = UDim2.new(1, 0, 0, 35),
		LayoutOrder = order or 1
	}, tabHolder)
	corner(b, UDim.new(0, 6))
	stroke(b, C.Stroke, 1.15)
	depth3D(b, Color3.fromRGB(255, 255, 255), Color3.fromRGB(185, 200, 225), 90)
	tabs[targetPage] = b
	b.MouseButton1Click:Connect(function()
		switchPage(targetPage)
	end)
	return b
end

local badge = new("TextButton", {
	AutoButtonColor = false,
	BackgroundColor3 = C.Panel,
	BackgroundTransparency = 0,
	BorderSizePixel = 0,
	Font = FontBold,
	Text = "▲  " .. CREATOR_NAME,
	TextColor3 = C.Primary,
	TextSize = 12.5,
	Size = UDim2.new(0, 100, 0, 28),
	Position = UDim2.new(1, -118, 0, 20),
	Visible = false,
	ZIndex = 20
}, gui)
corner(badge, UDim.new(0, 6))
stroke(badge, C.Primary, 1.3)
depth3D(badge, Color3.fromRGB(255, 255, 255), Color3.fromRGB(185, 200, 225), 90)

do
	local dragging, dragStart, startPos = false, nil, nil
	header.InputBegan:Connect(function(inp)
		if inp.UserInputType == Enum.UserInputType.MouseButton1 or inp.UserInputType == Enum.UserInputType.Touch then
			dragging = true
			dragStart = inp.Position
			startPos = root.Position
		end
	end)
	UserInput.InputChanged:Connect(function(inp)
		if dragging and (inp.UserInputType == Enum.UserInputType.MouseMovement or inp.UserInputType == Enum.UserInputType.Touch) then
			local delta = inp.Position - dragStart
			root.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
		end
	end)
	UserInput.InputEnded:Connect(function(inp)
		if inp.UserInputType == Enum.UserInputType.MouseButton1 or inp.UserInputType == Enum.UserInputType.Touch then
			dragging = false
		end
	end)
end

minBtn.MouseButton1Click:Connect(function()
	root.Visible = false
	badge.Visible = true
end)

badge.MouseButton1Click:Connect(function()
	badge.Visible = false
	root.Visible = true
end)

closeBtn.MouseButton1Click:Connect(function()
	if cleanupAllEffects then pcall(cleanupAllEffects) end
	gui:Destroy()
end)

local function makeSection(parentFrame, titleText, order, barColor)
	local col = barColor or C.Primary
	local sec = new("Frame", {
		BackgroundColor3 = C.PanelAlt,
		BackgroundTransparency = 0,
		BorderSizePixel = 0,
		Size = UDim2.new(1, 0, 0, 28),
		LayoutOrder = order or 1
	}, parentFrame)
	corner(sec, UDim.new(0, 6))
	stroke(sec, C.Stroke, 1.15)
	depth3D(sec, Color3.fromRGB(255, 255, 255), Color3.fromRGB(190, 202, 225), 90)
	new("Frame", {
		BackgroundColor3 = col,
		BorderSizePixel = 0,
		Size = UDim2.new(0, 4, 0.72, 0),
		Position = UDim2.new(0, 6, 0.14, 0)
	}, sec)
	label({
		Parent = sec,
		Text = titleText,
		Font = FontBold,
		Size = 13,
		Color = col,
		SizeUDim2 = UDim2.new(1, -20, 1, 0),
		Position = UDim2.new(0, 15, 0, 0)
	})
	return sec
end

local function makeActionButton(parentFrame, text, onClick, order, accentColor)
	local col = accentColor or C.Secondary
	local btn = new("TextButton", {
		AutoButtonColor = false,
		BackgroundColor3 = C.Card,
		BorderSizePixel = 0,
		Font = FontBold,
		Text = text,
		TextColor3 = col,
		TextSize = 12.5,
		Size = UDim2.new(1, 0, 0, 35),
		LayoutOrder = order or 1
	}, parentFrame)
	corner(btn, UDim.new(0, 6))
	stroke(btn, col, 1.2)
	depth3D(btn, Color3.fromRGB(255, 255, 255), Color3.fromRGB(185, 200, 225), 90)
	btn.MouseButton1Click:Connect(function()
		if onClick then pcall(onClick) end
	end)
	return btn
end

local function makeToggle(parentFrame, text, onChange, defaultState, order, getController)
	local row = new("Frame", {
		BackgroundColor3 = C.Card,
		BorderSizePixel = 0,
		Size = UDim2.new(1, 0, 0, 38),
		LayoutOrder = order or 1
	}, parentFrame)
	corner(row, UDim.new(0, 6))
	stroke(row, C.Stroke, 1.15)
	depth3D(row, Color3.fromRGB(255, 255, 255), Color3.fromRGB(192, 205, 228), 90)

	label({
		Parent = row,
		Text = text,
		Font = FontBold,
		Size = 13,
		Color = C.Text,
		SizeUDim2 = UDim2.new(1, -64, 1, 0),
		Position = UDim2.new(0, 10, 0, 0)
	})

	local track = new("Frame", {
		BackgroundColor3 = C.PanelAlt,
		BorderSizePixel = 0,
		Size = UDim2.new(0, 38, 0, 20),
		Position = UDim2.new(1, -48, 0.5, -10)
	}, row)
	corner(track, UDim.new(1, 0))
	stroke(track, C.Stroke, 1.1)

	local knob = new("Frame", {
		BackgroundColor3 = C.TextDim,
		BorderSizePixel = 0,
		Size = UDim2.new(0, 14, 0, 14),
		Position = UDim2.new(0, 3, 0.5, -7)
	}, track)
	corner(knob, UDim.new(1, 0))

	local hit = new("TextButton", {
		BackgroundTransparency = 1,
		Text = "",
		Size = UDim2.new(0, 56, 1, 0),
		Position = UDim2.new(1, -56, 0, 0)
	}, row)

	local on = false
	local function render()
		if on then
			tween(track, 0.14, { BackgroundColor3 = C.PrimaryDim })
			tween(knob, 0.14, { Position = UDim2.new(1, -17, 0.5, -7), BackgroundColor3 = C.Primary })
		else
			tween(track, 0.14, { BackgroundColor3 = C.PanelAlt })
			tween(knob, 0.14, { Position = UDim2.new(0, 3, 0.5, -7), BackgroundColor3 = C.TextDim })
		end
	end

	render()
	hit.MouseButton1Click:Connect(function()
		on = not on
		render()
		if onChange then pcall(onChange, on) end
	end)

	if getController then
		getController({
			setState = function(v, fire)
				on = v and true or false
				render()
			
