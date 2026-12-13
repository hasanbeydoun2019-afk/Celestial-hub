-- Celestial Manual Redeem V1
-- You paste the code, you click Redeem. No automation.

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")

local player = Players.LocalPlayer
local gui = Instance.new("ScreenGui")
gui.Name = "CelestialManual"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local purple = Color3.fromRGB(135, 65, 210)
local dark   = Color3.fromRGB(24, 12, 43)
local panel  = Color3.fromRGB(43, 24, 68)
local white  = Color3.fromRGB(245, 235, 255)
local soft   = Color3.fromRGB(190, 145, 235)
local red    = Color3.fromRGB(220, 80, 80)
local green  = Color3.fromRGB(100, 210, 160)

local main = Instance.new("Frame")
main.Size = UDim2.fromOffset(340, 300)
main.Position = UDim2.new(0.5, -170, 0.5, -150)
main.BackgroundColor3 = dark
main.BorderSizePixel = 0
main.Parent = gui

Instance.new("UICorner", main).CornerRadius = UDim.new(0, 12)
local stroke = Instance.new("UIStroke", main)
stroke.Color = purple
stroke.Thickness = 2

-- Draggable
local dragging, dragStart, startPos
main.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = input.Position
        startPos = main.Position
    end
end)
UserInputService.InputChanged:Connect(function(input)
    if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement
    or input.UserInputType == Enum.UserInputType.Touch) then
        local d = input.Position - dragStart
        main.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X,
                                  startPos.Y.Scale, startPos.Y.Offset + d.Y)
    end
end)
UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        dragging = false
    end
end)

-- Discord
local discord = Instance.new("TextLabel", main)
discord.Size = UDim2.new(1, 0, 0, 16)
discord.Position = UDim2.fromOffset(0, 4)
discord.BackgroundTransparency = 1
discord.Text = "discord.gg/celestialsniper"
discord.TextColor3 = soft
discord.TextSize = 10
discord.Font = Enum.Font.Gotham

-- Title
local title = Instance.new("TextLabel", main)
title.Position = UDim2.fromOffset(0, 18)
title.Size = UDim2.new(1, 0, 0, 36)
title.BackgroundTransparency = 1
title.Text = "✦ CELESTIAL"
title.TextColor3 = white
title.TextSize = 22
title.Font = Enum.Font.GothamBold

local subtitle = Instance.new("TextLabel", main)
subtitle.Position = UDim2.fromOffset(0, 52)
subtitle.Size = UDim2.new(1, 0, 0, 18)
subtitle.BackgroundTransparency = 1
subtitle.Text = "MANUAL REDEEM"
subtitle.TextColor3 = soft
subtitle.TextSize = 11
subtitle.Font = Enum.Font.Gotham

-- Status
local status = Instance.new("TextLabel", main)
status.Position = UDim2.fromOffset(15, 78)
status.Size = UDim2.new(1, -30, 0, 36)
status.BackgroundColor3 = panel
status.Text = "Paste a code below"
status.TextColor3 = white
status.TextSize = 13
status.Font = Enum.Font.GothamMedium
Instance.new("UICorner", status).CornerRadius = UDim.new(0, 8)

-- Code input
local input = Instance.new("TextBox", main)
input.Position = UDim2.fromOffset(15, 124)
input.Size = UDim2.new(1, -30, 0, 40)
input.BackgroundColor3 = panel
input.BorderSizePixel = 0
input.Text = ""
input.PlaceholderText = "Enter code here..."
input.PlaceholderColor3 = soft
input.TextColor3 = white
input.TextSize = 14
input.Font = Enum.Font.Gotham
input.ClearTextOnFocus = false
Instance.new("UICorner", input).CornerRadius = UDim.new(0, 8)

-- Redeem button
local redeem = Instance.new("TextButton", main)
redeem.Position = UDim2.fromOffset(15, 172)
redeem.Size = UDim2.new(1, -30, 0, 44)
redeem.BackgroundColor3 = purple
redeem.Text = "REDEEM"
redeem.TextColor3 = white
redeem.TextSize = 15
redeem.Font = Enum.Font.GothamBold
Instance.new("UICorner", redeem).CornerRadius = UDim.new(0, 8)

-- Footer
local footer = Instance.new("TextLabel", main)
footer.Position = UDim2.fromOffset(15, 268)
footer.Size = UDim2.new(1, -30, 0, 20)
footer.BackgroundTransparency = 1
footer.Text = "Enter a code to redeem"
footer.TextColor3 = soft
footer.TextSize = 11
footer.Font = Enum.Font.Gotham

-- ============================================
-- MANUAL REDEEM LOGIC
-- ============================================
-- Finds the game's code TextBox (read-only — we only write when YOU click Redeem)
local function findCodeInput()
    local playerGui = player:FindFirstChild("PlayerGui")
    if not playerGui then return nil end
    for _, g in pairs(playerGui:GetChildren()) do
        if g:IsA("ScreenGui") and g.Enabled and g ~= gui then
            for _, obj in pairs(g:GetDescendants()) do
                if obj:IsA("TextBox") then
                    local t = obj.Text or ""
                    local p = obj.PlaceholderText or ""
                    local n = obj.Name or ""
                    if string.find(t, "Code Here")
                    or string.find(p, "Code Here")
                    or string.find(n, "Code") then
                        return obj
                    end
                end
            end
        end
    end
    return nil
end

redeem.MouseButton1Click:Connect(function()
    local code = (input.Text or ""):gsub("%s+", "")
    if code == "" then
        status.Text = "⚠ enter a code first"
        status.TextColor3 = red
        return
    end

    local box = findCodeInput()
    if not box then
        status.Text = "✗ code box not found"
        status.TextColor3 = red
        return
    end

    -- You clicked Redeem → we write YOUR code into the game box
    box.Text = code
    status.Text = "✓ wrote: " .. (code:sub(1, 16) .. (#code > 16 and "..." or ""))
    status.TextColor3 = green
    footer.Text = "Redeem written — press Enter in game to submit"
end)

-- Enter key in the input = same as clicking Redeem
input.FocusLost:Connect(function(enterPressed)
    if enterPressed then
        redeem:GetPropertyChangedSignal("Text") -- noop, just clarity
        local btn = redeem
        btn:GetPropertyChangedSignal("Text")
        -- reuse click logic
        local code = (input.Text or ""):gsub("%s+", "")
        if code == "" then return end
        local box = findCodeInput()
        if box then
            box.Text = code
            status.Text = "✓ wrote: " .. code
            status.TextColor3 = green
        end
    end
end)

-- Submit button (bottom)
local submit = Instance.new("TextButton", main)
submit.Position = UDim2.fromOffset(15, 224)
submit.Size = UDim2.new(1, -30, 0, 36)
submit.BackgroundColor3 = panel
submit.Text = "SUBMIT"
submit.TextColor3 = white
submit.TextSize = 14
submit.Font = Enum.Font.GothamBold
Instance.new("UICorner", submit).CornerRadius = UDim.new(0, 8)
local subStroke = Instance.new("UIStroke", submit)
subStroke.Color = purple
subStroke.Thickness = 1

local SUBMIT_DELAY = 0.04 -- 40ms
local busy = false

submit.MouseButton1Click:Connect(function()
    if busy then return end
    busy = true

    local box = findCodeInput()
    if not box then
        status.Text = "✗ code box not found"
        status.TextColor3 = red
        busy = false
        return
    end

    -- count 1 2 3 4 5, then submit
    for i = 1, 5 do
        status.Text = tostring(i)
        status.TextColor3 = soft
        task.wait(SUBMIT_DELAY)
    end

    -- write the code and submit
    local code = (input.Text or ""):gsub("%s+", "")
    if code ~= "" then box.Text = code end

    if firesignal then
        firesignal(box.FocusLost, true)
        status.Text = "✓ submitted"
        status.TextColor3 = green
    else
        status.Text = "✗ executor has no firesignal"
        status.TextColor3 = red
    end
    busy = false
end)

-- R = reset
UserInputService.InputBegan:Connect(function(i, gpe)
    if gpe then return end
    if i.KeyCode == Enum.KeyCode.R then
        input.Text = ""
        status.Text = "Paste a code below"
        status.TextColor3 = white
        footer.Text = "Enter a code to redeem"
    end
end)

print("[CELESTIAL] Manual Redeem loaded — paste a code and click Redeem.")
