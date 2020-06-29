Disable dev mode players :  
**server.lua**  
```lua
local yrpf = ImportPackage("yrpf")
AddRemoteEvent("Admin:CheckDevMode", function(player)
    local account = yrpf.GetAccount(player)
    if account.adminLevel <= 0 then
        KickPlayer(player, "Dev mode is not allowed on this server")
    end
end)
```
**client.lua**  
```lua
function OnPackageStart()
    CreateTimer(function()
        local devMode = 0
        if IsGameDevMode() then
            devMode = 1
        end
        CallRemoteEvent("Admin:CheckDevMode", devMode)
    end, 2500) 
end
AddEvent("OnPackageStart", OnPackageStart)
```
