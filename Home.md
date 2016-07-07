dofile('cslib.lua')
--    ____
--  / ____|					   _	  _	   _
-- | |     ___  _      _ ____ | |  __| \  / |
-- | |    / _ \|  \  /  |  _  \ |/ _ \  \/ /
-- | |___| (_) |   \/   | |_| | |  __/  /\ \
--  \_____\___/|_|\__/|_|  ___|_|\___|_/  \_|
--	    				| |
--  					|_|
--========DP SPOT 0 = STACKABLE========--
--========DP SPOT 1 = STACKABLE2========--
--========DP SPOT 2 = RARES============--
--========DP SPOT 3 = FOOD=============--
--========DP SPOT 4 = Scarab Coins=====--

--========Backpacks====================--
mainBP = "backpack of holding"
stackBP = "red backpack" -- Use Zaoan Chess Box, otherwise you won't be able to loot all different kind of items.
lootBP = "green backpack"
suppliesBP = "camouflage backpack"

--========Mana=========================--
mPots = "Great Mana Potion"
maxMP = 200 --- Manas to bring
minMP = 80 --- Manas to leave

--========Runes=========================--
runes = "Great Fireball Rune"
maxRune = 200 --- Gfbs to bring
minRune = 100 --- Gfbs to leave
runes2 = "Avalanche Rune"
maxRune2 = 200 --- Avalanches to bring
minRune2 = 100 --- Avalanches to leave

--========Other========================--
foodID = 3725 --- Food id to withdraw from 3rd BP in DP
scarabID = 3042 --- Scarab Coin id to withdraw from 4th BP in DP
minCap = 10 --- Cap to leave
extraCash = 1000 --- Extra cash to withdraw just in case
staminaLogout = true --- logout at 16h stamina
dropVials = true -- Drop vials?
screenShot = true -- Take Screenshot at level?
bpReopen = true -- open backpacks after ss/kick ?
--========Optional=====================--
huntHardcore = true --- Do you want to hunt at the lowest floor too?
huntOnlyHardcore = true --- Do you want to only hunt at the lowest floor?

Looter.Start()
Targeting.Start()
registerEventListener(WALKER_SELECTLABEL, "onLabel")
print("[Mage] Ancient Ruins Tomb\nBy\n[[COMPLEX SCRIPTS]]")
--========FUNCTIONS====================--
function onLabel(label)
	if (label == "Backpacks") then
		CS.OpenBackpacks()
	elseif (label == "Deposit") then
-- stackables
Self.DepositItems({5913, 0}, {11467, 0}, {10291, 0}, {11484, 0}, {11474, 0}, {5909, 0}, {3740, 0}, {9690, 0}, {3032, 0}, {3033, 0}, {9641, 0}, {3027, 0}, {3017, 0}, {5914, 0}, {11466, 0}, {9649, 0}, {3026, 0}, {3061, 0}, {9057, 0}, {3030, 0}, {9647, 0}, {10320, 0})
-- stackables2
Self.DepositItems({268, 1}, {11512, 1}, {5898, 1}, {3028, 1}, {10283, 1}, {11481, 1}, {9651, 1}, {9634, 1}, {236, 1}, {3010, 1}, {11449, 1}, {9685, 1}, {10310, 1}, {10278, 1}, {266, 1}, {10277, 1}, {3732, 1}, {5925, 1}, {237, 1}, {11446, 1}, {10420, 1}, {11475, 1})
-- non stackables
Self.DepositItems({3052, 2}, {3049, 2}, {3432, 2}, {3007, 2}, {3429, 2}, {3065, 2}, {3418, 2}, {3434, 2}, {3271, 2}, {3284, 2}, {3373, 2}, {10426, 2}, {10244, 2}, {3566, 2}, {3098, 2}, {811, 2}, {3081, 2}, {3567, 2}, {3004, 2}, {12320, 2}, {3037, 2}, {3324, 2}, {3055, 2}, {3062, 2}, {820, 2}, {3435, 2}, {12304, 2}, {3415, 2}, {3078, 2}, {3079, 2}, {3574, 2}, {7456, 2}, {8073, 2}, {10290, 2})
	elseif (label == "Stamina") then
		CS.CheckStamina()
	elseif (label == "Bank") then	
		CS.Bank()
	elseif (label == "Withdraw") then
	    CS.Withdraw(foodID, 100, 3)
		wait(1000)
	    CS.Withdraw(scarabID, 10, 4)
	elseif (label == "BuySupplies") then
		CS.BuySupplies()
	elseif (label == "BuyRunes") then
		CS.BuyRunes()
	elseif (label == "JumpToHC") then
	    Walker.Goto("Hardcore")
	elseif (label == "JumpToSkipOnly") then
	    Walker.Goto("SkipOnlyHC")
    elseif(label == "TargetingOFF") then
	    Targeting.Stop() 
    elseif(label == "TargetingON") then
        Targeting.Start() 
	elseif (label == "StepNorth") then
	    Self.Step(NORTH)
	elseif (label == "PutScarabCoin") then
		Self.DropItem(33276, 32552, 14, 3042, 1)
		wait(1000)
	elseif (label == "CheckTeleport") then
		Walker.ConditionalGoto(Self.Position().x ~= 33271 or Self.Position().y ~= 32553, "ScarabCoin")
	elseif (label == "CheckOnlyHC") then
		Walker.ConditionalGoto(huntOnlyHardcore, "OnlyHC", "SkipOnlyHC")
	elseif (label == "CheckOnlyHC1") then
		Walker.ConditionalGoto(huntOnlyHardcore, "Hardcore", "SkipOnlyHC1")
	elseif (label == "CheckHardcore") then
		Walker.ConditionalGoto(huntHardcore, "ToHardcore", "SkipOnlyHC")
	elseif (label == "PreCheck") then
		Walker.ConditionalGoto((Self.ItemCount(Item.GetID(mPots)) < maxMP) or (Self.ItemCount(Item.GetID(runes)) < maxRune) or (Self.ItemCount(Item.GetID(runes2)) < maxRune2), "ContinueSupply", "ToHunt")
	elseif (label == "CheckBefore") then
		Walker.ConditionalGoto((Self.ItemCount(Item.GetID(mPots)) < maxMP) or (Self.ItemCount(Item.GetID(runes)) < maxRune) or (Self.ItemCount(Item.GetID(runes2)) < maxRune2), "Resupply", "ToHunt")
	elseif(label == "Check1") then
		Walker.ConditionalGoto((Self.ItemCount(Item.GetID(mPots)) <= minMP) or (Self.Cap() <= minCap) or (Self.ItemCount(Item.GetID(runes)) <= minRune) or (Self.ItemCount(Item.GetID(runes2)) <= minRune2), "Leave", "Continue1")
	elseif(label == "Check2") then
		Walker.ConditionalGoto((Self.ItemCount(Item.GetID(mPots)) <= minMP) or (Self.Cap() <= minCap) or (Self.ItemCount(Item.GetID(runes)) <= minRune) or (Self.ItemCount(Item.GetID(runes2)) <= minRune2), "Leave", "Continue2")
	elseif(label == "Check3") then
		Walker.ConditionalGoto((Self.ItemCount(Item.GetID(mPots)) <= minMP) or (Self.Cap() <= minCap) or (Self.ItemCount(Item.GetID(runes)) <= minRune) or (Self.ItemCount(Item.GetID(runes2)) <= minRune2), "Leave", "Continue3")
	elseif(label == "Check4") then
		Walker.ConditionalGoto((Self.ItemCount(Item.GetID(mPots)) <= minMP) or (Self.Cap() <= minCap) or (Self.ItemCount(Item.GetID(runes)) <= minRune) or (Self.ItemCount(Item.GetID(runes2)) <= minRune2), "ToLeave", "Continue4")
	elseif(label == "Check5") then
		Walker.ConditionalGoto((Self.ItemCount(Item.GetID(mPots)) <= minMP) or (Self.Cap() <= minCap) or (Self.ItemCount(Item.GetID(runes)) <= minRune) or (Self.ItemCount(Item.GetID(runes2)) <= minRune2), "ToLeave", "Continue5")
	elseif(label == "Check6") then
		Walker.ConditionalGoto((Self.ItemCount(Item.GetID(mPots)) <= minMP) or (Self.Cap() <= minCap) or (Self.ItemCount(Item.GetID(runes)) <= minRune) or (Self.ItemCount(Item.GetID(runes2)) <= minRune2), "ToLeave", "Continue6")
	elseif(label == "Check7") then
		Walker.ConditionalGoto((Self.ItemCount(Item.GetID(mPots)) <= minMP) or (Self.Cap() <= minCap) or (Self.ItemCount(Item.GetID(runes)) <= minRune) or (Self.ItemCount(Item.GetID(runes2)) <= minRune2), "ToLeave", "CheckOnlyHC1")
	end
end

--========MODULES========================--
	
if bpReopen then
	Module.Start('BP_Reconnect')
end

if dropVials then
	Module.Start('Drop_Vials')
end

if screenShot then
	Module.Start('Screenshot')
end

Module.Start('Move_Supplies')