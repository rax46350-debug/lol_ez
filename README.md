--===========================================================
--  RivalsHalos.lua  ·  v1.0
--  把所有「光環」類效果集中到一個可拖動的 UI 面板
--  Insert = 開關面板      Delete = 全部卸載
--  有 Drawing 就用 Drawing（性能好），沒有自動退回 3D 圓盤
--===========================================================
local Players    = game:GetService("Players")
local RunService = game:GetService("RunService")
local UIS        = game:GetService("UserInputService")
local Workspace  = game:GetService("Workspace")
local LP         = Players.LocalPlayer

-- 重複執行時先把舊的收掉
if getgenv then
    local old = getgenv().RivalsHalos
    if type(old) == "table" and type(old.Destroy) == "function" then
        pcall(old.Destroy)
    end
end

local H = { Version = "1.0" }

--===========================================================
--  設定
--===========================================================
H.Settings = {
    radius    = 1.8,      -- 光環半徑（studs）
    thickness = 1.8,      -- 線寬（px，Drawing 模式）
    alpha     = 0.85,     -- 不透明度 0-1
    maxDist   = 450,      -- 超過這距離不畫
    pulse     = true,     -- 呼吸脈衝
    double    = false,    -- 雙環
    mode      = "ground", -- ground / head / both
    on        = true,     -- 總開關
}

local PALETTE = {
    Color3.fromRGB(255, 64, 64),
    Color3.fromRGB(255, 140, 40),
    Color3.fromRGB(255, 220, 60),
    Color3.fromRGB(90, 255, 120),
    Color3.fromRGB(80, 230, 255),
    Color3.fromRGB(80, 140, 255),
    Color3.fromRGB(200, 120, 255),
    Color3.fromRGB(255, 255, 255),
}

H.Targets = {
    { id = "enemy",   name = "敵人光環",       on = true,  ci = 1, scale = 1.00 },
    { id = "target",  name = "準心目標高亮",   on = true,  ci = 3, scale = 1.15 },
    { id = "nearest", name = "最近敵人高亮",   on = false, ci = 2, scale = 1.15 },
    { id = "team",    name = "隊友光環",       on = false, ci = 4, scale = 1.00 },
    { id = "self",    name = "自己光環",       on = true,  ci = 6, scale = 1.00 },
    { id = "npc",     name = "NPC 光環",       on = false, ci = 7, scale = 1.00 },
    { id = "item",    name = "掉落物光環",     on = false, ci = 5, scale = 0.70 },
    { id = "dead",    name = "屍體光環",       on = false, ci = 8, scale = 0.90 },
}

local T = {}
for _, t in ipairs(H.Targets) do T[t.id] = t end

local function col(t) return PALETTE[t.ci] end

--===========================================================
--  渲染後端偵測
--===========================================================
local hasDrawing = false
do
    local ok = pcall(function()
        local c = Drawing.new("Circle")
        c.Visible = false
        c:Remove()
    end)
    hasDrawing = ok
end

local drawPool = {}
local partPool = {}

local function getDraw(key)
    local o = drawPool[key]
    if not o then
        o = Drawing.new("Circle")
        o.NumSides = 48
        o.Filled = false
        o.Thickness = H.Settings.thickness
        o.Visible = false
        drawPool[key] = o
    end
    return o
end

local function getPart(key)
    local p = partPool[key]
    if not p or not p.Parent then
        p = Instance.new("Part")
        p.Name = "ZK_Halo"
        p.Anchored = true
        p.CanCollide = false
        p.CanQuery = false
        p.CanTouch = false
        p.CastShadow = false
        p.Material = Enum.Material.Neon
        p.Shape = Enum.PartType.Cylinder
        p.Parent = Workspace
        partPool[key] = p
    end
    return p
end

--===========================================================
--  工具
--===========================================================
local function cam() return Workspace.CurrentCamera end

local function project(pos)
    local c = cam()
    if not c then return Vector2.new(0, 0), false, 0 end
    local sp, on = c:WorldToViewportPoint(pos)
    return Vector2.new(sp.X, sp.Y), (on and sp.Z > 0), sp.Z
end

local function screenR(worldPos, worldR)
    local c = cam()
    if not c then return 0 end
    local dist = math.max((c.CFrame.Position - worldPos).Magnitude, 1)
    local fov  = math.rad(c.FieldOfView)
    local r    = worldR * (c.ViewportSize.Y / (2 * dist * math.tan(fov * 0.5)))
    return math.clamp(r, 2, 1200)
end

local function sameTeam(plr)
    if plr.Team ~= nil and LP.Team ~= nil then
        return plr.Team == LP.Team
    end
    return false
end

--===========================================================
--  NPC / 掉落物 快取（慢速掃描，不影響幀數）
--===========================================================
local npcs, items = {}, {}

task.spawn(function()
    while true do
        local needNPC  = T.npc.on
        local needItem = T.item.on
        local ns, is = {}, {}

        if needNPC then
            for _, d in ipairs(Workspace:GetDescendants()) do
                if d:IsA("Humanoid") then
                    local model = d.Parent
                    if model and Players:GetPlayerFromCharacter(model) == nil and d.Health > 0 then
                        local root = model:FindFirstChild("HumanoidRootPart") or model.PrimaryPart
                        if root then
                            table.insert(ns, { pos = root.Position })
                        end
                    end
                end
            end
        end

        if needItem then
            for _, d in ipairs(Workspace:GetDescendants()) do
                if d:IsA("Tool") then
                    local h = d:FindFirstChild("Handle")
                    if h and h.Position then
                        table.insert(is, { pos = h.Position })
                    end
                end
            end
        end

        npcs, items = ns, is
        task.wait((needNPC or needItem) and 1.5 or 3)
    end
end)

--===========================================================
--  主渲染
--===========================================================
local function render()
    local c = cam()
    if not c then return end
    local s = H.Settings

    -- 每幀先全部藏起來，用到才開
    if hasDrawing then
        for _, o in pairs(drawPool) do o.Visible = false end
    else
        for _, p in pairs(partPool) do p.Transparency = 1 end
    end

    if not s.on then return end

    local lpChar = LP.Character
    local lpRoot = lpChar and lpChar:FindFirstChild("HumanoidRootPart")
    local origin = (lpRoot and lpRoot.Position) or c.CFrame.Position

    -- 呼吸脈衝
    local pulse = 1
    if s.pulse then
        pulse = 0.55 + 0.45 * (0.5 + 0.5 * math.sin(os.clock() * 2.2))
    end
    local alpha = math.clamp(s.alpha * pulse, 0, 1)

    local centerPix = Vector2.new(c.ViewportSize.X * 0.5, c.ViewportSize.Y * 0.5)

    -- 玩家分類
    local enemies  = {}
    local nearest, nearestD = nil, math.huge
    local centered, centerD = nil, 190

    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= LP then
            local ch = plr.Character
            local rt = ch and ch:FindFirstChild("HumanoidRootPart")
            local hu = ch and ch:FindFirstChildOfClass("Humanoid")
            if rt and hu then
                local dead = hu.Health <= 0
                local d    = (rt.Position - origin).Magnitude
                if not dead and not sameTeam(plr) then
                    table.insert(enemies, { plr = plr, root = rt, dist = d })
                    if d < nearestD then nearestD = d; nearest = plr end
                    local sp, on = c:WorldToViewportPoint(rt.Position)
                    if on and sp.Z > 0 then
                        local dd = (Vector2.new(sp.X, sp.Y) - centerPix).Magnitude
                        if dd < centerD then centerD = dd; centered = plr end
                    end
                end
            end
        end
    end

    -- 位置組（腳下 / 頭頂 / 兩者）
    local function positionsFor(rootPos)
        local list = {}
        if s.mode == "ground" or s.mode == "both" then
            table.insert(list, rootPos - Vector3.new(0, 2.6, 0))
        end
        if s.mode == "head" or s.mode == "both" then
            table.insert(list, rootPos + Vector3.new(0, 2.4, 0))
        end
        return list
    end

    -- 畫一個環
    local function emit(key, worldPos, worldRadius, color, thickScale)
        if hasDrawing then
            local sp, on, depth = project(worldPos)
            if not on or depth <= 0 then return end
            local r = screenR(worldPos, worldRadius)
            local o = getDraw(key)
            o.Position     = sp
            o.Radius       = r
            o.Thickness    = math.max(1, s.thickness * (thickScale or 1))
            o.Color        = color
            o.Transparency = 1 - alpha
            o.Visible      = true

            if s.double then
                local o2 = getDraw(key .. "_in")
                o2.Position     = sp
                o2.Radius       = r * 0.62
                o2.Thickness    = math.max(1, s.thickness * 0.6)
                o2.Color        = color
                o2.Transparency = 1 - alpha * 0.65
                o2.Visible      = true
            end
        else
            local p = getPart(key)
            p.Size    = Vector3.new(0.06, worldRadius * 2, worldRadius * 2)
            p.CFrame  = CFrame.new(worldPos) * CFrame.Angles(0, 0, math.rad(90))
            p.Color   = color
            p.Transparency = math.clamp(1 - alpha * 0.55, 0, 1)
        end
    end

    local function paint(keyBase, rootPos, worldRadius, color, thickScale)
        local i = 0
        for _, pp in ipairs(positionsFor(rootPos)) do
            i = i + 1
            emit(keyBase .. i, pp, worldRadius, color, thickScale)
        end
    end

    -- 敵人 + 準心目標 / 最近敵人 高亮
    -- 敵人光環（獨立）
    if T.enemy.on then
        for _, e in ipairs(enemies) do
            if e.dist <= s.maxDist then
                paint("p_" .. e.plr.Name, e.root.Position, s.radius * T.enemy.scale, col(T.enemy), 1)
            end
        end
    end

    -- 準心目標光環（獨立，畫在敵人環外面，更粗）
    if T.target.on and centered then
        for _, e in ipairs(enemies) do
            if e.plr == centered and e.dist <= s.maxDist then
                paint("tgt", e.root.Position, s.radius * T.target.scale, col(T.target), 2)
                break
            end
        end
    end

    -- 最近敵人光環（獨立）
    if T.nearest.on and nearest then
        for _, e in ipairs(enemies) do
            if e.plr == nearest and e.dist <= s.maxDist then
                paint("near", e.root.Position, s.radius * T.nearest.scale, col(T.nearest), 2)
                break
            end
        end
    end

    -- 自己 / 隊友 / 屍體
    for _, plr in ipairs(Players:GetPlayers()) do
        local ch = plr.Character
        local rt = ch and ch:FindFirstChild("HumanoidRootPart")
        local hu = ch and ch:FindFirstChildOfClass("Humanoid")
        if rt and hu then
            local d = (rt.Position - origin).Magnitude
            if d <= s.maxDist then
                if plr == LP then
                    if T.self.on then
                        paint("p_self", rt.Position, s.radius * T.self.scale, col(T.self), 1)
                    end
                else
                    local dead = hu.Health <= 0
                    if dead then
                        if T.dead.on then
                            paint("p_" .. plr.Name .. "_dead", rt.Position, s.radius * T.dead.scale, col(T.dead), 1)
                        end
                    elseif sameTeam(plr) and T.team.on then
                        paint("p_" .. plr.Name .. "_team", rt.Position, s.radius * T.team.scale, col(T.team), 1)
                    end
                end
            end
        end
    end

    -- NPC
    if T.npc.on then
        for i, n in ipairs(npcs) do
            if (n.pos - origin).Magnitude <= s.maxDist then
                paint("npc_" .. i, n.pos, s.radius * T.npc.scale, col(T.npc), 1)
            end
        end
    end

    -- 掉落物
    if T.item.on then
        for i, it in ipairs(items) do
            if (it.pos - origin).Magnitude <= s.maxDist then
                paint("item_" .. i, it.pos, s.radius * T.item.scale, col(T.item), 1)
            end
        end
    end
end

--===========================================================
--  UI
--===========================================================
local gui

local function mk(cls, props, parent)
    local o = Instance.new(cls)
    for k, v in pairs(props) do
        o[k] = v
    end
    if parent then o.Parent = parent end
    return o
end

local function buildUI()
    gui = mk("ScreenGui", {
        Name = "ZK_Halos",
        ResetOnSpawn = false,
        ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
        IgnoreGuiInset = true,
        DisplayOrder = 999,
    })

    local ok = pcall(function()
        local hui = (gethui and gethui()) or game:GetService("CoreGui")
        gui.Parent = hui
    end)
    if not ok or not gui.Parent then
        gui.Parent = LP:WaitForChild("PlayerGui")
    end

    local main = mk("Frame", {
        Name = "Main",
        Size = UDim2.new(0, 272, 0, 408),
        Position = UDim2.new(0.5, -136, 0.5, -204),
        BackgroundColor3 = Color3.fromRGB(18, 18, 22),
        BorderSizePixel = 0,
        Active = true,
    }, gui)
    mk("UICorner", { CornerRadius = UDim.new(0, 10) }, main)
    mk("UIStroke", { Color = Color3.fromRGB(58, 58, 72), Thickness = 1 }, main)

    -- 標題列
    local bar = mk("Frame", {
        Size = UDim2.new(1, 0, 0, 34),
        BackgroundTransparency = 1,
    }, main)

    mk("TextLabel", {
        Size = UDim2.new(1, -80, 1, 0),
        Position = UDim2.new(0, 12, 0, 0),
        BackgroundTransparency = 1,
        Font = Enum.Font.GothamBold,
        Text = "⠿  HALOS · 全部光環",
        TextSize = 13,
        TextColor3 = Color3.fromRGB(232, 232, 242),
        TextXAlignment = Enum.TextXAlignment.Left,
    }, bar)

    local masterBtn = mk("TextButton", {
        Size = UDim2.new(0, 34, 0, 18),
        Position = UDim2.new(1, -78, 0.5, -9),
        BackgroundColor3 = Color3.fromRGB(50, 190, 110),
        BorderSizePixel = 0,
        Text = "ON",
        Font = Enum.Font.GothamBold,
        TextSize = 10,
        TextColor3 = Color3.fromRGB(255, 255, 255),
        AutoButtonColor = false,
    }, bar)
    mk("UICorner", { CornerRadius = UDim.new(0, 100) }, masterBtn)

    local closeBtn = mk("TextButton", {
        Size = UDim2.new(0, 18, 0, 18),
        Position = UDim2.new(1, -26, 0.5, -9),
        BackgroundColor3 = Color3.fromRGB(58, 58, 70),
        BorderSizePixel = 0,
        Text = "×",
        Font = Enum.Font.GothamBold,
        TextSize = 14,
        TextColor3 = Color3.fromRGB(220, 220, 230),
        AutoButtonColor = false,
    }, bar)
    mk("UICorner", { CornerRadius = UDim.new(0, 100) }, closeBtn)

    -- 內容清單
    local list = mk("ScrollingFrame", {
        Size = UDim2.new(1, -16, 1, -80),
        Position = UDim2.new(0, 8, 0, 38),
        BackgroundTransparency = 1,
        BorderSizePixel = 0,
        ScrollBarThickness = 3,
        ScrollBarImageColor3 = Color3.fromRGB(80, 80, 96),
        CanvasSize = UDim2.new(0, 0, 0, 0),
        AutomaticCanvasSize = Enum.AutomaticSize.Y,
        ScrollingDirection = Enum.ScrollingDirection.Y,
    }, main)
    mk("UIListLayout", {
        Padding = UDim.new(0, 4),
        SortOrder = Enum.SortOrder.LayoutOrder,
    }, list)

    -- 底部提示
    mk("TextLabel", {
        Size = UDim2.new(1, -16, 0, 28),
        Position = UDim2.new(0, 8, 1, -32),
        BackgroundTransparency = 1,
        Font = Enum.Font.Gotham,
        Text = "Insert 開關 · Delete 卸載 · 點圓點換色",
        TextSize = 10,
        TextColor3 = Color3.fromRGB(120, 120, 138),
        TextXAlignment = Enum.TextXAlignment.Left,
    }, main)

    -- 一行目標
    local order = 0
    local rowBtns = {}

    -- 全部開 / 全部關
    order = order + 1
    local bulkRow = mk("Frame", {
        Size = UDim2.new(1, -6, 0, 26),
        BackgroundTransparency = 1,
        LayoutOrder = order,
    }, list)

    local function setAll(v)
        for _, t in ipairs(H.Targets) do
            t.on = v
            local b = rowBtns[t.id]
            if b then
                b.Text = v and "ON" or "OFF"
                b.BackgroundColor3 = v and Color3.fromRGB(50, 190, 110) or Color3.fromRGB(52, 52, 62)
            end
        end
    end

    local onBtn = mk("TextButton", {
        Size = UDim2.new(0, 128, 1, 0),
        Position = UDim2.new(0, 0, 0, 0),
        BackgroundColor3 = Color3.fromRGB(34, 90, 60),
        BorderSizePixel = 0,
        Text = "全部開",
        Font = Enum.Font.GothamBold,
        TextSize = 11,
        TextColor3 = Color3.fromRGB(150, 255, 190),
        AutoButtonColor = false,
    }, bulkRow)
    mk("UICorner", { CornerRadius = UDim.new(0, 6) }, onBtn)

    local offBtn = mk("TextButton", {
        Size = UDim2.new(0, 128, 1, 0),
        Position = UDim2.new(1, -128, 0, 0),
        BackgroundColor3 = Color3.fromRGB(60, 34, 38),
        BorderSizePixel = 0,
        Text = "全部關",
        Font = Enum.Font.GothamBold,
        TextSize = 11,
        TextColor3 = Color3.fromRGB(255, 150, 150),
        AutoButtonColor = false,
    }, bulkRow)
    mk("UICorner", { CornerRadius = UDim.new(0, 6) }, offBtn)

    onBtn.MouseButton1Click:Connect(function() setAll(true) end)
    offBtn.MouseButton1Click:Connect(function() setAll(false) end)

    local function targetRow(t)
        order = order + 1
        local r = mk("Frame", {
            Size = UDim2.new(1, -6, 0, 30),
            BackgroundColor3 = Color3.fromRGB(26, 26, 32),
            BorderSizePixel = 0,
            LayoutOrder = order,
        }, list)
        mk("UICorner", { CornerRadius = UDim.new(0, 6) }, r)

        local dot = mk("TextButton", {
            Size = UDim2.new(0, 14, 0, 14),
            Position = UDim2.new(0, 9, 0.5, -7),
            BackgroundColor3 = col(t),
            BorderSizePixel = 0,
            Text = "",
            AutoButtonColor = false,
        }, r)
        mk("UICorner", { CornerRadius = UDim.new(0, 100) }, dot)

        mk("TextLabel", {
            Size = UDim2.new(1, -110, 1, 0),
            Position = UDim2.new(0, 31, 0, 0),
            BackgroundTransparency = 1,
            Font = Enum.Font.Gotham,
            Text = t.name,
            TextSize = 12,
            TextColor3 = Color3.fromRGB(214, 214, 226),
            TextXAlignment = Enum.TextXAlignment.Left,
        }, r)

        local btn = mk("TextButton", {
            Size = UDim2.new(0, 42, 0, 18),
            Position = UDim2.new(1, -50, 0.5, -9),
            BackgroundColor3 = t.on and Color3.fromRGB(50, 190, 110) or Color3.fromRGB(52, 52, 62),
            BorderSizePixel = 0,
            Text = t.on and "ON" or "OFF",
            Font = Enum.Font.GothamBold,
            TextSize = 10,
            TextColor3 = Color3.fromRGB(255, 255, 255),
            AutoButtonColor = false,
        }, r)
        mk("UICorner", { CornerRadius = UDim.new(0, 100) }, btn)
        rowBtns[t.id] = btn

        btn.MouseButton1Click:Connect(function()
            t.on = not t.on
            btn.Text = t.on and "ON" or "OFF"
            btn.BackgroundColor3 = t.on and Color3.fromRGB(50, 190, 110) or Color3.fromRGB(52, 52, 62)
        end)

        dot.MouseButton1Click:Connect(function()
            t.ci = (t.ci % #PALETTE) + 1
            dot.BackgroundColor3 = col(t)
        end)
    end

    for _, t in ipairs(H.Targets) do
        targetRow(t)
    end

    -- 滑桿
    local function slider(label, minv, maxv, get, set)
        order = order + 1
        local r = mk("Frame", {
            Size = UDim2.new(1, -6, 0, 34),
            BackgroundTransparency = 1,
            LayoutOrder = order,
        }, list)

        mk("TextLabel", {
            Size = UDim2.new(0, 96, 0, 14),
            BackgroundTransparency = 1,
            Font = Enum.Font.Gotham,
            Text = label,
            TextSize = 11,
            TextColor3 = Color3.fromRGB(172, 172, 188),
            TextXAlignment = Enum.TextXAlignment.Left,
        }, r)

        local valLbl = mk("TextLabel", {
            Size = UDim2.new(0, 64, 0, 14),
            Position = UDim2.new(1, -64, 0, 0),
            BackgroundTransparency = 1,
            Font = Enum.Font.GothamBold,
            Text = string.format("%.2f", get()),
            TextSize = 11,
            TextColor3 = Color3.fromRGB(232, 232, 242),
            TextXAlignment = Enum.TextXAlignment.Right,
        }, r)

        local track = mk("Frame", {
            Size = UDim2.new(1, 0, 0, 5),
            Position = UDim2.new(0, 0, 0, 23),
            BackgroundColor3 = Color3.fromRGB(46, 46, 56),
            BorderSizePixel = 0,
        }, r)
        mk("UICorner", { CornerRadius = UDim.new(0, 100) }, track)

        local fill = mk("Frame", {
            Size = UDim2.new(0, 0, 1, 0),
            BackgroundColor3 = Color3.fromRGB(120, 130, 255),
            BorderSizePixel = 0,
        }, track)
        mk("UICorner", { CornerRadius = UDim.new(0, 100) }, fill)

        local dragging = false
        local function apply(absX)
            local w = math.max(track.AbsoluteSize.X, 1)
            local rel = math.clamp((absX - track.AbsolutePosition.X) / w, 0, 1)
            local v = minv + (maxv - minv) * rel
            set(v)
            fill.Size = UDim2.new(rel, 0, 1, 0)
            valLbl.Text = string.format("%.2f", v)
        end

        track.InputBegan:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
                dragging = true
                apply(input.Position.X)
            end
        end)
        UIS.InputChanged:Connect(function(input)
            if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch) then
                apply(input.Position.X)
            end
        end)
        UIS.InputEnded:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
                dragging = false
            end
        end)

        local initRel = (get() - minv) / (maxv - minv)
        fill.Size = UDim2.new(initRel, 0, 1, 0)
    end

    slider("光環半徑",  0.5, 6.0,  function() return H.Settings.radius end,    function(v) H.Settings.radius = v end)
    slider("線寬",      0.5, 6.0,  function() return H.Settings.thickness end, function(v) H.Settings.thickness = v end)
    slider("不透明度",  0.1, 1.0,  function() return H.Settings.alpha end,     function(v) H.Settings.alpha = v end)
    slider("顯示距離", 50.0, 1000.0, function() return H.Settings.maxDist end, function(v) H.Settings.maxDist = v end)

    -- 模式列
    order = order + 1
    local mrow = mk("Frame", {
        Size = UDim2.new(1, -6, 0, 32),
        BackgroundTransparency = 1,
        LayoutOrder = order,
    }, list)

    mk("TextLabel", {
        Size = UDim2.new(0, 96, 0, 14),
        BackgroundTransparency = 1,
        Font = Enum.Font.Gotham,
        Text = "光環位置",
        TextSize = 11,
        TextColor3 = Color3.fromRGB(172, 172, 188),
        TextXAlignment = Enum.TextXAlignment.Left,
    }, mrow)

    local modes = { { "ground", "腳下" }, { "head", "頭頂" }, { "both", "兩者" } }
    local mbtns = {}
    for i, m in ipairs(modes) do
        local b = mk("TextButton", {
            Size = UDim2.new(0, 46, 0, 20),
            Position = UDim2.new(0, 98 + (i - 1) * 50, 0, 2),
            BackgroundColor3 = H.Settings.mode == m[1] and Color3.fromRGB(80, 120, 255) or Color3.fromRGB(44, 44, 54),
            BorderSizePixel = 0,
            Text = m[2],
            Font = Enum.Font.Gotham,
            TextSize = 10,
            TextColor3 = Color3.fromRGB(238, 238, 245),
            AutoButtonColor = false,
        }, mrow)
        mk("UICorner", { CornerRadius = UDim.new(0, 4) }, b)
        mbtns[m[1]] = b
        b.MouseButton1Click:Connect(function()
            H.Settings.mode = m[1]
            for k, bb in pairs(mbtns) do
                bb.BackgroundColor3 = (k == m[1]) and Color3.fromRGB(80, 120, 255) or Color3.fromRGB(44, 44, 54)
            end
        end)
    end

    -- 開關列（脈衝 / 雙環）
    local function toggleRow(label, getter, setter)
        order = order + 1
        local r = mk("Frame", {
            Size = UDim2.new(1, -6, 0, 30),
            BackgroundColor3 = Color3.fromRGB(26, 26, 32),
            BorderSizePixel = 0,
            LayoutOrder = order,
        }, list)
        mk("UICorner", { CornerRadius = UDim.new(0, 6) }, r)

        mk("TextLabel", {
            Size = UDim2.new(1, -70, 1, 0),
            Position = UDim2.new(0, 11, 0, 0),
            BackgroundTransparency = 1,
            Font = Enum.Font.Gotham,
            Text = label,
            TextSize = 12,
            TextColor3 = Color3.fromRGB(214, 214, 226),
            TextXAlignment = Enum.TextXAlignment.Left,
        }, r)

        local b = mk("TextButton", {
            Size = UDim2.new(0, 42, 0, 18),
            Position = UDim2.new(1, -50, 0.5, -9),
            BackgroundColor3 = getter() and Color3.fromRGB(50, 190, 110) or Color3.fromRGB(52, 52, 62),
            BorderSizePixel = 0,
            Text = getter() and "ON" or "OFF",
            Font = Enum.Font.GothamBold,
            TextSize = 10,
            TextColor3 = Color3.fromRGB(255, 255, 255),
            AutoButtonColor = false,
        }, r)
        mk("UICorner", { CornerRadius = UDim.new(0, 100) }, b)

        b.MouseButton1Click:Connect(function()
            setter(not getter())
            local on = getter()
            b.Text = on and "ON" or "OFF"
            b.BackgroundColor3 = on and Color3.fromRGB(50, 190, 110) or Color3.fromRGB(52, 52, 62)
        end)
    end

    toggleRow("呼吸脈衝", function() return H.Settings.pulse end,  function(v) H.Settings.pulse = v end)
    toggleRow("雙環",     function() return H.Settings.double end, function(v) H.Settings.double = v end)

    -- 按鈕
    masterBtn.MouseButton1Click:Connect(function()
        H.Settings.on = not H.Settings.on
        masterBtn.Text = H.Settings.on and "ON" or "OFF"
        masterBtn.BackgroundColor3 = H.Settings.on and Color3.fromRGB(50, 190, 110) or Color3.fromRGB(52, 52, 62)
    end)

    closeBtn.MouseButton1Click:Connect(function()
        gui.Enabled = false
    end)

    -- 拖動（標題列 / 面板空白處 / 底部提示 都能拖，按鈕和滑桿不受影響）
    local dragging, dragStart, startPos = false, nil, nil

    local function beginDrag(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then
            dragging  = true
            dragStart = input.Position
            startPos  = main.Position
            main.ZIndex = 20
            bar.ZIndex  = 21
        end
    end

    bar.InputBegan:Connect(beginDrag)
    main.InputBegan:Connect(beginDrag)

    UIS.InputChanged:Connect(function(input)
        if not dragging then return end
        if input.UserInputType == Enum.UserInputType.MouseMovement
        or input.UserInputType == Enum.UserInputType.Touch then
            local d = input.Position - dragStart
            main.Position = UDim2.new(
                startPos.X.Scale, startPos.X.Offset + d.X,
                startPos.Y.Scale, startPos.Y.Offset + d.Y
            )
        end
    end)

    UIS.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end)
end

buildUI()

--===========================================================
--  主循環
--===========================================================
local conn = RunService.RenderStepped:Connect(function()
    local ok, err = pcall(render)
    if not ok then
        warn("[Halos] " .. tostring(err))
    end
end)

--===========================================================
--  鍵位
--===========================================================
local keyConn = UIS.InputBegan:Connect(function(input, gp)
    if gp then return end
    if input.KeyCode == Enum.KeyCode.Insert then
        if gui then gui.Enabled = not gui.Enabled end
    elseif input.KeyCode == Enum.KeyCode.Delete then
        H.Destroy()
    end
end)

--===========================================================
--  卸載
--===========================================================
function H.Destroy()
    H.Settings.on = false
    if conn then conn:Disconnect() end
    if keyConn then keyConn:Disconnect() end
    for _, o in pairs(drawPool) do pcall(function() o:Remove() end) end
    for _, p in pairs(partPool) do pcall(function() p:Destroy() end) end
    drawPool = {}
    partPool = {}
    if gui then pcall(function() gui:Destroy() end) end
    if getgenv then getgenv().RivalsHalos = nil end
    print("[Halos] 已卸載")
end

if getgenv then getgenv().RivalsHalos = H end

print("[Halos] 已載入 v" .. H.Version
    .. " | 後端: " .. (hasDrawing and "Drawing" or "3D 圓盤")
    .. " | Insert 開關面板, Delete 卸載")
# lol_ez