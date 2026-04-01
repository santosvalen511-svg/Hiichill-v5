-- Private Hiichill | Muscle Master
-- Fast Rebirth | Fast Glitch | Auto Farm | Complete Script

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local StarterGui = game:GetService("StarterGui")

local player = Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local humanoid = character:WaitForChild("Humanoid")
local rootPart = character:WaitForChild("HumanoidRootPart")

-- ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
-- CONFIG
-- ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
local CONFIG = {
    AutoLift       = True,
    AutoRebirth    = True,
    FastRebirth    = True,
    FastGlitch     = True,
    AutoSell       = True,
    Autofarm     = True,
    antikill    =  True,
    anti afk    = True,  
    
    FastRebirthDelay  = 0.01,   -- seconds between fast rebirth fires
    FastGlitchSpeed   = 150,    -- walkspeed when glitch is ON
    FastGlitchJump    = 120,    -- jumppower when glitch is ON
    NormalSpeed       = 16,
    NormalJump        = 50,
}

-- ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
-- REMOTE FINDER
-- ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
local remoteCache = {}

local function findRemote(...)
    local keywords = {...}
    for _, kw in ipairs(keywords) do
        local key = kw:lower()
        if remoteCache[key] then return remoteCache[key] end
