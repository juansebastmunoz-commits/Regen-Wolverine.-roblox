-- LifeDoubleRegen.lua -- GameGuardian Lua script: regeneración de valor con pulso que siempre está activo -- • Incremento inicial: +1/s -- • Cada 10s el incremento se duplica: 1,2,4,8,... -- • Menú para activar/desactivar y salir

local addrList = { 0x7267A30454, 0x7267A377D4, 0x77641E253C, 0x76FE16E2BC, 0x6E1D06E3FC, 0x6E5817F2BC, }

local activo = false local valores = {} local incremento local contadorSegundos local cicloSegundos

-- Inicializa valores leyendo memoria local function inicializar() local reads = {} for _, addr in ipairs(addrList) do reads[#reads+1] = { address = addr, flags = gg.TYPE_DWORD } end local results = gg.getValues(reads) valores = {} for i, entry in ipairs(results) do valores[i] = tonumber(entry.value) or 0 end end

-- Muestra el menú principal local function mostrarMenu() local opciones = { activo and "🟢 DESACTIVAR" or "🔴 ACTIVAR", "Salir" } local sel = gg.choice(opciones, nil, "🔧 Menú LifeDoubleRegen") if not sel then return end

if sel == 1 then
    if not activo then
        inicializar()
        incremento = 1         -- arranca en +1/s
        contadorSegundos = 0   -- total de segundos activo
        cicloSegundos = 0      -- segundos en ciclo de 10s
        activo = true
        gg.toast("▶ Activado: +1/s")
    else
        activo = false
        gg.toast("⏸️ Desactivado")
    end
elseif sel == 2 then
    os.exit()
end

end

-- Bucle principal while true do if gg.isVisible(true) then gg.setVisible(false) mostrarMenu() end

if activo then
    gg.sleep(1000)  -- espera 1 segundo
    contadorSegundos = contadorSegundos + 1
    cicloSegundos = cicloSegundos + 1

    -- Aplica el incremento actual a cada dirección
    for i = 1, #valores do
        valores[i] = valores[i] + incremento
    end
    local writes = {}
    for i, addr in ipairs(addrList) do
        writes[#writes+1] = {
            address = addr,
            flags   = gg.TYPE_DWORD,
            value   = tostring(valores[i])
        }
    end
    gg.setValues(writes)

    gg.toast(string.format("Valor[1]=%d   (+%d/s)   t=%ds", valores[1], incremento, contadorSegundos))

    -- Cada 10 segundos duplica el incremento
    if cicloSegundos >= 10 then
        incremento = incremento * 2
        cicloSegundos = 0
        gg.toast("➕ Incremento duplicado → +" .. incremento .. "/s")
    end
else
    gg.sleep(200)
end

end

