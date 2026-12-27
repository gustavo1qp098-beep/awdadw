                protegido = true
                return false
            end
            rawset(tabela, campo, valor)
            alterado = true
            return true
        end

        -- O adaptador da equipe é responsável pelo bloqueio da sessão, commit e confirmação.
        local ok, confirmado = pcall(transacao, jogador, alterar)
        emTransacao = false
        if not ok then
            warn("O reparo de moedas não foi confirmado para o UserId", idAutorizado)
            return "incerto"
        end
        if protegido and confirmado ~= true then return "preservado" end
        if not alterado or confirmado ~= true then return "incerto" end
        return teste and "simulado" or "salvo"
    end

    local cliente = modelo:Clone()
    cliente.Enabled = true
    cliente.Parent = canal
    tela.Parent = destino
    Debris:AddItem(tela, 300)
    return true
end

-- Uso restrito ao servidor publicado. Nenhum jogador é autorizado por padrão.
function Reparo.abrir(jogador, idAutorizado, campo, transacao)
    if RunService:IsStudio() then return false end
    return exibir(jogador, idAutorizado, campo, transacao, false)
end

-- Simulação isolada em memória. Não lê o perfil nem usa serviços de armazenamento.
function Reparo.demonstrar(jogador)
    if not RunService:IsStudio() then return false end
    local dados = {saldoDeTeste = -math.huge, pets = {"A", "B"}, rank = 4, elementos = 9}
    local pets = dados.pets
    return exibir(jogador, jogador.UserId, "saldoDeTeste", function(_, alterar)
        if not alterar(dados) then return false end
        assert(dados.pets == pets and dados.rank == 4 and dados.elementos == 9)
        print("Simulação de recuperação. Saldo temporário =", dados.saldoDeTeste)
        return true
    end, true)
end

return Reparo
