# Homelab Proxmox

Servidor doméstico que eu projetei e opero: um iMac 2017 rodando Proxmox VE com 10 containers LXC,
DNS próprio, proxy reverso com HTTPS interno, monitoramento com alertas no Discord, backup fora do
servidor e um painel de telemetria feito do zero.

> Projetado e operado por mim. O Claude Code (IA) me ajuda nas investigações de problemas e na
> manutenção do servidor.

![Painel Telemetria no desktop](assets/painel-desktop.png)

<details>
<summary>Mais imagens do painel</summary>

| Aba Economia | Linha do meio com a FURIA ao vivo (simulação) |
|---|---|
| ![Aba Economia](assets/painel-economia.png) | ![Linha do meio](assets/painel-linha-do-meio.png) |

**iPhone deitado:** carrossel de 4 telas, sem rolagem

| | |
|---|---|
| ![Tela 1: estado, host e São Paulo](assets/iphone-tela-1.png) | ![Tela 2: serviços](assets/iphone-tela-2.png) |
| ![Tela 3: chave, discos, internet, FURIA e ASF](assets/iphone-tela-3.png) | ![Tela 4: economia](assets/iphone-tela-4.png) |

</details>

## Em números
| | |
|---|---|
| Hardware | iMac 2017 · i5-7360U 2c/4t · 16 GB · HDD 1 TB + SSD |
| Virtualização | Proxmox VE 9 · 11 containers LXC (Debian 13) · Docker Compose dentro dos CTs |
| Rede | 10.0.77.0/24 · AirPort Extreme como roteador · modem em bridge |
| Acesso externo | só Tailscale (subnet router + exit node) — **nenhuma porta aberta no roteador** |
| Consumo | ~20 W medidos pelo sensor da própria Apple (SMC) |

## O que roda
| Área | Serviços |
|---|---|
| Infra | Pi-hole (DNS, curinga `*.home`), Caddy (proxy reverso, `tls internal`), Wake-on-LAN |
| Monitoramento | Uptime Kuma, Beszel, Diun, avisos do host no Discord (temperatura, travas, backup, containers) |
| Mídia | Jellyfin + Radarr/Sonarr/Prowlarr/Bazarr/qBittorrent |
| Bots e apps | bots de Discord, pedidos de torrent e de jogos (minerva-seerr), plataforma de dados em Python + PostgreSQL + Grafana |
| Painel | página própria "Telemetria" em Python puro (sem framework), servida no `homepage.home` |

## Projetos com código aberto
Cada um tem README com prints, guia de instalação e licença MIT, e foi escrito para rodar fora daqui também.

| Repositório | O que faz | Stack |
|---|---|---|
| [minerva-seerr](https://github.com/feartsOFC/minerva-seerr) | pedidos de jogos (estilo Overseerr) sobre o Minerva Archive: baixa só os arquivos escolhidos, DLCs do Xbox 360, Xbox clássico no 360, aba do que roda no R36S (arcade, DOS, 30+ consoles), capas em caixa 3D com o disco girando (libretro, LaunchBox e IGDB, escolhidas por certeza), entrega no PC | FastAPI, SQLite FTS5, HTMX, qBittorrent API |
| [painel-telemetria](https://github.com/feartsOFC/painel-telemetria) | o painel do `homepage.home` e os scripts do host que o alimentam; a pasta `estetica/` tem o CSS do estilo "telemetria" separado, com página de exemplo e guia | Python stdlib, uma página HTML |
| [wake-center](https://github.com/feartsOFC/wake-center) | liga/desliga os PCs pelo navegador e pela Siri | Flask, Wake-on-LAN, OpenSSH do Windows |
| [pedidos-torrent](https://github.com/feartsOFC/pedidos-torrent) | bot de Discord para pedir torrents + worker que entrega no PC ou no Jellyfin | discord.py, qBittorrent API |
| [homelab-scripts](https://github.com/feartsOFC/homelab-scripts) | scripts do host: avisos no Discord (boot, trava, containers, backup, temperatura), backup para o PC Windows com WoL, teste de restauração, energia (SMC + Tarifa Branca), guarda da rede e diagnóstico automático pelo Claude Code | Python stdlib, bash, systemd, cron |
| [xeon-watch](https://github.com/feartsOFC/xeon-watch) | preços das peças do próximo servidor, avisos no Discord | Python stdlib, API do Mercado Livre |

| minerva-seerr: caixas 3D | wake-center |
|---|---|
| ![Caixas 3D do minerva-seerr](assets/minerva-caixa-3d.gif) | ![Wake Center no desktop](assets/wake-center-desktop.png) |

![homelab-scripts: o que roda no host](assets/homelab-scripts-fluxo.png)

## Estudos de caso
1. [O servidor que reiniciava sozinho toda semana](docs/casos/01-reboots-watchdog.md) — de "falta de luz" a watchdog de 60 s por travamento de disco
2. [Trocando a rede inteira de faixa sem derrubar nada](docs/casos/02-rede-10077.md) — AirPort como roteador, modem em bridge, fim do NAT duplo
3. [Um painel de telemetria do zero](docs/casos/03-painel-telemetria.md) — energia pelo SMC da Apple, Tarifa Branca, iPhone e widget
4. [Container .NET que achava ter 16 GB](docs/casos/04-oom-dotnet.md) — OOM dentro de LXC e por que o Docker dizia que estava tudo bem
5. [Placar da FURIA no painel: escolhendo fontes de dados](docs/casos/05-furia-fontes.md) — Liquipedia, APIs pagas, robots.txt e limites de uso

## Documentação
- [Arquitetura](docs/arquitetura.md)
- [Decisões e regras da casa](docs/decisoes.md)
- [Scripts](scripts/README.md)

## Regras que eu sigo
- Nenhuma porta aberta para a internet; acesso de fora só pela VPN.
- A solução mais simples que resolve: sem Kubernetes, sem microserviços.
- Toda mudança é registrada com data; antes de editar, backup do arquivo e diff.
- Backup diário fora do servidor, com teste de restauração.
