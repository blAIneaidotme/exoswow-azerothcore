# MyGrid UI grid system design — reconciliation

Status: historical artifact recovery, not a new implementation or runtime certification.

## Source evidence

- Markdown: `extracted_chats/ExosWoW Addons Project/UI grid system design_69a460ac-eb04-8325-b05b-8ce258f9fc79.md` (blob `b3720df3357993d7942a48347c370b8e94388275`)
- Raw: `extracted_chats/ExosWoW Addons Project/UI grid system design_69a460ac-eb04-8325-b05b-8ce258f9fc79.raw.json` (blob `e3c5ba6ba03685d4640e7a7d596648b7c5b1a048`)
- Raw nodes: 99/99 on active branch. 64/64 visible messages text-matched (image placeholders excluded from text comparison). 13 referenced image attachments, not recovered as binary assets.
- Fenced blocks: 57.

## Findings

Recover all 57 fenced blocks plus the user's directly pasted Core.lua in message 61, and the final narrative handoff (message 64). Distinct Lua revisions include initial .toc/Core/Overlay/Snap/Frames/Picker scaffolding, legacy texture compatibility, input-lock fix, snap while dragging, slash-command changes, many grid parity/center experiments, center-only proof builds, debug helpers and a full replacement Core.lua. The initial .toc targets Interface 100207, incompatible with the required Wrath 3.3.5 target; SetColorTexture runtime failure likewise establishes incompatibility. User confirmed visible grid and shorter /mg command, but repeated off-center, edge asymmetry, double-line and center-block defects. A picker captured input; proposed fixes avoided keyboard capture. User explicitly chose a minimal center-cross proof before rebuilding the grid. Final handoff: DB scaffold and slash commands working per historical report, snap/profile restoration not fully validated, center/grid unfinished. Preserve rejected designs as historical, not recommended builds.

## Reconciliation issues and limits

Local UI layout editing is separate from server enforcement, but third-party frame modification and protected frames require a deliberate scope decision under ExosAddons charter. No matching dedicated MyGrid module identified in original four repo snapshots. Screenshots are asset references only; image bytes not supplied. No runtime testing performed here.

## Message provenance

- 1: user `2a52a6b6-04bb-447d-873c-c5f463504192`
- 2: assistant `d31e07d0-9cc5-4a86-9f1d-50383d891e1e`
- 3: user `7ee42844-28eb-4a1a-868a-bbba053cd942`
- 4: assistant `633411ab-b9be-4517-925c-f9e8b0b97b8e`
- 5: user `54603a14-5319-424e-9cd6-48fd59b9c74b`
- 6: assistant `ba7c6baf-761b-42f1-99dd-e891d3172805`
- 7: user `3cfebee3-f940-4a88-bdba-fa4cb478de68`
- 8: assistant `601b6e6d-ba7f-47aa-ac86-627dbd492911`
- 9: user `db1a8ac5-fc31-4d4b-b057-752d575b2d6e`
- 10: assistant `8f9880e9-be6c-4041-ba85-c02645dc3559`
- 11: user `f975a046-2f5d-44c5-8444-d4de5b0dddba`
- 12: assistant `222d886b-3bcb-48b9-91f3-315d9fe9c4b2`
- 13: user `11547acd-5522-422f-a616-820526df0387`
- 14: assistant `4a567ac5-59e7-4c68-9025-e9c13e58e20b`
- 15: user `0abf87b0-f6cd-4c99-9a8d-ba9c6539a62f`
- 16: assistant `ec3313d3-19cd-4d79-8dfb-645bce1f81db`
- 17: user `0856f9c1-34fa-47ee-8c5e-a9651204d7b5`
- 18: assistant `4d49bac5-a6ae-4c41-8ae7-624b32c874af`
- 19: user `d033c9fc-aedf-4cc3-8ebc-e5ca88c5c7f8`
- 20: assistant `a559894f-3cf3-4723-87fc-7e86c7738dce`
- 21: user `e4912b79-64e1-4b9e-a729-c452c56f3572`
- 22: assistant `4e7aa8ea-c546-4dd3-a9cf-325f992e5fe9`
- 23: user `54beacb1-026c-4dc0-80ab-909084875556`
- 24: assistant `78e1ac71-e2c0-4ec6-887f-a633c66f0d99`
- 25: user `0fc1d705-cc99-4f1d-aec3-cec13e161d8f`
- 26: assistant `fcb567b9-8190-4639-9744-eafc1f10264c`
- 27: user `2d4eaea8-5106-42cc-8b01-a3de171cdb87`
- 28: assistant `5390666f-4d1e-4aab-9e6d-acbc5583788a`
- 29: user `48a9ad28-b3c5-4a84-98a6-90824932f7ba`
- 30: assistant `0914bd47-9056-417b-88f5-1d67eabab596`
- 31: user `b14014b4-31c2-4b50-9221-1bdaba6495a5`
- 32: user `7929c8b4-ffd0-436b-855a-6028b8324105`
- 33: assistant `828211a8-63f7-430c-8ada-6ec2c04cc8ab`
- 34: user `5eadc926-310e-4e3d-8c06-3c910019e81e`
- 35: assistant `431fe125-6601-40a2-93a9-de696e1298e6`
- 36: user `49facea2-d878-4fe9-b63b-6e69ba70125b`
- 37: assistant `001467e0-9d05-4a47-b578-29ad226e5759`
- 38: user `03b40b6e-90e9-4a0a-ad83-11499963ad8e`
- 39: assistant `82ffe309-8c04-4181-a2bd-4a603f8a0d4a`
- 40: user `11c69dd8-ea41-4760-af09-eef9c78e2763`
- 41: assistant `b4e1bbb1-90bb-4f63-803e-de1c0e052a79`
- 42: user `e3738f1e-7549-4c71-aee1-6c9cce33726d`
- 43: assistant `2b82cd96-9c68-414d-a7ba-08c86c32c669`
- 44: user `7fb6dd59-a382-47b9-ac42-92620914efd6`
- 45: assistant `b301aea3-a3a4-4a68-b063-18a95e293c21`
- 46: user `a15a8708-4241-463a-93e9-aacae936355c`
- 47: user `24f52f12-570c-4b3c-a2f9-815984e0b5f8`
- 48: assistant `6267f211-4462-4a56-8475-40d02b79afd0`
- 49: user `3150dc65-4944-464d-831b-ca42358bad17`
- 50: assistant `49211120-056f-4aae-a554-6e93cb6da478`
- 51: user `10faef22-3d75-4c40-9b37-340bfbf21083`
- 52: assistant `60d5dce8-2d97-4569-922c-29fc527b9630`
- 53: user `9c821177-2fc2-4a0b-92c8-3b94242041af`
- 54: assistant `7381d754-35f5-4916-a583-c623b0f661ce`
- 55: user `6417401f-5637-47a1-a7db-c4b57dc7a1be`
- 56: assistant `fee3311d-49d8-4115-b706-3116744516de`
- 57: user `9cddece6-57ff-4ef4-af78-0a0eab755b55`
- 58: assistant `9cc404dc-2ad8-4529-986f-687970998c17`
- 59: user `7caa66ab-3095-48d4-9389-094ede4fe3f3`
- 60: assistant `e6f8f6f7-e7bf-46e9-a77b-086261ba760a`
- 61: user `8a759eb9-2733-4e99-b72a-a9074e71e5dc`
- 62: assistant `8ad6d9bb-339f-4239-ab07-697819e4d97a`
- 63: user `12f745b5-e81d-46d5-9f84-e41c1835ed1f`
- 64: assistant `6dc92590-a305-49e9-bf5e-a67a3cf3f515`

## Recovered fenced artifacts (in conversation order)

### Message 2, block 1: lua

```lua
MyAddonDB = {
  activeProfile = "Default",
  profiles = {
    ["Default"] = {
      grid = { enabled=false, size=16, alpha=0.35, snap=true },
      frames = {
        ["MyFrameName"] = {
          point="CENTER",
          relativeTo="UIParent",
          relativePoint="CENTER",
          x=120.5,
          y=-40.25,
          scale=1.0,
        },
      },
    },
    ["Raid"] = { ... },
  }
}
```

### Message 4, block 1: lua

```lua
MyGridDB = {
  version = 1,
  global = {
    activeProfile = "Default",
    profiles = {
      ["Default"] = {
        grid = { size=16, alpha=0.35, enabled=false, snap=true },
        frames = {  -- frameKey -> placement
          ["SomeAddonFrame"] = { point="CENTER", rel="UIParent", relPoint="CENTER", x=0, y=0 },
        },
      },
    },
  },
}

MyGridCharDB = {
  version = 1,
  char = {
    useCharProfiles = false,         -- toggle: global vs character
    activeProfile = "Default-Char",
    profiles = {
      ["Default-Char"] = { grid = {...}, frames = {...} },
    },
  },
}
```

### Message 4, block 2: lua

```lua
snap = function(v, grid) return math.floor((v / grid) + 0.5) * grid end
```

### Message 6, block 1: lua

```lua
local frame = GetMouseFocus()
```

### Message 6, block 2: lua

```lua
if not frame or frame == UIParent then return end
if frame:IsForbidden() then return end
```

### Message 6, block 3: lua

```lua
local name = frame:GetName()
if name and _G[name] == frame then
    frameKey = name
else
    frameKey = "anon_" .. tostring(frame)
end
```

### Message 6, block 4: lua

```lua
frame:SetMovable(true)
frame:EnableMouse(true)
frame:RegisterForDrag("LeftButton")
```

### Message 6, block 5: lua

```lua
frame:SetScript("OnDragStart", function(self)
    if InCombatLockdown() then return end
    self:StartMoving()
end)

frame:SetScript("OnDragStop", function(self)
    self:StopMovingOrSizing()
    MyGrid:ApplySnap(self)
    MyGrid:SavePosition(self)
end)
```

### Message 6, block 6: lua

```lua
local scale = UIParent:GetEffectiveScale()
local cx, cy = frame:GetCenter()
local ux, uy = UIParent:GetCenter()

local x = (cx - ux)
local y = (cy - uy)
```

### Message 6, block 7: lua

```lua
point = "CENTER"
rel = "UIParent"
relPoint = "CENTER"
x = x
y = y
```

### Message 6, block 8: lua

```lua
frame:ClearAllPoints()
frame:SetPoint("CENTER", UIParent, "CENTER", x, y)
```

### Message 6, block 9: lua

```lua
if InCombatLockdown() then
    queueApply = true
    return
end
```

### Message 6, block 10: lua

```lua
C_Timer.After(0.5, function()
    local newX, newY = GetCurrentOffset(frame)
    if math.abs(newX - storedX) > 2 or math.abs(newY - storedY) > 2 then
        markFrameVolatile(frameKey)
    end
end)
```

### Message 6, block 11: lua

```lua
function MyGrid:GetActiveProfile()
    if MyGridCharDB.char.useCharProfiles then
        return MyGridCharDB.char.profiles[MyGridCharDB.char.activeProfile]
    else
        return MyGridDB.global.profiles[MyGridDB.global.activeProfile]
    end
end
```

### Message 8, block 1: plain text

```
MyGrid/
 ├─ MyGrid.toc
 ├─ Core.lua
 ├─ Overlay.lua
 ├─ Snap.lua
 ├─ Frames.lua
 └─ Picker.lua
```

### Message 8, block 2: toc

```toc
## Interface: 100207
## Title: MyGrid
## Notes: Grid overlay + layout profiles
## Author: You
## Version: 1.0
## SavedVariables: MyGridDB
## SavedVariablesPerCharacter: MyGridCharDB

Core.lua
Overlay.lua
Snap.lua
Frames.lua
Picker.lua
```

### Message 8, block 3: lua

```lua
MyGrid = {}
MyGrid.frames = {}
MyGrid.overlayVisible = false

local function InitDB()
    MyGridDB = MyGridDB or {
        version = 1,
        global = {
            activeProfile = "Default",
            profiles = {
                ["Default"] = {
                    grid = { size = 16, alpha = 0.35, snap = true },
                    frames = {}
                }
            }
        }
    }

    MyGridCharDB = MyGridCharDB or {
        version = 1,
        char = {
            useCharProfiles = false,
            activeProfile = "CharDefault",
            profiles = {
                ["CharDefault"] = {
                    grid = { size = 16, alpha = 0.35, snap = true },
                    frames = {}
                }
            }
        }
    }
end

function MyGrid:GetActiveProfile()
    if MyGridCharDB.char.useCharProfiles then
        return MyGridCharDB.char.profiles[MyGridCharDB.char.activeProfile]
    else
        return MyGridDB.global.profiles[MyGridDB.global.activeProfile]
    end
end

function MyGrid:Print(msg)
    print("|cff00ff88MyGrid:|r " .. msg)
end

SLASH_MYGRID1 = "/mygrid"
SlashCmdList["MYGRID"] = function(msg)
    if msg == "overlay" then
        MyGrid:ToggleOverlay()
    elseif msg == "pick" then
        MyGrid:TogglePicker()
    else
        MyGrid:Print("Commands: overlay, pick")
    end
end

local f = CreateFrame("Frame")
f:RegisterEvent("ADDON_LOADED")
f:RegisterEvent("PLAYER_LOGIN")
f:RegisterEvent("PLAYER_REGEN_ENABLED")

f:SetScript("OnEvent", function(self, event, arg1)
    if event == "ADDON_LOADED" and arg1 == "MyGrid" then
        InitDB()
    elseif event == "PLAYER_LOGIN" then
        MyGrid:RestoreAll()
    elseif event == "PLAYER_REGEN_ENABLED" then
        MyGrid:RestoreAll()
    end
end)
```

### Message 8, block 4: lua

```lua
function MyGrid:CreateOverlay()
    if self.overlay then return end

    self.overlay = CreateFrame("Frame", nil, UIParent)
    self.overlay:SetAllPoints(UIParent)
    self.overlay:SetFrameStrata("TOOLTIP")
    self.overlay.lines = {}
end

function MyGrid:BuildGrid()
    local profile = self:GetActiveProfile()
    local size = profile.grid.size
    local alpha = profile.grid.alpha

    for _, line in ipairs(self.overlay.lines) do
        line:Hide()
    end
    wipe(self.overlay.lines)

    local w = UIParent:GetWidth()
    local h = UIParent:GetHeight()

    for x = 0, w, size do
        local tex = self.overlay:CreateTexture(nil, "BACKGROUND")
        tex:SetColorTexture(0, 1, 0, alpha)
        tex:SetPoint("TOPLEFT", x, 0)
        tex:SetPoint("BOTTOMLEFT", x, 0)
        tex:SetWidth(1)
        table.insert(self.overlay.lines, tex)
    end

    for y = 0, h, size do
        local tex = self.overlay:CreateTexture(nil, "BACKGROUND")
        tex:SetColorTexture(0, 1, 0, alpha)
        tex:SetPoint("TOPLEFT", 0, -y)
        tex:SetPoint("TOPRIGHT", 0, -y)
        tex:SetHeight(1)
        table.insert(self.overlay.lines, tex)
    end
end

function MyGrid:ToggleOverlay()
    self:CreateOverlay()

    self.overlayVisible = not self.overlayVisible

    if self.overlayVisible then
        self.overlay:Show()
        self:BuildGrid()
        self:Print("Overlay ON")
    else
        self.overlay:Hide()
        self:Print("Overlay OFF")
    end
end
```

### Message 8, block 5: lua

```lua
function MyGrid:SnapValue(v, grid)
    return math.floor((v / grid) + 0.5) * grid
end

function MyGrid:ApplySnap(frame)
    if not self.overlayVisible then return end

    local profile = self:GetActiveProfile()
    if not profile.grid.snap then return end

    local cx, cy = frame:GetCenter()
    local ux, uy = UIParent:GetCenter()

    local dx = cx - ux
    local dy = cy - uy

    dx = self:SnapValue(dx, profile.grid.size)
    dy = self:SnapValue(dy, profile.grid.size)

    frame:ClearAllPoints()
    frame:SetPoint("CENTER", UIParent, "CENTER", dx, dy)
end
```

### Message 8, block 6: lua

```lua
function MyGrid:RegisterFrame(frame)
    if not frame then return end

    local name = frame:GetName()
    local key

    if name and _G[name] == frame then
        key = name
    else
        key = "anon_" .. tostring(frame)
        self:Print("Warning: anonymous frame registered.")
    end

    self.frames[key] = frame

    frame:SetMovable(true)
    frame:EnableMouse(true)
    frame:RegisterForDrag("LeftButton")

    frame:SetScript("OnDragStart", function(self)
        if InCombatLockdown() then return end
        self:StartMoving()
    end)

    frame:SetScript("OnDragStop", function(self)
        self:StopMovingOrSizing()
        MyGrid:ApplySnap(self)
        MyGrid:SavePosition(self)
    end)

    self:SavePosition(frame)
    self:Print("Registered: " .. key)
end

function MyGrid:SavePosition(frame)
    local profile = self:GetActiveProfile()
    local cx, cy = frame:GetCenter()
    local ux, uy = UIParent:GetCenter()

    local dx = cx - ux
    local dy = cy - uy

    local key = frame:GetName() or tostring(frame)

    profile.frames[key] = {
        x = dx,
        y = dy
    }
end

function MyGrid:RestoreAll()
    if InCombatLockdown() then return end

    local profile = self:GetActiveProfile()
    if not profile.frames then return end

    for key, data in pairs(profile.frames) do
        local frame = _G[key]
        if frame then
            frame:ClearAllPoints()
            frame:SetPoint("CENTER", UIParent, "CENTER", data.x, data.y)
        end
    end
end
```

### Message 8, block 7: lua

```lua
function MyGrid:CreatePicker()
    if self.pickerFrame then return end

    self.pickerFrame = CreateFrame("Frame")
    self.pickerFrame:SetScript("OnUpdate", function()
        if not MyGrid.pickerActive then return end

        local focus = GetMouseFocus()
        if focus and focus ~= UIParent then
            GameTooltip:SetOwner(UIParent, "ANCHOR_CURSOR")
            GameTooltip:SetText("Frame: " .. (focus:GetName() or "<anonymous>"))
            GameTooltip:AddLine("Press CTRL+SHIFT+G to register")
            GameTooltip:Show()
        else
            GameTooltip:Hide()
        end
    end)

    self.pickerFrame:SetScript("OnKeyDown", function(_, key)
        if key == "G" and IsControlKeyDown() and IsShiftKeyDown() then
            local focus = GetMouseFocus()
            if focus then
                MyGrid:RegisterFrame(focus)
            end
        end
    end)

    self.pickerFrame:EnableKeyboard(true)
end

function MyGrid:TogglePicker()
    self:CreatePicker()

    self.pickerActive = not self.pickerActive

    if self.pickerActive then
        self.pickerFrame:Show()
        self:Print("Picker ON")
    else
        GameTooltip:Hide()
        self.pickerFrame:Hide()
        self:Print("Picker OFF")
    end
end
```

### Message 10, block 1: plain text

```
/mygrid
```

### Message 10, block 2: plain text

```
/mygrid overlay
```

### Message 10, block 3: plain text

```
/mygrid pick
```

### Message 10, block 4: plain text

```
/mygrid size 16
/mygrid alpha 0.3
/mygrid profile list
/mygrid profile set <name>
/mygrid profile usechar
/mygrid profile useglobal
/mygrid status
```

### Message 12, block 1: lua

```lua
-- Overlay.lua (WotLK-compatible: no SetColorTexture)

function MyGrid:CreateOverlay()
    if self.overlay then return end

    self.overlay = CreateFrame("Frame", nil, UIParent)
    self.overlay:SetAllPoints(UIParent)
    self.overlay:SetFrameStrata("TOOLTIP")
    self.overlay:Hide()

    -- Texture pool
    self.overlay.lines = {}
end

local function AcquireLine(overlay, idx)
    local tex = overlay.lines[idx]
    if not tex then
        tex = overlay:CreateTexture(nil, "BACKGROUND")
        tex:SetTexture("Interface\\Buttons\\WHITE8x8") -- solid pixel texture (3.3.5-safe)
        overlay.lines[idx] = tex
    end
    tex:Show()
    return tex
end

function MyGrid:BuildGrid()
    local profile = self:GetActiveProfile()
    local size = (profile.grid and profile.grid.size) or 16
    local alpha = (profile.grid and profile.grid.alpha) or 0.35

    local overlay = self.overlay
    if not overlay then return end

    local w = UIParent:GetWidth()
    local h = UIParent:GetHeight()

    local i = 1

    -- Vertical lines
    local x = 0
    while x <= w do
        local tex = AcquireLine(overlay, i)
        tex:ClearAllPoints()
        tex:SetVertexColor(0, 1, 0, alpha)
        tex:SetPoint("TOPLEFT", overlay, "TOPLEFT", x, 0)
        tex:SetPoint("BOTTOMLEFT", overlay, "BOTTOMLEFT", x, 0)
        tex:SetWidth(1)
        i = i + 1
        x = x + size
    end

    -- Horizontal lines
    local y = 0
    while y <= h do
        local tex = AcquireLine(overlay, i)
        tex:ClearAllPoints()
        tex:SetVertexColor(0, 1, 0, alpha)
        tex:SetPoint("TOPLEFT", overlay, "TOPLEFT", 0, -y)
        tex:SetPoint("TOPRIGHT", overlay, "TOPRIGHT", 0, -y)
        tex:SetHeight(1)
        i = i + 1
        y = y + size
    end

    -- Hide any unused pooled textures
    for j = i, #overlay.lines do
        overlay.lines[j]:Hide()
    end
end

function MyGrid:ToggleOverlay()
    self:CreateOverlay()

    self.overlayVisible = not self.overlayVisible

    if self.overlayVisible then
        self.overlay:Show()
        self:BuildGrid()
        self:Print("Overlay ON")
    else
        self.overlay:Hide()
        self:Print("Overlay OFF")
    end
end
```

### Message 12, block 2: lua

```lua
-- Frames.lua

MyGrid.frameKeys = MyGrid.frameKeys or {} -- [frame] = key

local function ResolveKeyForFrame(frame)
    local name = frame and frame:GetName()
    if name and _G[name] == frame then
        return name, true
    end
    return "anon_" .. tostring(frame), false
end

function MyGrid:RegisterFrame(frame)
    if not frame then return end
    if frame.IsForbidden and frame:IsForbidden() then return end

    local key, isGlobalName = ResolveKeyForFrame(frame)

    self.frames[key] = frame
    self.frameKeys[frame] = key

    if not isGlobalName then
        self:Print("Warning: anonymous frame registered (won't persist across reload reliably).")
    end

    -- Make movable (best effort; some frames may still resist)
    frame:SetMovable(true)
    frame:EnableMouse(true)
    frame:RegisterForDrag("LeftButton")

    frame:SetScript("OnDragStart", function(selfFrame)
        if InCombatLockdown and InCombatLockdown() then return end
        selfFrame:StartMoving()
    end)

    frame:SetScript("OnDragStop", function(selfFrame)
        selfFrame:StopMovingOrSizing()
        MyGrid:ApplySnap(selfFrame)
        MyGrid:SavePosition(selfFrame)
    end)

    self:SavePosition(frame)
    self:Print("Registered: " .. key)
end

function MyGrid:SavePosition(frame)
    if not frame then return end

    local profile = self:GetActiveProfile()
    profile.frames = profile.frames or {}

    local key = self.frameKeys[frame] or frame:GetName() or tostring(frame)

    local cx, cy = frame:GetCenter()
    local ux, uy = UIParent:GetCenter()
    if not (cx and cy and ux and uy) then return end

    local dx = cx - ux
    local dy = cy - uy

    profile.frames[key] = { x = dx, y = dy }
end

function MyGrid:RestoreAll()
    if InCombatLockdown and InCombatLockdown() then return end

    local profile = self:GetActiveProfile()
    if not (profile and profile.frames) then return end

    for key, data in pairs(profile.frames) do
        local frame = self.frames[key] or _G[key]
        if frame and data and data.x and data.y then
            frame:ClearAllPoints()
            frame:SetPoint("CENTER", UIParent, "CENTER", data.x, data.y)
        end
    end
end
```

### Message 14, block 1: lua

```lua
-- Overlay.lua (WotLK-compatible + centered grid)

function MyGrid:CreateOverlay()
    if self.overlay then return end

    self.overlay = CreateFrame("Frame", nil, UIParent)
    self.overlay:SetAllPoints(UIParent)
    self.overlay:SetFrameStrata("TOOLTIP")
    self.overlay:Hide()

    -- Texture pool
    self.overlay.lines = {}
end

local function AcquireLine(overlay, idx)
    local tex = overlay.lines[idx]
    if not tex then
        tex = overlay:CreateTexture(nil, "BACKGROUND")
        tex:SetTexture("Interface\\Buttons\\WHITE8x8") -- solid pixel texture (3.3.5-safe)
        overlay.lines[idx] = tex
    end
    tex:Show()
    return tex
end

local function Mod(a, b)
    -- Lua 5.1 safe modulo for floats/ints
    return a - math.floor(a / b) * b
end

function MyGrid:BuildGrid()
    local profile = self:GetActiveProfile()
    local size = (profile.grid and profile.grid.size) or 16
    local alpha = (profile.grid and profile.grid.alpha) or 0.35

    local overlay = self.overlay
    if not overlay then return end

    -- Use overlay dimensions (tracks UIParent due to SetAllPoints)
    local w = overlay:GetWidth()
    local h = overlay:GetHeight()
    if not (w and h) or w <= 0 or h <= 0 then return end

    -- Center the grid so leftover pixels are split evenly on both sides
    local xRemainder = Mod(w, size)
    local yRemainder = Mod(h, size)
    local xOffset = xRemainder / 2
    local yOffset = yRemainder / 2

    local i = 1

    -- Vertical lines (x increases to the right)
    local x = xOffset
    while x <= w do
        local tex = AcquireLine(overlay, i)
        tex:ClearAllPoints()
        tex:SetVertexColor(0, 1, 0, alpha)
        tex:SetPoint("TOPLEFT", overlay, "TOPLEFT", x, 0)
        tex:SetPoint("BOTTOMLEFT", overlay, "BOTTOMLEFT", x, 0)
        tex:SetWidth(1)
        i = i + 1
        x = x + size
    end

    -- Horizontal lines (y increases downward; UI uses negative offsets from TOP)
    local y = yOffset
    while y <= h do
        local tex = AcquireLine(overlay, i)
        tex:ClearAllPoints()
        tex:SetVertexColor(0, 1, 0, alpha)
        tex:SetPoint("TOPLEFT", overlay, "TOPLEFT", 0, -y)
        tex:SetPoint("TOPRIGHT", overlay, "TOPRIGHT", 0, -y)
        tex:SetHeight(1)
        i = i + 1
        y = y + size
    end

    -- Hide unused pooled textures
    for j = i, #overlay.lines do
        overlay.lines[j]:Hide()
    end
end

function MyGrid:ToggleOverlay()
    self:CreateOverlay()

    self.overlayVisible = not self.overlayVisible

    if self.overlayVisible then
        self.overlay:Show()
        self:BuildGrid()
        self:Print("Overlay ON")
    else
        self.overlay:Hide()
        self:Print("Overlay OFF")
    end
end
```

### Message 16, block 1: lua

```lua
-- Picker.lua (WotLK-safe, NO keyboard capture / no input lock)

function MyGrid:CreatePicker()
    if self.pickerFrame then return end

    -- Driver frame (no keyboard enabled)
    self.pickerFrame = CreateFrame("Frame", "MyGridPickerFrame", UIParent)
    self.pickerFrame:Hide()

    -- Hidden button that the keybind clicks
    self.pickerButton = CreateFrame("Button", "MyGridPickerHotkeyButton", UIParent, "SecureActionButtonTemplate")
    self.pickerButton:Hide()

    self.pickerButton:SetScript("OnClick", function()
        if not MyGrid.pickerActive then return end
        local focus = GetMouseFocus()
        if focus and focus ~= UIParent then
            MyGrid:RegisterFrame(focus)
        end
    end)

    -- Tooltip updater
    self.pickerFrame:SetScript("OnUpdate", function()
        if not MyGrid.pickerActive then
            GameTooltip:Hide()
            return
        end

        local focus = GetMouseFocus()
        if focus and focus ~= UIParent then
            GameTooltip:SetOwner(UIParent, "ANCHOR_CURSOR")
            GameTooltip:SetText("Frame: " .. (focus:GetName() or "<anonymous>"))
            GameTooltip:AddLine("Press CTRL+SHIFT+G to register")
            GameTooltip:Show()
        else
            GameTooltip:Hide()
        end
    end)
end

function MyGrid:EnablePickerBinding()
    -- Non-persistent, per-session binding that won't taint chat/ESC
    ClearOverrideBindings(self.pickerFrame)
    SetOverrideBindingClick(self.pickerFrame, true, "CTRL-SHIFT-G", "MyGridPickerHotkeyButton")
end

function MyGrid:DisablePickerBinding()
    ClearOverrideBindings(self.pickerFrame)
end

function MyGrid:TogglePicker()
    self:CreatePicker()

    self.pickerActive = not self.pickerActive

    if self.pickerActive then
        self.pickerFrame:Show()
        self:EnablePickerBinding()
        self:Print("Picker ON (CTRL+SHIFT+G)")
    else
        self:DisablePickerBinding()
        GameTooltip:Hide()
        self.pickerFrame:Hide()
        self:Print("Picker OFF")
    end
end
```

### Message 18, block 1: lua

```lua
-- Core.lua

MyGrid = {}
MyGrid.frames = MyGrid.frames or {}
MyGrid.frameKeys = MyGrid.frameKeys or {}
MyGrid.overlayVisible = false
MyGrid.pickerActive = false

local function InitDB()
    MyGridDB = MyGridDB or {
        version = 1,
        global = {
            activeProfile = "Default",
            profiles = {
                ["Default"] = {
                    grid = { size = 16, alpha = 0.35, snap = true },
                    frames = {}
                }
            }
        }
    }

    MyGridCharDB = MyGridCharDB or {
        version = 1,
        char = {
            useCharProfiles = false,
            activeProfile = "CharDefault",
            profiles = {
                ["CharDefault"] = {
                    grid = { size = 16, alpha = 0.35, snap = true },
                    frames = {}
                }
            }
        }
    }
end

function MyGrid:GetActiveProfile()
    if MyGridCharDB and MyGridCharDB.char and MyGridCharDB.char.useCharProfiles then
        return MyGridCharDB.char.profiles[MyGridCharDB.char.activeProfile]
    else
        return MyGridDB.global.profiles[MyGridDB.global.activeProfile]
    end
end

function MyGrid:Print(msg)
    print("|cff00ff88MyGrid:|r " .. msg)
end

-- SAFETY BELT: hard-disable picker + bindings so input can never be bricked
function MyGrid:ForcePickerOff()
    self.pickerActive = false

    -- Clear any override bindings if the picker frame exists
    if self.pickerFrame then
        ClearOverrideBindings(self.pickerFrame)
        self.pickerFrame:Hide()
    end

    -- Hide any tooltip we might be showing
    if GameTooltip then
        GameTooltip:Hide()
    end
end

SLASH_MYGRID1 = "/mygrid"
SlashCmdList["MYGRID"] = function(msg)
    msg = msg and msg:lower() or ""

    if msg == "overlay" then
        MyGrid:ToggleOverlay()
    elseif msg == "pick" then
        MyGrid:TogglePicker()
    else
        MyGrid:Print("Commands: overlay, pick")
    end
end

local f = CreateFrame("Frame")
f:RegisterEvent("ADDON_LOADED")
f:RegisterEvent("PLAYER_LOGIN")
f:RegisterEvent("PLAYER_REGEN_ENABLED")

f:SetScript("OnEvent", function(self, event, arg1)
    if event == "ADDON_LOADED" and arg1 == "MyGrid" then
        InitDB()

    elseif event == "PLAYER_LOGIN" then
        -- Safety belt: ensure picker is OFF on login no matter what
        MyGrid:ForcePickerOff()

        -- Restore frames when safe
        MyGrid:RestoreAll()

    elseif event == "PLAYER_REGEN_ENABLED" then
        MyGrid:RestoreAll()
    end
end)
```

### Message 20, block 1: text

```text
/mygrid size 12
```

### Message 20, block 2: text

```text
/mygrid alpha 0.25
```

### Message 20, block 3: text

```text
/mygrid overlay
```

### Message 20, block 4: lua

```lua
-- Snap.lua

function MyGrid:SnapValue(v, grid)
    return math.floor((v / grid) + 0.5) * grid
end

function MyGrid:SnapOffsets(dx, dy)
    if not self.overlayVisible then
        return dx, dy
    end

    local profile = self:GetActiveProfile()
    if not (profile and profile.grid and profile.grid.snap) then
        return dx, dy
    end

    local g = profile.grid.size or 16
    return self:SnapValue(dx, g), self:SnapValue(dy, g)
end

function MyGrid:ApplySnap(frame)
    if not frame then return end

    local cx, cy = frame:GetCenter()
    local ux, uy = UIParent:GetCenter()
    if not (cx and cy and ux and uy) then return end

    local dx, dy = cx - ux, cy - uy
    dx, dy = self:SnapOffsets(dx, dy)

    frame:ClearAllPoints()
    frame:SetPoint("CENTER", UIParent, "CENTER", dx, dy)
end
```

### Message 20, block 5: lua

```lua
-- Frames.lua (snap while dragging, WotLK-safe)

MyGrid.frameKeys = MyGrid.frameKeys or {} -- [frame] = key
MyGrid.dragState = MyGrid.dragState or {} -- [frame] = {grabX, grabY}

local function ResolveKeyForFrame(frame)
    local name = frame and frame:GetName()
    if name and _G[name] == frame then
        return name, true
    end
    return "anon_" .. tostring(frame), false
end

local function GetCursorUIParent()
    local scale = UIParent:GetEffectiveScale() or 1
    local x, y = GetCursorPosition() -- screen pixels
    return x / scale, y / scale
end

function MyGrid:RegisterFrame(frame)
    if not frame then return end
    if frame.IsForbidden and frame:IsForbidden() then return end

    local key, isGlobalName = ResolveKeyForFrame(frame)

    self.frames[key] = frame
    self.frameKeys[frame] = key

    if not isGlobalName then
        self:Print("Warning: anonymous frame registered (persistence across reload is unlikely).")
    end

    frame:SetMovable(true)
    frame:EnableMouse(true)
    frame:RegisterForDrag("LeftButton")

    frame:SetScript("OnDragStart", function(selfFrame)
        if InCombatLockdown and InCombatLockdown() then return end
        MyGrid:BeginDrag(selfFrame)
    end)

    frame:SetScript("OnDragStop", function(selfFrame)
        MyGrid:EndDrag(selfFrame)
    end)

    self:SavePosition(frame)
    self:Print("Registered: " .. key)
end

function MyGrid:BeginDrag(frame)
    if not frame then return end

    local cx, cy = frame:GetCenter()
    if not (cx and cy) then return end

    local mx, my = GetCursorUIParent()

    -- Grab offset between cursor and frame center (so the frame doesn't jump)
    self.dragState[frame] = { grabX = mx - cx, grabY = my - cy }

    frame:SetScript("OnUpdate", function(selfFrame)
        MyGrid:UpdateDrag(selfFrame)
    end)
end

function MyGrid:UpdateDrag(frame)
    local st = self.dragState[frame]
    if not st then return end

    -- If mouse released unexpectedly, stop cleanly
    if not IsMouseButtonDown("LeftButton") then
        self:EndDrag(frame)
        return
    end

    local mx, my = GetCursorUIParent()
    local desiredCX = mx - st.grabX
    local desiredCY = my - st.grabY

    -- Convert desired center to offsets from UIParent center
    local ux, uy = UIParent:GetCenter()
    if not (ux and uy) then return end

    local dx = desiredCX - ux
    local dy = desiredCY - uy

    -- Snap continuously only when overlay is visible
    dx, dy = self:SnapOffsets(dx, dy)

    frame:ClearAllPoints()
    frame:SetPoint("CENTER", UIParent, "CENTER", dx, dy)
end

function MyGrid:EndDrag(frame)
    if not frame then return end

    frame:SetScript("OnUpdate", nil)
    self.dragState[frame] = nil

    self:SavePosition(frame)
end

function MyGrid:SavePosition(frame)
    if not frame then return end

    local profile = self:GetActiveProfile()
    profile.frames = profile.frames or {}

    local key = self.frameKeys[frame] or frame:GetName() or tostring(frame)

    local cx, cy = frame:GetCenter()
    local ux, uy = UIParent:GetCenter()
    if not (cx and cy and ux and uy) then return end

    profile.frames[key] = { x = cx - ux, y = cy - uy }
end

function MyGrid:RestoreAll()
    if InCombatLockdown and InCombatLockdown() then return end

    local profile = self:GetActiveProfile()
    if not (profile and profile.frames) then return end

    for key, data in pairs(profile.frames) do
        local frame = self.frames[key] or _G[key]
        if frame and data and data.x and data.y then
            frame:ClearAllPoints()
            frame:SetPoint("CENTER", UIParent, "CENTER", data.x, data.y)
        end
    end
end
```

### Message 20, block 6: lua

```lua
-- Core.lua

MyGrid = {}
MyGrid.frames = MyGrid.frames or {}
MyGrid.frameKeys = MyGrid.frameKeys or {}
MyGrid.overlayVisible = false
MyGrid.pickerActive = false
MyGrid.dragState = MyGrid.dragState or {}

local function InitDB()
    MyGridDB = MyGridDB or {
        version = 1,
        global = {
            activeProfile = "Default",
            profiles = {
                ["Default"] = {
                    grid = { size = 16, alpha = 0.35, snap = true },
                    frames = {}
                }
            }
        }
    }

    MyGridCharDB = MyGridCharDB or {
        version = 1,
        char = {
            useCharProfiles = false,
            activeProfile = "CharDefault",
            profiles = {
                ["CharDefault"] = {
                    grid = { size = 16, alpha = 0.35, snap = true },
                    frames = {}
                }
            }
        }
    }
end

function MyGrid:GetActiveProfile()
    if MyGridCharDB and MyGridCharDB.char and MyGridCharDB.char.useCharProfiles then
        return MyGridCharDB.char.profiles[MyGridCharDB.char.activeProfile]
    else
        return MyGridDB.global.profiles[MyGridDB.global.activeProfile]
    end
end

function MyGrid:Print(msg)
    print("|cff00ff88MyGrid:|r " .. msg)
end

function MyGrid:ForcePickerOff()
    self.pickerActive = false
    if self.pickerFrame then
        ClearOverrideBindings(self.pickerFrame)
        self.pickerFrame:Hide()
    end
    if GameTooltip then GameTooltip:Hide() end
end

local function Clamp(v, lo, hi)
    if v < lo then return lo end
    if v > hi then return hi end
    return v
end

SLASH_MYGRID1 = "/mygrid"
SlashCmdList["MYGRID"] = function(msg)
    msg = msg or ""
    local cmd, a = msg:match("^%s*(%S+)%s*(.-)%s*$")
    cmd = cmd and cmd:lower() or ""

    if cmd == "overlay" then
        MyGrid:ToggleOverlay()
        return
    end

    if cmd == "pick" then
        MyGrid:TogglePicker()
        return
    end

    if cmd == "size" then
        local n = tonumber(a)
        if not n or n < 4 then
            MyGrid:Print("Usage: /mygrid size 12")
            return
        end
        local p = MyGrid:GetActiveProfile()
        p.grid.size = math.floor(n + 0.5)
        if MyGrid.overlayVisible then MyGrid:BuildGrid() end
        MyGrid:Print("Grid size = " .. p.grid.size)
        return
    end

    if cmd == "alpha" then
        local n = tonumber(a)
        if not n then
            MyGrid:Print("Usage: /mygrid alpha 0.25")
            return
        end
        local p = MyGrid:GetActiveProfile()
        p.grid.alpha = Clamp(n, 0.05, 1.0)
        if MyGrid.overlayVisible then MyGrid:BuildGrid() end
        MyGrid:Print("Grid alpha = " .. string.format("%.2f", p.grid.alpha))
        return
    end

    MyGrid:Print("Commands: overlay, pick, size <n>, alpha <0.05-1.0>")
end

local f = CreateFrame("Frame")
f:RegisterEvent("ADDON_LOADED")
f:RegisterEvent("PLAYER_LOGIN")
f:RegisterEvent("PLAYER_REGEN_ENABLED")

f:SetScript("OnEvent", function(self, event, arg1)
    if event == "ADDON_LOADED" and arg1 == "MyGrid" then
        InitDB()

    elseif event == "PLAYER_LOGIN" then
        MyGrid:ForcePickerOff()
        MyGrid:RestoreAll()

    elseif event == "PLAYER_REGEN_ENABLED" then
        MyGrid:RestoreAll()
    end
end)
```

### Message 22, block 1: lua

```lua
-- Overlay.lua (WotLK-compatible + true center-origin grid + white lines)

function MyGrid:CreateOverlay()
    if self.overlay then return end

    self.overlay = CreateFrame("Frame", nil, UIParent)
    self.overlay:SetAllPoints(UIParent)
    self.overlay:SetFrameStrata("TOOLTIP")
    self.overlay:Hide()

    -- Texture pool
    self.overlay.lines = {}
end

local function AcquireLine(overlay, idx)
    local tex = overlay.lines[idx]
    if not tex then
        tex = overlay:CreateTexture(nil, "BACKGROUND")
        tex:SetTexture("Interface\\Buttons\\WHITE8x8") -- solid pixel texture (3.3.5-safe)
        overlay.lines[idx] = tex
    end
    tex:Show()
    return tex
end

function MyGrid:BuildGrid()
    local profile = self:GetActiveProfile()
    local size  = (profile.grid and profile.grid.size)  or 16
    local alpha = (profile.grid and profile.grid.alpha) or 0.35

    local overlay = self.overlay
    if not overlay then return end

    local w = overlay:GetWidth()
    local h = overlay:GetHeight()
    if not (w and h) or w <= 0 or h <= 0 then return end

    -- Hide everything in pool; we will re-show what we need
    for _, line in ipairs(overlay.lines) do
        line:Hide()
    end

    local i = 1
    local halfW = w / 2
    local halfH = h / 2

    -- How many steps we need from center to reach edges
    local stepsX = math.ceil(halfW / size)
    local stepsY = math.ceil(halfH / size)

    -- Vertical lines: x offsets from center: 0, ±size, ±2*size, ...
    for n = 0, stepsX do
        local off = n * size

        -- +off
        do
            local tex = AcquireLine(overlay, i)
            tex:ClearAllPoints()
            tex:SetVertexColor(1, 1, 1, alpha) -- WHITE
            tex:SetWidth(1)
            tex:SetPoint("TOP", overlay, "CENTER", off, 0)
            tex:SetPoint("BOTTOM", overlay, "CENTER", off, 0)
            i = i + 1
        end

        -- -off (skip when off==0 to avoid double-drawing center line)
        if off ~= 0 then
            local tex = AcquireLine(overlay, i)
            tex:ClearAllPoints()
            tex:SetVertexColor(1, 1, 1, alpha) -- WHITE
            tex:SetWidth(1)
            tex:SetPoint("TOP", overlay, "CENTER", -off, 0)
            tex:SetPoint("BOTTOM", overlay, "CENTER", -off, 0)
            i = i + 1
        end
    end

    -- Horizontal lines: y offsets from center: 0, ±size, ±2*size, ...
    for n = 0, stepsY do
        local off = n * size

        -- +off (upwards)
        do
            local tex = AcquireLine(overlay, i)
            tex:ClearAllPoints()
            tex:SetVertexColor(1, 1, 1, alpha) -- WHITE
            tex:SetHeight(1)
            tex:SetPoint("LEFT", overlay, "CENTER", 0, off)
            tex:SetPoint("RIGHT", overlay, "CENTER", 0, off)
            i = i + 1
        end

        -- -off (downwards) (skip when off==0)
        if off ~= 0 then
            local tex = AcquireLine(overlay, i)
            tex:ClearAllPoints()
            tex:SetVertexColor(1, 1, 1, alpha) -- WHITE
            tex:SetHeight(1)
            tex:SetPoint("LEFT", overlay, "CENTER", 0, -off)
            tex:SetPoint("RIGHT", overlay, "CENTER", 0, -off)
            i = i + 1
        end
    end

    -- Any remaining pooled textures stay hidden
end

function MyGrid:ToggleOverlay()
    self:CreateOverlay()

    self.overlayVisible = not self.overlayVisible

    if self.overlayVisible then
        self.overlay:Show()
        self:BuildGrid()
        self:Print("Overlay ON")
    else
        self.overlay:Hide()
        self:Print("Overlay OFF")
    end
end
```

### Message 24, block 1: lua

```lua
-- Overlay.lua (WotLK 3.3.5 compatible)
-- True center-origin grid (hard center lines), white, robust against 0-width frames.

function MyGrid:CreateOverlay()
    if self.overlay then return end

    self.overlay = CreateFrame("Frame", nil, UIParent)
    self.overlay:SetAllPoints(UIParent)
    self.overlay:SetFrameStrata("TOOLTIP")
    self.overlay:Hide()

    self.overlay.lines = {}
    self.overlay.needsRebuild = false

    -- If the frame gets shown later (or UI scale changes), we can rebuild.
    self.overlay:SetScript("OnShow", function()
        if MyGrid.overlayVisible then
            MyGrid:BuildGrid()
        end
    end)
end

local function AcquireLine(overlay, idx)
    local tex = overlay.lines[idx]
    if not tex then
        tex = overlay:CreateTexture(nil, "BACKGROUND")
        tex:SetTexture("Interface\\Buttons\\WHITE8x8") -- 3.3.5-safe solid texture
        overlay.lines[idx] = tex
    end
    tex:Show()
    return tex
end

local function HideAll(overlay)
    for _, t in ipairs(overlay.lines) do
        t:Hide()
    end
end

function MyGrid:BuildGrid()
    local profile = self:GetActiveProfile()
    local size  = (profile.grid and profile.grid.size)  or 16
    local alpha = (profile.grid and profile.grid.alpha) or 0.35

    local overlay = self.overlay
    if not overlay then return end

    -- IMPORTANT: Use UIParent dimensions (overlay may report 0 on 3.3.5 until next frame)
    local w = UIParent:GetWidth()
    local h = UIParent:GetHeight()

    if not (w and h) or w <= 0 or h <= 0 then
        -- Defer one tick and try again
        if not overlay.needsRebuild then
            overlay.needsRebuild = true
            if C_Timer and C_Timer.After then
                C_Timer.After(0, function()
                    overlay.needsRebuild = false
                    if MyGrid.overlayVisible and overlay:IsShown() then
                        MyGrid:BuildGrid()
                    end
                end)
            end
        end
        return
    end

    HideAll(overlay)

    local halfW = w / 2
    local halfH = h / 2
    local stepsX = math.ceil(halfW / size)
    local stepsY = math.ceil(halfH / size)

    local i = 1

    -- Vertical lines: x offsets from center = 0, ±size, ±2*size, ...
    for n = 0, stepsX do
        local off = n * size

        -- +off
        do
            local tex = AcquireLine(overlay, i)
            tex:ClearAllPoints()
            tex:SetVertexColor(1, 1, 1, alpha) -- WHITE
            tex:SetWidth(1)
            tex:SetPoint("TOP", overlay, "CENTER", off, 0)
            tex:SetPoint("BOTTOM", overlay, "CENTER", off, 0)
            i = i + 1
        end

        -- -off (skip duplicate at 0)
        if off ~= 0 then
            local tex = AcquireLine(overlay, i)
            tex:ClearAllPoints()
            tex:SetVertexColor(1, 1, 1, alpha) -- WHITE
            tex:SetWidth(1)
            tex:SetPoint("TOP", overlay, "CENTER", -off, 0)
            tex:SetPoint("BOTTOM", overlay, "CENTER", -off, 0)
            i = i + 1
        end
    end

    -- Horizontal lines: y offsets from center = 0, ±size, ±2*size, ...
    for n = 0, stepsY do
        local off = n * size

        -- +off (up)
        do
            local tex = AcquireLine(overlay, i)
            tex:ClearAllPoints()
            tex:SetVertexColor(1, 1, 1, alpha) -- WHITE
            tex:SetHeight(1)
            tex:SetPoint("LEFT", overlay, "CENTER", 0, off)
            tex:SetPoint("RIGHT", overlay, "CENTER", 0, off)
            i = i + 1
        end

        -- -off (down) (skip duplicate at 0)
        if off ~= 0 then
            local tex = AcquireLine(overlay, i)
            tex:ClearAllPoints()
            tex:SetVertexColor(1, 1, 1, alpha) -- WHITE
            tex:SetHeight(1)
            tex:SetPoint("LEFT", overlay, "CENTER", 0, -off)
            tex:SetPoint("RIGHT", overlay, "CENTER", 0, -off)
            i = i + 1
        end
    end
end

function MyGrid:ToggleOverlay()
    self:CreateOverlay()

    self.overlayVisible = not self.overlayVisible

    if self.overlayVisible then
        self.overlay:Show()
        -- Build now and also once next tick (handles 0-width race cleanly)
        self:BuildGrid()
        if C_Timer and C_Timer.After then
            C_Timer.After(0, function()
                if MyGrid.overlayVisible and MyGrid.overlay and MyGrid.overlay:IsShown() then
                    MyGrid:BuildGrid()
                end
            end)
        end
        self:Print("Overlay ON")
    else
        self.overlay:Hide()
        self:Print("Overlay OFF")
    end
end
```

### Message 26, block 1: lua

```lua
-- Overlay.lua (WotLK 3.3.5)
-- True center-origin grid: definitive center cross, expands outward symmetrically.
-- Uses TOPLEFT-based anchoring to avoid 3.3.5 texture sizing quirks.
-- White lines.

function MyGrid:CreateOverlay()
    if self.overlay then return end

    self.overlay = CreateFrame("Frame", nil, UIParent)
    self.overlay:SetAllPoints(UIParent)

    -- Put it on top of basically everything
    self.overlay:SetFrameStrata("FULLSCREEN_DIALOG")
    self.overlay:SetFrameLevel(9999)

    self.overlay:Hide()
    self.overlay.lines = {}
end

local function AcquireLine(overlay, idx)
    local tex = overlay.lines[idx]
    if not tex then
        tex = overlay:CreateTexture(nil, "BACKGROUND")
        tex:SetTexture("Interface\\Buttons\\WHITE8x8") -- solid pixel (3.3.5-safe)
        overlay.lines[idx] = tex
    end
    tex:Show()
    return tex
end

local function HideAll(overlay)
    for _, t in ipairs(overlay.lines) do
        t:Hide()
    end
end

function MyGrid:BuildGrid()
    local profile = self:GetActiveProfile()
    local size  = (profile.grid and profile.grid.size)  or 16
    local alpha = (profile.grid and profile.grid.alpha) or 0.35

    local overlay = self.overlay
    if not overlay then return end

    local w = UIParent:GetWidth()
    local h = UIParent:GetHeight()
    if not (w and h) or w <= 0 or h <= 0 then return end

    HideAll(overlay)

    local halfW = w / 2
    local halfH = h / 2

    local stepsX = math.ceil(halfW / size)
    local stepsY = math.ceil(halfH / size)

    local i = 1

    -- Vertical lines: x positions from left = halfW + n*size and halfW - n*size
    for n = 0, stepsX do
        local off = n * size

        -- right side (includes center at off=0)
        do
            local x = halfW + off
            local tex = AcquireLine(overlay, i)
            tex:ClearAllPoints()
            tex:SetVertexColor(1, 1, 1, alpha) -- WHITE
            tex:SetPoint("TOPLEFT", overlay, "TOPLEFT", x, 0)
            tex:SetPoint("BOTTOMLEFT", overlay, "BOTTOMLEFT", x, 0)
            tex:SetWidth(1)
            i = i + 1
        end

        -- left side (skip center duplicate)
        if off ~= 0 then
            local x = halfW - off
            local tex = AcquireLine(overlay, i)
            tex:ClearAllPoints()
            tex:SetVertexColor(1, 1, 1, alpha) -- WHITE
            tex:SetPoint("TOPLEFT", overlay, "TOPLEFT", x, 0)
            tex:SetPoint("BOTTOMLEFT", overlay, "BOTTOMLEFT", x, 0)
            tex:SetWidth(1)
            i = i + 1
        end
    end

    -- Horizontal lines: y positions from top = halfH - n*size (up) and halfH + n*size (down)
    for n = 0, stepsY do
        local off = n * size

        -- up (includes center at off=0)
        do
            local y = halfH - off
            local tex = AcquireLine(overlay, i)
            tex:ClearAllPoints()
            tex:SetVertexColor(1, 1, 1, alpha) -- WHITE
            tex:SetPoint("TOPLEFT", overlay, "TOPLEFT", 0, -y)
            tex:SetPoint("TOPRIGHT", overlay, "TOPRIGHT", 0, -y)
            tex:SetHeight(1)
            i = i + 1
        end

        -- down (skip center duplicate)
        if off ~= 0 then
            local y = halfH + off
            local tex = AcquireLine(overlay, i)
            tex:ClearAllPoints()
            tex:SetVertexColor(1, 1, 1, alpha) -- WHITE
            tex:SetPoint("TOPLEFT", overlay, "TOPLEFT", 0, -y)
            tex:SetPoint("TOPRIGHT", overlay, "TOPRIGHT", 0, -y)
            tex:SetHeight(1)
            i = i + 1
        end
    end
end

function MyGrid:ToggleOverlay()
    self:CreateOverlay()

    self.overlayVisible = not self.overlayVisible

    if self.overlayVisible then
        self.overlay:Show()
        self:BuildGrid()
        self:Print("Overlay ON")
    else
        self.overlay:Hide()
        self:Print("Overlay OFF")
    end
end
```

### Message 28, block 1: lua

```lua
-- Overlay.lua (WotLK 3.3.5)
-- Pixel-perfect symmetric center-origin grid

function MyGrid:CreateOverlay()
    if self.overlay then return end

    self.overlay = CreateFrame("Frame", nil, UIParent)
    self.overlay:SetAllPoints(UIParent)
    self.overlay:SetFrameStrata("FULLSCREEN_DIALOG")
    self.overlay:SetFrameLevel(9999)
    self.overlay:Hide()

    self.overlay.lines = {}
end

local function AcquireLine(overlay, idx)
    local tex = overlay.lines[idx]
    if not tex then
        tex = overlay:CreateTexture(nil, "BACKGROUND")
        tex:SetTexture("Interface\\Buttons\\WHITE8x8")
        overlay.lines[idx] = tex
    end
    tex:Show()
    return tex
end

local function HideAll(overlay)
    for _, t in ipairs(overlay.lines) do
        t:Hide()
    end
end

local function Round(n)
    return math.floor(n + 0.5)
end

function MyGrid:BuildGrid()
    local profile = self:GetActiveProfile()
    local size  = (profile.grid and profile.grid.size)  or 16
    local alpha = (profile.grid and profile.grid.alpha) or 0.35

    local overlay = self.overlay
    if not overlay then return end

    local w = UIParent:GetWidth()
    local h = UIParent:GetHeight()
    if not (w and h) or w <= 0 or h <= 0 then return end

    HideAll(overlay)

    -- Pixel-perfect center
    local halfW = Round(w / 2)
    local halfH = Round(h / 2)

    local stepsX = math.ceil(halfW / size)
    local stepsY = math.ceil(halfH / size)

    local i = 1

    -- Vertical lines
    for n = 0, stepsX do
        local off = n * size

        -- right side (includes center at n=0)
        local x1 = Round(halfW + off)
        local tex1 = AcquireLine(overlay, i)
        tex1:ClearAllPoints()
        tex1:SetVertexColor(1, 1, 1, alpha)
        tex1:SetPoint("TOPLEFT", overlay, "TOPLEFT", x1, 0)
        tex1:SetPoint("BOTTOMLEFT", overlay, "BOTTOMLEFT", x1, 0)
        tex1:SetWidth(1)
        i = i + 1

        -- left side
        if off ~= 0 then
            local x2 = Round(halfW - off)
            local tex2 = AcquireLine(overlay, i)
            tex2:ClearAllPoints()
            tex2:SetVertexColor(1, 1, 1, alpha)
            tex2:SetPoint("TOPLEFT", overlay, "TOPLEFT", x2, 0)
            tex2:SetPoint("BOTTOMLEFT", overlay, "BOTTOMLEFT", x2, 0)
            tex2:SetWidth(1)
            i = i + 1
        end
    end

    -- Horizontal lines
    for n = 0, stepsY do
        local off = n * size

        -- up (includes center)
        local y1 = Round(halfH - off)
        local tex1 = AcquireLine(overlay, i)
        tex1:ClearAllPoints()
        tex1:SetVertexColor(1, 1, 1, alpha)
        tex1:SetPoint("TOPLEFT", overlay, "TOPLEFT", 0, -y1)
        tex1:SetPoint("TOPRIGHT", overlay, "TOPRIGHT", 0, -y1)
        tex1:SetHeight(1)
        i = i + 1

        -- down
        if off ~= 0 then
            local y2 = Round(halfH + off)
            local tex2 = AcquireLine(overlay, i)
            tex2:ClearAllPoints()
            tex2:SetVertexColor(1, 1, 1, alpha)
            tex2:SetPoint("TOPLEFT", overlay, "TOPLEFT", 0, -y2)
            tex2:SetPoint("TOPRIGHT", overlay, "TOPRIGHT", 0, -y2)
            tex2:SetHeight(1)
            i = i + 1
        end
    end
end

function MyGrid:ToggleOverlay()
    self:CreateOverlay()

    self.overlayVisible = not self.overlayVisible

    if self.overlayVisible then
        self.overlay:Show()
        self:BuildGrid()
        self:Print("Overlay ON")
    else
        self.overlay:Hide()
        self:Print("Overlay OFF")
    end
end
```

### Message 30, block 1: lua

```lua
-- Overlay.lua (WotLK 3.3.5)
-- True center-origin grid, white, pixel-perfect (UI scale aware), symmetric to edges.

function MyGrid:CreateOverlay()
    if self.overlay then return end

    self.overlay = CreateFrame("Frame", nil, UIParent)
    self.overlay:SetAllPoints(UIParent)
    self.overlay:SetFrameStrata("FULLSCREEN_DIALOG")
    self.overlay:SetFrameLevel(9999)
    self.overlay:Hide()

    self.overlay.lines = {}
end

local function AcquireLine(overlay, idx)
    local tex = overlay.lines[idx]
    if not tex then
        tex = overlay:CreateTexture(nil, "BACKGROUND")
        tex:SetTexture("Interface\\Buttons\\WHITE8x8") -- solid pixel texture
        overlay.lines[idx] = tex
    end
    tex:Show()
    return tex
end

local function HideAll(overlay)
    for _, t in ipairs(overlay.lines) do
        t:Hide()
    end
end

-- Snap a UIParent-unit coordinate to the nearest physical screen pixel.
local function PixelSnap(v)
    local s = UIParent:GetEffectiveScale() or 1
    return math.floor(v * s + 0.5) / s
end

function MyGrid:BuildGrid()
    local profile = self:GetActiveProfile()
    local size  = (profile.grid and profile.grid.size)  or 16
    local alpha = (profile.grid and profile.grid.alpha) or 0.35

    local overlay = self.overlay
    if not overlay then return end

    local w = UIParent:GetWidth()
    local h = UIParent:GetHeight()
    if not (w and h) or w <= 0 or h <= 0 then return end

    HideAll(overlay)

    -- True mathematical center (can be fractional in UI units)
    local cx = w / 2
    local cy = h / 2

    local i = 1

    -- Vertical lines: x = cx ± n*size, only if in [0, w]
    do
        local n = 0
        while true do
            local off = n * size
            local any = false

            local xR = cx + off
            if xR >= 0 and xR <= w then
                xR = PixelSnap(xR)
                local tex = AcquireLine(overlay, i)
                tex:ClearAllPoints()
                tex:SetVertexColor(1, 1, 1, alpha) -- WHITE
                tex:SetPoint("TOPLEFT", overlay, "TOPLEFT", xR, 0)
                tex:SetPoint("BOTTOMLEFT", overlay, "BOTTOMLEFT", xR, 0)
                tex:SetWidth(1)
                i = i + 1
                any = true
            end

            if off ~= 0 then
                local xL = cx - off
                if xL >= 0 and xL <= w then
                    xL = PixelSnap(xL)
                    local tex = AcquireLine(overlay, i)
                    tex:ClearAllPoints()
                    tex:SetVertexColor(1, 1, 1, alpha) -- WHITE
                    tex:SetPoint("TOPLEFT", overlay, "TOPLEFT", xL, 0)
                    tex:SetPoint("BOTTOMLEFT", overlay, "BOTTOMLEFT", xL, 0)
                    tex:SetWidth(1)
                    i = i + 1
                    any = true
                end
            end

            -- stop when neither side produced a line (we've passed both edges)
            if not any then break end
            n = n + 1
        end
    end

    -- Horizontal lines: y = cy ± n*size, only if in [0, h]
    do
        local n = 0
        while true do
            local off = n * size
            local any = false

            -- "up": y = cy - off (measured from top in our anchoring)
            local yU = cy - off
            if yU >= 0 and yU <= h then
                yU = PixelSnap(yU)
                local tex = AcquireLine(overlay, i)
                tex:ClearAllPoints()
                tex:SetVertexColor(1, 1, 1, alpha) -- WHITE
                tex:SetPoint("TOPLEFT", overlay, "TOPLEFT", 0, -yU)
                tex:SetPoint("TOPRIGHT", overlay, "TOPRIGHT", 0, -yU)
                tex:SetHeight(1)
                i = i + 1
                any = true
            end

            if off ~= 0 then
                local yD = cy + off
                if yD >= 0 and yD <= h then
                    yD = PixelSnap(yD)
                    local tex = AcquireLine(overlay, i)
                    tex:ClearAllPoints()
                    tex:SetVertexColor(1, 1, 1, alpha) -- WHITE
                    tex:SetPoint("TOPLEFT", overlay, "TOPLEFT", 0, -yD)
                    tex:SetPoint("TOPRIGHT", overlay, "TOPRIGHT", 0, -yD)
                    tex:SetHeight(1)
                    i = i + 1
                    any = true
                end
            end

            if not any then break end
            n = n + 1
        end
    end

    -- Leave any unused pooled textures hidden
end

function MyGrid:ToggleOverlay()
    self:CreateOverlay()

    self.overlayVisible = not self.overlayVisible

    if self.overlayVisible then
        self.overlay:Show()
        self:BuildGrid()
        self:Print("Overlay ON")
    else
        self.overlay:Hide()
        self:Print("Overlay OFF")
    end
end
```

### Message 33, block 1: lua

```lua
-- Overlay.lua (WotLK 3.3.5)
-- Center-origin grid using REAL SCREEN PIXELS -> converted into UIParent units.
-- White lines. Symmetric from the exact pixel center.

function MyGrid:CreateOverlay()
    if self.overlay then return end

    self.overlay = CreateFrame("Frame", nil, UIParent)
    self.overlay:SetAllPoints(UIParent)
    self.overlay:SetFrameStrata("FULLSCREEN_DIALOG")
    self.overlay:SetFrameLevel(9999)
    self.overlay:Hide()

    self.overlay.lines = {}
end

local function AcquireLine(overlay, idx)
    local tex = overlay.lines[idx]
    if not tex then
        tex = overlay:CreateTexture(nil, "BACKGROUND")
        tex:SetTexture("Interface\\Buttons\\WHITE8x8") -- solid pixel texture (3.3.5-safe)
        overlay.lines[idx] = tex
    end
    tex:Show()
    return tex
end

local function HideAll(overlay)
    for _, t in ipairs(overlay.lines) do
        t:Hide()
    end
end

function MyGrid:BuildGrid()
    local profile = self:GetActiveProfile()
    local spacingPx = (profile.grid and profile.grid.size) or 16   -- interpret as PHYSICAL PIXELS
    local alpha     = (profile.grid and profile.grid.alpha) or 0.35

    local overlay = self.overlay
    if not overlay then return end

    local screenW = GetScreenWidth()
    local screenH = GetScreenHeight()
    if not (screenW and screenH) or screenW <= 0 or screenH <= 0 then return end

    local scale = UIParent:GetEffectiveScale() or 1

    HideAll(overlay)

    -- Exact pixel center. If width is odd, center is between 2 pixels.
    -- We choose a deterministic "center line" pixel via floor.
    local centerXPx = math.floor(screenW / 2)
    local centerYPx = math.floor(screenH / 2)

    local i = 1

    -- Vertical lines: xPx = centerXPx ± n*spacingPx
    do
        local n = 0
        while true do
            local off = n * spacingPx
            local any = false

            local xR = centerXPx + off
            if xR >= 0 and xR <= screenW then
                local xUI = xR / scale
                local tex = AcquireLine(overlay, i)
                tex:ClearAllPoints()
                tex:SetVertexColor(1, 1, 1, alpha) -- WHITE
                tex:SetPoint("TOPLEFT", overlay, "TOPLEFT", xUI, 0)
                tex:SetPoint("BOTTOMLEFT", overlay, "BOTTOMLEFT", xUI, 0)
                tex:SetWidth(1)
                i = i + 1
                any = true
            end

            if off ~= 0 then
                local xL = centerXPx - off
                if xL >= 0 and xL <= screenW then
                    local xUI = xL / scale
                    local tex = AcquireLine(overlay, i)
                    tex:ClearAllPoints()
                    tex:SetVertexColor(1, 1, 1, alpha) -- WHITE
                    tex:SetPoint("TOPLEFT", overlay, "TOPLEFT", xUI, 0)
                    tex:SetPoint("BOTTOMLEFT", overlay, "BOTTOMLEFT", xUI, 0)
                    tex:SetWidth(1)
                    i = i + 1
                    any = true
                end
            end

            if not any then break end
            n = n + 1
        end
    end

    -- Horizontal lines: yPx = centerYPx ± n*spacingPx
    -- Note: UI anchoring uses negative offsets from TOP.
    do
        local n = 0
        while true do
            local off = n * spacingPx
            local any = false

            -- Up from center (toward top): smaller pixel Y from top => yU
            local yU = centerYPx - off
            if yU >= 0 and yU <= screenH then
                local yUI = yU / scale
                local tex = AcquireLine(overlay, i)
                tex:ClearAllPoints()
                tex:SetVertexColor(1, 1, 1, alpha) -- WHITE
                tex:SetPoint("TOPLEFT", overlay, "TOPLEFT", 0, -yUI)
                tex:SetPoint("TOPRIGHT", overlay, "TOPRIGHT", 0, -yUI)
                tex:SetHeight(1)
                i = i + 1
                any = true
            end

            if off ~= 0 then
                local yD = centerYPx + off
                if yD >= 0 and yD <= screenH then
                    local yUI = yD / scale
                    local tex = AcquireLine(overlay, i)
                    tex:ClearAllPoints()
                    tex:SetVertexColor(1, 1, 1, alpha) -- WHITE
                    tex:SetPoint("TOPLEFT", overlay, "TOPLEFT", 0, -yUI)
                    tex:SetPoint("TOPRIGHT", overlay, "TOPRIGHT", 0, -yUI)
                    tex:SetHeight(1)
                    i = i + 1
                    any = true
                end
            end

            if not any then break end
            n = n + 1
        end
    end
end

function MyGrid:ToggleOverlay()
    self:CreateOverlay()

    self.overlayVisible = not self.overlayVisible

    if self.overlayVisible then
        self.overlay:Show()
        self:BuildGrid()
        self:Print("Overlay ON")
    else
        self.overlay:Hide()
        self:Print("Overlay OFF")
    end
end
```

### Message 35, block 1: lua

```lua
-- Overlay.lua (WotLK 3.3.5)
-- Pixel-accurate grid (GetScreenWidth/Height) converted to UI units by UIParent effective scale.
-- White lines. Definitive center axes (1px if possible, otherwise 2px).

function MyGrid:CreateOverlay()
    if self.overlay then return end

    self.overlay = CreateFrame("Frame", nil, UIParent)
    self.overlay:SetAllPoints(UIParent)
    self.overlay:SetFrameStrata("FULLSCREEN_DIALOG")
    self.overlay:SetFrameLevel(9999)
    self.overlay:Hide()

    self.overlay.lines = {}
end

local function AcquireLine(overlay, idx)
    local tex = overlay.lines[idx]
    if not tex then
        tex = overlay:CreateTexture(nil, "BACKGROUND")
        tex:SetTexture("Interface\\Buttons\\WHITE8x8")
        overlay.lines[idx] = tex
    end
    tex:Show()
    return tex
end

local function HideAll(overlay)
    for _, t in ipairs(overlay.lines) do
        t:Hide()
    end
end

local function RoundInt(x)
    return math.floor(x + 0.5)
end

function MyGrid:BuildGrid()
    local profile = self:GetActiveProfile()
    local spacingPx = (profile.grid and profile.grid.size) or 16   -- interpreted as PHYSICAL PIXELS
    local alpha     = (profile.grid and profile.grid.alpha) or 0.35

    local overlay = self.overlay
    if not overlay then return end

    local screenW = GetScreenWidth()
    local screenH = GetScreenHeight()
    if not screenW or not screenH or screenW <= 0 or screenH <= 0 then return end

    local scale = UIParent:GetEffectiveScale() or 1

    HideAll(overlay)

    -- True pixel center may be between pixels when dimension is odd.
    -- Use (W-1)/2 so odd widths yield .5 center.
    local centerX = (screenW - 1) / 2
    local centerY = (screenH - 1) / 2

    -- Center axes: 1px if center is integer, else 2px (floor+ceil) to represent the true midline.
    local centerX1 = math.floor(centerX)
    local centerX2 = math.ceil(centerX)
    local centerY1 = math.floor(centerY)
    local centerY2 = math.ceil(centerY)

    local i = 1

    local function DrawV(xPx)
        local xUI = xPx / scale
        local tex = AcquireLine(overlay, i)
        tex:ClearAllPoints()
        tex:SetVertexColor(1, 1, 1, alpha)
        tex:SetPoint("TOPLEFT", overlay, "TOPLEFT", xUI, 0)
        tex:SetPoint("BOTTOMLEFT", overlay, "BOTTOMLEFT", xUI, 0)
        tex:SetWidth(1)
        i = i + 1
    end

    local function DrawH(yPx)
        local yUI = yPx / scale
        local tex = AcquireLine(overlay, i)
        tex:ClearAllPoints()
        tex:SetVertexColor(1, 1, 1, alpha)
        tex:SetPoint("TOPLEFT", overlay, "TOPLEFT", 0, -yUI)
        tex:SetPoint("TOPRIGHT", overlay, "TOPRIGHT", 0, -yUI)
        tex:SetHeight(1)
        i = i + 1
    end

    -- Draw center axes first (definitive)
    DrawV(centerX1)
    if centerX2 ~= centerX1 then DrawV(centerX2) end

    DrawH(centerY1)
    if centerY2 ~= centerY1 then DrawH(centerY2) end

    -- Now expand out from the TRUE center in steps of spacingPx.
    -- We compute positions, round to integer pixels, and skip duplicates.
    local seenV = {}
    local seenH = {}
    seenV[centerX1] = true
    seenV[centerX2] = true
    seenH[centerY1] = true
    seenH[centerY2] = true

    -- Vertical lines
    do
        local n = 1
        while true do
            local off = n * spacingPx
            local any = false

            local xR = RoundInt(centerX + off)
            if xR >= 0 and xR <= screenW - 1 then
                if not seenV[xR] then
                    seenV[xR] = true
                    DrawV(xR)
                end
                any = true
            end

            local xL = RoundInt(centerX - off)
            if xL >= 0 and xL <= screenW - 1 then
                if not seenV[xL] then
                    seenV[xL] = true
                    DrawV(xL)
                end
                any = true
            end

            if not any then break end
            n = n + 1
        end
    end

    -- Horizontal lines
    do
        local n = 1
        while true do
            local off = n * spacingPx
            local any = false

            local yU = RoundInt(centerY - off)
            if yU >= 0 and yU <= screenH - 1 then
                if not seenH[yU] then
                    seenH[yU] = true
                    DrawH(yU)
                end
                any = true
            end

            local yD = RoundInt(centerY + off)
            if yD >= 0 and yD <= screenH - 1 then
                if not seenH[yD] then
                    seenH[yD] = true
                    DrawH(yD)
                end
                any = true
            end

            if not any then break end
            n = n + 1
        end
    end
end

function MyGrid:ToggleOverlay()
    self:CreateOverlay()

    self.overlayVisible = not self.overlayVisible

    if self.overlayVisible then
        self.overlay:Show()
        self:BuildGrid()
        self:Print("Overlay ON")
    else
        self.overlay:Hide()
        self:Print("Overlay OFF")
    end
end
```

### Message 35, block 2: lua

```lua
-- Snap.lua (WotLK 3.3.5)
-- Snap offsets to the same PIXEL-based grid as Overlay.lua.

local function RoundInt(x)
    return math.floor(x + 0.5)
end

function MyGrid:SnapOffsets(dxUI, dyUI)
    if not self.overlayVisible then
        return dxUI, dyUI
    end

    local profile = self:GetActiveProfile()
    if not (profile and profile.grid and profile.grid.snap) then
        return dxUI, dyUI
    end

    local spacingPx = profile.grid.size or 16
    local scale = UIParent:GetEffectiveScale() or 1

    -- Convert UI offsets (center-relative) -> physical pixels
    local dxPx = dxUI * scale
    local dyPx = dyUI * scale

    -- Snap in pixel space
    local sxPx = RoundInt(dxPx / spacingPx) * spacingPx
    local syPx = RoundInt(dyPx / spacingPx) * spacingPx

    -- Back to UI units
    return sxPx / scale, syPx / scale
end
```

### Message 37, block 1: lua

```lua
-- Overlay.lua (WotLK 3.3.5)
-- Pixel-perfect grid:
-- - Uses GetScreenWidth/Height (physical pixels)
-- - Picks ONE definitive center pixel for each axis (no "double center" ever)
-- - Generates unique integer pixel coordinates only (no rounding collisions)
-- - Converts pixel -> UI units using UIParent effective scale
-- - White lines

function MyGrid:CreateOverlay()
    if self.overlay then return end

    self.overlay = CreateFrame("Frame", nil, UIParent)
    self.overlay:SetAllPoints(UIParent)
    self.overlay:SetFrameStrata("FULLSCREEN_DIALOG")
    self.overlay:SetFrameLevel(9999)
    self.overlay:Hide()

    self.overlay.lines = {}
end

local function AcquireLine(overlay, idx)
    local tex = overlay.lines[idx]
    if not tex then
        tex = overlay:CreateTexture(nil, "BACKGROUND")
        tex:SetTexture("Interface\\Buttons\\WHITE8x8")
        overlay.lines[idx] = tex
    end
    tex:Show()
    return tex
end

local function HideAll(overlay)
    for _, t in ipairs(overlay.lines) do
        t:Hide()
    end
end

function MyGrid:BuildGrid()
    local profile = self:GetActiveProfile()
    local spacingPx = (profile.grid and profile.grid.size) or 16   -- PHYSICAL PIXELS
    local alpha     = (profile.grid and profile.grid.alpha) or 0.35

    local overlay = self.overlay
    if not overlay then return end

    local screenW = GetScreenWidth()
    local screenH = GetScreenHeight()
    if not screenW or not screenH or screenW <= 0 or screenH <= 0 then return end

    -- Clamp spacing to something sane
    if spacingPx < 2 then spacingPx = 2 end

    local scale = UIParent:GetEffectiveScale() or 1

    HideAll(overlay)

    -- Pick ONE definitive center pixel.
    -- For odd sizes there is no single "true center"; choosing one pixel is the only way to guarantee a single midline.
    local cx = math.floor(screenW / 2)
    local cy = math.floor(screenH / 2)

    local i = 1

    local function DrawV(xPx)
        if xPx < 0 or xPx > screenW - 1 then return end
        local xUI = xPx / scale
        local tex = AcquireLine(overlay, i)
        tex:ClearAllPoints()
        tex:SetVertexColor(1, 1, 1, alpha) -- WHITE
        tex:SetPoint("TOPLEFT", overlay, "TOPLEFT", xUI, 0)
        tex:SetPoint("BOTTOMLEFT", overlay, "BOTTOMLEFT", xUI, 0)
        tex:SetWidth(1)
        i = i + 1
    end

    local function DrawH(yPx)
        if yPx < 0 or yPx > screenH - 1 then return end
        local yUI = yPx / scale
        local tex = AcquireLine(overlay, i)
        tex:ClearAllPoints()
        tex:SetVertexColor(1, 1, 1, alpha) -- WHITE
        tex:SetPoint("TOPLEFT", overlay, "TOPLEFT", 0, -yUI)
        tex:SetPoint("TOPRIGHT", overlay, "TOPRIGHT", 0, -yUI)
        tex:SetHeight(1)
        i = i + 1
    end

    -- Center cross first
    DrawV(cx)
    DrawH(cy)

    -- Vertical lines expanding outward (unique by construction)
    do
        local x = cx - spacingPx
        while x >= 0 do
            DrawV(x)
            x = x - spacingPx
        end

        x = cx + spacingPx
        while x <= screenW - 1 do
            DrawV(x)
            x = x + spacingPx
        end
    end

    -- Horizontal lines expanding outward (unique by construction)
    do
        local y = cy - spacingPx
        while y >= 0 do
            DrawH(y)
            y = y - spacingPx
        end

        y = cy + spacingPx
        while y <= screenH - 1 do
            DrawH(y)
            y = y + spacingPx
        end
    end
end

function MyGrid:ToggleOverlay()
    self:CreateOverlay()

    self.overlayVisible = not self.overlayVisible

    if self.overlayVisible then
        self.overlay:Show()
        self:BuildGrid()
        self:Print("Overlay ON")
    else
        self.overlay:Hide()
        self:Print("Overlay OFF")
    end
end
```

### Message 39, block 1: lua

```lua
-- Core.lua

MyGrid = {}
MyGrid.frames = MyGrid.frames or {}
MyGrid.frameKeys = MyGrid.frameKeys or {}
MyGrid.overlayVisible = false
MyGrid.pickerActive = false
MyGrid.dragState = MyGrid.dragState or {}

local function InitDB()
    MyGridDB = MyGridDB or {
        version = 1,
        global = {
            activeProfile = "Default",
            profiles = {
                ["Default"] = {
                    grid = { size = 16, alpha = 0.35, snap = true },
                    frames = {}
                }
            }
        }
    }

    MyGridCharDB = MyGridCharDB or {
        version = 1,
        char = {
            useCharProfiles = false,
            activeProfile = "CharDefault",
            profiles = {
                ["CharDefault"] = {
                    grid = { size = 16, alpha = 0.35, snap = true },
                    frames = {}
                }
            }
        }
    }
end

function MyGrid:GetActiveProfile()
    if MyGridCharDB and MyGridCharDB.char and MyGridCharDB.char.useCharProfiles then
        return MyGridCharDB.char.profiles[MyGridCharDB.char.activeProfile]
    else
        return MyGridDB.global.profiles[MyGridDB.global.activeProfile]
    end
end

function MyGrid:Print(msg)
    print("|cff00ff88MyGrid:|r " .. msg)
end

function MyGrid:ForcePickerOff()
    self.pickerActive = false
    if self.pickerFrame then
        ClearOverrideBindings(self.pickerFrame)
        self.pickerFrame:Hide()
    end
    if GameTooltip then GameTooltip:Hide() end
end

local function Clamp(v, lo, hi)
    if v < lo then return lo end
    if v > hi then return hi end
    return v
end

local function Abs(x) return x < 0 and -x or x end

-- Choose a "good" grid spacing (in physical pixels) near requested.
-- Goals:
-- 1) Avoid center looking like a block: nearest grid line to center shouldn't land 1px away.
-- 2) Prefer clean edge fit: minimize remainder on both axes.
-- 3) Stay close to requested.
function MyGrid:NormalizeGridSize(requested)
    local screenW = GetScreenWidth()
    local screenH = GetScreenHeight()
    if not screenW or not screenH or screenW <= 0 or screenH <= 0 then
        return requested
    end

    requested = math.floor(requested + 0.5)
    requested = Clamp(requested, 2, 128)

    local cx = math.floor(screenW / 2)
    local cy = math.floor(screenH / 2)

    local best = requested
    local bestScore = nil

    -- search neighborhood; widen if needed
    local minS = 2
    local maxS = 128

    for s = minS, maxS do
        -- Skip weird spacings that are too dense
        -- (keep this if you want; comment out if you want full freedom)
        -- if s < 4 then goto continue end

        -- Edge fit: remainder when stepping from center to edges.
        -- We measure how close the last line gets to each edge.
        local leftRem  = cx % s
        local rightRem = (screenW - 1 - cx) % s
        local topRem   = cy % s
        local botRem   = (screenH - 1 - cy) % s

        -- Symmetry: left vs right remainders should be close; same for top/bottom.
        local sym = Abs(leftRem - rightRem) + Abs(topRem - botRem)

        -- Center-block avoidance:
        -- If s is even and screen dimension is odd, lines can crowd around center.
        -- Penalize if the first line from center lands at 1px away due to parity effects.
        -- Practically: prefer spacings where s is odd when screen dimension is odd.
        local parityPenalty = 0
        if (screenW % 2 == 1) and (s % 2 == 0) then parityPenalty = parityPenalty + 3 end
        if (screenH % 2 == 1) and (s % 2 == 0) then parityPenalty = parityPenalty + 3 end

        -- Closeness to requested
        local closeness = Abs(s - requested)

        -- Total score (lower is better)
        local score = sym * 2 + parityPenalty * 10 + closeness

        if bestScore == nil or score < bestScore then
            bestScore = score
            best = s
        end

        -- ::continue::
    end

    return best
end

SLASH_MYGRID1 = "/mygrid"
SlashCmdList["MYGRID"] = function(msg)
    msg = msg or ""
    local cmd, a = msg:match("^%s*(%S+)%s*(.-)%s*$")
    cmd = cmd and cmd:lower() or ""

    if cmd == "overlay" then
        MyGrid:ToggleOverlay()
        return
    end

    if cmd == "pick" then
        MyGrid:TogglePicker()
        return
    end

    if cmd == "size" then
        local n = tonumber(a)
        if not n then
            MyGrid:Print("Usage: /mygrid size 15")
            return
        end

        local normalized = MyGrid:NormalizeGridSize(n)

        local p = MyGrid:GetActiveProfile()
        p.grid.size = normalized

        if MyGrid.overlayVisible then MyGrid:BuildGrid() end

        if normalized ~= math.floor(n + 0.5) then
            MyGrid:Print("Grid size adjusted to " .. normalized .. " (best fit for your resolution)")
        else
            MyGrid:Print("Grid size = " .. normalized)
        end
        return
    end

    if cmd == "alpha" then
        local n = tonumber(a)
        if not n then
            MyGrid:Print("Usage: /mygrid alpha 0.25")
            return
        end
        local p = MyGrid:GetActiveProfile()
        p.grid.alpha = Clamp(n, 0.05, 1.0)
        if MyGrid.overlayVisible then MyGrid:BuildGrid() end
        MyGrid:Print("Grid alpha = " .. string.format("%.2f", p.grid.alpha))
        return
    end

    MyGrid:Print("Commands: overlay, pick, size <n>, alpha <0.05-1.0>")
end

local f = CreateFrame("Frame")
f:RegisterEvent("ADDON_LOADED")
f:RegisterEvent("PLAYER_LOGIN")
f:RegisterEvent("PLAYER_REGEN_ENABLED")

f:SetScript("OnEvent", function(self, event, arg1)
    if event == "ADDON_LOADED" and arg1 == "MyGrid" then
        InitDB()
    elseif event == "PLAYER_LOGIN" then
        MyGrid:ForcePickerOff()
        MyGrid:RestoreAll()
    elseif event == "PLAYER_REGEN_ENABLED" then
        MyGrid:RestoreAll()
    end
end)
```

### Message 41, block 1: lua

```lua
-- Overlay.lua (WotLK 3.3.5)
-- Pixel-perfect grid with NO moire/thick-line artifacts.
-- Strategy:
--   1) Generate integer pixel coordinates.
--   2) Convert pixel -> UI units.
--   3) Snap UI units back onto physical pixel boundaries (ui*scale is integer).
-- White lines.

function MyGrid:CreateOverlay()
    if self.overlay then return end

    self.overlay = CreateFrame("Frame", nil, UIParent)
    self.overlay:SetAllPoints(UIParent)
    self.overlay:SetFrameStrata("FULLSCREEN_DIALOG")
    self.overlay:SetFrameLevel(9999)
    self.overlay:Hide()

    self.overlay.lines = {}
end

local function AcquireLine(overlay, idx)
    local tex = overlay.lines[idx]
    if not tex then
        tex = overlay:CreateTexture(nil, "BACKGROUND")
        tex:SetTexture("Interface\\Buttons\\WHITE8x8")
        overlay.lines[idx] = tex
    end
    tex:Show()
    return tex
end

local function HideAll(overlay)
    for _, t in ipairs(overlay.lines) do
        t:Hide()
    end
end

local function PixelSnapUI(ui, scale)
    -- ensures ui*scale is an integer pixel
    return math.floor(ui * scale + 0.5) / scale
end

function MyGrid:BuildGrid()
    local profile = self:GetActiveProfile()
    local spacingPx = (profile.grid and profile.grid.size) or 16 -- PHYSICAL PIXELS
    local alpha     = (profile.grid and profile.grid.alpha) or 0.35

    local overlay = self.overlay
    if not overlay then return end

    local screenW = GetScreenWidth()
    local screenH = GetScreenHeight()
    if not screenW or not screenH or screenW <= 0 or screenH <= 0 then return end

    if spacingPx < 2 then spacingPx = 2 end

    local scale = UIParent:GetEffectiveScale() or 1

    HideAll(overlay)

    -- One definitive center pixel (single midline)
    local cx = math.floor(screenW / 2)
    local cy = math.floor(screenH / 2)

    local i = 1

    local function DrawV(xPx)
        if xPx < 0 or xPx > screenW - 1 then return end
        local ui = xPx / scale
        ui = PixelSnapUI(ui, scale)

        local tex = AcquireLine(overlay, i)
        tex:ClearAllPoints()
        tex:SetVertexColor(1, 1, 1, alpha)
        tex:SetPoint("TOPLEFT", overlay, "TOPLEFT", ui, 0)
        tex:SetPoint("BOTTOMLEFT", overlay, "BOTTOMLEFT", ui, 0)
        tex:SetWidth(1)
        i = i + 1
    end

    local function DrawH(yPx)
        if yPx < 0 or yPx > screenH - 1 then return end
        local ui = yPx / scale
        ui = PixelSnapUI(ui, scale)

        local tex = AcquireLine(overlay, i)
        tex:ClearAllPoints()
        tex:SetVertexColor(1, 1, 1, alpha)
        tex:SetPoint("TOPLEFT", overlay, "TOPLEFT", 0, -ui)
        tex:SetPoint("TOPRIGHT", overlay, "TOPRIGHT", 0, -ui)
        tex:SetHeight(1)
        i = i + 1
    end

    -- Center cross
    DrawV(cx)
    DrawH(cy)

    -- Vertical lines outward
    do
        local x = cx - spacingPx
        while x >= 0 do
            DrawV(x)
            x = x - spacingPx
        end

        x = cx + spacingPx
        while x <= screenW - 1 do
            DrawV(x)
            x = x + spacingPx
        end
    end

    -- Horizontal lines outward
    do
        local y = cy - spacingPx
        while y >= 0 do
            DrawH(y)
            y = y - spacingPx
        end

        y = cy + spacingPx
        while y <= screenH - 1 do
            DrawH(y)
            y = y + spacingPx
        end
    end
end

function MyGrid:ToggleOverlay()
    self:CreateOverlay()

    self.overlayVisible = not self.overlayVisible

    if self.overlayVisible then
        self.overlay:Show()
        self:BuildGrid()
        self:Print("Overlay ON")
    else
        self.overlay:Hide()
        self:Print("Overlay OFF")
    end
end
```

### Message 43, block 1: lua

```lua
SLASH_MYGRID1 = "/mygrid"
SlashCmdList["MYGRID"] = function(msg)
```

### Message 43, block 2: lua

```lua
SLASH_MYGRID1 = "/mg"
SLASH_MYGRID2 = "/mygrid"

SlashCmdList["MYGRID"] = function(msg)
    msg = msg or ""
    local cmd, a = msg:match("^%s*(%S+)%s*(.-)%s*$")
    cmd = cmd and cmd:lower() or ""

    -- No argument = toggle overlay
    if cmd == "" then
        MyGrid:ToggleOverlay()
        return
    end

    if cmd == "size" then
        local n = tonumber(a)
        if not n then
            MyGrid:Print("Usage: /mg size 16")
            return
        end

        local normalized = MyGrid:NormalizeGridSize(n)
        local p = MyGrid:GetActiveProfile()
        p.grid.size = normalized

        if MyGrid.overlayVisible then
            MyGrid:BuildGrid()
        end

        if normalized ~= math.floor(n + 0.5) then
            MyGrid:Print("Grid size adjusted to " .. normalized)
        else
            MyGrid:Print("Grid size = " .. normalized)
        end
        return
    end

    if cmd == "alpha" then
        local n = tonumber(a)
        if not n then
            MyGrid:Print("Usage: /mg alpha 0.35")
            return
        end

        local p = MyGrid:GetActiveProfile()
        p.grid.alpha = math.max(0.05, math.min(1.0, n))

        if MyGrid.overlayVisible then
            MyGrid:BuildGrid()
        end

        MyGrid:Print("Grid alpha = " .. string.format("%.2f", p.grid.alpha))
        return
    end

    if cmd == "pick" then
        MyGrid:TogglePicker()
        return
    end

    MyGrid:Print("Commands: /mg, /mg size <n>, /mg alpha <0-1>, /mg pick")
end
```

### Message 48, block 1: lua

```lua
-- Overlay.lua (WotLK 3.3.5)
-- Minimal proof: draw ONLY a center cross (one vertical + one horizontal line).
-- Based on physical pixels, scale-correct, pixel-snapped.

function MyGrid:CreateOverlay()
    if self.overlay then return end

    self.overlay = CreateFrame("Frame", nil, UIParent)
    self.overlay:SetAllPoints(UIParent)
    self.overlay:SetFrameStrata("FULLSCREEN_DIALOG")
    self.overlay:SetFrameLevel(9999)
    self.overlay:Hide()

    self.overlay.lines = {}
end

local function AcquireLine(overlay, idx)
    local tex = overlay.lines[idx]
    if not tex then
        tex = overlay:CreateTexture(nil, "BACKGROUND")
        tex:SetTexture("Interface\\Buttons\\WHITE8x8") -- 3.3.5-safe solid
        overlay.lines[idx] = tex
    end
    tex:Show()
    return tex
end

local function HideAll(overlay)
    for _, t in ipairs(overlay.lines) do
        t:Hide()
    end
end

local function PixelSnapUI(ui, scale)
    -- ensures ui*scale becomes an integer pixel
    return math.floor(ui * scale + 0.5) / scale
end

function MyGrid:BuildGrid()
    local profile = self:GetActiveProfile()
    local alpha = (profile.grid and profile.grid.alpha) or 0.35

    local overlay = self.overlay
    if not overlay then return end

    local screenW = GetScreenWidth()
    local screenH = GetScreenHeight()
    if not screenW or not screenH or screenW <= 0 or screenH <= 0 then return end

    local scale = UIParent:GetEffectiveScale() or 1

    HideAll(overlay)

    -- Choose ONE deterministic center pixel for each axis.
    local cxPx = math.floor(screenW / 2)
    local cyPx = math.floor(screenH / 2)

    -- Convert to UI units, then pixel-snap in UI units.
    local cxUI = PixelSnapUI(cxPx / scale, scale)
    local cyUI = PixelSnapUI(cyPx / scale, scale)

    -- Vertical center line
    do
        local tex = AcquireLine(overlay, 1)
        tex:ClearAllPoints()
        tex:SetVertexColor(1, 1, 1, alpha)
        tex:SetPoint("TOPLEFT", overlay, "TOPLEFT", cxUI, 0)
        tex:SetPoint("BOTTOMLEFT", overlay, "BOTTOMLEFT", cxUI, 0)
        tex:SetWidth(1)
    end

    -- Horizontal center line
    do
        local tex = AcquireLine(overlay, 2)
        tex:ClearAllPoints()
        tex:SetVertexColor(1, 1, 1, alpha)
        tex:SetPoint("TOPLEFT", overlay, "TOPLEFT", 0, -cyUI)
        tex:SetPoint("TOPRIGHT", overlay, "TOPRIGHT", 0, -cyUI)
        tex:SetHeight(1)
    end
end

function MyGrid:ToggleOverlay()
    self:CreateOverlay()

    self.overlayVisible = not self.overlayVisible

    if self.overlayVisible then
        self.overlay:Show()
        self:BuildGrid()
        self:Print("Overlay ON (center cross)")
    else
        self.overlay:Hide()
        self:Print("Overlay OFF")
    end
end
```

### Message 52, block 1: lua

```lua
-- Overlay.lua (WotLK 3.3.5)
-- Proof build: draw ONLY a center cross, but centered on the VISIBLE WORLD viewport (WorldFrame).
-- This matches CTViewport / viewport offsets.
-- White lines, pixel-snapped.

function MyGrid:CreateOverlay()
    if self.overlay then return end

    self.overlay = CreateFrame("Frame", nil, UIParent)
    self.overlay:SetAllPoints(UIParent)
    self.overlay:SetFrameStrata("FULLSCREEN_DIALOG")
    self.overlay:SetFrameLevel(9999)
    self.overlay:Hide()

    self.overlay.lines = {}
end

local function AcquireLine(overlay, idx)
    local tex = overlay.lines[idx]
    if not tex then
        tex = overlay:CreateTexture(nil, "BACKGROUND")
        tex:SetTexture("Interface\\Buttons\\WHITE8x8")
        overlay.lines[idx] = tex
    end
    tex:Show()
    return tex
end

local function HideAll(overlay)
    for _, t in ipairs(overlay.lines) do
        t:Hide()
    end
end

local function PixelSnapUI(ui, scale)
    return math.floor(ui * scale + 0.5) / scale
end

local function GetWorldFrameCenterUI()
    if not WorldFrame then return nil end

    local left   = WorldFrame:GetLeft()
    local right  = WorldFrame:GetRight()
    local top    = WorldFrame:GetTop()
    local bottom = WorldFrame:GetBottom()

    if not left or not right or not top or not bottom then
        return nil
    end

    -- These are already in UIParent coordinate space.
    local cx = (left + right) / 2
    local cy = (top + bottom) / 2
    return cx, cy
end

function MyGrid:BuildGrid()
    local profile = self:GetActiveProfile()
    local alpha = (profile.grid and profile.grid.alpha) or 0.35

    local overlay = self.overlay
    if not overlay then return end

    HideAll(overlay)

    local scale = UIParent:GetEffectiveScale() or 1

    -- Prefer WorldFrame center (viewport-correct). Fallback to UIParent center.
    local cxUI, cyUI = GetWorldFrameCenterUI()
    if not cxUI or not cyUI then
        local w = UIParent:GetWidth()
        local h = UIParent:GetHeight()
        if not w or not h or w <= 0 or h <= 0 then return end
        cxUI = w / 2
        cyUI = h / 2
    end

    -- Pixel-snap in UI units
    cxUI = PixelSnapUI(cxUI, scale)
    cyUI = PixelSnapUI(cyUI, scale)

    -- Vertical center line
    do
        local tex = AcquireLine(overlay, 1)
        tex:ClearAllPoints()
        tex:SetVertexColor(1, 1, 1, alpha)
        tex:SetPoint("TOPLEFT", overlay, "TOPLEFT", cxUI, 0)
        tex:SetPoint("BOTTOMLEFT", overlay, "BOTTOMLEFT", cxUI, 0)
        tex:SetWidth(1)
    end

    -- Horizontal center line
    do
        local tex = AcquireLine(overlay, 2)
        tex:ClearAllPoints()
        tex:SetVertexColor(1, 1, 1, alpha)
        tex:SetPoint("LEFT", overlay, "BOTTOMLEFT", 0, cyUI)
        tex:SetPoint("RIGHT", overlay, "BOTTOMRIGHT", 0, cyUI)
        tex:SetHeight(1)
    end
end

function MyGrid:ToggleOverlay()
    self:CreateOverlay()

    self.overlayVisible = not self.overlayVisible

    if self.overlayVisible then
        self.overlay:Show()
        self:BuildGrid()
        self:Print("Overlay ON (WorldFrame center cross)")
    else
        self.overlay:Hide()
        self:Print("Overlay OFF")
    end
end
```

### Message 54, block 1: lua

```lua
-- Overlay.lua (WotLK 3.3.5)
-- Minimal proof: draw ONLY a center cross.
-- Center is taken from WorldFrame:GetCenter() (viewport-correct).
-- White lines. Pixel-snapped. Safe fallback if GetCenter() is nil.

function MyGrid:CreateOverlay()
    if self.overlay then return end

    self.overlay = CreateFrame("Frame", nil, UIParent)
    self.overlay:SetAllPoints(UIParent)
    self.overlay:SetFrameStrata("FULLSCREEN_DIALOG")
    self.overlay:SetFrameLevel(9999)
    self.overlay:Hide()

    self.overlay.lines = {}
end

local function AcquireLine(overlay, idx)
    local tex = overlay.lines[idx]
    if not tex then
        tex = overlay:CreateTexture(nil, "BACKGROUND")
        tex:SetTexture("Interface\\Buttons\\WHITE8x8")
        overlay.lines[idx] = tex
    end
    tex:Show()
    return tex
end

local function HideAll(overlay)
    for _, t in ipairs(overlay.lines) do
        t:Hide()
    end
end

local function PixelSnapUI(ui, scale)
    return math.floor(ui * scale + 0.5) / scale
end

local function GetViewportCenterUI()
    -- Prefer WorldFrame:GetCenter() (most robust with viewport mods)
    if WorldFrame and WorldFrame.GetCenter then
        local cx, cy = WorldFrame:GetCenter()
        if cx and cy then
            return cx, cy
        end
    end

    -- Fallback: UIParent center
    local w = UIParent:GetWidth()
    local h = UIParent:GetHeight()
    if w and h and w > 0 and h > 0 then
        return w / 2, h / 2
    end

    return nil
end

function MyGrid:BuildGrid()
    local profile = self:GetActiveProfile()
    local alpha = (profile.grid and profile.grid.alpha) or 0.35

    local overlay = self.overlay
    if not overlay then return end

    HideAll(overlay)

    local scale = UIParent:GetEffectiveScale() or 1
    local cxUI, cyUI = GetViewportCenterUI()
    if not cxUI or not cyUI then return end

    cxUI = PixelSnapUI(cxUI, scale)
    cyUI = PixelSnapUI(cyUI, scale)

    -- Vertical center line at x = cxUI
    do
        local tex = AcquireLine(overlay, 1)
        tex:ClearAllPoints()
        tex:SetVertexColor(1, 1, 1, alpha)
        tex:SetPoint("TOP", overlay, "TOPLEFT", cxUI, 0)
        tex:SetPoint("BOTTOM", overlay, "BOTTOMLEFT", cxUI, 0)
        tex:SetWidth(1)
    end

    -- Horizontal center line at y = cyUI (use BOTTOM anchoring so y is direct)
    do
        local tex = AcquireLine(overlay, 2)
        tex:ClearAllPoints()
        tex:SetVertexColor(1, 1, 1, alpha)
        tex:SetPoint("LEFT", overlay, "BOTTOMLEFT", 0, cyUI)
        tex:SetPoint("RIGHT", overlay, "BOTTOMRIGHT", 0, cyUI)
        tex:SetHeight(1)
    end
end

function MyGrid:ToggleOverlay()
    self:CreateOverlay()

    self.overlayVisible = not self.overlayVisible

    if self.overlayVisible then
        self.overlay:Show()

        -- Build twice: once immediately, once next frame (WorldFrame center can update after show/viewport changes)
        self:BuildGrid()
        if self.overlay.SetScript then
            local t = 0
            self.overlay:SetScript("OnUpdate", function(_, elapsed)
                t = t + elapsed
                if t >= 0 then
                    MyGrid.overlay:SetScript("OnUpdate", nil)
                    MyGrid:BuildGrid()
                end
            end)
        end

        self:Print("Overlay ON (viewport center cross)")
    else
        if self.overlay.SetScript then self.overlay:SetScript("OnUpdate", nil) end
        self.overlay:Hide()
        self:Print("Overlay OFF")
    end
end
```

### Message 56, block 1: lua

```lua
-- Overlay.lua (WotLK 3.3.5)
-- Minimal proof: center cross relative to UIParent (screen/UI center).
-- White lines, pixel-snapped.

function MyGrid:CreateOverlay()
    if self.overlay then return end

    self.overlay = CreateFrame("Frame", nil, UIParent)
    self.overlay:SetAllPoints(UIParent)
    self.overlay:SetFrameStrata("FULLSCREEN_DIALOG")
    self.overlay:SetFrameLevel(9999)
    self.overlay:Hide()

    self.overlay.lines = {}
end

local function AcquireLine(overlay, idx)
    local tex = overlay.lines[idx]
    if not tex then
        tex = overlay:CreateTexture(nil, "BACKGROUND")
        tex:SetTexture("Interface\\Buttons\\WHITE8x8")
        overlay.lines[idx] = tex
    end
    tex:Show()
    return tex
end

local function HideAll(overlay)
    for _, t in ipairs(overlay.lines) do
        t:Hide()
    end
end

local function PixelSnapUI(ui, scale)
    return math.floor(ui * scale + 0.5) / scale
end

function MyGrid:BuildGrid()
    local profile = self:GetActiveProfile()
    local alpha = (profile.grid and profile.grid.alpha) or 0.35

    local overlay = self.overlay
    if not overlay then return end

    local w = UIParent:GetWidth()
    local h = UIParent:GetHeight()
    if not w or not h or w <= 0 or h <= 0 then return end

    local scale = UIParent:GetEffectiveScale() or 1

    HideAll(overlay)

    local cxUI = PixelSnapUI(w / 2, scale)
    local cyUI = PixelSnapUI(h / 2, scale)

    -- Vertical line
    do
        local tex = AcquireLine(overlay, 1)
        tex:ClearAllPoints()
        tex:SetVertexColor(1, 1, 1, alpha)
        tex:SetPoint("TOP", overlay, "TOPLEFT", cxUI, 0)
        tex:SetPoint("BOTTOM", overlay, "BOTTOMLEFT", cxUI, 0)
        tex:SetWidth(1)
    end

    -- Horizontal line
    do
        local tex = AcquireLine(overlay, 2)
        tex:ClearAllPoints()
        tex:SetVertexColor(1, 1, 1, alpha)
        tex:SetPoint("LEFT", overlay, "BOTTOMLEFT", 0, cyUI)
        tex:SetPoint("RIGHT", overlay, "BOTTOMRIGHT", 0, cyUI)
        tex:SetHeight(1)
    end
end

function MyGrid:ToggleOverlay()
    self:CreateOverlay()

    self.overlayVisible = not self.overlayVisible

    if self.overlayVisible then
        self.overlay:Show()
        self:BuildGrid()
        self:Print("Overlay ON (UI center cross)")
    else
        self.overlay:Hide()
        self:Print("Overlay OFF")
    end
end
```

### Message 58, block 1: lua

```lua
-- Overlay.lua (WotLK 3.3.5)
-- DEBUG: draw 3 center crosses to prove which "center" is correct.
-- Red   = Screen pixel center (GetScreenWidth/Height)
-- Green = UIParent center
-- Blue  = WorldFrame center

function MyGrid:CreateOverlay()
    if self.overlay then return end

    self.overlay = CreateFrame("Frame", nil, UIParent)
    self.overlay:SetAllPoints(UIParent)
    self.overlay:SetFrameStrata("FULLSCREEN_DIALOG")
    self.overlay:SetFrameLevel(9999)
    self.overlay:Hide()

    self.overlay.lines = {}
end

local function AcquireLine(overlay, idx)
    local tex = overlay.lines[idx]
    if not tex then
        tex = overlay:CreateTexture(nil, "BACKGROUND")
        tex:SetTexture("Interface\\Buttons\\WHITE8x8")
        overlay.lines[idx] = tex
    end
    tex:Show()
    return tex
end

local function HideAll(overlay)
    for _, t in ipairs(overlay.lines) do
        t:Hide()
    end
end

local function PixelSnapUI(ui, scale)
    return math.floor(ui * scale + 0.5) / scale
end

local function DrawCross(overlay, idxBase, xUI, yUI, r, g, b, a)
    -- vertical
    do
        local tex = AcquireLine(overlay, idxBase)
        tex:ClearAllPoints()
        tex:SetVertexColor(r, g, b, a)
        tex:SetPoint("TOP", overlay, "TOPLEFT", xUI, 0)
        tex:SetPoint("BOTTOM", overlay, "BOTTOMLEFT", xUI, 0)
        tex:SetWidth(1)
    end
    -- horizontal
    do
        local tex = AcquireLine(overlay, idxBase + 1)
        tex:ClearAllPoints()
        tex:SetVertexColor(r, g, b, a)
        tex:SetPoint("LEFT", overlay, "BOTTOMLEFT", 0, yUI)
        tex:SetPoint("RIGHT", overlay, "BOTTOMRIGHT", 0, yUI)
        tex:SetHeight(1)
    end
end

function MyGrid:BuildGrid()
    local profile = self:GetActiveProfile()
    local alpha = (profile.grid and profile.grid.alpha) or 0.60  -- make it obvious

    local overlay = self.overlay
    if not overlay then return end

    HideAll(overlay)

    local scale = UIParent:GetEffectiveScale() or 1

    -- 1) Screen pixel center -> UI units
    local screenW = GetScreenWidth()
    local screenH = GetScreenHeight()
    local sxUI, syUI
    if screenW and screenH and screenW > 0 and screenH > 0 then
        local cxPx = math.floor(screenW / 2)
        local cyPx = math.floor(screenH / 2)
        sxUI = PixelSnapUI(cxPx / scale, scale)
        syUI = PixelSnapUI(cyPx / scale, scale)
    end

    -- 2) UIParent center
    local uw = UIParent:GetWidth()
    local uh = UIParent:GetHeight()
    local uxUI, uyUI
    if uw and uh and uw > 0 and uh > 0 then
        uxUI = PixelSnapUI(uw / 2, scale)
        uyUI = PixelSnapUI(uh / 2, scale)
    end

    -- 3) WorldFrame center (viewport/render rect)
    local wxUI, wyUI
    if WorldFrame and WorldFrame.GetCenter then
        local cx, cy = WorldFrame:GetCenter()
        if cx and cy then
            wxUI = PixelSnapUI(cx, scale)
            wyUI = PixelSnapUI(cy, scale)
        end
    end

    -- Draw them
    local idx = 1
    if sxUI and syUI then
        DrawCross(overlay, idx, sxUI, syUI, 1, 0, 0, alpha) -- RED
        idx = idx + 2
    end
    if uxUI and uyUI then
        DrawCross(overlay, idx, uxUI, uyUI, 0, 1, 0, alpha) -- GREEN
        idx = idx + 2
    end
    if wxUI and wyUI then
        DrawCross(overlay, idx, wxUI, wyUI, 0, 0.6, 1, alpha) -- BLUE
        idx = idx + 2
    end

    -- Print numbers (so we can reason without eyeballing)
    if sxUI and syUI then
        self:Print(string.format("ScreenCenter UI=(%.2f, %.2f) scale=%.4f", sxUI, syUI, scale))
    end
    if uxUI and uyUI then
        self:Print(string.format("UIParentCenter UI=(%.2f, %.2f) UIParent=(%.2f, %.2f)", uxUI, uyUI, uw or 0, uh or 0))
    end
    if wxUI and wyUI then
        self:Print(string.format("WorldFrameCenter UI=(%.2f, %.2f)", wxUI, wyUI))
    end
end

function MyGrid:ToggleOverlay()
    self:CreateOverlay()

    self.overlayVisible = not self.overlayVisible

    if self.overlayVisible then
        self.overlay:Show()
        self:BuildGrid()
        self:Print("Overlay ON (debug centers: red=screen green=UI blue=world)")
    else
        self.overlay:Hide()
        self:Print("Overlay OFF")
    end
end
```

### Message 60, block 1: lua

```lua
function MyGrid:DumpCenterDebug()
    local scale = UIParent:GetEffectiveScale() or 1
    local uw, uh = UIParent:GetWidth() or 0, UIParent:GetHeight() or 0

    local sw, sh = GetScreenWidth() or 0, GetScreenHeight() or 0

    local wfcx, wfcy = nil, nil
    if WorldFrame and WorldFrame.GetCenter then
        wfcx, wfcy = WorldFrame:GetCenter()
    end

    local wfl, wfb, wfr, wft = nil, nil, nil, nil
    if WorldFrame then
        wfl, wfb, wfr, wft = WorldFrame:GetLeft(), WorldFrame:GetBottom(), WorldFrame:GetRight(), WorldFrame:GetTop()
    end

    self:Print(string.format("scale=%.6f UIParent=(%.2f x %.2f)", scale, uw, uh))
    self:Print(string.format("GetScreen=(%.0f x %.0f)", sw, sh))
    if wfcx and wfcy then
        self:Print(string.format("WorldFrame:GetCenter()=(%.2f, %.2f)", wfcx, wfcy))
    else
        self:Print("WorldFrame:GetCenter()=nil")
    end
    if wfl and wfr and wfb and wft then
        self:Print(string.format("WorldFrame rect L/B/R/T=(%.2f, %.2f, %.2f, %.2f)", wfl, wfb, wfr, wft))
        self:Print(string.format("WorldFrame size=(%.2f x %.2f)", (wfr-wfl), (wft-wfb)))
    else
        self:Print("WorldFrame rect unavailable")
    end
end
```

### Message 60, block 2: lua

```lua
if cmd == "debug" then
    MyGrid:DumpCenterDebug()
    return
end
```

### Message 62, block 1: lua

```lua
-- Core.lua

MyGrid = {}
MyGrid.frames = MyGrid.frames or {}
MyGrid.frameKeys = MyGrid.frameKeys or {}
MyGrid.overlayVisible = false
MyGrid.pickerActive = false
MyGrid.dragState = MyGrid.dragState or {}

local function InitDB()
    MyGridDB = MyGridDB or {
        version = 1,
        global = {
            activeProfile = "Default",
            profiles = {
                ["Default"] = {
                    grid = { size = 16, alpha = 0.35, snap = true },
                    frames = {}
                }
            }
        }
    }

    MyGridCharDB = MyGridCharDB or {
        version = 1,
        char = {
            useCharProfiles = false,
            activeProfile = "CharDefault",
            profiles = {
                ["CharDefault"] = {
                    grid = { size = 16, alpha = 0.35, snap = true },
                    frames = {}
                }
            }
        }
    }
end

function MyGrid:GetActiveProfile()
    if MyGridCharDB and MyGridCharDB.char and MyGridCharDB.char.useCharProfiles then
        return MyGridCharDB.char.profiles[MyGridCharDB.char.activeProfile]
    else
        return MyGridDB.global.profiles[MyGridDB.global.activeProfile]
    end
end

function MyGrid:Print(msg)
    print("|cff00ff88MyGrid:|r " .. msg)
end

function MyGrid:ForcePickerOff()
    self.pickerActive = false
    if self.pickerFrame then
        ClearOverrideBindings(self.pickerFrame)
        self.pickerFrame:Hide()
    end
    if GameTooltip then GameTooltip:Hide() end
end

local function Clamp(v, lo, hi)
    if v < lo then return lo end
    if v > hi then return hi end
    return v
end

local function Abs(x) return x < 0 and -x or x end

-- Choose a "good" grid spacing (in physical pixels) near requested.
-- Goals:
-- 1) Avoid center looking like a block: nearest grid line to center shouldn't land 1px away.
-- 2) Prefer clean edge fit: minimize remainder on both axes.
-- 3) Stay close to requested.
function MyGrid:NormalizeGridSize(requested)
    local screenW = GetScreenWidth()
    local screenH = GetScreenHeight()
    if not screenW or not screenH or screenW <= 0 or screenH <= 0 then
        return requested
    end

    requested = math.floor(requested + 0.5)
    requested = Clamp(requested, 2, 128)

    local cx = math.floor(screenW / 2)
    local cy = math.floor(screenH / 2)

    local best = requested
    local bestScore = nil

    local minS = 2
    local maxS = 128

    for s = minS, maxS do
        local leftRem  = cx % s
        local rightRem = (screenW - 1 - cx) % s
        local topRem   = cy % s
        local botRem   = (screenH - 1 - cy) % s

        local sym = Abs(leftRem - rightRem) + Abs(topRem - botRem)

        local parityPenalty = 0
        if (screenW % 2 == 1) and (s % 2 == 0) then parityPenalty = parityPenalty + 3 end
        if (screenH % 2 == 1) and (s % 2 == 0) then parityPenalty = parityPenalty + 3 end

        local closeness = Abs(s - requested)

        local score = sym * 2 + parityPenalty * 10 + closeness

        if bestScore == nil or score < bestScore then
            bestScore = score
            best = s
        end
    end

    return best
end

-- DEBUG: print all center-related numbers so we can stop guessing.
function MyGrid:DumpCenterDebug()
    local scale = UIParent:GetEffectiveScale() or 1
    local uw, uh = UIParent:GetWidth() or 0, UIParent:GetHeight() or 0
    local ul, ub, ur, ut = UIParent:GetLeft(), UIParent:GetBottom(), UIParent:GetRight(), UIParent:GetTop()

    local sw, sh = GetScreenWidth() or 0, GetScreenHeight() or 0

    local wfcx, wfcy = nil, nil
    if WorldFrame and WorldFrame.GetCenter then
        wfcx, wfcy = WorldFrame:GetCenter()
    end

    local wfl, wfb, wfr, wft = nil, nil, nil, nil
    if WorldFrame then
        wfl, wfb, wfr, wft = WorldFrame:GetLeft(), WorldFrame:GetBottom(), WorldFrame:GetRight(), WorldFrame:GetTop()
    end

    self:Print(string.format("scale=%.6f", scale))
    self:Print(string.format("GetScreenWidth/Height = %.0f x %.0f", sw, sh))
    self:Print(string.format("UIParent:GetWidth/Height = %.2f x %.2f", uw, uh))

    if ul and ub and ur and ut then
        self:Print(string.format("UIParent rect L/B/R/T = %.2f, %.2f, %.2f, %.2f", ul, ub, ur, ut))
        self:Print(string.format("UIParent center (rect) = (%.2f, %.2f)", (ul + ur) / 2, (ub + ut) / 2))
    else
        self:Print("UIParent rect unavailable (GetLeft/Right/Top/Bottom nil)")
    end

    if wfcx and wfcy then
        self:Print(string.format("WorldFrame:GetCenter() = (%.2f, %.2f)", wfcx, wfcy))
    else
        self:Print("WorldFrame:GetCenter() = nil")
    end

    if wfl and wfb and wfr and wft then
        self:Print(string.format("WorldFrame rect L/B/R/T = %.2f, %.2f, %.2f, %.2f", wfl, wfb, wfr, wft))
        self:Print(string.format("WorldFrame size = %.2f x %.2f", (wfr - wfl), (wft - wfb)))
        self:Print(string.format("WorldFrame center (rect) = (%.2f, %.2f)", (wfl + wfr) / 2, (wfb + wft) / 2))
    else
        self:Print("WorldFrame rect unavailable (GetLeft/Right/Top/Bottom nil)")
    end
end

SLASH_MYGRID1 = "/mg"
SLASH_MYGRID2 = "/mygrid"

SlashCmdList["MYGRID"] = function(msg)
    msg = msg or ""
    local cmd, a = msg:match("^%s*(%S+)%s*(.-)%s*$")
    cmd = cmd and cmd:lower() or ""

    -- No argument = toggle overlay
    if cmd == "" then
        MyGrid:ToggleOverlay()
        return
    end

    if cmd == "debug" then
        MyGrid:DumpCenterDebug()
        return
    end

    if cmd == "size" then
        local n = tonumber(a)
        if not n then
            MyGrid:Print("Usage: /mg size 16")
            return
        end

        local normalized = MyGrid:NormalizeGridSize(n)
        local p = MyGrid:GetActiveProfile()
        p.grid.size = normalized

        if MyGrid.overlayVisible then
            MyGrid:BuildGrid()
        end

        if normalized ~= math.floor(n + 0.5) then
            MyGrid:Print("Grid size adjusted to " .. normalized)
        else
            MyGrid:Print("Grid size = " .. normalized)
        end
        return
    end

    if cmd == "alpha" then
        local n = tonumber(a)
        if not n then
            MyGrid:Print("Usage: /mg alpha 0.35")
            return
        end

        local p = MyGrid:GetActiveProfile()
        p.grid.alpha = math.max(0.05, math.min(1.0, n))

        if MyGrid.overlayVisible then
            MyGrid:BuildGrid()
        end

        MyGrid:Print("Grid alpha = " .. string.format("%.2f", p.grid.alpha))
        return
    end

    if cmd == "pick" then
        MyGrid:TogglePicker()
        return
    end

    MyGrid:Print("Commands: /mg, /mg size <n>, /mg alpha <0-1>, /mg pick, /mg debug")
end

local f = CreateFrame("Frame")
f:RegisterEvent("ADDON_LOADED")
f:RegisterEvent("PLAYER_LOGIN")
f:RegisterEvent("PLAYER_REGEN_ENABLED")

f:SetScript("OnEvent", function(self, event, arg1)
    if event == "ADDON_LOADED" and arg1 == "MyGrid" then
        InitDB()
    elseif event == "PLAYER_LOGIN" then
        MyGrid:ForcePickerOff()
        if MyGrid.RestoreAll then
            MyGrid:RestoreAll()
        end
    elseif event == "PLAYER_REGEN_ENABLED" then
        if MyGrid.RestoreAll then
            MyGrid:RestoreAll()
        end
    end
end)
```

## Directly pasted user source — message 61

Raw node: `8a759eb9-2733-4e99-b72a-a9074e71e5dc`. Exact user-provided code below; distinct from assistant replacement.

```lua
-- Core.lua

MyGrid = {}
MyGrid.frames = MyGrid.frames or {}
MyGrid.frameKeys = MyGrid.frameKeys or {}
MyGrid.overlayVisible = false
MyGrid.pickerActive = false
MyGrid.dragState = MyGrid.dragState or {}

local function InitDB()
    MyGridDB = MyGridDB or {
        version = 1,
        global = {
            activeProfile = "Default",
            profiles = {
                ["Default"] = {
                    grid = { size = 16, alpha = 0.35, snap = true },
                    frames = {}
                }
            }
        }
    }

    MyGridCharDB = MyGridCharDB or {
        version = 1,
        char = {
            useCharProfiles = false,
            activeProfile = "CharDefault",
            profiles = {
                ["CharDefault"] = {
                    grid = { size = 16, alpha = 0.35, snap = true },
                    frames = {}
                }
            }
        }
    }
end

function MyGrid:GetActiveProfile()
    if MyGridCharDB and MyGridCharDB.char and MyGridCharDB.char.useCharProfiles then
        return MyGridCharDB.char.profiles[MyGridCharDB.char.activeProfile]
    else
        return MyGridDB.global.profiles[MyGridDB.global.activeProfile]
    end
end

function MyGrid:Print(msg)
    print("|cff00ff88MyGrid:|r " .. msg)
end

function MyGrid:ForcePickerOff()
    self.pickerActive = false
    if self.pickerFrame then
        ClearOverrideBindings(self.pickerFrame)
        self.pickerFrame:Hide()
    end
    if GameTooltip then GameTooltip:Hide() end
end

local function Clamp(v, lo, hi)
    if v < lo then return lo end
    if v > hi then return hi end
    return v
end

local function Abs(x) return x < 0 and -x or x end

-- Choose a "good" grid spacing (in physical pixels) near requested.
-- Goals:
-- 1) Avoid center looking like a block: nearest grid line to center shouldn't land 1px away.
-- 2) Prefer clean edge fit: minimize remainder on both axes.
-- 3) Stay close to requested.
function MyGrid:NormalizeGridSize(requested)
    local screenW = GetScreenWidth()
    local screenH = GetScreenHeight()
    if not screenW or not screenH or screenW <= 0 or screenH <= 0 then
        return requested
    end

    requested = math.floor(requested + 0.5)
    requested = Clamp(requested, 2, 128)

    local cx = math.floor(screenW / 2)
    local cy = math.floor(screenH / 2)

    local best = requested
    local bestScore = nil

    -- search neighborhood; widen if needed
    local minS = 2
    local maxS = 128

    for s = minS, maxS do
        -- Skip weird spacings that are too dense
        -- (keep this if you want; comment out if you want full freedom)
        -- if s < 4 then goto continue end

        -- Edge fit: remainder when stepping from center to edges.
        -- We measure how close the last line gets to each edge.
        local leftRem  = cx % s
        local rightRem = (screenW - 1 - cx) % s
        local topRem   = cy % s
        local botRem   = (screenH - 1 - cy) % s

        -- Symmetry: left vs right remainders should be close; same for top/bottom.
        local sym = Abs(leftRem - rightRem) + Abs(topRem - botRem)

        -- Center-block avoidance:
        -- If s is even and screen dimension is odd, lines can crowd around center.
        -- Penalize if the first line from center lands at 1px away due to parity effects.
        -- Practically: prefer spacings where s is odd when screen dimension is odd.
        local parityPenalty = 0
        if (screenW % 2 == 1) and (s % 2 == 0) then parityPenalty = parityPenalty + 3 end
        if (screenH % 2 == 1) and (s % 2 == 0) then parityPenalty = parityPenalty + 3 end

        -- Closeness to requested
        local closeness = Abs(s - requested)

        -- Total score (lower is better)
        local score = sym * 2 + parityPenalty * 10 + closeness

        if bestScore == nil or score < bestScore then
            bestScore = score
            best = s
        end

        -- ::continue::
    end

    return best
end

SLASH_MYGRID1 = "/mg"
SLASH_MYGRID2 = "/mygrid"

SlashCmdList["MYGRID"] = function(msg)
    msg = msg or ""
    local cmd, a = msg:match("^%s*(%S+)%s*(.-)%s*$")
    cmd = cmd and cmd:lower() or ""

    -- No argument = toggle overlay
    if cmd == "" then
        MyGrid:ToggleOverlay()
        return
    end

    if cmd == "size" then
        local n = tonumber(a)
        if not n then
            MyGrid:Print("Usage: /mg size 16")
            return
        end

        local normalized = MyGrid:NormalizeGridSize(n)
        local p = MyGrid:GetActiveProfile()
        p.grid.size = normalized

        if MyGrid.overlayVisible then
            MyGrid:BuildGrid()
        end

        if normalized ~= math.floor(n + 0.5) then
            MyGrid:Print("Grid size adjusted to " .. normalized)
        else
            MyGrid:Print("Grid size = " .. normalized)
        end
        return
    end

    if cmd == "alpha" then
        local n = tonumber(a)
        if not n then
            MyGrid:Print("Usage: /mg alpha 0.35")
            return
        end

        local p = MyGrid:GetActiveProfile()
        p.grid.alpha = math.max(0.05, math.min(1.0, n))

        if MyGrid.overlayVisible then
            MyGrid:BuildGrid()
        end

        MyGrid:Print("Grid alpha = " .. string.format("%.2f", p.grid.alpha))
        return
    end

    if cmd == "pick" then
        MyGrid:TogglePicker()
        return
    end

    MyGrid:Print("Commands: /mg, /mg size <n>, /mg alpha <0-1>, /mg pick")
end

local f = CreateFrame("Frame")
f:RegisterEvent("ADDON_LOADED")
f:RegisterEvent("PLAYER_LOGIN")
f:RegisterEvent("PLAYER_REGEN_ENABLED")

f:SetScript("OnEvent", function(self, event, arg1)
    if event == "ADDON_LOADED" and arg1 == "MyGrid" then
        InitDB()
    elseif event == "PLAYER_LOGIN" then
        MyGrid:ForcePickerOff()
        MyGrid:RestoreAll()
    elseif event == "PLAYER_REGEN_ENABLED" then
        MyGrid:RestoreAll()
    end
end)
```

## Final handoff — message 64

### MyGrid — Grid Overlay / Snap System — Clean Hand-Off (2026-03-01)

#### 1) What we’re building (goal)
A WoW 3.3.5 addon (“MyGrid”) that:
- Shows a grid overlay you can toggle quickly (`/mg`).
- Lets you align UI elements (including other addons’ frames) to a consistent grid.
- Eventually supports snapping + profiles (account-wide + per-character).

#### 2) What’s done
- **Slash commands simplified**: `/mg` and `/mygrid` exist; no-arg toggles overlay.  
  Also supported: `/mg size <n>`, `/mg alpha <0-1>`, `/mg pick` (picker work depends on other files).
- **DB scaffold exists**:
  - `MyGridDB` (global/account) with profiles.
  - `MyGridCharDB` (per-character) with profiles.
  - Profile contains `grid = { size, alpha, snap }` and `frames = {}`.
- **We proved the center problem is not “guessing” anymore** by adding `/mg debug` and capturing real runtime numbers.

#### 3) What we learned (the key facts from `/mg debug`)
Your client is running at **non-1.0 UI scale** and **odd screen pixel size**, which causes the “center” and “grid parity” issues if we don’t handle it correctly:

- `scale = 0.900000`
- `GetScreenWidth/Height = 1517 x 853`  (physical pixels; odd numbers)
- `UIParent:GetWidth/Height = 1517.04 x 853.33` (UI units; slightly fractional due to scale)
- `UIParent rect center = (758.52, 426.67)`
- `WorldFrame:GetCenter() = (682.67, 384.00)`
- `WorldFrame rect = L/B/R/T = 0.00, 0.00, 1365.33, 768.00`
- `WorldFrame center = (682.67, 384.00)`

**Interpretation:**
- **WorldFrame is smaller than UIParent** (1365×768 vs ~1517×853) and anchored at bottom-left.  
  That means the **world viewport is letterboxed** relative to the full UI area.
- So there are *two legitimate “centers”*:
  - **UI center** (for aligning UI frames): ~ (758.5, 426.7)
  - **World viewport center** (for aligning to the 3D view): ~ (682.7, 384.0)

Your “it’s not centered” screenshots were real because we were drawing one definition of center while you were visually judging the other.

#### 4) Current state (what is working vs not)
**Working**
- `/mg` toggles overlay.
- `/mg size` changes stored grid size.
- `/mg debug` prints reliable geometry inputs.

**Not working / not finalized**
- The overlay grid itself is not correct yet (double lines / uneven edges / “block at center” artifacts).
- “Center cross” alignment is not finalized because we haven’t chosen the intended center space and enforced pixel snapping correctly for that space.
- Snapping UI frames to the grid has not been implemented yet (still pending).

#### 5) What we’re working on right now (next objective)
**Objective A — Define the coordinate space** (must pick one, or support both):
- **UI mode (UIParent center)**: correct for aligning addon frames.
- **Viewport mode (WorldFrame center)**: correct if you insist the grid aligns to the rendered world viewport.

Given your use case (“align my other UI elements”), the correct default is **UIParent**.  
But your debug proves the viewport is letterboxed, so visually it will look “off” relative to the world if you expect world center.

**Objective B — Build grid from center with pixel-perfect snapping**
Once the center basis is chosen, the grid algorithm must:
- Step outward from the selected center in **physical pixel space**.
- Convert to UI coords using `scale`.
- **Snap coordinates to pixel boundaries** so 1px lines don’t blur and create moiré patterns.
- Avoid parity artifacts on odd resolutions + non-1.0 scale (your case).

#### 6) Concrete “next step” (single action)
You already captured the debug output; that’s the hard part.

Next step is to implement a **final Overlay.lua** that supports:
- `centerMode = "ui"` vs `"world"` (default `"ui"`),
- draws the center cross correctly for the selected mode,
- then expands to a full grid using snapped pixel coordinates.

(When you start the new chat, paste this handoff + the debug numbers; that’s sufficient.)

#### 7) Files involved
- `Core.lua` (you provided): contains DB init, slash commands, `NormalizeGridSize`, and `/mg debug`.
- `Overlay.lua`: currently being iterated; needs the final center+grid logic rewrite.
- Other files likely exist (`Picker.lua`, `Snap.lua`, etc.) but were not provided here.

#### 8) Known gotchas encountered (so we don’t repeat them)
- `SetColorTexture` is not available in 3.3.5 → must use `SetTexture("Interface\\Buttons\\WHITE8x8")`.
- Viewport letterboxing exists even with CT_Viewport disabled → the **WorldFrame rect proves it**.
- Odd pixel resolution + non-1.0 UI scale makes naive “center = width/2” look wrong unless we snap correctly.

---

If you start a fresh chat, open with:
1) This handoff
2) The `/mg debug` output (already captured)
3) Your current `Overlay.lua` (full file)

Then I can return a full replacement `Overlay.lua` that is deterministic: correct center cross, correct grid, no double lines, no drift, and a toggle for UI vs world center.

