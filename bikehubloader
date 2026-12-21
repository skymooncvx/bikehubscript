-- BIKE HUB LOADER
-- Показує вікно ключа. Основний скрипт приходить з сервера лише за дійсним ключем.

local SITE = "https://bikehub.ustimrapko.workers.dev"
local KEY_REMEMBER = true
local KEY_FILE = "BikeHubKey.txt"
local KEY_MAX_TRIES = 5

local Players = game:GetService("Players")
local CoreGui = game:GetService("CoreGui")
local HttpService = game:GetService("HttpService")
local PlayerGui = Players.LocalPlayer:WaitForChild("PlayerGui")

local function trim(s)
    return (s:gsub("^%s+", ""):gsub("%s+$", ""))
end

-- повертає текст скрипта або nil (неправильний ключ / немає зв'язку)
local function fetchScript(k)
    k = trim(k or "")
    if k == "" then return nil end
    local ok, res = pcall(function()
        return game:HttpGet(SITE .. "/script?key=" .. HttpService:UrlEncode(k))
    end)
    if ok and type(res) == "string" and #res > 200 then
        return res
    end
    return nil
end

local function run(src)
    local fn, err = loadstring(src)
    if not fn then
        warn("BikeHub load error: " .. tostring(err))
        return false
    end
    task.spawn(fn)
    return true
end

-- збережений ключ
if KEY_REMEMBER and typeof(readfile) == "function" and typeof(isfile) == "function" then
    local ok, saved = pcall(function()
        if isfile(KEY_FILE) then return readfile(KEY_FILE) end
    end)
    if ok and saved then
        local src = fetchScript(saved)
        if src and run(src) then return end
    end
end

-- вікно ключа
local keyGui = Instance.new("ScreenGui")
keyGui.Name = "BikeEngineHubKey"
keyGui.ResetOnSpawn = false
keyGui.Parent = CoreGui
if keyGui.Parent ~= CoreGui then keyGui.Parent = PlayerGui end

local box = Instance.new("Frame", keyGui)
box.Size = UDim2.fromOffset(300, 220)
box.Position = UDim2.new(.5, -150, .3, 0)
box.BackgroundColor3 = Color3.fromRGB(24, 27, 35)
box.Active = true
box.Draggable = true
Instance.new("UICorner", box).CornerRadius = UDim.new(0, 12)

local t = Instance.new("TextLabel", box)
t.Size = UDim2.new(1, 0, 0, 40)
t.BackgroundTransparency = 1
t.Text = "BIKE HUB - ENTER KEY"
t.TextColor3 = Color3.new(1, 1, 1)
t.Font = Enum.Font.GothamBold
t.TextSize = 15

local input = Instance.new("TextBox", box)
input.Position = UDim2.fromOffset(15, 48)
input.Size = UDim2.new(1, -30, 0, 38)
input.BackgroundColor3 = Color3.fromRGB(42, 46, 57)
input.TextColor3 = Color3.new(1, 1, 1)
input.PlaceholderText = "Paste your key here"
input.Text = ""
input.Font = Enum.Font.Gotham
input.TextSize = 14
input.ClearTextOnFocus = false
Instance.new("UICorner", input).CornerRadius = UDim.new(0, 8)

local msg = Instance.new("TextLabel", box)
msg.Position = UDim2.fromOffset(15, 90)
msg.Size = UDim2.new(1, -30, 0, 22)
msg.BackgroundTransparency = 1
msg.Text = ""
msg.TextColor3 = Color3.fromRGB(255, 110, 110)
msg.Font = Enum.Font.Gotham
msg.TextSize = 12

local unlockBtn = Instance.new("TextButton", box)
unlockBtn.Position = UDim2.fromOffset(15, 118)
unlockBtn.Size = UDim2.new(0.6, -18, 0, 40)
unlockBtn.BackgroundColor3 = Color3.fromRGB(35, 145, 90)
unlockBtn.Text = "UNLOCK"
unlockBtn.TextColor3 = Color3.new(1, 1, 1)
unlockBtn.Font = Enum.Font.GothamBold
unlockBtn.TextSize = 14
Instance.new("UICorner", unlockBtn).CornerRadius = UDim.new(0, 8)

local cancelBtn = Instance.new("TextButton", box)
cancelBtn.Position = UDim2.new(0.6, 3, 0, 118)
cancelBtn.Size = UDim2.new(0.4, -18, 0, 40)
cancelBtn.BackgroundColor3 = Color3.fromRGB(160, 60, 60)
cancelBtn.Text = "CANCEL"
cancelBtn.TextColor3 = Color3.new(1, 1, 1)
cancelBtn.Font = Enum.Font.GothamBold
cancelBtn.TextSize = 14
Instance.new("UICorner", cancelBtn).CornerRadius = UDim.new(0, 8)

local getBtn = Instance.new("TextButton", box)
getBtn.Position = UDim2.fromOffset(15, 168)
getBtn.Size = UDim2.new(1, -30, 0, 36)
getBtn.BackgroundColor3 = Color3.fromRGB(49, 91, 145)
getBtn.Text = "GET KEY (copy link)"
getBtn.TextColor3 = Color3.new(1, 1, 1)
getBtn.Font = Enum.Font.GothamBold
getBtn.TextSize = 13
Instance.new("UICorner", getBtn).CornerRadius = UDim.new(0, 8)

local state = "wait" -- wait | ok | cancel
local tries = 0
local busy = false
local loadedSrc, loadedKey

getBtn.MouseButton1Click:Connect(function()
    if typeof(setclipboard) == "function" and pcall(setclipboard, SITE .. "/") then
        msg.TextColor3 = Color3.fromRGB(110, 255, 150)
        msg.Text = "Link copied, open in browser"
    else
        msg.TextColor3 = Color3.fromRGB(255, 210, 50)
        input.Text = SITE .. "/"
        msg.Text = "Copy the link from the box"
    end
end)

local function tryUnlock()
    if state ~= "wait" or busy then return end
    busy = true
    msg.TextColor3 = Color3.fromRGB(255, 210, 50)
    msg.Text = "Checking..."
    local src = fetchScript(input.Text)
    busy = false
    if src then
        loadedSrc = src
        loadedKey = trim(input.Text)
        state = "ok"
    else
        tries += 1
        msg.TextColor3 = Color3.fromRGB(255, 110, 110)
        if tries >= KEY_MAX_TRIES then
            msg.Text = "Too many attempts"
            task.wait(1)
            state = "cancel"
        else
            msg.Text = "Wrong key ("..tries.."/"..KEY_MAX_TRIES..")"
        end
    end
end

unlockBtn.MouseButton1Click:Connect(tryUnlock)
input.FocusLost:Connect(function(enter)
    if enter then tryUnlock() end
end)
cancelBtn.MouseButton1Click:Connect(function()
    state = "cancel"
end)

while state == "wait" and keyGui.Parent do
    task.wait(0.1)
end

keyGui:Destroy()

if state ~= "ok" then return end

if KEY_REMEMBER and typeof(writefile) == "function" then
    pcall(writefile, KEY_FILE, loadedKey)
end

run(loadedSrc)
