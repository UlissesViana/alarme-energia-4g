# Parâmetros do alarme de aspersão — Fazenda Santa Rita

A LilyGO baixa o `config.json` deste repositório pelo 4G a cada `buscar_config_min` minutos.
Os valores só são aplicados quando o arquivo **muda**. Parâmetro que não estiver no arquivo continua como está na placa.
Chaves do ThingSpeak e telefones/apikeys do WhatsApp **não** ficam aqui (este repositório é público): eles continuam só na placa.

O GitHub pode levar até ~5 min para entregar a versão nova. Para aplicar na hora, digite `config buscar` no monitor serial da LilyGO; `config` mostra os valores em uso.

| Parâmetro | Padrão | O que faz |
|---|---|---|
| `nome` | Fazenda Santa Rita | nome do local nas mensagens |
| **Verificação dos setores** | | |
| `tempo_agua_s` | 60 | segundos entre abrir a válvula e a água ter que chegar ao sensor |
| `gotas_agua` | 3 | pulsos que confirmam água no sensor |
| `setores_chuva` | 5 | setores molhados sem comando ao mesmo tempo = chuva (um aviso só) |
| `verifica_fechado_s` | 60 | após fechar e escoar (`tempo_agua_s`), por quanto tempo procura água com a válvula fechada |
| `rearme_seco_min` | 10 | "água sem comando" volta a avisar depois de N min seco |
| **Alarmes / WhatsApp** | | |
| `agrupar_alarmes_s` | 10 | junta numa mensagem os alarmes que chegam com menos de N s entre si |
| `agrupar_max_s` | 30 | ... mas envia no máximo N s após o primeiro |
| `sem_comunicacao_s` | 120 | placa sem enviar há N s = "sem comunicação" |
| `whats_reenvio_s` | 60 | mensagem que falhou é tentada de novo em N s |
| `sms_reserva_s` | 180 | se o WhatsApp não chegar em N s, manda SMS pelo chip (0 = sem SMS) |
| `seco_alarme_s` | 600 | **sensor seco:** alarme se um sensor ficar sem água por N s dentro do horário (0 = desligado). Não depende do leitor de válvulas |
| `seco_inicio_h` | 7 | sensor seco: hora em que a vigilância começa (0-23) |
| `seco_fim_h` | 17 | sensor seco: hora em que a vigilância termina (17 = até 16:59; igual ao início = o dia todo) |
| **Energia** | | |
| `confirmar_energia_s` | 10 | a falta/volta da energia precisa durar N s para valer |
| `limiar_energia_v` | 4.0 | abaixo desta tensão na entrada 5 V = sem energia |
| `repetir_falta_min` | 30 | repete o aviso de falta a cada N min (0 = não repete) |
| `bateria_baixa_v` | 3.5 | avisa bateria fraca abaixo disso durante a falta |
| `aviso_diario_hora` | 8 | hora do aviso diário "sistema ok" (-1 = desligado) |
| **ThingSpeak** | | |
| `ts_setores_s` | 30 | canais dos sensores: envio a cada N s (mín. 15) |
| `ts_outros_min` | 5 | canais de válvulas e status: envio sem mudança a cada N min |
| `ts_minimo_s` | 15 | intervalo mínimo entre dois envios do mesmo canal |
| `ts_espera_falha_s` | 60 | após uma falha de envio, espera N s |
| **Geral** | | |
| `buscar_config_min` | 10 | de quantos em quantos minutos a LilyGO busca este arquivo |
