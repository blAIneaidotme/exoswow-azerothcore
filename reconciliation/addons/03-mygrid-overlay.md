# MyGrid Overlay Implementation — reconciliation

Status: historical artifact recovery, not a new implementation or runtime certification.

## Source evidence

- Markdown: `extracted_chats/ExosWoW Addons Project/MyGrid Overlay Implementation_69a47f9a-4fe0-832b-8d9c-afdb36bc5cb1.md` (blob `077615b08583c78587b0e121a87113c18d13a741`)
- Raw: `extracted_chats/ExosWoW Addons Project/MyGrid Overlay Implementation_69a47f9a-4fe0-832b-8d9c-afdb36bc5cb1.raw.json` (blob `8796cf2611d9dabd17ce89b061c1cb0cba681d02`)
- Raw nodes: 29/29 on active branch. 22/22 visible messages text-matched (image placeholders excluded from text comparison). 3 referenced image attachments, not recovered as binary assets.
- Fenced blocks: 41.

## Findings

Recover 41 fenced blocks including the complete proposed replacement Overlay.lua with ui/world center mode, pixel snapping and grid rendering; later diagnostic commands and measured runtime data. User supplied prior handoff in message 1. Earlier assistant attributed 1365×768 / 1517×853 to UI scale, display driver or viewport behavior; these inferences were contested. User measured UIParent and WorldFrame matching at 1365.3334×768 with effective scale 1 and gxResolution 1920x1080; gxWindow=1. User stated windowed mode was temporary to run commands and would retest fullscreen. No fullscreen result or demonstrated grid fix appears in this export. Preserve all diagnostics and proposals without asserting a cause beyond measured facts.

## Reconciliation issues and limits

Prior handoff's claim of letterboxing and physical-pixel interpretation is not established for fullscreen; do not canonicalize it. Fullscreen retest and actual current files needed before runtime verification. No dedicated MyGrid implementation found in four original repo inventory. Screenshot assets not available in archive; no visual revalidation.

## Message provenance

- 1: user `38050409-38a8-4283-ad35-d67c4aa12e95`
- 2: assistant `5eb1cbfc-a814-40ec-ac90-1a491ece8513`
- 3: user `0b8bfab4-f351-4289-b4fe-c9eb55fc0abf`
- 4: assistant `289699d4-ea25-4cbf-b048-509607c1825b`
- 5: user `97f04f2b-2004-4782-84e2-65c705966b55`
- 6: assistant `058e1ee1-c3e8-4227-ba42-935c340a53bb`
- 7: user `ad954e6e-a7bd-47e9-b583-39e395bad0cb`
- 8: assistant `2a2184b7-12a2-47c4-a208-562af23db24a`
- 9: user `f7ba5233-95e6-4d4a-b144-e6863c330fed`
- 10: assistant `2871c9a1-2452-404a-a569-09ca11afba90`
- 11: user `37b50503-1328-43ac-8790-245fac38e5b5`
- 12: assistant `01f8f381-9b4d-4055-a36c-8320eaccee97`
- 13: user `1e450a8c-ca8c-4857-87ee-7967288387a5`
- 14: assistant `5fbeb0a1-eb98-4285-abe0-e0c0fa07ee20`
- 15: user `67e8fdff-06b1-43f5-8960-6103975f9066`
- 16: assistant `e7a6bb6f-7a36-4928-9acc-6cb45fd40baf`
- 17: user `1ffa38ed-6c8b-48c2-8bc7-9c393f40e12a`
- 18: assistant `6643b267-2acb-4641-85b8-9386d6302a4d`
- 19: user `8f40f3cf-1547-4f22-a5b1-aa588a574637`
- 20: assistant `dcb3baeb-2866-481f-a803-7f39573d01f5`
- 21: user `d15c224d-3d4b-4916-b3dd-b0afae955540`
- 22: assistant `f0a0fe46-c2a4-4ae1-913a-0ff96afc54d3`

## Recovered fenced artifacts (in conversation order)

### Message 2, block 1: lua

```lua
-- Overlay.lua (WoW 3.3.5 compatible)
-- Grid overlay + center cross with pixel-snapped lines.
-- Supports centerMode = "ui" (UIParent) or "world" (WorldFrame).

MyGrid = MyGrid or {}

-- Default center mode: align UI frames
MyGrid.centerMode = MyGrid.centerMode or "ui" -- "ui" | "world"

-- Internal overlay frame + line pool
MyGrid._overlay = MyGrid._overlay or nil
MyGrid._lines = MyGrid._lines or {}

-- ------------------------------------------------------------
-- Small utilities
-- ------------------------------------------------------------

local function clamp01(a)
    if a < 0 then return 0 end
    if a > 1 then return 1 end
    return a
end

local function getEffectiveScale()
    -- UIParent is the correct scale reference for UI-space rendering
    local s = UIParent and UIParent.GetEffectiveScale and UIParent:GetEffectiveScale()
    if not s or s <= 0 then s = 1 end
    return s
end

local function pixelSize()
    -- 1 physical pixel in UI coordinates
    return 1 / getEffectiveScale()
end

local function snapToPixel(v)
    -- Snap a UI coordinate to nearest physical pixel boundary
    local px = pixelSize()
    return math.floor((v / px) + 0.5) * px
end

local function safeRect(frame)
    -- Returns l,b,r,t in UI coordinates, if possible.
    -- If frame geometry isn't ready, fall back to width/height at (0,0).
    if not frame then return 0, 0, 0, 0 end

    local l = frame.GetLeft and frame:GetLeft()
    local b = frame.GetBottom and frame:GetBottom()
    local r = frame.GetRight and frame:GetRight()
    local t = frame.GetTop and frame:GetTop()

    if l and b and r and t then
        return l, b, r, t
    end

    local w = frame.GetWidth and frame:GetWidth() or 0
    local h = frame.GetHeight and frame:GetHeight() or 0
    return 0, 0, w, h
end

local function rectCenter(l, b, r, t)
    return (l + r) * 0.5, (b + t) * 0.5
end

local function getGridConfig()
    -- Minimal, defensive config fetch:
    -- Prefer active profile if your Core.lua exposes it; otherwise fall back to DB defaults.
    local size = 16
    local alpha = 0.35

    -- If you later add a helper like MyGrid:GetActiveProfileGrid(), this will pick it up.
    if MyGrid.GetActiveProfileGrid then
        local g = MyGrid:GetActiveProfileGrid()
        if g then
            if g.size then size = tonumber(g.size) or size end
            if g.alpha then alpha = tonumber(g.alpha) or alpha end
        end
        return size, clamp01(alpha)
    end

    -- Conservative fallback to MyGridDB global Default profile
    if MyGridDB and MyGridDB.global and MyGridDB.global.profiles and MyGridDB.global.activeProfile then
        local p = MyGridDB.global.profiles[MyGridDB.global.activeProfile]
        if p and p.grid then
            if p.grid.size then size = tonumber(p.grid.size) or size end
            if p.grid.alpha then alpha = tonumber(p.grid.alpha) or alpha end
        end
    elseif MyGridDB and MyGridDB.global and MyGridDB.global.profiles and MyGridDB.global.profiles["Default"] then
        local p = MyGridDB.global.profiles["Default"]
        if p and p.grid then
            if p.grid.size then size = tonumber(p.grid.size) or size end
            if p.grid.alpha then alpha = tonumber(p.grid.alpha) or alpha end
        end
    end

    return size, clamp01(alpha)
end

-- ------------------------------------------------------------
-- Line pooling
-- ------------------------------------------------------------

local function acquireLine(parent)
    local t = table.remove(MyGrid._lines, 1)
    if t then
        t:SetParent(parent)
        t:ClearAllPoints()
        t:Show()
        return t
    end

    t = parent:CreateTexture(nil, "OVERLAY")
    t:SetTexture("Interface\\Buttons\\WHITE8x8")
    t:Show()
    return t
end

local function releaseLine(t)
    t:Hide()
    t:ClearAllPoints()
    t:SetParent(nil)
    table.insert(MyGrid._lines, t)
end

local function clearAllActiveLines(overlay)
    if not overlay or not overlay._activeLines then return end
    for i = 1, #overlay._activeLines do
        releaseLine(overlay._activeLines[i])
    end
    wipe(overlay._activeLines)
end

-- ------------------------------------------------------------
-- Overlay creation / refresh
-- ------------------------------------------------------------

function MyGrid:EnsureOverlay()
    if self._overlay then return end

    local f = CreateFrame("Frame", "MyGridOverlay", UIParent)
    f:SetFrameStrata("TOOLTIP")
    f:SetAllPoints(UIParent)
    f:Hide()

    f._activeLines = {}

    self._overlay = f
end

local function pushActive(overlay, tex)
    overlay._activeLines[#overlay._activeLines + 1] = tex
end

local function drawVLine(overlay, x, b, t, thickness, r, g, bl, a)
    local tex = acquireLine(overlay)
    tex:SetVertexColor(r, g, bl, a)
    tex:SetWidth(thickness)
    tex:SetHeight(t - b)
    tex:ClearAllPoints()
    tex:SetPoint("BOTTOMLEFT", UIParent, "BOTTOMLEFT", x - (thickness * 0.5), b)
    pushActive(overlay, tex)
end

local function drawHLine(overlay, y, l, rgt, thickness, r, g, bl, a)
    local tex = acquireLine(overlay)
    tex:SetVertexColor(r, g, bl, a)
    tex:SetHeight(thickness)
    tex:SetWidth(rgt - l)
    tex:ClearAllPoints()
    tex:SetPoint("BOTTOMLEFT", UIParent, "BOTTOMLEFT", l, y - (thickness * 0.5))
    pushActive(overlay, tex)
end

local function drawCenterCross(overlay, cx, cy, l, b, r, t, baseAlpha)
    local px = pixelSize()

    -- Center lines slightly stronger than grid lines
    local a = clamp01(baseAlpha * 1.75)
    if a < 0.25 then a = 0.25 end
    if a > 1.0 then a = 1.0 end

    -- Snap center to pixel boundary so 1px is crisp
    cx = snapToPixel(cx)
    cy = snapToPixel(cy)

    -- Vertical + horizontal through center
    drawVLine(overlay, cx, b, t, px, 1, 1, 1, a)
    drawHLine(overlay, cy, l, r, px, 1, 1, 1, a)

    -- Optional: a small “center dot” (2x2 px) for visibility
    local dot = acquireLine(overlay)
    dot:SetVertexColor(1, 1, 1, a)
    dot:SetWidth(px * 2)
    dot:SetHeight(px * 2)
    dot:ClearAllPoints()
    dot:SetPoint("CENTER", UIParent, "BOTTOMLEFT", cx, cy)
    pushActive(overlay, dot)
end

local function buildGrid(overlay, cx, cy, l, b, r, t, gridSize, alpha)
    local px = pixelSize()
    local a = alpha

    -- Snap bounds so edges don’t shimmer
    l = snapToPixel(l)
    b = snapToPixel(b)
    r = snapToPixel(r)
    t = snapToPixel(t)

    -- Snap center to pixel boundary (critical for odd res + non-1.0 scale)
    cx = snapToPixel(cx)
    cy = snapToPixel(cy)

    -- Sanity on grid size
    if not gridSize or gridSize <= 1 then gridSize = 16 end

    -- Grid step in UI units; each line snapped to pixel boundary afterward
    local step = gridSize

    -- Safety cap to avoid runaway texture counts
    -- (Even huge UI sizes won’t exceed this under normal settings.)
    local MAX_LINES = 800

    local count = 0

    -- Vertical lines: center outward
    local x = cx
    while x <= r and count < MAX_LINES do
        drawVLine(overlay, snapToPixel(x), b, t, px, 1, 1, 1, a)
        x = x + step
        count = count + 1
    end

    x = cx - step
    while x >= l and count < MAX_LINES do
        drawVLine(overlay, snapToPixel(x), b, t, px, 1, 1, 1, a)
        x = x - step
        count = count + 1
    end

    -- Horizontal lines: center outward
    local y = cy
    while y <= t and count < MAX_LINES do
        drawHLine(overlay, snapToPixel(y), l, r, px, 1, 1, 1, a)
        y = y + step
        count = count + 1
    end

    y = cy - step
    while y >= b and count < MAX_LINES do
        drawHLine(overlay, snapToPixel(y), l, r, px, 1, 1, 1, a)
        y = y - step
        count = count + 1
    end
end

local function getModeFrameAndRect(mode)
    if mode == "world" then
        local l, b, r, t = safeRect(WorldFrame)
        return WorldFrame, l, b, r, t
    end

    -- default UI mode
    local l, b, r, t = safeRect(UIParent)
    return UIParent, l, b, r, t
end

function MyGrid:RefreshOverlay()
    self:EnsureOverlay()
    local overlay = self._overlay
    if not overlay or not overlay:IsShown() then return end

    clearAllActiveLines(overlay)

    local gridSize, alpha = getGridConfig()

    local mode = self.centerMode or "ui"
    local _, l, b, r, t = getModeFrameAndRect(mode)

    local cx, cy = rectCenter(l, b, r, t)

    -- Draw center cross for the selected coordinate space
    drawCenterCross(overlay, cx, cy, l, b, r, t, alpha)

    -- Draw full grid for the selected bounds
    buildGrid(overlay, cx, cy, l, b, r, t, gridSize, alpha)
end

function MyGrid:ShowOverlay()
    self:EnsureOverlay()
    self._overlay:Show()
    self.overlayVisible = true
    self:RefreshOverlay()
end

function MyGrid:HideOverlay()
    if not self._overlay then return end
    clearAllActiveLines(self._overlay)
    self._overlay:Hide()
    self.overlayVisible = false
end

function MyGrid:ToggleOverlay()
    if self._overlay and self._overlay:IsShown() then
        self:HideOverlay()
    else
        self:ShowOverlay()
    end
end

function MyGrid:SetCenterMode(mode)
    if mode ~= "ui" and mode ~= "world" then
        mode = "ui"
    end
    self.centerMode = mode
    if self._overlay and self._overlay:IsShown() then
        self:RefreshOverlay()
    end
end
```

### Message 4, block 1: plain text

```
UI units = Physical pixels × UI scale
```

### Message 4, block 2: plain text

```
1920 × 0.9 = 1728
1080 × 0.9 = 972
```

### Message 4, block 3: plain text

```
WorldFrame rect = 1365.33 × 768.00
```

### Message 4, block 4: plain text

```
1365.33 / 0.9 ≈ 1517 physical pixels
768.00  / 0.9 ≈ 853 physical pixels
```

### Message 4, block 5: plain text

```
GetScreenWidth/Height = 1517 × 853
```

### Message 4, block 6: plain text

```
Actual render resolution ≈ 1517 × 853
UI scale = 0.9
WorldFrame = renderResolution × scale
```

### Message 4, block 7: plain text

```
/dump GetScreenWidth()
/dump GetScreenHeight()
```

### Message 4, block 8: plain text

```
WorldFrame width ≈ 1920 × UI scale
WorldFrame height ≈ 1080 × UI scale
```

### Message 6, block 1: plain text

```
GetScreenWidth() ≈ 1517
GetScreenHeight() ≈ 853
```

### Message 6, block 2: plain text

```
1517 / 853 ≈ 1.778
```

### Message 6, block 3: plain text

```
1517 / 1920 ≈ 0.79
853 / 1080 ≈ 0.79
```

### Message 6, block 4: plain text

```
Backbuffer: 1517×853
Internal UI scale: 0.9
WorldFrame: 1365×768
```

### Message 6, block 5: plain text

```
/dump GetScreenWidth()
/dump GetScreenHeight()
```

### Message 8, block 1: plain text

```
1280 × 800  (16:10)
```

### Message 8, block 2: plain text

```
1517 × 0.9 ≈ 1365
853  × 0.9 ≈ 768
```

### Message 8, block 3: plain text

```
1280 × 800
```

### Message 8, block 4: plain text

```
/dump GetScreenWidth()
```

### Message 10, block 1: plain text

```
/dump GetScreenWidth()
```

### Message 10, block 2: plain text

```
GetScreenWidth()
```

### Message 12, block 1: plain text

```
GetScreenWidth() ≈ 1517
GetScreenHeight() ≈ 853
```

### Message 12, block 2: plain text

```
WoW requests 1920×1080
↓
Driver creates scaled intermediate surface (~1517×853)
↓
Windows compositor scales to 3840×2160
↓
TV displays at 4K
```

### Message 12, block 3: plain text

```
1920 × 1080 @ 120 Hz
```

### Message 12, block 4: plain text

```
/dump GetScreenWidth()
```

### Message 12, block 5: plain text

```
3840 × 2160
```

### Message 12, block 6: plain text

```
3840 × 2160 @ 60 Hz
```

### Message 12, block 7: plain text

```
GetScreenWidth()
GetScreenHeight()
```

### Message 14, block 1: plain text

```
/dump GetScreenWidth()
```

### Message 14, block 2: plain text

```
/dump WorldFrame:GetWidth()
```

### Message 14, block 3: plain text

```
/dump UIParent:GetWidth()
```

### Message 16, block 1: lua

```lua
/console useUiScale 1
/console uiScale 1
/reload
```

### Message 16, block 2: lua

```lua
/dump UIParent:GetWidth()
/dump WorldFrame:GetWidth()
/dump UIParent:GetEffectiveScale()
```

### Message 18, block 1: lua

```lua
/dump GetScreenWidth()
/dump GetScreenHeight()

/dump GetCVar("gxResolution")
/dump GetCVar("gxRefresh")
/dump GetCVar("gxWindow")
/dump GetCVar("gxMaximize")
/dump GetCVar("useUiScale")
/dump GetCVar("uiScale")
```

### Message 20, block 1: plain text

```
GetCVar("gxWindow") = "1"
```

### Message 20, block 2: plain text

```
GetScreenWidth()  = 1365.3334
GetScreenHeight() = 767.99998
```

### Message 20, block 3: plain text

```
1366 × 768
```

### Message 20, block 4: plain text

```
gxResolution = "1920x1080"
```

### Message 20, block 5: plain text

```
useUiScale = 1
uiScale = 1
UIParent:GetEffectiveScale() = 1
```

### Message 20, block 6: plain text

```
/console gxWindow 0
/console gxMaximize 0
/reload
```

### Message 20, block 7: plain text

```
/dump GetScreenWidth()
```

### Message 22, block 1: lua

```lua
/dump GetCVar("gxWindow")
/dump GetCVar("gxResolution")
/dump GetCVar("gxRefresh")

/dump GetScreenWidth()
/dump GetScreenHeight()

/dump UIParent:GetWidth()
/dump UIParent:GetHeight()
/dump UIParent:GetEffectiveScale()

/dump WorldFrame:GetWidth()
/dump WorldFrame:GetHeight()
```

## User-provided carry-forward handoff — message 1

[Image attachment]

MyGrid — Grid Overlay / Snap System — Clean Hand-Off (2026-03-01)
1) What we’re building (goal)

A WoW 3.3.5 addon (“MyGrid”) that:

Shows a grid overlay you can toggle quickly (/mg).

Lets you align UI elements (including other addons’ frames) to a consistent grid.

Eventually supports snapping + profiles (account-wide + per-character).

2) What’s done

Slash commands simplified: /mg and /mygrid exist; no-arg toggles overlay.
Also supported: /mg size <n>, /mg alpha <0-1>, /mg pick (picker work depends on other files).

DB scaffold exists:

MyGridDB (global/account) with profiles.

MyGridCharDB (per-character) with profiles.

Profile contains grid = { size, alpha, snap } and frames = {}.

We proved the center problem is not “guessing” anymore by adding /mg debug and capturing real runtime numbers.

3) What we learned (the key facts from /mg debug)

Your client is running at non-1.0 UI scale and odd screen pixel size, which causes the “center” and “grid parity” issues if we don’t handle it correctly:

scale = 0.900000

GetScreenWidth/Height = 1517 x 853 (physical pixels; odd numbers)

UIParent:GetWidth/Height = 1517.04 x 853.33 (UI units; slightly fractional due to scale)

UIParent rect center = (758.52, 426.67)

WorldFrame:GetCenter() = (682.67, 384.00)

WorldFrame rect = L/B/R/T = 0.00, 0.00, 1365.33, 768.00

WorldFrame center = (682.67, 384.00)

Interpretation:

WorldFrame is smaller than UIParent (1365×768 vs ~1517×853) and anchored at bottom-left.
That means the world viewport is letterboxed relative to the full UI area.

So there are two legitimate “centers”:

UI center (for aligning UI frames): ~ (758.5, 426.7)

World viewport center (for aligning to the 3D view): ~ (682.7, 384.0)

Your “it’s not centered” screenshots were real because we were drawing one definition of center while you were visually judging the other.

4) Current state (what is working vs not)

Working

/mg toggles overlay.

/mg size changes stored grid size.

/mg debug prints reliable geometry inputs.

Not working / not finalized

The overlay grid itself is not correct yet (double lines / uneven edges / “block at center” artifacts).

“Center cross” alignment is not finalized because we haven’t chosen the intended center space and enforced pixel snapping correctly for that space.

Snapping UI frames to the grid has not been implemented yet (still pending).

5) What we’re working on right now (next objective)

Objective A — Define the coordinate space (must pick one, or support both):

UI mode (UIParent center): correct for aligning addon frames.

Viewport mode (WorldFrame center): correct if you insist the grid aligns to the rendered world viewport.

Given your use case (“align my other UI elements”), the correct default is UIParent.
But your debug proves the viewport is letterboxed, so visually it will look “off” relative to the world if you expect world center.

Objective B — Build grid from center with pixel-perfect snapping
Once the center basis is chosen, the grid algorithm must:

Step outward from the selected center in physical pixel space.

Convert to UI coords using scale.

Snap coordinates to pixel boundaries so 1px lines don’t blur and create moiré patterns.

Avoid parity artifacts on odd resolutions + non-1.0 scale (your case).

6) Concrete “next step” (single action)

You already captured the debug output; that’s the hard part.

Next step is to implement a final Overlay.lua that supports:

centerMode = "ui" vs "world" (default "ui"),

draws the center cross correctly for the selected mode,

then expands to a full grid using snapped pixel coordinates.

(When you start the new chat, paste this handoff + the debug numbers; that’s sufficient.)

7) Files involved

Core.lua (you provided): contains DB init, slash commands, NormalizeGridSize, and /mg debug.

Overlay.lua: currently being iterated; needs the final center+grid logic rewrite.

Other files likely exist (Picker.lua, Snap.lua, etc.) but were not provided here.

8) Known gotchas encountered (so we don’t repeat them)

SetColorTexture is not available in 3.3.5 → must use SetTexture("Interface\\Buttons\\WHITE8x8").

Viewport letterboxing exists even with CT_Viewport disabled → the WorldFrame rect proves it.

Odd pixel resolution + non-1.0 UI scale makes naive “center = width/2” look wrong unless we snap correctly.

## Final diagnostic recommendation — message 22

Do it — that explains the 1366×768 perfectly. In windowed mode you were measuring the **client-area backbuffer**, not your configured fullscreen mode, so all grid/center conclusions from those specific dumps are invalid for fullscreen.

Run this minimal fullscreen re-test set (enough to lock the coordinate space):

1) **Switch to fullscreen and restart the client** (important; don’t just toggle and stay in-session).

2) In-game, run and paste outputs:

```lua
/dump GetCVar("gxWindow")
/dump GetCVar("gxResolution")
/dump GetCVar("gxRefresh")

/dump GetScreenWidth()
/dump GetScreenHeight()

/dump UIParent:GetWidth()
/dump UIParent:GetHeight()
/dump UIParent:GetEffectiveScale()

/dump WorldFrame:GetWidth()
/dump WorldFrame:GetHeight()
```

What we’re looking for:

- `gxWindow` must be `"0"`.
- `GetScreenWidth/Height` should match the real fullscreen backbuffer (ideally 1920×1080 in UI units if effective scale = 1).
- `UIParent` vs `WorldFrame`:
  - If equal → no letterboxing / single coordinate space.
  - If different → viewport letterboxing exists again and we keep **centerMode** support.

Once you paste that, I’ll tell you *exactly* which center mode is correct by default and whether we need to treat WorldFrame separately on your fullscreen setup.

