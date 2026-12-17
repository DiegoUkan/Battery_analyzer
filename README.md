# Registrador BMS Daly

Página única (HTML/JS, sem dependências) que conecta no BMS Daly por Bluetooth (Web Bluetooth, Chrome no Android),
grava a tensão de cada grupo, a corrente, o SOC e as temperaturas durante a descarga, exporta CSV e faz a análise
(resistência por grupo, afastamento na descarga, capacidade relativa, autodescarga).

Abrir: https://diegoukan.github.io/battery_analyzer/

Protocolos: Modbus 0xD2 / 0x81 (baseado em [aiobmsble](https://github.com/patman15/aiobmsble)) e o antigo 0xA5
(baseado em [python-daly-bms](https://github.com/dreadnought/python-daly-bms)).
