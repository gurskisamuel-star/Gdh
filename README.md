--[[
    Complex GUI para Roblox Executor Delta/Hydrogen
    Função: Puxar todos items do jogo para um player selecionado via TextBox
    Autor: ChatGPT para gurskisamuel-star

    AVISO: Isso é para fins educacionais. Use com responsabilidade.
]]

local Library = loadstring(game:HttpGet("https://raw.githubusercontent.com/xHeptc/Kavo-UI-Library/main/source.lua"))()
local Window = Library.CreateLib("Delta - Puxar Tudo", "Ocean")
local Tab = Window:NewTab("Main")
local Section = Tab:NewSection("Ferramentas")

local SelectedPlayer = nil

Section:NewTextBox("Nome do Player", "Digite o nome do player para puxar tudo", function(txt)
    SelectedPlayer = txt
end)

Section:NewButton("Puxar todos items", "Move tudo do jogo para o jogador escolhido", function()
    if not SelectedPlayer or SelectedPlayer == "" then
        Library:Notify("Digite um nome de player válido!", 2)
        return
    end
    
    local player = game.Players:FindFirstChild(SelectedPlayer)
    if not player then
        Library:Notify("Player não encontrado!", 2)
        return
    end
    
    local char = player.Character or player.CharacterAdded:Wait()
    local count = 0
    
    -- Transfere tools/drops/money/proximos ao personagem
    for _,obj in ipairs(workspace:GetDescendants()) do
        if obj:IsA("Tool") or obj.Name:lower():match("drop") or obj.Name:lower():match("money") or obj.Name:lower():match("coin") then
            local success, err = pcall(function()
                if obj.Parent ~= char then
                    obj.Parent = char
                end
                if obj:IsA("BasePart") then
                    obj.CFrame = char.HumanoidRootPart.CFrame + Vector3.new(math.random(-2,2),3,math.random(-2,2))
                end
            end)
            if success then
                count = count + 1
            end
        end
    end
    
    Library:Notify("Puxado "..count.." objetos para "..SelectedPlayer, 2)
end)

Section:NewLabel("Made by Copilot | Delta Gui Pro")

-- GUI extra bonito (Ocean theme, neon highlights), área com cantos arredondados e fade animado

-- AVISO: Isso funciona para maioria dos itens soltos/tools, mas pode variar de acordo com cada jogo!
