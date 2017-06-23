## player:GetMoney() 
when called on a player, returns the money stored in their wallet
example:  
`local players = player.GetAll`  
`for k,v in pairs(players) do`  
    `print(v:nick().." : "..v:GetMoney())`  
`end`  

output
`GamingMad101 : 1000`

## player:AddMoney(amount) 
adds money to the players wallet

## player:SetMoney(amount) 
sets the players wallet to that amount

## player:SaveMoney() 
saves the players wallet onto the server, activated on disconnect

## player:SaveMoneyTXT() 
save money in a txt file, useful for logging (if you're into the sort of thing)

## player:TakeMoney(amount)
removes the amount from the players wallet