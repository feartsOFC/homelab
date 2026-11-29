# Scripts

Os scripts do host foram publicados num repositório próprio, com README, instalação e os valores da casa
trocados por exemplos: **[feartsOFC/homelab-scripts](https://github.com/feartsOFC/homelab-scripts)**.

| Script | O que faz |
|---|---|
| `homelab-energia.py` | potência do iMac pelo SMC + custo na Tarifa Branca (ANEEL) |
| `homelab-trava-discord.py` | detecta travamento de disco/sistema e avisa no Discord quando volta |
| `homelab-copia-windows.py` | WoL + cópia SMB dos backups + retenção (7 diários + 4 semanais) + desliga o PC |
| `homelab-teste-restauracao.sh` | restaura um backup da cópia no PC num CT temporário e confere se sobe |
| `homelab-claude-diagnostico.py` | diagnóstico automático, só leitura, pelo Claude Code quando um alerta dispara |
| outros | boot, containers, backup atrasado, temperatura, guarda da rede, modo cópia, fstrim semanal |

O coletor de inventário (`collect-inventory.sh`) fica na memória privada do homelab: ele é específico demais
desta instalação para servir de exemplo.
