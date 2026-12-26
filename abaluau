-- ============================================================
--    ABA // CYBER DECK v4  -  Anime Battle Arena (Matcha)
--    ZOOM (Black Flash) - any move that zooms the camera
--    NANAMI             - Critical Hit / Black Flash bar
--    KOKUSHIBO          - Moon Breathing crescent (M2)
--    MIKU               - Rhythm circles (press the move key on ring close)
-- ============================================================

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local LocalPlayer = Players.LocalPlayer

local function C(r, g, b) return Color3.fromRGB(r, g, b) end

local Col = {
    bg = C(8, 10, 18),
    header = C(17, 20, 38),
    panel = C(16, 20, 34),
    panelHover = C(30, 36, 62),
    track = C(38, 46, 76),
    text = C(240, 244, 255),
    dim = C(122, 136, 170),
    dark = C(8, 10, 18),
    white = C(255, 255, 255),
    online = C(84, 255, 140),
}
local ACC = { C(53, 224, 255), C(155, 107, 255), C(255, 79, 216) }
local ACC_DIM = { C(22, 72, 94), C(54, 38, 98), C(94, 32, 80) }

local DF = Drawing.Fonts or {}
local FONT_HEAD = DF.SystemBold or DF.UI or 0
local FONT_TXT = DF.System or DF.UI or 0

-- every setting id with its default value
local DEFAULTS = {
    aba_blackflash = false,
    aba_nanami = false,
    aba_kokushibo = false,
    aba_zoom_drop = 12,
    aba_zoom_recover = 90,
    aba_click_delay = 0,
    aba_koku_delay = 120,

    aba_hud = true,
    aba_menu_opacity = 92,

    aba_miku = false,
    aba_miku_aim = false,
    aba_miku_offset = 0,
    aba_miku_close = 107,
}

-- values changed by the menu live here
local Settings = {}
local function opt(id, default)
    local v = Settings[id]
    if v ~= nil then return v end
    return default
end

local function echo(id, value)
    print("[ABA] " .. tostring(id) .. " = " .. tostring(value))
end

-- shared state for stats, unload and the main loop connection
local unloaded = false
local mainConn = nil
local statHits = 0
local statSkipped = 0

-- ================= SHARED HELPERS =================
local screenW, screenH = 1920, 1080

local function pingMs()
    local ok, v = pcall(GetPingValue)
    if ok and type(v) == "number" then return math.floor(v + 0.5) end
    return 0
end

local function readProp(obj, prop)
    if obj == nil then return nil end
    local ok, v = pcall(function() return obj[prop] end)
    if ok then return v end
    return nil
end

-- returns x, y, w, h (AbsolutePosition / AbsoluteSize) or nil
local function absRect(obj)
    local ok, x, y, w, h = pcall(function()
        local p = obj.AbsolutePosition
        local s = obj.AbsoluteSize
        return p.X, p.Y, s.X, s.Y
    end)
    if ok and type(x) == "number" and type(y) == "number" and type(w) == "number" and type(h) == "number" then
        return x, y, w, h
    end
    return nil
end

-- stable table key for an Instance
local function instKey(inst)
    local addr = readProp(inst, "Address")
    if type(addr) == "number" then return addr end
    return tostring(inst)
end

local function soon(sec, fn)
    task.spawn(function()
        if sec and sec > 0 then wait(sec) end
        pcall(fn)
    end)
end

-- Human-like click: press the button, hold it ~30 ms so a game that
-- samples the held state sees it, then release. The release is driven by
-- the frame loop (no spawned thread at all). Falls back to the instant
-- click function.
local mouseHold = { m1 = nil, m2 = nil }
local function releaseHold(slot)
    local e = mouseHold[slot]
    if e == nil then return end
    mouseHold[slot] = nil
    pcall(e.release)
end
local function updateHolds(nowT)
    if mouseHold.m1 ~= nil and nowT >= mouseHold.m1.releaseAt then releaseHold("m1") end
    if mouseHold.m2 ~= nil and nowT >= mouseHold.m2.releaseAt then releaseHold("m2") end
end

local function clickNow(which)
    local pressFn, releaseFn, clickFn, slot
    if which == "m2" then
        pressFn = mouse2press
        releaseFn = mouse2release
        clickFn = mouse2click
        slot = "m2"
    else
        pressFn = mouse1press
        releaseFn = mouse1release
        clickFn = mouse1click
        slot = "m1"
    end
    -- same as the working Nanami press: turn injected input on first
    if type(setrobloxinput) == "function" then pcall(setrobloxinput, true) end
    if type(pressFn) == "function" and type(releaseFn) == "function" then
        -- a late release from the last click: let go first, then press fresh
        if mouseHold[slot] ~= nil then releaseHold(slot) end
        local okP = pcall(pressFn)
        if okP then
            mouseHold[slot] = { release = releaseFn, releaseAt = tick() + 0.03 }
            return true
        end
    end
    if type(clickFn) == "function" then
        if pcall(clickFn) then return true end
    end
    return false
end

local function clickMouse(which, delayMs)
    if delayMs and delayMs > 0 then
        soon(delayMs / 1000, function()
            if unloaded then return end
            clickNow(which)
        end)
        return true
    end
    return clickNow(which)
end

-- ================= SHARED TIMING LOG =================
-- Timing log is removed. tlog keeps the name so feature code stays simple.
moveKeyAt = 0
function tlog(line)
end

-- ================= CHEAP NEW-GUI WATCHER =================
-- PlayerGui has 4000+ objects. A full GetDescendants() scan stalls the
-- loop for about a second, so timers use this light watcher instead:
-- it checks PlayerGui children and their direct children by child count,
-- and only dives (bounded) into subtrees that were just added.
GUI_BFS_CAP = 140
guiWatchTop = nil
guiWatchKids = {}
guiWatchAt = 0
guiWatchNew = {}

function guiWatchReset()
    guiWatchTop = nil
    guiWatchKids = {}
    guiWatchAt = 0
    guiWatchNew = {}
end

function guiWatchAddTree(root, out)
    local queue = { root }
    local qi = 1
    local visited = 0
    while qi <= #queue and visited < GUI_BFS_CAP do
        local node = queue[qi]
        qi = qi + 1
        visited = visited + 1
        local cls = readProp(node, "ClassName")
        local x, y, w, h = absRect(node)
        if x then
            out[#out + 1] = {
                obj = node, cls = cls, key = instKey(node),
                name = tostring(readProp(node, "Name") or ""),
                x = x, y = y, w = w, h = h,
            }
        end
        local okCh, ch = pcall(function() return node:GetChildren() end)
        if okCh and ch then
            for j = 1, #ch do
                if #queue >= GUI_BFS_CAP + 30 then break end
                queue[#queue + 1] = ch[j]
            end
        end
    end
end

function guiWatchProbe(pg, nowT)
    if guiWatchTop ~= nil and nowT - guiWatchAt > 0.8 then
        -- watcher was idle: start a new baseline
        guiWatchTop = nil
        guiWatchKids = {}
    end
    if nowT - guiWatchAt < 0.12 then return end
    guiWatchAt = nowT
    local out = {}
    local okT, tops = pcall(function() return pg:GetChildren() end)
    if not okT or not tops then
        guiWatchNew = out
        return
    end
    local topNow = {}
    local freshRoots = {}
    for i = 1, #tops do
        local t = tops[i]
        local tk = instKey(t)
        topNow[tk] = true
        if guiWatchTop ~= nil and not guiWatchTop[tk] then
            freshRoots[#freshRoots + 1] = t
        end
        local okK, kids = pcall(function() return t:GetChildren() end)
        if okK and kids then
            local prev = guiWatchKids[tk]
            if prev == nil then
                local map = { n = #kids }
                for j = 1, #kids do map[instKey(kids[j])] = true end
                guiWatchKids[tk] = map
            elseif prev.n ~= #kids then
                local map = { n = #kids }
                for j = 1, #kids do
                    local kk = instKey(kids[j])
                    map[kk] = true
                    if not prev[kk] then
                        freshRoots[#freshRoots + 1] = kids[j]
                    end
                end
                guiWatchKids[tk] = map
            end
        end
    end
    for tk in pairs(guiWatchKids) do
        if not topNow[tk] then guiWatchKids[tk] = nil end
    end
    guiWatchTop = topNow
    for i = 1, #freshRoots do
        guiWatchAddTree(freshRoots[i], out)
    end
    guiWatchNew = out
end

-- ================= AUTO BLACK FLASH (ZOOM TIMING) =================
-- Universal zoom timing: works with any normal FOV and any zoom move.
--  1. Idle: learn the normal FOV (zoomBase) from a settled camera.
--  2. Zoom in: FOV drops "Zoom Arm Drop %" below normal -> arm.
--  3. Track the lowest FOV of the zoom (zoomMin).
--  4. Zoom out: click M1 when FOV rises "Zoom Click Recover %" of the
--     way from zoomMin back to normal (100 = full zoom out).
-- Known zoom moves: Yuji Itadori Black Flash, Aoi Todo Black Flash,
-- Nanami Black Flash, and any other move that zooms the camera.
zoomTriggered = false
zoomLastClick = 0
zoomPhase = "idle"
zoomBase = nil
zoomMin = 0
zoomPrevFov = nil
zoomStableSince = 0

function resetZoom()
    zoomTriggered = false
    zoomPhase = "idle"
    zoomBase = nil
    zoomMin = 0
    zoomPrevFov = nil
    zoomStableSince = 0
end

function updateZoom(cam)
    if not opt("aba_blackflash", DEFAULTS.aba_blackflash) then
        resetZoom()
        return
    end
    local fov = readProp(cam, "FieldOfView")
    if type(fov) ~= "number" or fov < 1 or fov > 170 then return end
    local nowT = tick()
    local dropPct = tonumber(opt("aba_zoom_drop", DEFAULTS.aba_zoom_drop)) or 12
    if dropPct < 1 then dropPct = 1 end
    local recPct = tonumber(opt("aba_zoom_recover", DEFAULTS.aba_zoom_recover)) or 90
    if recPct < 10 then recPct = 10 elseif recPct > 100 then recPct = 100 end

    if zoomBase == nil or zoomPrevFov == nil then
        zoomBase = fov
        zoomPrevFov = fov
        zoomStableSince = nowT
        return
    end
    -- settled = seconds since the FOV last moved
    if math.abs(fov - zoomPrevFov) > 0.05 then zoomStableSince = nowT end
    zoomPrevFov = fov
    local settled = nowT - zoomStableSince
    local dropAbs = zoomBase * dropPct / 100
    if dropAbs < 2 then dropAbs = 2 end
    local armLevel = zoomBase - dropAbs

    if zoomPhase == "idle" then
        if fov < armLevel then
            if settled > 1.0 then
                -- FOV has been sitting low: this is the new normal FOV
                zoomBase = fov
                zoomMin = 0
                return
            end
            -- zoom-in started
            zoomTriggered = false
            zoomPhase = "in"
            zoomMin = fov
            return
        end
        if settled > 0.3 then
            if fov > zoomBase then
                -- settled wider FOV: learn the new normal FOV
                zoomBase = fov
            elseif fov < zoomBase then
                -- follow small baseline drift (FOV setting changes)
                zoomBase = zoomBase + (fov - zoomBase) * 0.05
            end
        end
        return
    end

    if fov < zoomMin then zoomMin = fov end
    local span = zoomBase - zoomMin
    local rise = fov - zoomMin
    if span > 1 then
        if zoomPhase == "in" and rise > span * 0.06 then zoomPhase = "out" end
        local trig = zoomMin + span * recPct / 100
        if (not zoomTriggered) and rise > 0 and fov >= trig then
            zoomTriggered = true
            zoomPhase = "out"
            if nowT - zoomLastClick > 0.25 then
                zoomLastClick = nowT
                statHits = statHits + 1
                local d = math.floor(tonumber(opt("aba_click_delay", DEFAULTS.aba_click_delay)) or 0)
                clickMouse("m1", d)
            else
                statSkipped = statSkipped + 1
            end
        end
    end

    -- normal camera again: get ready for the next move
    if fov >= zoomBase - dropAbs * 0.15 then
        zoomTriggered = false
        zoomPhase = "idle"
        zoomMin = 0
    elseif settled > 1.5 then
        -- FOV stopped at a different level for a long time: new normal FOV
        zoomBase = fov
        zoomTriggered = false
        zoomPhase = "idle"
        zoomMin = 0
    end
end

-- ================= AUTO NANAMI STATE =================
-- Live state only (the bar logic is in the NANAMI CUT GUI block below).
nanamiWasOn = false
nanamiLastClick = 0
nanamiBars = 0
nanamiCutterX = 0
nanamiTargetX = 0
nanamiGui = nil
nanamiCutGui = nil
nanamiCutMain = nil
nanamiCutGoal = nil
nanamiCutSlice = nil
nanamiCutFired = false
nanamiCutAt = 0
nanamiHrpList = nil
nanamiHrpAt = 0

-- ================= NANAMI CUT GUI (same logic as the working script) =================
-- The game puts a BillboardGui "NanamiCutGUI" on the target's
-- HumanoidRootPart: NanamiCutGUI > MainBar > Goal + Cutter.
-- Roots: every Player character's HumanoidRootPart + workspace.Live children,
-- refreshed once a second. Fire M1 when the distance between the Cutter
-- center and the Goal center is <= MainBar width * 0.012. Wait until the
-- gui is gone before looking for the next bar.
function nanamiRefreshHrps(nowT)
    if nanamiHrpList ~= nil and nowT - nanamiHrpAt < 1.0 then return end
    nanamiHrpAt = nowT
    local out = {}
    local okP, plist = pcall(function() return Players:GetPlayers() end)
    if okP and plist then
        for i = 1, #plist do
            local okC, ch = pcall(function() return plist[i].Character end)
            if okC and ch ~= nil then
                local okH, hrp = pcall(function() return ch:FindFirstChild("HumanoidRootPart") end)
                if okH and hrp ~= nil then out[#out + 1] = hrp end
            end
        end
    end
    if workspace ~= nil then
        local okL, live = pcall(function() return workspace:FindFirstChild("Live") end)
        if okL and live ~= nil then
            local okK, kids = pcall(function() return live:GetChildren() end)
            if okK and kids then
                for i = 1, #kids do
                    local okH, hrp = pcall(function() return kids[i]:FindFirstChild("HumanoidRootPart") end)
                    if okH and hrp ~= nil then out[#out + 1] = hrp end
                end
            end
        end
    end
    nanamiHrpList = out
end

-- same as findCutGui() in the working script, and it latches the bar
function nanamiFindCutHrp(nowT)
    nanamiRefreshHrps(nowT)
    local list = nanamiHrpList
    if list == nil then return false end
    for i = 1, #list do
        local okF, g = pcall(function() return list[i]:FindFirstChild("NanamiCutGUI") end)
        if okF and g ~= nil then
            local okM, main = pcall(function() return g:FindFirstChild("MainBar") end)
            if okM and main ~= nil then
                local okG, goal = pcall(function() return main:FindFirstChild("Goal") end)
                local okC, cutter = pcall(function() return main:FindFirstChild("Cutter") end)
                if okG and okC and goal ~= nil and cutter ~= nil then
                    nanamiCutGui = g
                    nanamiCutMain = main
                    nanamiCutGoal = goal
                    nanamiCutSlice = cutter
                    nanamiCutFired = false
                    nanamiCutAt = nowT
                    nanamiGui = g
                    tlog("nanami CUT found hrp=" .. tostring(list[i]))
                    return true
                end
            end
        end
    end
    return false
end

-- same as findCutGui() ~= nil, without latching
function nanamiCutAlive(nowT)
    nanamiRefreshHrps(nowT)
    local list = nanamiHrpList
    if list == nil then return false end
    for i = 1, #list do
        local okF, g = pcall(function() return list[i]:FindFirstChild("NanamiCutGUI") end)
        if okF and g ~= nil then return true end
    end
    return false
end

function nanamiClearCut()
    nanamiCutGui = nil
    nanamiCutMain = nil
    nanamiCutGoal = nil
    nanamiCutSlice = nil
    nanamiGui = nil
    nanamiBars = 0
    nanamiCutFired = false
    -- refresh the root list at once for the next bar (lastRefresh = 0)
    nanamiHrpAt = 0
end

function nanamiCutUpdate(nowT)
    local main, goal, cutter = nanamiCutMain, nanamiCutGoal, nanamiCutSlice
    if main == nil or goal == nil or cutter == nil then return end
    if not nanamiCutAlive(nowT) then
        local wasFired = nanamiCutFired
        nanamiClearCut()
        tlog("nanami CUT gone fired=" .. tostring(wasFired))
        return
    end
    local mx, my, barW, mh = absRect(main)
    local gx, gy, gw, gh = absRect(goal)
    local cx, cy, cw, ch = absRect(cutter)
    nanamiBars = 0
    if barW ~= nil and gx ~= nil and cx ~= nil and barW > 0 and cw > 0 and gw > 0 then
        local cpX = cx + cw * 0.5
        local cpY = cy + ch * 0.5
        local gpX = gx + gw * 0.5
        local gpY = gy + gh * 0.5
        local dx = cpX - gpX
        local dy = cpY - gpY
        local dist = math.sqrt(dx * dx + dy * dy)
        local ratio = dist / barW
        nanamiCutterX = cpX
        nanamiTargetX = gpX
        if not nanamiCutFired then
            if dist <= barW * 0.012 then
                nanamiCutFired = true
                nanamiLastClick = nowT
                statHits = statHits + 1
                nanamiBars = 1
                if type(setrobloxinput) == "function" then pcall(setrobloxinput, true) end
                -- same as the working script: mouse1press, 30 ms, mouse1release
                if type(mouse1press) == "function" and type(mouse1release) == "function" then
                    pcall(mouse1press)
                    task.spawn(function()
                        wait(0.03)
                        pcall(mouse1release)
                    end)
                else
                    clickMouse("m1", 0)
                end
                tlog(string.format("nanami FIRE cut dist=%.2f barW=%.1f ratio=%.4f", dist, barW, ratio))
            elseif nowT - nanamiCutAt > 5 then
                -- 5 s cap, same as the working script's loop
                nanamiCutFired = true
                tlog("nanami CUT timeout")
            end
        end
    end
end

function updateNanami()
    local enabled = opt("aba_nanami", DEFAULTS.aba_nanami)
    if not enabled then
        if nanamiWasOn then tlog("nanami OFF") end
        nanamiWasOn = false
        nanamiGui = nil
        nanamiClearCut()
        nanamiBars = 0
        return
    end
    if not nanamiWasOn then
        nanamiWasOn = true
        tlog("nanami ON")
    end
    local nowT = tick()
    -- NanamiCutGUI on a target HumanoidRootPart (same as the working script)
    if nanamiCutGui ~= nil then
        nanamiCutUpdate(nowT)
        return
    end
    if nanamiFindCutHrp(nowT) then
        nanamiCutUpdate(nowT)
        return
    end
    nanamiGui = nil
    nanamiBars = 0
end

-- ================= AUTO KOKUSHIBO (M2 CRESCENT TIMING) =================
-- Yellow crescents show at the sides of the screen, stay still briefly,
-- then spiral away. Press M2 (right click) after they show.
-- The script looks for the crescent GUI: new side images in PlayerGui
-- (cheap child-count watcher) and GUI objects on character
-- HumanoidRootParts (the same place Nanami's bar GUI lives).
-- When the crescent first shows: click M2 once, "Click Delay" ms later,
-- plus one back-up right click (Windows right-button code 0x02) 60 ms
-- after that. Key 2 has two prompts: one click pair per crescent show.
KOKU_VKS = { 0x31, 0x32, 0x33, 0x34 }
KOKU_WORDS = { "crescent", "koku", "moon", "breath", "dba" }
KOKU_CLASSES = {
    ImageLabel = true, ImageButton = true, Frame = true,
    CanvasGroup = true, ViewportFrame = true,
}

kokuKeyDown = { false, false, false, false }
kokuLastKey = 0
kokuLastKeyAt = 0
kokuPrompts = 0
kokuSeen = {}
kokuWasOn = false
kokuLastPromptAt = 0
kokuLastTapAt = 0
kokuVkDown = nil
kokuClickAt = 0
kokuAltAt = 0
kokuSeenUntil = 0
kokuFallbackAt = 0
kokuFallbackLeft = 0
kokuHrpList = nil
kokuHrpAt = 0

function kokuNameHit(name)
    local n = string.lower(tostring(name or ""))
    for _, kw in ipairs(KOKU_WORDS) do
        if string.find(n, kw, 1, true) then return true end
    end
    return false
end

function guiShown(obj, stopAt, skipOwn)
    local cur = obj
    local depth = 0
    while cur ~= nil and cur ~= stopAt and depth < 9 do
        local cls = readProp(cur, "ClassName")
        if cls == "ScreenGui" or cls == "BillboardGui" then
            local en = readProp(cur, "Enabled")
            if en == false then return false end
        end
        local vis = readProp(cur, "Visible")
        if vis == false then return false end
        local par = readProp(cur, "Parent")
        if par == nil then break end
        cur = par
        depth = depth + 1
    end
    if skipOwn then return true end
    -- fully transparent images / frames do not count
    local cls2 = readProp(obj, "ClassName")
    if cls2 == "ImageLabel" or cls2 == "ImageButton" then
        local tr = readProp(obj, "ImageTransparency")
        if type(tr) == "number" and tr >= 0.98 then return false end
    elseif cls2 == "Frame" or cls2 == "CanvasGroup" then
        local tr = readProp(obj, "BackgroundTransparency")
        if type(tr) == "number" and tr >= 0.98 then return false end
    end
    return true
end

-- one right click through Matcha's mouse press (frame-driven release)
function kokuDoTap()
    local nowT = tick()
    if nowT - kokuLastTapAt < 0.02 then
        statSkipped = statSkipped + 1
        return false
    end
    kokuLastTapAt = nowT
    if type(setrobloxinput) == "function" then pcall(setrobloxinput, true) end
    if clickMouse("m2", 0) == false then return false end
    statHits = statHits + 1
    return true
end

-- back-up right click: Windows right-button key code 0x02 (frame-driven release)
function kokuVkTap()
    if kokuVkDown ~= nil then return false end
    if type(keypress) ~= "function" or type(keyrelease) ~= "function" then return false end
    local nowT = tick()
    if type(setrobloxinput) == "function" then pcall(setrobloxinput, true) end
    if not pcall(keypress, 0x02) then return false end
    kokuVkDown = { releaseAt = nowT + 0.03 }
    statHits = statHits + 1
    return true
end

-- same test for both crescent sources: a visible image/frame at a screen
-- side, middle height, big (>= 48 px) or a keyword name (crescent, koku..)
function kokuSideImage(x, y, w, h, kw)
    if w < 16 or h < 16 or w >= screenW * 0.6 or h >= screenH * 0.92 then return false end
    local cx = x + w * 0.5
    local cy = y + h * 0.5
    local side = (cx < screenW * 0.36) or (cx > screenW * 0.64)
    local midY = (cy > screenH * 0.10) and (cy < screenH * 0.90)
    if not (side and midY) then return false end
    return kw or (w >= 48 and h >= 48)
end

-- own HRP list (Players characters + workspace.Live children), 1 s cache
function kokuRefreshHrps(nowT)
    if kokuHrpList ~= nil and nowT - kokuHrpAt < 1.0 then return end
    kokuHrpAt = nowT
    local out = {}
    local okP, plist = pcall(function() return Players:GetPlayers() end)
    if okP and plist then
        for i = 1, #plist do
            local okC, ch = pcall(function() return plist[i].Character end)
            if okC and ch ~= nil then
                local okH, hrp = pcall(function() return ch:FindFirstChild("HumanoidRootPart") end)
                if okH and hrp ~= nil then out[#out + 1] = hrp end
            end
        end
    end
    if workspace ~= nil then
        local okL, live = pcall(function() return workspace:FindFirstChild("Live") end)
        if okL and live ~= nil then
            local okK, kids = pcall(function() return live:GetChildren() end)
            if okK and kids then
                for i = 1, #kids do
                    local okH, hrp = pcall(function() return kids[i]:FindFirstChild("HumanoidRootPart") end)
                    if okH and hrp ~= nil then out[#out + 1] = hrp end
                end
            end
        end
    end
    kokuHrpList = out
end

-- The crescent prompt is a GUI. It can show in PlayerGui (a new side image)
-- or as a GUI on a character's HumanoidRootPart (the same place Nanami's
-- bar is NanamiCutGUI on a HRP). Look at both and say if a crescent-like
-- side image is on screen right now.
function kokuSideVisible(pg, nowT)
    -- 1. new PlayerGui objects since the last look
    if pg ~= nil then
        guiWatchProbe(pg, nowT)
        for i = 1, #guiWatchNew do
            local o = guiWatchNew[i]
            if not kokuSeen[o.key] then
                kokuSeen[o.key] = true
                if KOKU_CLASSES[o.cls] and guiShown(o.obj, pg) then
                    if kokuSideImage(o.x, o.y, o.w, o.h, kokuNameHit(o.name)) then return true end
                end
            end
        end
    end
    -- 2. GUI objects on a character HRP: walk the small GUI tree
    kokuRefreshHrps(nowT)
    local list = kokuHrpList
    if list ~= nil then
        for i = 1, #list do
            local okC, kids = pcall(function() return list[i]:GetChildren() end)
            if okC and kids then
                for j = 1, #kids do
                    local g = kids[j]
                    local cls = readProp(g, "ClassName")
                    if cls ~= nil and (KOKU_CLASSES[cls] or cls == "ScreenGui" or cls == "BillboardGui") then
                        if kokuNameHit(tostring(readProp(g, "Name") or "")) then return true end
                        local queue = { g }
                        local qi = 1
                        local visited = 0
                        while qi <= #queue and visited < 80 do
                            local node = queue[qi]
                            qi = qi + 1
                            visited = visited + 1
                            local c2 = readProp(node, "ClassName")
                            if c2 ~= nil then
                                if KOKU_CLASSES[c2] and guiShown(node, nil) then
                                    local x, y, w, h = absRect(node)
                                    if x and kokuSideImage(x, y, w, h, false) then return true end
                                end
                                local okK, ch2 = pcall(function() return node:GetChildren() end)
                                if okK and ch2 then
                                    for k = 1, #ch2 do
                                        if #queue >= 100 then break end
                                        queue[#queue + 1] = ch2[k]
                                    end
                                end
                            end
                        end
                    end
                end
            end
        end
    end
    return false
end

function kokuKeyPressed(idx, nowT)
    kokuLastKey = idx
    kokuLastKeyAt = nowT
    -- a click that is already scheduled for the crescent on screen must
    -- not be cancelled by the next key press, and the 0.30 s prompt space
    -- (kokuLastPromptAt) is kept: spamming keys 1 and 2 still clicks
    kokuSeenUntil = 0
    -- fallback only if no crescent is ever seen: a few slow test clicks.
    -- A new key press does not restart them while some are still left
    if kokuFallbackLeft <= 0 or nowT - kokuFallbackAt > 0.6 then
        kokuFallbackAt = nowT + 0.5
        kokuFallbackLeft = 6
        if idx == 2 then kokuFallbackLeft = 9 end
    end
end

function updateKokushibo()
    local enabled = opt("aba_kokushibo", DEFAULTS.aba_kokushibo)
    local nowT = tick()
    if kokuVkDown ~= nil and nowT >= kokuVkDown.releaseAt then
        if type(keyrelease) == "function" then pcall(keyrelease, 0x02) end
        kokuVkDown = nil
    end
    if enabled and not kokuWasOn then
        guiWatchReset()
        kokuSeen = {}
    end
    kokuWasOn = enabled
    if not enabled then
        kokuClickAt = 0
        kokuAltAt = 0
        kokuFallbackLeft = 0
        return
    end

    -- exact clicks scheduled after the crescent showed
    if kokuClickAt > 0 and nowT >= kokuClickAt then
        kokuClickAt = 0
        kokuDoTap()
    end
    if kokuAltAt > 0 and nowT >= kokuAltAt then
        kokuAltAt = 0
        kokuVkTap()
    end

    if kokuLastKey <= 0 or nowT - kokuLastKeyAt > 5.0 then return end

    local pg = LocalPlayer:FindFirstChild("PlayerGui")
    if kokuSideVisible(pg, nowT) then
        if nowT > kokuSeenUntil and nowT - kokuLastPromptAt > 0.30 then
            -- crescent just appeared: click M2 once, Click Delay ms later,
            -- and one back-up right click 60 ms after that. Every distinct
            -- show gets a click pair (key 2 has two shows), and watching
            -- goes on so one wrong image never stops the next click.
            kokuPrompts = kokuPrompts + 1
            kokuFallbackLeft = 0
            local d = math.floor(tonumber(opt("aba_koku_delay", DEFAULTS.aba_koku_delay)) or 120)
            if d < 0 then d = 0 end
            -- never push a click that is already pending further away
            if kokuClickAt == 0 and kokuAltAt == 0 then
                kokuClickAt = nowT + d / 1000
                kokuAltAt = kokuClickAt + 0.06
            end
            kokuSeenUntil = nowT + 0.25
            kokuLastPromptAt = nowT
        else
            -- still the same crescent show
            kokuSeenUntil = nowT + 0.20
        end
        return
    end
    -- no crescent seen: a few slow test clicks (not a fast spam), only
    -- until 4.5 s after the key press
    if kokuFallbackLeft > 0 and nowT >= kokuFallbackAt then
        if nowT - kokuLastKeyAt > 4.5 then
            kokuFallbackLeft = 0
        elseif kokuDoTap() then
            kokuFallbackLeft = kokuFallbackLeft - 1
            kokuFallbackAt = nowT + 0.22
        end
    end
end

-- ================= AUTO MIKU (RHYTHM / OSU CIRCLE TIMING) =================
-- Miku's moves open a rhythm prompt: a ring shrinks onto a hit circle.
-- Press the SAME move key again when the ring closes on the circle.
-- Rolling Girl has 4 sets of 3 circles; the bottom-up triangle is the
-- last set.
-- Detect: scan PlayerGui for square GUI objects. The shrinking one is
-- the ring, the static one at the same center is the hit circle.
-- Press when ring width reaches hit circle width x Close Size % (107).
-- Aim + Click mode: move the mouse to the circle and click M1 instead.
MIKU_VKS = { 0x31, 0x32, 0x33, 0x34 }
MIKU_CLASSES = {
    ImageLabel = true, ImageButton = true, Frame = true,
    CanvasGroup = true, ViewportFrame = true,
}
mikuLastKey = 0
mikuLastKeyAt = 0
mikuWasOn = false
mikuTrack = {}
mikuScanAt = 0
mikuQteAt = 0
mikuLastPressAt = 0
mikuPrompts = 0
mikuCands = 0
mikuLastDir = "-"
mikuPool = {}
mikuPoolAt = 0
mikuKnown = {}
mikuScanLogged = false
mikuRoots = {}
mikuRootKeys = {}
mikuTopKeys = nil
mikuChildKnown = {}
mikuProbeAt = 0
mikuNameProbeAt = 0
mikuNameProbe2At = 0
mikuChildProbeAt = 0
mikuKeyDown = nil
mikuRootGoodAt = 0

mikuLogAdd = tlog

function mikuClearDiscovery()
    mikuRoots = {}
    mikuRootKeys = {}
    mikuTopKeys = nil
    mikuChildKnown = {}
    mikuProbeAt = 0
    mikuNameProbeAt = 0
    mikuNameProbe2At = 0
    mikuChildProbeAt = 0
    mikuRootGoodAt = 0
end

-- clear only the found roots and probe timers; the screen baseline
-- (mikuTopKeys / mikuChildKnown) is kept as it is
function mikuResetRoots()
    mikuRoots = {}
    mikuRootKeys = {}
    mikuProbeAt = 0
    mikuNameProbeAt = 0
    mikuNameProbe2At = 0
    mikuChildProbeAt = 0
    mikuRootGoodAt = 0
end

function mikuResetState(quiet)
    if mikuKeyDown ~= nil then
        if type(keyrelease) == "function" then pcall(keyrelease, mikuKeyDown.vk) end
        mikuKeyDown = nil
    end
    mikuTrack = {}
    mikuLastKey = 0
    mikuLastKeyAt = 0
    mikuScanAt = 0
    mikuQteAt = 0
    mikuLastPressAt = 0
    mikuPrompts = 0
    mikuCands = 0
    mikuLastDir = "-"
    mikuPool = {}
    mikuPoolAt = 0
    mikuKnown = {}
    mikuScanLogged = false
    mikuClearDiscovery()
    if not quiet then print("[ABA] miku timing state reset") end
end

-- Frame-driven key tap: the key is released by updateMiku on a later
-- frame (never in a spawned thread). So the next press can never land
-- while the same key is still down, even at low FPS or after a hitch.
function mikuTapKey(vk)
    if type(keypress) ~= "function" then return false end
    if mikuKeyDown ~= nil then return false end
    local okP = pcall(keypress, vk)
    if not okP then return false end
    -- 30 ms hold: 2 frames, and a second ring still gets its press fast
    mikuKeyDown = { vk = vk, releaseAt = tick() + 0.03 }
    return true
end

function mikuFire(cx, cy, tag)
    if unloaded then return false end
    local nowT = tick()
    -- wait only while the key is still down (frame-driven release) or for
    -- a very short gap; two rings due together both get a press quickly
    if mikuKeyDown ~= nil or nowT - mikuLastPressAt < 0.03 then
        statSkipped = statSkipped + 1
        return false
    end
    local active = true
    if type(isrbxactive) == "function" then
        local okA, a = pcall(isrbxactive)
        if okA then active = a and true or false end
    end
    if not active then return false end
    local ok = false
    local aimMode = opt("aba_miku_aim", DEFAULTS.aba_miku_aim) and (type(mousemoveabs) == "function")
    if aimMode then
        local okM = pcall(mousemoveabs, math.floor(cx + 0.5), math.floor(cy + 0.5))
        if okM then
            ok = true
            task.spawn(function()
                wait(0.03)
                if unloaded then return end
                clickMouse("m1", 0)
            end)
        end
    end
    if not ok then
        local key = mikuLastKey
        if key >= 1 and key <= 4 then
            ok = mikuTapKey(MIKU_VKS[key])
        end
    end
    if ok then
        mikuPrompts = mikuPrompts + 1
        statHits = statHits + 1
        mikuLastPressAt = nowT
        return true
    end
    return false
end

-- one key poll for keys 1-4 (Kokushibo keys + Miku last move key)
function updateKeys(nowT)
    if type(iskeypressed) ~= "function" then return end
    local active = true
    if type(isrbxactive) == "function" then
        local okA, a = pcall(isrbxactive)
        if okA then active = a and true or false end
    end
    if not active then
        for i = 1, 4 do kokuKeyDown[i] = false end
        return
    end
    local kokuOn = opt("aba_kokushibo", DEFAULTS.aba_kokushibo)
    -- Only our own key that is still held down right now (mikuKeyDown, the
    -- 30 ms auto press) is ignored. A different move key pressed right after
    -- an auto press (ability 1 then ability 2 quickly) is always seen, so
    -- its QTE fires with the right key.
    for i = 1, 4 do
        local okK, kd = pcall(iskeypressed, KOKU_VKS[i])
        kd = okK and kd and true or false
        local ownInjected = (mikuKeyDown ~= nil) and (mikuKeyDown.vk == KOKU_VKS[i])
        if kd and not kokuKeyDown[i] and not ownInjected then
            mikuLastKey = i
            mikuLastKeyAt = nowT
            moveKeyAt = nowT
            if opt("aba_nanami", DEFAULTS.aba_nanami) then
                tlog("nanami key " .. tostring(i) .. " window start")
            end
            mikuScanLogged = false
            mikuPool = {}
            mikuPoolAt = 0
            -- clear the found roots but keep the screen baseline, so a QTE
            -- screen already on screen for this move is still seen as new
            mikuResetRoots()
            mikuLogAdd("move key " .. tostring(i) .. " pressed, miku " .. (opt("aba_miku", DEFAULTS.aba_miku) and "ON" or "OFF"))
            if kokuOn then kokuKeyPressed(i, nowT) end
        end
        kokuKeyDown[i] = kd
    end
end

-- Miku scanning is kept cheap. PlayerGui has 4000+ objects, so a full
-- scan blocks the loop for about a second. The QTE objects are created
-- new when the QTE starts (for example "Circle" and "Ring"). We find
-- their container with small probes and only track objects inside it.
MIKU_ROOT_CAP = 8
MIKU_BFS_CAP = 180

function mikuAddRoot(pg, root, why)
    if root == nil or root == pg then return end
    if #mikuRoots >= MIKU_ROOT_CAP then return end
    local rk = instKey(root)
    if mikuRootKeys[rk] then return end
    mikuRootKeys[rk] = true
    mikuRoots[#mikuRoots + 1] = root
    mikuPoolAt = 0
    local full = "?"
    pcall(function() full = root:GetFullName() end)
    mikuLogAdd("root " .. tostring(why) .. " " .. tostring(full))
end

function mikuLooksLikeQte(obj)
    local smallSide = screenW
    if screenH < smallSide then smallSide = screenH end
    local maxSide = smallSide * 0.5
    local x, y, w, h = absRect(obj)
    if not x or w < 16 or h < 16 or w > maxSide or h > maxSide then return false end
    local ratio = w / h
    if ratio < 0.72 or ratio > 1.38 then return false end
    local cx, cy = x + w * 0.5, y + h * 0.5
    if cx < -20 or cx > screenW + 20 or cy < -20 or cy > screenH + 20 then return false end
    return true
end

-- Add the containers around a QTE object: walk up from its parent.
-- Top-level screens (direct children of PlayerGui) are only added when
-- they are small, so the big HUD screen does not join the pool.
function mikuRootsFromObject(pg, obj, why)
    local par = readProp(obj, "Parent")
    local hops = 0
    while par ~= nil and par ~= pg and hops < 6 do
        local pp = readProp(par, "Parent")
        if pp == pg then
            local okC, ch = pcall(function() return par:GetChildren() end)
            local pnm = tostring(readProp(par, "Name") or "")
            -- do not add the big HUD screen: pool stays small and clean
            if okC and ch and #ch <= 32 and pnm ~= "HUD" then mikuAddRoot(pg, par, why) end
            break
        end
        mikuAddRoot(pg, par, why)
        par = pp
        hops = hops + 1
    end
end

-- A top-level screen that already holds a QTE-like circle or has a QTE
-- word in its name. Used on the first look after a move key press: some
-- moves open the QTE screen at once, before the first look, so it must
-- still become a root (it is not "new" against an empty baseline).
function mikuTopLooksQte(t)
    local n = string.lower(tostring(readProp(t, "Name") or ""))
    if string.find(n, "ring", 1, true) or string.find(n, "circle", 1, true)
        or string.find(n, "miku", 1, true) or string.find(n, "qte", 1, true)
        or string.find(n, "osu", 1, true) or string.find(n, "note", 1, true) then
        return true
    end
    local okK, tkids = pcall(function() return t:GetChildren() end)
    if not okK or not tkids then return false end
    if #tkids == 0 or #tkids > 60 then return false end
    local smallSide = screenW
    if screenH < smallSide then smallSide = screenH end
    local maxSide = smallSide * 0.5
    for j = 1, #tkids do
        local x, y, w, h = absRect(tkids[j])
        if x and w >= 64 and h >= 64 and w <= maxSide and h <= maxSide then
            local ratio = w / h
            if ratio >= 0.72 and ratio <= 1.38 then
                local cx, cy = x + w * 0.5, y + h * 0.5
                if cx >= -20 and cx <= screenW + 20 and cy >= -20 and cy <= screenH + 20 then
                    return true
                end
            end
        end
    end
    return false
end

function mikuDiscover(pg, nowT)
    local okC, kids = pcall(function() return pg:GetChildren() end)
    if not okC or not kids then return end
    local topNow = {}
    local topList = {}
    for i = 1, #kids do
        local k = kids[i]
        local kk = instKey(k)
        topNow[kk] = true
        topList[#topList + 1] = { obj = k, key = kk }
    end
    if mikuTopKeys ~= nil then
        for i = 1, #topList do
            if not mikuTopKeys[topList[i].key] then
                mikuAddRoot(pg, topList[i].obj, "new top")
            end
        end
    else
        -- first look after a move key press: keep a QTE screen that is
        -- already on screen (a move with a fast QTE would otherwise never
        -- be found, and every one of its rings would miss)
        for i = 1, #topList do
            if mikuTopLooksQte(topList[i].obj) then
                mikuAddRoot(pg, topList[i].obj, "first top")
            end
        end
    end
    mikuTopKeys = topNow

    local names = { "Ring", "Circle" }

    -- name probe 1: recursive FindFirstChild (works when Matcha supports it)
    if nowT - mikuNameProbeAt >= 0.3 then
        mikuNameProbeAt = nowT
        for i = 1, #names do
            local okF, found = pcall(function() return pg:FindFirstChild(names[i], true) end)
            if okF and found ~= nil and mikuLooksLikeQte(found) then
                mikuRootsFromObject(pg, found, "probe " .. names[i])
            end
        end
    end

    -- name probe 2: documented non-recursive FindFirstChild on top-level
    -- GUIs and their direct children (keeps running until a found root yields
    -- a QTE-named object, so a false root can never block it)
    if nowT - mikuRootGoodAt > 0.6 and nowT - mikuNameProbe2At >= 0.4 then
        mikuNameProbe2At = nowT
        local foundAny = false
        for i = 1, #topList do
            if foundAny then break end
            local tc = topList[i].obj
            local okK, kids2 = pcall(function() return tc:GetChildren() end)
            if okK and kids2 and #kids2 > 0 and #kids2 <= 60 then
                for ni = 1, #names do
                    local okF, f1 = pcall(function() return tc:FindFirstChild(names[ni]) end)
                    if okF and f1 ~= nil and mikuLooksLikeQte(f1) then
                        mikuRootsFromObject(pg, f1, "name1 " .. names[ni])
                        foundAny = true
                    end
                end
                if not foundAny then
                    for j = 1, #kids2 do
                        if foundAny then break end
                        local dc = kids2[j]
                        for ni = 1, #names do
                            local okF, f2 = pcall(function() return dc:FindFirstChild(names[ni]) end)
                            if okF and f2 ~= nil and mikuLooksLikeQte(f2) then
                                mikuRootsFromObject(pg, f2, "name2 " .. names[ni])
                                foundAny = true
                            end
                        end
                    end
                end
            end
        end
    end

    -- fallback: a new direct child under a top-level GUI (keeps running
    -- until a found root yields a QTE-named object)
    if nowT - mikuRootGoodAt > 0.6 and nowT - mikuChildProbeAt >= 0.35 then
        mikuChildProbeAt = nowT
        for i = 1, #topList do
            local tk = topList[i].key
            local okK, tkids = pcall(function() return topList[i].obj:GetChildren() end)
            if okK and tkids then
                local known = mikuChildKnown[tk]
                if known == nil then
                    known = {}
                    for j = 1, #tkids do known[instKey(tkids[j])] = true end
                    mikuChildKnown[tk] = known
                else
                    for j = 1, #tkids do
                        local ck = instKey(tkids[j])
                        if not known[ck] then
                            known[ck] = true
                            mikuAddRoot(pg, tkids[j], "new child")
                        end
                    end
                end
            end
        end
    end
end

function mikuScanRoots(pg)
    local pool = {}
    local seen = {}
    local smallSide = screenW
    if screenH < smallSide then smallSide = screenH end
    local maxSide = smallSide * 0.5
    local rootsNow = {}
    for i = 1, #mikuRoots do rootsNow[i] = mikuRoots[i] end
    for ri = 1, #rootsNow do
        local queue = { rootsNow[ri] }
        local qi = 1
        local visited = 0
        while qi <= #queue and visited < MIKU_BFS_CAP do
            local node = queue[qi]
            qi = qi + 1
            visited = visited + 1
            local cls = readProp(node, "ClassName")
            if cls ~= nil then
                if MIKU_CLASSES[cls] then
                    local x, y, w, h = absRect(node)
                    if x and w >= 16 and h >= 16 and w <= maxSide and h <= maxSide then
                        local ratio = w / h
                        if ratio >= 0.72 and ratio <= 1.38 then
                            local cx, cy = x + w * 0.5, y + h * 0.5
                            if cx >= -20 and cx <= screenW + 20 and cy >= -20 and cy <= screenH + 20 then
                                local key = instKey(node)
                                if not seen[key] and guiShown(node, pg, true) then
                                    seen[key] = true
                                    pool[#pool + 1] = {
                                        obj = node, key = key, cls = cls,
                                        name = tostring(readProp(node, "Name") or ""),
                                    }
                                    local nmLow = string.lower(pool[#pool].name)
                                    if string.find(nmLow, "ring", 1, true) or string.find(nmLow, "circle", 1, true)
                                        or string.find(nmLow, "point", 1, true) or string.find(nmLow, "note", 1, true) then
                                        mikuRootGoodAt = tick()
                                    end
                                end
                            end
                        end
                    end
                end
                local okCh, ch = pcall(function() return node:GetChildren() end)
                if okCh and ch then
                    for j = 1, #ch do
                        if #queue >= MIKU_BFS_CAP + 20 then break end
                        queue[#queue + 1] = ch[j]
                    end
                end
            end
        end
    end
    return pool
end

function mikuReadPool(pg)
    local list = {}
    local smallSide = screenW
    if screenH < smallSide then smallSide = screenH end
    local maxSide = smallSide * 0.5
    for i = 1, #mikuPool do
        local p = mikuPool[i]
        local x, y, w, h = absRect(p.obj)
        if x then
            if w >= 16 and h >= 16 and w <= maxSide and h <= maxSide then
                local cx, cy = x + w * 0.5, y + h * 0.5
                if cx >= -20 and cx <= screenW + 20 and cy >= -20 and cy <= screenH + 20 then
                    -- visibility was checked when the pool was built
                    -- (rebuilt every 0.18 s), so no per-scan ancestor reads
                    list[#list + 1] = { key = p.key, w = w, h = h, cx = cx, cy = cy, name = p.name }
                end
            end
        end
    end
    return list
end

function mikuFindBase(c, list, nowT)
    local best, bestD = nil, nil
    local startW = c.tr and c.tr.startW or c.w
    for _, o in ipairs(list) do
        if o.key ~= c.key then
            local dx, dy = o.cx - c.cx, o.cy - c.cy
            local d = math.sqrt(dx * dx + dy * dy)
            local lim = math.max(6, math.min(c.w, o.w) * 0.12)
            -- Real data: hit circle = 173; rings start at 221-268; stale
            -- rings from an old prompt sit at 184-230 at the same center;
            -- "Point" markers are 73. The hit circle is the SMALLEST stable
            -- circle (>= 96 px) that is smaller than the ring start.
            if d <= lim and o.w >= 96 and o.w <= startW * 0.95 then
                local stable = true
                -- only a real shrinking ring (>= 6 px total) is excluded;
                -- 1-2 px width noise on the hit circle must not drop the base
                if o.tr and (o.tr.shrinkSum or 0) >= 6 and (nowT - (o.tr.lastShrinkAt or 0)) <= 0.25 then stable = false end
                if stable then
                    if best == nil or o.w < best.w or (o.w == best.w and d < bestD) then
                        best, bestD = o, d
                    end
                end
            end
        end
    end
    return best
end

local function updateMiku(nowT)
    -- release the move key of the last press (every frame, also when off)
    if mikuKeyDown ~= nil and nowT >= mikuKeyDown.releaseAt then
        if type(keyrelease) == "function" then pcall(keyrelease, mikuKeyDown.vk) end
        mikuKeyDown = nil
    end
    if not opt("aba_miku", DEFAULTS.aba_miku) then
        if mikuWasOn then
            mikuTrack = {}
            mikuPool = {}
            mikuPoolAt = 0
            mikuCands = 0
            mikuLastDir = "-"
            mikuClearDiscovery()
            mikuLogAdd("miku OFF")
        end
        mikuWasOn = false
        mikuQteAt = 0
        return
    end
    if not mikuWasOn then
        mikuWasOn = true
        mikuTrack = {}
        mikuPool = {}
        mikuPoolAt = 0
        mikuQteAt = 0
        mikuCands = 0
        mikuLastDir = "-"
        mikuClearDiscovery()
        mikuLogAdd("miku ON")
    end

    local inKeyWindow = (mikuLastKey > 0) and (nowT - mikuLastKeyAt <= 5.0)
    local inQte = (nowT - mikuQteAt <= 2.5)
    if not inKeyWindow and not inQte then
        if (next(mikuTrack) ~= nil or #mikuRoots > 0 or mikuTopKeys ~= nil) and nowT - mikuScanAt > 0.6 then
            mikuTrack = {}
            mikuPool = {}
            mikuPoolAt = 0
            mikuCands = 0
            mikuClearDiscovery()
        end
        return
    end
    -- While the ring is shrinking (QTE active) read the pool EVERY frame:
    -- a 24 ms throttle skipped frames and made the press 1-2 frames late
    -- at random, so the same ring sometimes perfect, sometimes missed.
    local gap = 0.045
    if inQte then gap = 0 end
    if gap > 0 and nowT - mikuScanAt < gap then return end
    mikuScanAt = nowT

    local pg = LocalPlayer:FindFirstChild("PlayerGui")
    if not pg then return end

    -- cheap probes for the QTE container (~0.15 s)
    if nowT - mikuProbeAt >= 0.15 then
        mikuProbeAt = nowT
        mikuDiscover(pg, nowT)
    end

    -- (pool rebuild moved after the fire test so a rebuild frame can
    -- never delay the key press)
    local list = mikuReadPool(pg)
    mikuCands = #list

    local seen = {}
    for _, c in ipairs(list) do
        seen[c.key] = true
        local tr = mikuTrack[c.key]
        if tr == nil then
            tr = {
                startW = c.w, shrinkN = 0, shrinkSum = 0, fired = false, lastShrinkAt = 0,
                prevW = c.w, prevT = nowT, rate = 0, seenAt = nowT,
            }
            mikuTrack[c.key] = tr
        else
            local dt = nowT - tr.prevT
            if dt > 0.004 then
                local dw = c.w - tr.prevW
                if dw < -0.35 then
                    tr.shrinkN = tr.shrinkN + 1
                    -- shrink amount only counts inside one 0.25 s window, so
                    -- old 1 px noise can never add up and drop the hit circle
                    if nowT - (tr.lastShrinkAt or 0) > 0.25 then tr.shrinkSum = 0 end
                    tr.shrinkSum = (tr.shrinkSum or 0) - dw
                    tr.lastShrinkAt = nowT
                    mikuQteAt = nowT
                    local inst = dw / dt
                    if tr.shrinkN == 1 then
                        tr.rate = inst
                        mikuLogAdd(string.format("shrink %s %.0f->%.0f rate=%.0fpx/s", c.name, tr.startW, c.w, inst))
                    else
                        tr.rate = tr.rate * 0.6 + inst * 0.4
                    end
                    if c.w > tr.startW then tr.startW = c.w end
                elseif dw > math.max(0.8, c.w * 0.03) then
                    -- ring grew back: new circle (Rolling Girl next set)
                    if tr.fired or tr.shrinkN > 0 then mikuQteAt = nowT end
                    mikuLogAdd(string.format("grow %s %.0f->%.0f", c.name, tr.prevW, c.w))
                    tr.startW = c.w
                    tr.shrinkN = 0
                    tr.shrinkSum = 0
                    tr.rate = 0
                    tr.fired = false
                end
            end
            tr.prevW = c.w
            tr.prevT = nowT
            tr.seenAt = nowT
        end
        c.tr = tr
    end
    for k, tr in pairs(mikuTrack) do
        if not seen[k] and (nowT - tr.seenAt > 0.4) then
            mikuTrack[k] = nil
        end
    end

    local closePct = tonumber(opt("aba_miku_close", DEFAULTS.aba_miku_close)) or 107
    local offMs = tonumber(opt("aba_miku_offset", DEFAULTS.aba_miku_offset)) or 0
    for _, c in ipairs(list) do
        local tr = c.tr
        if tr and (not tr.fired) then
            local targetW, mode, minShrinks, base = nil, nil, nil, nil
            base = mikuFindBase(c, list, nowT)
            if base ~= nil then
                targetW = base.w * closePct / 100
                mode = "ring"
                minShrinks = 1
            else
                targetW = tr.startW * 0.72 * closePct / 100
                mode = "half"
                minShrinks = 3
            end
            if tr.shrinkN >= minShrinks then
                local thresh = targetW
                if tr.rate < -0.5 then
                    thresh = targetW + tr.rate * (offMs / 1000)
                end
                if c.w <= thresh then
                    -- only mark fired when the key was really sent;
                    -- a throttled press retries on the next scan
                    local sent = mikuFire(c.cx, c.cy, mode .. " " .. c.name)
                    if sent then
                        tr.fired = true
                        mikuQteAt = nowT
                        mikuLastDir = string.format("%s %.0f>%.0f", mode, tr.startW, c.w)
                        local baseTxt = "none"
                        if base ~= nil then baseTxt = string.format("%s w=%.0f", base.name, base.w) end
                        mikuLogAdd(string.format("FIRE %s key=%d %s %.0f->%.0f target=%.0f base=%s", mode, mikuLastKey, c.name, tr.startW, c.w, thresh, baseTxt))
                    end
                end
            end
        end
    end

    -- rebuild the small pool inside the QTE container(s), after the fire test
    if nowT - mikuPoolAt >= 0.18 then
        mikuPool = mikuScanRoots(pg)
        mikuPoolAt = nowT
        local nextKnown = {}
        local logged = 0
        local fresh = inKeyWindow or (nowT - mikuQteAt <= 2.5)
        if fresh and not mikuScanLogged then
            if #mikuRoots > 0 then
                mikuScanLogged = true
                mikuLogAdd(string.format("scan: pool=%d roots=%d", #mikuPool, #mikuRoots))
            elseif inKeyWindow and nowT - mikuLastKeyAt > 2.0 then
                mikuScanLogged = true
                mikuLogAdd("scan: no qte root found")
            end
        end
        for i = 1, #mikuPool do
            local p = mikuPool[i]
            nextKnown[p.key] = true
            local isNew = fresh and not mikuKnown[p.key]
            if isNew and logged < 8 then
                local rx, ry, rw, rh = absRect(p.obj)
                if rx then
                    logged = logged + 1
                    mikuLogAdd(string.format("new %s %s %.0fx%.0f @%.0f,%.0f", tostring(p.cls), p.name, rw, rh, rx, ry))
                end
            end
        end
        mikuKnown = nextKnown
    end
end

-- ================= TIMING GUIDE =================
local function buildGuideLines()
    local zd = string.format("%g", DEFAULTS.aba_zoom_drop)
    local zr = string.format("%g", DEFAULTS.aba_zoom_recover)
    local cd = string.format("%g", DEFAULTS.aba_click_delay)
    local kd = string.format("%g", DEFAULTS.aba_koku_delay)
    local mo = string.format("%g", DEFAULTS.aba_miku_offset)
    local mc = string.format("%g", DEFAULTS.aba_miku_close)
    return {
        "===== ABA TIMING GUIDE (CYBER DECK) =====",
        "ZOOM / BLACK FLASH (M1): Yuji Itadori, Aoi Todo, Nanami Black Flash, and",
        "  any move where the camera zooms in and then zooms back out.",
        "  Universal: the script learns your normal FOV (any FOV setting works).",
        "  1. Zoom in: FOV drops " .. zd .. "% under normal FOV (Zoom Arm Drop).",
        "  2. Zoom out: click M1 when FOV recovers " .. zr .. "% back to normal (Zoom Click Recover).",
        "     100% = click at full zoom out (right when the zoom ends).",
        "  Tune: Zoom Arm Drop = " .. zd .. "%, Zoom Click Recover = " .. zr .. "%, Click Delay = " .. cd .. " ms.",
        "NANAMI / RATIO BAR (M1): Bisecting Slash, 7:3 Combo, Ratio Technique.",
        "  The bar has 10 ticks. The red tick is number 7.",
        "  Click M1 when the Cutter slider is on the red Goal zone.",
        "  The bar is NanamiCutGUI on the target: M1 clicks when Cutter reaches Goal.",
        "KOKUSHIBO / MOON BREATHING (M2):",
        "  Yellow crescents show at the sides of the screen, then spiral away.",
        "  Press M2 (right click) after they show, before they spiral.",
        "  Script finds the crescent GUI (PlayerGui or character gui) and clicks",
        "  M2 once, " .. kd .. " ms after the crescent shows, plus one back-up right",
        "  click 60 ms later. Key 2 has two prompts: one click pair for each show.",
        "  If no crescent is seen: a few slow test clicks after 0.5 s (more for key 2).",
        "MIKU / RHYTHM QTE (move key or M1): Hatsune Miku.",
        "  Moves 1-4 open a rhythm prompt: a ring shrinks onto a hit circle.",
        "  Press the SAME move key again when the ring touches the hit circle border.",
        "  Script finds the ring + circle in PlayerGui, then re-presses your move key.",
        "  Tune: Timing Offset = " .. mo .. " ms (minus = early, plus = late), Close Size = " .. mc .. "%.",
        "  Close Size 100% = ring width equal to circle width. Real ring stops at about 106%.",
        "  Aim + Click mode: moves the mouse to the circle and clicks M1 instead.",
        "  Rolling Girl: 4 sets of 3 circles. The bottom-up triangle is the last set.",
        "  Check HUD: MIKU hits N goes up when the script sends the key.",
        "OTHER CHARACTERS: Tengen Uzui (C/V rhythm) uses screen prompts too.",
        "  He is not in this script.",
    }
end

local function printGuide()
    for _, line in ipairs(buildGuideLines()) do
        print("[ABA] " .. line)
    end
end

local function copyGuide()
    local txt = table.concat(buildGuideLines(), "\n")
    if type(setclipboard) == "function" then
        pcall(setclipboard, txt)
        print("[ABA] timing guide copied to clipboard")
    else
        print("[ABA] setclipboard is not available")
    end
end

local function resetStats()
    statHits = 0
    statSkipped = 0
    print("[ABA] stats reset")
end

local function resetTimingState()
    resetZoom()
    zoomLastClick = 0
    nanamiLastClick = 0
    nanamiGui = nil
    nanamiClearCut()
    nanamiBars = 0
    kokuSeen = {}
    kokuLastKey = 0
    kokuLastKeyAt = 0
    kokuPrompts = 0
    kokuLastPromptAt = 0
    kokuLastTapAt = 0
    if kokuVkDown ~= nil then
        if type(keyrelease) == "function" then pcall(keyrelease, 0x02) end
        kokuVkDown = nil
    end
    kokuClickAt = 0
    kokuAltAt = 0
    kokuSeenUntil = 0
    kokuFallbackAt = 0
    kokuFallbackLeft = 0
    kokuHrpList = nil
    kokuHrpAt = 0
    guiWatchReset()
    mikuResetState(true)
    tlog("timings reset")
    print("[ABA] timing state reset")
end

-- ================= TIMING HUD =================
local HUD_X, HUD_Y = 28, 124
local HUD_W, HUD_H = 330, 180
local hudPanel = nil
local hudEdge = nil
local hudTitle = nil
local hudZoomText = nil
local hudNanamiText = nil
local hudKokuText = nil
local hudMikuText = nil
local hudStatsText = nil
local hudLastAt = 0

-- one property per pcall: a missing Drawing property must not stop the rest
local function setProp(obj, k, v)
    if obj == nil then return end
    pcall(function() obj[k] = v end)
end

local function newHudText(text, x, y, color, size)
    local ok, t = pcall(function() return Drawing.new("Text") end)
    if not ok or not t then return nil end
    setProp(t, "Text", text)
    setProp(t, "Color", color)
    setProp(t, "Font", FONT_TXT)
    setProp(t, "FontSize", size or 12)
    setProp(t, "Outline", true)
    setProp(t, "Center", false)
    setProp(t, "ZIndex", 3)
    setProp(t, "Position", Vector2.new(x, y))
    setProp(t, "Visible", false)
    return t
end

local function buildHud()
    local okP, panel = pcall(function() return Drawing.new("Square") end)
    if okP and panel then
        hudPanel = panel
        setProp(panel, "Color", Col.bg)
        setProp(panel, "Filled", true)
        setProp(panel, "Transparency", 0.35)
        setProp(panel, "Size", Vector2.new(HUD_W, HUD_H))
        setProp(panel, "Position", Vector2.new(HUD_X - 10, HUD_Y - 10))
        setProp(panel, "ZIndex", 2)
        setProp(panel, "Visible", false)
    end
    local okE, edge = pcall(function() return Drawing.new("Line") end)
    if okE and edge then
        hudEdge = edge
        setProp(edge, "Color", ACC[1])
        setProp(edge, "Thickness", 2)
        setProp(edge, "Transparency", 0.4)
        setProp(edge, "From", Vector2.new(HUD_X - 10, HUD_Y - 10))
        setProp(edge, "To", Vector2.new(HUD_X - 10 + HUD_W, HUD_Y - 10))
        setProp(edge, "Visible", false)
    end
    -- 28 px per line: stays readable even if the font is taller than asked
    hudTitle = newHudText("TIMING MONITOR", HUD_X, HUD_Y, ACC[1], 11)
    hudZoomText = newHudText("ZOOM    off", HUD_X, HUD_Y + 28, Col.text, 12)
    hudNanamiText = newHudText("NANAMI  off", HUD_X, HUD_Y + 56, Col.text, 12)
    hudKokuText = newHudText("KOKU    off", HUD_X, HUD_Y + 84, Col.text, 12)
    hudMikuText = newHudText("MIKU    off", HUD_X, HUD_Y + 112, Col.text, 12)
    hudStatsText = newHudText("STATS   hits 0  skip 0  in 0 ms", HUD_X, HUD_Y + 142, Col.dim, 11)
end

buildHud()

-- every HUD drawing in one list (visibility + unload)
local HUD_OBS = { hudPanel, hudEdge, hudTitle, hudZoomText, hudNanamiText, hudKokuText, hudMikuText, hudStatsText }
local hudShown = false

local function setHudVisible(show)
    if show == hudShown then return end
    hudShown = show
    for i = 1, #HUD_OBS do
        local o = HUD_OBS[i]
        if o then pcall(function() o.Visible = show end) end
    end
end

local function updateHud(cam)
    local show = opt("aba_hud", DEFAULTS.aba_hud) and true or false
    setHudVisible(show)
    if not show then return end
    local nowT = tick()
    if nowT - hudLastAt < 0.08 then return end
    hudLastAt = nowT

    local fov = readProp(cam, "FieldOfView")
    if type(fov) ~= "number" then fov = 0 end

    local zline
    if not opt("aba_blackflash", DEFAULTS.aba_blackflash) then
        zline = string.format("ZOOM off  FOV %.1f", fov)
    elseif zoomBase == nil then
        zline = string.format("ZOOM learn  FOV %.1f", fov)
    else
        zline = string.format("ZOOM %s  FOV %.1f  b%.1f m%.1f", string.upper(zoomPhase), fov, zoomBase, zoomMin)
    end

    local nline
    if not opt("aba_nanami", DEFAULTS.aba_nanami) then
        nline = "NANAMI off"
    elseif nanamiGui == nil then
        nline = "NANAMI ready"
    elseif nanamiBars > 0 then
        nline = "NANAMI IN ZONE"
    else
        nline = "NANAMI bar open"
    end

    local kline
    if not opt("aba_kokushibo", DEFAULTS.aba_kokushibo) then
        kline = "KOKU off"
    else
        kline = string.format("KOKU on  prompts %d", kokuPrompts)
    end

    local mline
    if not opt("aba_miku", DEFAULTS.aba_miku) then
        mline = "MIKU off"
    elseif mikuLastKey == 0 then
        mline = "MIKU ready"
    else
        mline = string.format("MIKU hits %d key %d", mikuPrompts, mikuLastKey)
    end

    local cd = math.floor(tonumber(opt("aba_click_delay", DEFAULTS.aba_click_delay)) or 0)
    local sline = string.format("STATS hits %d skip %d in %d ms", statHits, statSkipped, pingMs() + cd)
    if hudZoomText then pcall(function() hudZoomText.Text = zline end) end
    if hudNanamiText then pcall(function() hudNanamiText.Text = nline end) end
    if hudKokuText then pcall(function() hudKokuText.Text = kline end) end
    if hudMikuText then pcall(function() hudMikuText.Text = mline end) end
    if hudStatsText then pcall(function() hudStatsText.Text = sline end) end
    -- re-apply positions every update: cheap safety so the HUD can never pile up
    setProp(hudTitle, "Position", Vector2.new(HUD_X, HUD_Y))
    setProp(hudZoomText, "Position", Vector2.new(HUD_X, HUD_Y + 28))
    setProp(hudNanamiText, "Position", Vector2.new(HUD_X, HUD_Y + 56))
    setProp(hudKokuText, "Position", Vector2.new(HUD_X, HUD_Y + 84))
    setProp(hudMikuText, "Position", Vector2.new(HUD_X, HUD_Y + 112))
    setProp(hudStatsText, "Position", Vector2.new(HUD_X, HUD_Y + 142))
end

-- ================= LIVE STATS (header HUD) =================
local hudPing = 0
local hudAuto = 0
local hudFov = 0

local function refreshHudStats()
    hudPing = pingMs()
    local auto = 0
    if opt("aba_blackflash", DEFAULTS.aba_blackflash) then auto = auto + 1 end
    if opt("aba_nanami", DEFAULTS.aba_nanami) then auto = auto + 1 end
    if opt("aba_kokushibo", DEFAULTS.aba_kokushibo) then auto = auto + 1 end
    if opt("aba_miku", DEFAULTS.aba_miku) then auto = auto + 1 end
    hudAuto = auto
    local cam = workspace.CurrentCamera
    if cam then
        local fov = readProp(cam, "FieldOfView")
        if type(fov) == "number" then hudFov = fov end
    end
end

------------------------------------------------------
-- OWN MENU v4 "CYBER DECK" (Drawing API, works in Matcha)
-- Slanted HUD window with live stats, scanline, glow tabs,
-- chips, switches and sliders.
------------------------------------------------------
local MENU_W, MENU_H = 560, 600
local MENU_X, MENU_Y = 330, 110
local SKEW = 26
local HEADER_H = 70
local FOOTER_H = 30
local CHIP_Y = HEADER_H + 10
local CHIP_H = 30
local CHIP_W = 112
local CHIP_GAP = 8
local CHIP_X0 = 34
local CONTENT_Y = HEADER_H + 52
local ROW_X = 30
local ROW_W = MENU_W - ROW_X - 24

local menuVisible = true
local activePage = 1
local drawObs, movables = {}, {}
local tabs = {}
local pages = {}
local allItems = {}
local pulseObs = {}
local menuBgObs = {}

local function draw(kind, props, relX, relY, page)
    local ok, obj = pcall(function() return Drawing.new(kind) end)
    if not ok or not obj then return nil end
    for k, v in pairs(props or {}) do pcall(function() obj[k] = v end) end
    pcall(function() obj.Visible = menuVisible end)
    drawObs[#drawObs + 1] = { obj = obj, page = page }
    if relX and relY then
        movables[#movables + 1] = { obj = obj, relX = relX, relY = relY }
        pcall(function() obj.Position = Vector2.new(MENU_X + relX, MENU_Y + relY) end)
    end
    return obj
end

local function drawLine(props, fx, fy, tx, ty, page)
    local ok, obj = pcall(function() return Drawing.new("Line") end)
    if not ok or not obj then return nil end
    for k, v in pairs(props or {}) do pcall(function() obj[k] = v end) end
    pcall(function() obj.Visible = menuVisible end)
    drawObs[#drawObs + 1] = { obj = obj, page = page }
    movables[#movables + 1] = { obj = obj, relFromX = fx, relFromY = fy, relToX = tx, relToY = ty }
    pcall(function()
        obj.From = Vector2.new(MENU_X + fx, MENU_Y + fy)
        obj.To = Vector2.new(MENU_X + tx, MENU_Y + ty)
    end)
    return obj
end

local function drawTri(color, p1, p2, p3, page, z, trans)
    local ok, obj = pcall(function() return Drawing.new("Triangle") end)
    if not ok or not obj then return nil end
    pcall(function()
        obj.Color = color
        obj.Transparency = trans or 0
        obj.ZIndex = z or 1
        obj.Visible = menuVisible
        obj.PointA = Vector2.new(MENU_X + p1[1], MENU_Y + p1[2])
        obj.PointB = Vector2.new(MENU_X + p2[1], MENU_Y + p2[2])
        obj.PointC = Vector2.new(MENU_X + p3[1], MENU_Y + p3[2])
    end)
    drawObs[#drawObs + 1] = { obj = obj, page = page }
    movables[#movables + 1] = { obj = obj, pts = { p1, p2, p3 } }
    return obj
end

local function quad(color, p1, p2, p3, p4, z, trans)
    local a = drawTri(color, p1, p2, p3, nil, z, trans)
    local b = drawTri(color, p1, p3, p4, nil, z, trans)
    return a, b
end

local function edgeL(y) return SKEW * (1 - y / MENU_H) end
local function edgeR(y) return MENU_W - SKEW * (y / MENU_H) end

-- collect background shapes for the Menu Opacity slider
local function addBg(...)
    for i = 1, select("#", ...) do
        local o = select(i, ...)
        if o then
            local base = readProp(o, "Transparency")
            if type(base) ~= "number" then base = 0 end
            menuBgObs[#menuBgObs + 1] = { obj = o, base = base }
        end
    end
end

local function unloadScript()
    if unloaded then return end
    unloaded = true
    -- let go of a move key that is still held by a Miku tap, and of any
    -- mouse button that is still held by a click
    pcall(mikuResetState, true)
    releaseHold("m1")
    releaseHold("m2")
    if kokuVkDown ~= nil then
        if type(keyrelease) == "function" then pcall(keyrelease, 0x02) end
        kokuVkDown = nil
    end
    Settings.aba_blackflash = false
    Settings.aba_nanami = false
    Settings.aba_kokushibo = false
    Settings.aba_miku = false
    if mainConn then
        pcall(function() mainConn:Disconnect() end)
        mainConn = nil
    end
    for i = #drawObs, 1, -1 do
        local e = drawObs[i]
        if e and e.obj then
            pcall(function() e.obj:Remove() end)
        end
    end
    drawObs = {}
    movables = {}
    menuBgObs = {}
    tabs = {}
    pulseObs = {}
    for i = 1, #HUD_OBS do
        local o = HUD_OBS[i]
        if o then
            pcall(function() o.Visible = false end)
            pcall(function() o:Remove() end)
        end
    end
    menuVisible = false
    hudShown = false
    print("[ABA] script unloaded")
    if type(notify) == "function" then
        pcall(notify, "ABA CYBER DECK unloaded", "Anime Battle Arena", 3)
    end
end

pages = {
    {
        name = "TIMING", accent = ACC[1], accentDim = ACC_DIM[1],
        items = {
            { kind = "toggle", id = "aba_blackflash", label = "Auto Black Flash (zoom)", default = DEFAULTS.aba_blackflash, key = "F7", keyvk = 0x76 },
            { kind = "toggle", id = "aba_nanami", label = "Auto Nanami (7:3 bar)", default = DEFAULTS.aba_nanami, key = "F8", keyvk = 0x77 },
            { kind = "toggle", id = "aba_kokushibo", label = "Auto Kokushibo (M2)", default = DEFAULTS.aba_kokushibo, key = "F6", keyvk = 0x75 },
            { kind = "slider", id = "aba_zoom_drop", label = "Zoom Arm Drop (%)", min = 3, max = 40, default = DEFAULTS.aba_zoom_drop, fmt = "%d", int = true },
            { kind = "slider", id = "aba_zoom_recover", label = "Zoom Click Recover (%)", min = 50, max = 100, default = DEFAULTS.aba_zoom_recover, fmt = "%d", int = true },
            { kind = "slider", id = "aba_click_delay", label = "Click Delay (ms)", min = 0, max = 150, default = DEFAULTS.aba_click_delay, fmt = "%d", int = true },
            { kind = "slider", id = "aba_koku_delay", label = "Kokushibo Click Delay (ms)", min = 0, max = 400, default = DEFAULTS.aba_koku_delay, fmt = "%d", int = true },
        },
    },
    {
        name = "TOOLS", accent = ACC[2], accentDim = ACC_DIM[2],
        items = {
            { kind = "toggle", id = "aba_hud", label = "Timing HUD (on screen)", default = DEFAULTS.aba_hud },
            { kind = "slider", id = "aba_menu_opacity", label = "Menu Opacity", min = 30, max = 100, default = DEFAULTS.aba_menu_opacity, fmt = "%d%%", int = true },
            { kind = "button", label = "Reset Stats", fn = function() resetStats() end },
            { kind = "button", label = "Reset Timings", fn = function() resetTimingState() end },
            { kind = "button", label = "Print Timing Guide", fn = function() printGuide() end },
            { kind = "button", label = "Copy Timing Guide", fn = function() copyGuide() end },
            { kind = "button", label = "Unload Script", fn = function() unloadScript() end },
        },
    },
    {
        name = "MIKU", accent = ACC[3], accentDim = ACC_DIM[3],
        items = {
            { kind = "toggle", id = "aba_miku", label = "Auto Miku Timing (rhythm)", default = DEFAULTS.aba_miku, key = "F5", keyvk = 0x74 },
            { kind = "toggle", id = "aba_miku_aim", label = "Miku Aim + Click (M1 mode)", default = DEFAULTS.aba_miku_aim },
            { kind = "slider", id = "aba_miku_offset", label = "Miku Timing Offset (ms)", min = -200, max = 200, default = DEFAULTS.aba_miku_offset, fmt = "%d", int = true },
            { kind = "slider", id = "aba_miku_close", label = "Miku Close Size (%)", min = 60, max = 140, default = DEFAULTS.aba_miku_close, fmt = "%d", int = true },
            { kind = "button", label = "Reset Miku State", fn = function() mikuResetState() end },
        },
    },
}

local function rowH(it)
    if it.kind == "slider" then return 46 end
    return 36
end
local function rowStep(it)
    if it.kind == "slider" then return 51 end
    return 41
end

for pi, pg in ipairs(pages) do
    local y = CONTENT_Y
    for _, it in ipairs(pg.items) do
        it.relX = ROW_X
        it.relY = y
        it.relW = ROW_W
        it.relH = rowH(it)
        it.pageIdx = pi
        it.accent = pg.accent
        it.accentDim = pg.accentDim
        y = y + rowStep(it)
    end
end

-- ===== slanted window shell =====
addBg(quad(ACC[2], { SKEW - 6, -6 }, { MENU_W + 6, -6 }, { MENU_W - SKEW + 6, MENU_H + 6 }, { -6, MENU_H + 6 }, 0, 0.9))
addBg(quad(Col.bg, { SKEW, 0 }, { MENU_W, 0 }, { MENU_W - SKEW, MENU_H }, { 0, MENU_H }, 1, 0))
local hy = HEADER_H
addBg(quad(Col.header, { SKEW, 0 }, { MENU_W, 0 }, { edgeR(hy), hy }, { edgeL(hy), hy }, 2, 0))
drawLine({ Color = Col.track, Thickness = 1, ZIndex = 3 }, edgeL(MENU_H - FOOTER_H), MENU_H - FOOTER_H, edgeR(MENU_H - FOOTER_H), MENU_H - FOOTER_H)

-- neon edge lines
drawLine({ Color = ACC[1], Thickness = 2, Transparency = 0.35, ZIndex = 4 }, SKEW, 0, MENU_W, 0)
drawLine({ Color = ACC[3], Thickness = 2, Transparency = 0.35, ZIndex = 4 }, MENU_W - SKEW, MENU_H, 0, MENU_H)
drawLine({ Color = ACC[2], Thickness = 1, Transparency = 0.5, ZIndex = 4 }, SKEW, 0, 0, MENU_H)
drawLine({ Color = ACC[2], Thickness = 1, Transparency = 0.5, ZIndex = 4 }, MENU_W, 0, MENU_W - SKEW, MENU_H)
local headerGlow = drawLine({ Color = ACC[1], Thickness = 2, Transparency = 0.25, ZIndex = 4 }, edgeL(hy), hy, edgeR(hy), hy)

-- corner brackets
local function bracket(x, y, dx, dy)
    drawLine({ Color = ACC[1], Thickness = 2, Transparency = 0.22, ZIndex = 4 }, x, y, x + dx, y)
    drawLine({ Color = ACC[1], Thickness = 2, Transparency = 0.22, ZIndex = 4 }, x, y, x, y + dy)
end
bracket(-10, -10, 22, 22)
bracket(MENU_W + 10, -10, -22, 22)
bracket(-10, MENU_H + 10, 22, -22)
bracket(MENU_W + 10, MENU_H + 10, -22, -22)

-- diagonal stripes + rings in the header
for i = 0, 2 do
    drawLine({ Color = ACC[i + 1], Thickness = 3, Transparency = 0.45, ZIndex = 2 }, MENU_W - 250 + i * 34, 2, MENU_W - 180 + i * 34, HEADER_H - 2)
end
draw("Circle", { Color = ACC[1], Thickness = 2, Transparency = 0.35, Radius = 26, NumSides = 40, ZIndex = 3 }, MENU_W - 74, HEADER_H / 2 - 26)
draw("Circle", { Color = ACC[3], Thickness = 1, Transparency = 0.5, Radius = 15, NumSides = 30, ZIndex = 3 }, MENU_W - 63, HEADER_H / 2 - 15)

-- header text
draw("Text", { Text = "ABA", Color = Col.white, Font = FONT_HEAD, FontSize = 32, Outline = false, ZIndex = 5 }, 42, 6)
draw("Text", { Text = "ANIME BATTLE ARENA  //  CYBER DECK", Color = ACC[1], Font = FONT_TXT, FontSize = 11, Outline = false, ZIndex = 5 }, 44, 48)

-- live stats in the header
local statText1 = draw("Text", { Text = "FOV --   PING --", Color = Col.dim, Font = FONT_TXT, FontSize = 11, Outline = false, ZIndex = 5 }, MENU_W - 330, 10)
local statText2 = draw("Text", { Text = "TIMING 0/4 ON", Color = Col.dim, Font = FONT_TXT, FontSize = 11, Outline = false, ZIndex = 5 }, MENU_W - 330, 27)

-- footer
local dot = draw("Square", { Color = Col.online, Filled = true, Size = Vector2.new(8, 8), ZIndex = 4 }, 34, MENU_H - 23)
pulseObs[#pulseObs + 1] = dot
draw("Text", { Text = "SYSTEM ONLINE", Color = Col.dim, Font = FONT_TXT, FontSize = 11, Outline = false, ZIndex = 5 }, 48, MENU_H - 24)
draw("Text", { Text = "RightShift hide/show  //  drag header", Color = Col.dim, Font = FONT_TXT, FontSize = 11, Outline = false, ZIndex = 5 }, MENU_W - 252, MENU_H - 24)

-- ===== chip tabs =====
for i, pg in ipairs(pages) do
    local tx = CHIP_X0 + (i - 1) * (CHIP_W + CHIP_GAP)
    local t = {}
    t.glow = draw("Square", { Color = pg.accent, Filled = true, Size = Vector2.new(CHIP_W, 2), Transparency = 0.2, ZIndex = 4 }, tx, CHIP_Y + CHIP_H)
    t.bg = draw("Square", { Color = Col.panel, Filled = true, Size = Vector2.new(CHIP_W, CHIP_H), ZIndex = 3 }, tx, CHIP_Y)
    addBg(t.bg)
    t.label = draw("Text", { Text = pg.name, Color = Col.dim, Font = FONT_HEAD, FontSize = 14, Outline = false, ZIndex = 5 }, tx + 14, CHIP_Y + 8)
    t.relX = tx
    t.relY = CHIP_Y
    t.relW = CHIP_W
    t.relH = CHIP_H
    t.page = pg
    t.index = i
    tabs[#tabs + 1] = t
end
draw("Text", { Text = "v4", Color = Col.dim, Font = FONT_TXT, FontSize = 11, Outline = false, ZIndex = 5 }, MENU_W - 64, MENU_H - 24)

-- scanline that slowly slides down the body
local scanBar = draw("Square", { Color = ACC[1], Transparency = 0.94, Filled = true, Size = Vector2.new(MENU_W - 2 * SKEW - 16, 20), ZIndex = 4 }, SKEW + 8, CONTENT_Y)

-- ===== page items =====
local knobMovables = {}

for pi, pg in ipairs(pages) do
    for _, it in ipairs(pg.items) do
        local rx, ry, rw = it.relX, it.relY, it.relW
        local acc = it.accent
        it.edge = draw("Square", { Color = it.accentDim, Filled = true, Size = Vector2.new(3, it.relH), ZIndex = 3 }, rx, ry, pi)
        it.bg = draw("Square", { Color = Col.panel, Filled = true, Size = Vector2.new(rw, it.relH), ZIndex = 2 }, rx, ry, pi)
        addBg(it.bg)
        if it.kind == "toggle" then
            if it.label and it.label ~= "" then
                draw("Text", { Text = it.label, Color = Col.text, Font = FONT_TXT, FontSize = 14, Outline = false, ZIndex = 5 }, rx + 16, ry + 10, pi)
            end
            local swX = rx + rw - 56
            if it.key then
                local chipX = swX - 46
                it.keyBox = draw("Square", { Color = acc, Filled = false, Thickness = 1, Size = Vector2.new(34, 18), ZIndex = 4 }, chipX, ry + 9, pi)
                it.keyText = draw("Text", { Text = it.key, Color = acc, Font = FONT_HEAD, FontSize = 11, Outline = false, Center = true, ZIndex = 5 }, chipX + 17, ry + 11, pi)
            end
            it.swGlow = draw("Square", { Color = acc, Filled = true, Size = Vector2.new(18, 18), Transparency = 1, ZIndex = 3 }, swX - 1, ry + 9, pi)
            it.swTrack = draw("Square", { Color = Col.track, Filled = true, Size = Vector2.new(40, 16), ZIndex = 3 }, swX, ry + 10, pi)
            it.swThumb = draw("Square", { Color = Col.dim, Filled = true, Size = Vector2.new(12, 12), ZIndex = 4 }, swX + 2, ry + 12, pi)
            it.swX = swX
        elseif it.kind == "slider" then
            draw("Text", { Text = it.label, Color = Col.text, Font = FONT_TXT, FontSize = 13, Outline = false, ZIndex = 5 }, rx + 16, ry + 6, pi)
            it.value = draw("Text", { Text = "", Color = acc, Font = FONT_TXT, FontSize = 13, Outline = false, ZIndex = 5 }, rx + rw - 74, ry + 6, pi)
            draw("Square", { Color = Col.track, Filled = true, Size = Vector2.new(rw - 32, 4), ZIndex = 2 }, rx + 16, ry + 33, pi)
            it.fill = draw("Square", { Color = acc, Filled = true, Size = Vector2.new(0, 4), ZIndex = 3 }, rx + 16, ry + 33, pi)
            it.glow = draw("Square", { Color = acc, Filled = true, Transparency = 0.6, Size = Vector2.new(10, 14), ZIndex = 3 }, rx + 16, ry + 28, pi)
            it.thumb = draw("Square", { Color = Col.white, Filled = true, Size = Vector2.new(4, 14), ZIndex = 4 }, rx + 16, ry + 28, pi)
            knobMovables[it] = true
        elseif it.kind == "button" then
            it.labelObj = draw("Text", { Text = "+  " .. it.label, Color = acc, Font = FONT_TXT, FontSize = 13, Outline = false, ZIndex = 5 }, rx + 16, ry + 10, pi)
        end
        allItems[#allItems + 1] = it
    end
end

local function refreshToggle(it)
    local on = opt(it.id, it.default) and true or false
    pcall(function()
        if it.swTrack then it.swTrack.Color = on and it.accentDim or Col.track end
        if it.edge then it.edge.Color = on and it.accent or it.accentDim end
        if it.swThumb then
            it.swThumb.Color = on and it.accent or Col.dim
            it.swThumb.Position = Vector2.new(MENU_X + (on and (it.swX + 26) or (it.swX + 2)), MENU_Y + it.relY + 12)
        end
        if it.swGlow then
            it.swGlow.Position = Vector2.new(MENU_X + (on and (it.swX + 23) or (it.swX - 1)), MENU_Y + it.relY + 9)
            it.swGlow.Transparency = on and 0.55 or 1
        end
    end)
end

local function toggleItem(it)
    local newVal = not (opt(it.id, it.default) and true or false)
    Settings[it.id] = newVal
    echo(it.id, newVal)
    refreshToggle(it)
end

local function refreshSlider(it)
    local v = tonumber(opt(it.id, it.default)) or it.default
    local tw = it.relW - 32
    local frac = (v - it.min) / (it.max - it.min)
    if frac < 0 then frac = 0 elseif frac > 1 then frac = 1 end
    local fx = it.relX + 16 + tw * frac
    pcall(function()
        it.fill.Size = Vector2.new(math.max(0.1, tw * frac), 4)
        it.value.Text = string.format(it.fmt, v)
        it.glow.Position = Vector2.new(MENU_X + fx - 5, MENU_Y + it.relY + 28)
        it.thumb.Position = Vector2.new(MENU_X + fx - 2, MENU_Y + it.relY + 28)
    end)
end

for _, it in ipairs(allItems) do
    if it.kind == "toggle" then refreshToggle(it) elseif it.kind == "slider" then refreshSlider(it) end
end

-- quick-toggle hotkeys (F6 / F7 / F8)
local HOTKEY_LIST = {}
for _, it in ipairs(allItems) do
    if it.kind == "toggle" and it.keyvk then
        HOTKEY_LIST[#HOTKEY_LIST + 1] = it
    end
end

-- Menu Opacity slider: changes the transparency of menu backgrounds
local lastMenuOpacity = -1
local function applyMenuOpacity()
    local pct = tonumber(opt("aba_menu_opacity", DEFAULTS.aba_menu_opacity)) or 92
    pct = math.floor(pct + 0.5)
    if pct < 10 then pct = 10 elseif pct > 100 then pct = 100 end
    if pct == lastMenuOpacity then return end
    lastMenuOpacity = pct
    local k = pct / 100
    for i = 1, #menuBgObs do
        local e = menuBgObs[i]
        if e and e.obj then
            local tr = 1 - k * (1 - e.base)
            pcall(function() e.obj.Transparency = tr end)
        end
    end
end
applyMenuOpacity()

local function applyVisibility()
    for _, e in ipairs(drawObs) do
        local vis = menuVisible and (e.page == nil or e.page == activePage)
        pcall(function() e.obj.Visible = vis end)
    end
    -- tab glows are page-less (always visible), only the active one shows
    for _, t in ipairs(tabs) do
        pcall(function() t.glow.Visible = menuVisible and t.index == activePage end)
    end
end

local function refreshTabs()
    for _, t in ipairs(tabs) do
        local active = (t.index == activePage)
        pcall(function()
            t.bg.Color = active and t.page.accent or Col.panel
            t.label.Color = active and Col.dark or Col.dim
        end)
    end
end

applyVisibility()
refreshTabs()
print("[ABA] cyber deck menu v4 built")

local function pointIn(px, py, rx, ry, rw, rh)
    return px >= MENU_X + rx and px <= MENU_X + rx + rw and py >= MENU_Y + ry and py <= MENU_Y + ry + rh
end

local function tabAt(px, py)
    for _, t in ipairs(tabs) do
        if pointIn(px, py, t.relX, t.relY, t.relW, t.relH) then return t end
    end
    return nil
end

local function itemAt(px, py)
    local pg = pages[activePage]
    for _, it in ipairs(pg.items) do
        if pointIn(px, py, it.relX, it.relY, it.relW, it.relH) then return it end
    end
    return nil
end

local function setSliderFromMouse(it, mx)
    local tw = it.relW - 32
    local frac = (mx - (MENU_X + it.relX + 16)) / tw
    if frac < 0 then frac = 0 elseif frac > 1 then frac = 1 end
    local v = it.min + frac * (it.max - it.min)
    if it.int then v = math.floor(v + 0.5) end
    Settings[it.id] = v
    refreshSlider(it)
end

-- menu loop: input + animations
task.spawn(function()
    local prevDown = false
    local prevShow = false
    local dragging = false
    local dragOffX, dragOffY = 0, 0
    local sliderDrag = nil
    local hoveredItem = nil
    local hoveredTab = nil
    local frame = 0
    local lastStat = 0

    while not unloaded do
        wait(0.016)
        frame = frame + 1
        local okLoop = pcall(function()
            local nowT = tick()

            -- pulse status dot + header glow (only while the menu is shown)
            if menuVisible and frame % 3 == 1 then
                local a = 0.45 + 0.45 * math.sin(nowT * 4)
                for _, o in ipairs(pulseObs) do pcall(function() o.Transparency = a end) end
                if headerGlow then headerGlow.Transparency = 0.2 + 0.2 * math.sin(nowT * 3) end
            end

            -- scanline
            if menuVisible and scanBar then
                local phase = (nowT % 5) / 5
                scanBar.Position = Vector2.new(MENU_X + SKEW + 8, MENU_Y + CONTENT_Y + phase * (MENU_H - FOOTER_H - 26 - CONTENT_Y))
            end

            -- live stats refresh ~3x per second
            if nowT - lastStat > 0.3 then
                lastStat = nowT
                refreshHudStats()
                if statText1 then statText1.Text = string.format("FOV %d   PING %d MS", math.floor(hudFov + 0.5), hudPing) end
                if statText2 then statText2.Text = string.format("TIMING %d/4 ON", hudAuto) end
            end

            -- RightShift (VK 0xA1) hide / show
            if type(iskeypressed) == "function" then
                local okK, kd = pcall(iskeypressed, 0xA1)
                kd = okK and kd and true or false
                if kd and not prevShow then
                    menuVisible = not menuVisible
                    applyVisibility()
                end
                prevShow = kd
            end

            local mx, my = -1, -1
            local okM, m = pcall(function() return LocalPlayer:GetMouse() end)
            if okM and m then
                local okX, mxx = pcall(function() return m.X end)
                local okY, myy = pcall(function() return m.Y end)
                if okX and okY then mx, my = mxx, myy end
            end

            local active = true
            if type(isrbxactive) == "function" then
                local okA, a = pcall(isrbxactive)
                if okA then active = a and true or false end
            end
            local down = false
            if active and type(ismouse1pressed) == "function" then
                local okD, d = pcall(ismouse1pressed)
                down = okD and d and true or false
            end
            local justDown = down and not prevDown

            -- quick-toggle hotkeys (F6 / F7 / F8)
            if active and type(iskeypressed) == "function" then
                for i = 1, #HOTKEY_LIST do
                    local it = HOTKEY_LIST[i]
                    local okH, hd = pcall(iskeypressed, it.keyvk)
                    hd = okH and hd and true or false
                    if hd and not it.keyDown and not unloaded then
                        toggleItem(it)
                    end
                    it.keyDown = hd
                end
            end
            if frame % 6 == 1 then applyMenuOpacity() end

            if menuVisible then
                -- tab hover
                local hovTab = tabAt(mx, my)
                if hovTab ~= hoveredTab then
                    if hoveredTab and hoveredTab.index ~= activePage then
                        pcall(function() hoveredTab.bg.Color = Col.panel end)
                        pcall(function() hoveredTab.label.Color = Col.dim end)
                    end
                    hoveredTab = hovTab
                    if hoveredTab and hoveredTab.index ~= activePage then
                        pcall(function() hoveredTab.bg.Color = Col.panelHover end)
                        pcall(function() hoveredTab.label.Color = Col.text end)
                    end
                end

                -- item hover
                local hovIt = itemAt(mx, my)
                if hovIt ~= hoveredItem then
                    if hoveredItem and hoveredItem.bg then pcall(function() hoveredItem.bg.Color = Col.panel end) end
                    hoveredItem = hovIt
                    if hoveredItem and hoveredItem.bg then pcall(function() hoveredItem.bg.Color = Col.panelHover end) end
                end

                if justDown then
                    if pointIn(mx, my, edgeL(HEADER_H * 0.5), 0, MENU_W, HEADER_H) then
                        dragging = true
                        dragOffX = mx - MENU_X
                        dragOffY = my - MENU_Y
                    elseif hovTab then
                        if activePage ~= hovTab.index then
                            activePage = hovTab.index
                            sliderDrag = nil
                            hoveredItem = nil
                            applyVisibility()
                        end
                        refreshTabs()
                    elseif hovIt then
                        if hovIt.kind == "toggle" then
                            toggleItem(hovIt)
                        elseif hovIt.kind == "slider" then
                            sliderDrag = hovIt
                            setSliderFromMouse(hovIt, mx)
                        elseif hovIt.kind == "button" then
                            pcall(hovIt.fn)
                        end
                    end
                end

                if dragging then
                    if down then
                        local nx, ny = mx - dragOffX, my - dragOffY
                        if nx < -MENU_W + 80 then nx = -MENU_W + 80 end
                        if ny < -10 then ny = -10 end
                        MENU_X, MENU_Y = nx, ny
                        for _, e in ipairs(movables) do
                            pcall(function()
                                if e.relX then
                                    e.obj.Position = Vector2.new(MENU_X + e.relX, MENU_Y + e.relY)
                                elseif e.pts then
                                    e.obj.PointA = Vector2.new(MENU_X + e.pts[1][1], MENU_Y + e.pts[1][2])
                                    e.obj.PointB = Vector2.new(MENU_X + e.pts[2][1], MENU_Y + e.pts[2][2])
                                    e.obj.PointC = Vector2.new(MENU_X + e.pts[3][1], MENU_Y + e.pts[3][2])
                                else
                                    e.obj.From = Vector2.new(MENU_X + e.relFromX, MENU_Y + e.relFromY)
                                    e.obj.To = Vector2.new(MENU_X + e.relToX, MENU_Y + e.relToY)
                                end
                            end)
                        end
                        for it in pairs(knobMovables) do refreshSlider(it) end
                        for _, it in ipairs(allItems) do
                            if it.kind == "toggle" then refreshToggle(it) end
                        end
                    else
                        dragging = false
                    end
                end

                if sliderDrag then
                    if down then
                        setSliderFromMouse(sliderDrag, mx)
                    else
                        echo(sliderDrag.id, opt(sliderDrag.id, sliderDrag.default))
                        sliderDrag = nil
                    end
                end
            end

            prevDown = down
        end)
        if not okLoop then
            -- never let one bad frame kill the menu loop
            prevDown = false
            dragging = false
            sliderDrag = nil
        end
    end
end)

-- ================= MAIN LOOP =================
local lastFrameErrAt = 0

-- one timing error must not stop the other timers
local function runStep(fn, a)
    local ok, err = pcall(fn, a)
    if not ok then
        local nowT = tick()
        if nowT - lastFrameErrAt > 5 then
            lastFrameErrAt = nowT
            print("[ABA] timing error: " .. tostring(err))
            if type(tlog) == "function" then tlog("ERR " .. tostring(err)) end
        end
    end
end

local function mainFrame()
    if unloaded then return end
    local loopNow = tick()
    updateHolds(loopNow)

    local cam = workspace.CurrentCamera
    if not cam then return end

    local okVS, vs = pcall(function() return cam.ViewportSize end)
    if okVS and vs ~= nil then
        local w = readProp(vs, "X")
        local h = readProp(vs, "Y")
        if type(w) == "number" and type(h) == "number" and w > 0 and h > 0 then
            screenW, screenH = w, h
        end
    end

    -- timing (each timer is isolated)
    runStep(updateZoom, cam)
    runStep(updateNanami)
    runStep(updateKeys, loopNow)
    runStep(updateKokushibo)
    runStep(updateMiku, loopNow)
    runStep(updateHud, cam)
end

mainConn = RunService.RenderStepped:Connect(function()
    local ok, err = pcall(mainFrame)
    if not ok then
        local nowT = tick()
        if nowT - lastFrameErrAt > 5 then
            lastFrameErrAt = nowT
            print("[ABA] frame error: " .. tostring(err))
        end
    end
end)

print("[ABA] loaded (timing only, no ESP). Zoom, Nanami, Kokushibo, Miku.")
print("[ABA] Open TOOLS > Print Timing Guide for all timing values.")
print("[ABA] Quick toggles: F7 zoom, F8 nanami, F6 kokushibo, F5 miku.")
notify("+ ABA CYBER DECK v4 loaded +", "Anime Battle Arena", 4)
