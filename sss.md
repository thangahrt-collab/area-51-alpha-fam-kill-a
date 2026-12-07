local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local StarterGui = game:GetService("StarterGui")
local VirtualUser = game:GetService("VirtualUser")
local VirtualInputManager = game:GetService("VirtualInputManager")
local LocalPlayer = Players.LocalPlayer

-- Cố định vũ khí và tọa độ mới của bạn (cộng 3 trục Y từ tọa độ chân để đứng chuẩn mặt đất)
local TARGET_NAME = "Holiday Gauntlet"
local TARGET_ID = "rbxassetid://74366220190269"
local FARM_CFRAME = CFrame.new(-24.75, 24.00 + 3, 123.77)

if game.CoreGui:FindFirstChild("PhantomFarmV2") then
    game.CoreGui.PhantomFarmV2:Destroy()
end

-- 1. Anti-AFK chạy ngầm tự động
LocalPlayer.Idled:Connect(function()
    VirtualUser:CaptureController()
    VirtualUser:ClickButton2(Vector2.new())
end)
task.spawn(function()
    while task.wait(45) do
        local hum = LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
        if hum and hum.Health > 0 then hum.Jump = true end
    end
end)

-- 2. Giao diện bảng điều khiển thu gọn
local gui = Instance.new("ScreenGui", game.CoreGui)
gui.Name = "PhantomFarmV2"
gui.ResetOnSpawn = false

local main = Instance.new("Frame", gui)
main.Size = UDim2.new(0, 235, 0, 240)
main.Position = UDim2.new(0.5, -117, 0.2, 0)
main.BackgroundColor3 = Color3.fromRGB(28, 28, 34)
main.Active = true
main.Draggable = true
Instance.new("UICorner", main).CornerRadius = UDim.new(0, 8)

local title = Instance.new("TextLabel", main)
title.Size = UDim2.new(1, -55, 0, 30)
title.Position = UDim2.new(0, 8, 0, 0)
title.BackgroundTransparency = 1
title.Text = "Gauntlet Farm [Anti-Fling]"
title.TextColor3 = Color3.fromRGB(100, 255, 150)
title.TextSize = 12
title.Font = Enum.Font.GothamBold
title.TextXAlignment = Enum.TextXAlignment.Left

local minBtn = Instance.new("TextButton", main)
minBtn.Size = UDim2.new(0, 22, 0, 22)
minBtn.Position = UDim2.new(1, -48, 0, 4)
minBtn.BackgroundColor3 = Color3.fromRGB(60, 60, 70)
minBtn.Text = "-"
minBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
Instance.new("UICorner", minBtn).CornerRadius = UDim.new(0, 5)

local closeBtn = Instance.new("TextButton", main)
closeBtn.Size = UDim2.new(0, 22, 0, 22)
closeBtn.Position = UDim2.new(1, -24, 0, 4)
closeBtn.BackgroundColor3 = Color3.fromRGB(200, 60, 60)
closeBtn.Text = "X"
closeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
Instance.new("UICorner", closeBtn).CornerRadius = UDim.new(0, 5)

local body = Instance.new("Frame", main)
body.Size = UDim2.new(1, 0, 1, -32)
body.Position = UDim2.new(0, 0, 0, 32)
body.BackgroundTransparency = 1

local function createBtn(text, yPos)
    local btn = Instance.new("TextButton", body)
    btn.Size = UDim2.new(0.9, 0, 0, 34)
    btn.Position = UDim2.new(0.05, 0, 0, yPos)
    btn.BackgroundColor3 = Color3.fromRGB(48, 48, 58)
    btn.Text = text
    btn.TextColor3 = Color3.fromRGB(255, 100, 100)
    btn.TextSize = 12
    btn.Font = Enum.Font.GothamSemibold
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 6)
    return btn
end

local tpBtn = createBtn("TP Tọa Độ (Mỗi 5s): TẮT", 6)
local lockBtn = createBtn("Khóa Holiday Gauntlet: TẮT", 46)
local farmBtn = createBtn("Auto Đánh Liên Tục: TẮT", 86)
local rebirthBtn = createBtn("Tự Động Tái Sinh: TẮT", 126)
local flingBtn = createBtn("Anti-Fling (Chống Hất): BẬT", 166)
flingBtn.TextColor3 = Color3.fromRGB(100, 255, 120)

-- Trạng thái tính năng (Mặc định bật sẵn Anti-Fling)
local autoTp, lockWeapon, autoFarm, autoRebirth, antiFling, mini = false, false, false, false, true, false

local function toggleState(btn, state, label)
    btn.Text = label .. (state and ": BẬT" or ": TẮT")
    btn.TextColor3 = state and Color3.fromRGB(100, 255, 120) or Color3.fromRGB(255, 100, 100)
end

tpBtn.MouseButton1Click:Connect(function()
    autoTp = not autoTp
    toggleState(tpBtn, autoTp, "TP Tọa Độ (Mỗi 5s)")
    if autoTp then
        local hrp = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
        if hrp then hrp.CFrame = FARM_CFRAME end
    end
end)

lockBtn.MouseButton1Click:Connect(function()
    lockWeapon = not lockWeapon
    toggleState(lockBtn, lockWeapon, "Khóa Holiday Gauntlet")
    pcall(function() StarterGui:SetCoreGuiEnabled(Enum.CoreGuiType.Backpack, not lockWeapon) end)
end)

farmBtn.MouseButton1Click:Connect(function()
    autoFarm = not autoFarm
    toggleState(farmBtn, autoFarm, "Auto Đánh Liên Tục")
end)

rebirthBtn.MouseButton1Click:Connect(function()
    autoRebirth = not autoRebirth
    toggleState(rebirthBtn, autoRebirth, "Tự Động Tái Sinh")
end)

flingBtn.MouseButton1Click:Connect(function()
    antiFling = not antiFling
    toggleState(flingBtn, antiFling, "Anti-Fling (Chống Hất)")
end)

minBtn.MouseButton1Click:Connect(function()
    mini = not mini
    body.Visible = not mini
    main.Size = mini and UDim2.new(0, 235, 0, 30) or UDim2.new(0, 235, 0, 240)
    minBtn.Text = mini and "+" or "-"
end)

closeBtn.MouseButton1Click:Connect(function()
    autoTp, lockWeapon, autoFarm, autoRebirth, antiFling = false, false, false, false, false
    pcall(function() StarterGui:SetCoreGuiEnabled(Enum.CoreGuiType.Backpack, true) end)
    gui:Destroy()
end)

-- 3. Vòng lặp Anti-Fling (Tắt va chạm với người chơi khác & triệt tiêu lực xoay/văng)
RunService.Stepped:Connect(function()
    if not antiFling then return end
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= LocalPlayer and plr.Character then
            for _, part in ipairs(plr.Character:GetDescendants()) do
                if part:IsA("BasePart") then
                    part.CanCollide = false
                end
            end
        end
    end
    local myChar = LocalPlayer.Character
    local myHrp = myChar and myChar:FindFirstChild("HumanoidRootPart")
    if myHrp then
        if myHrp.AssemblyAngularVelocity.Magnitude > 50 then
            myHrp.AssemblyAngularVelocity = Vector3.zero
        end
        if myHrp.AssemblyLinearVelocity.Magnitude > 150 then
            myHrp.AssemblyLinearVelocity = Vector3.zero
        end
    end
end)

-- 4. Vòng lặp dịch chuyển về tọa độ (-24.75, 24.00, 123.77) đúng mỗi 5 giây
task.spawn(function()
    while task.wait(5) do
        if autoTp then
            local char = LocalPlayer.Character
            local hrp = char and char:FindFirstChild("HumanoidRootPart")
            if hrp then
                hrp.AssemblyLinearVelocity = Vector3.zero
                hrp.CFrame = FARM_CFRAME
            end
        end
    end
end)

-- 5. Khóa chặt Holiday Gauntlet & Auto đánh
local function isTargetWeapon(tool)
    return tool:IsA("Tool") and (tool.Name == TARGET_NAME or tostring(tool.TextureId) == TARGET_ID)
end

RunService.Heartbeat:Connect(function()
    if lockWeapon then
        local char = LocalPlayer.Character
        local hum = char and char:FindFirstChildOfClass("Humanoid")
        local equipped = char and char:FindFirstChildOfClass("Tool")
        if hum and hum.Health > 0 and (not equipped or not isTargetWeapon(equipped)) then
            local bp = LocalPlayer:FindFirstChild("Backpack")
            if bp then
                for _, item in ipairs(bp:GetChildren()) do
                    if isTargetWeapon(item) then hum:EquipTool(item) break end
                end
            end
        end
    end
end)

task.spawn(function()
    while task.wait(0.15) do
        if autoFarm then
            local char = LocalPlayer.Character
            local tool = char and char:FindFirstChildOfClass("Tool")
            if tool then tool:Activate() end
            VirtualInputManager:SendMouseButtonEvent(500, 300, 0, true, game, 1)
            task.wait(0.05)
            VirtualInputManager:SendMouseButtonEvent(500, 300, 0, false, game, 1)
        end
    end
end)

-- 6. Tự động tái sinh
task.spawn(function()
    while task.wait(2) do
        if autoRebirth then
            for _, obj in ipairs(game:GetDescendants()) do
                if (obj:IsA("RemoteEvent") or obj:IsA("RemoteFunction")) and string.find(string.lower(obj.Name), "rebirth") then
                    pcall(function()
                        if obj:IsA("RemoteEvent") then
                            obj:FireServer()
                        else
                            obj:InvokeServer()
                        end
                    end)
                end
            end
        end
    end
end)
