-- سكربت المشي الطبيعي بالضغط (Click to Walk Normally)
local Players = game:GetService("Players")
local player = Players.LocalPlayer
local mouse = player:GetMouse()

-- إيقاف أي تفعيل قديم
if _G.NormalClickMove then
	_G.NormalClickMove:Disconnect()
	_G.NormalClickMove = nil
end

-- تفعيل المشي عند الضغط بالإصبع
_G.NormalClickMove = mouse.Button1Down:Connect(function()
	local char = player.Character
	if not char then return end
	local humanoid = char:FindFirstChildOfClass("Humanoid")
	
	if humanoid then
		-- أمر المشي الطبيعي المباشر للنقطة التي ضغطت عليها
		humanoid:MoveTo(mouse.Hit.Position)
	end
end)

print("تم تفعيل المشي الطبيعي بالضغط!")
