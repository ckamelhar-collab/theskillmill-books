# Bijlage A: Commando-overzicht

Dit overzicht zet de commando's uit het boek bij elkaar. Alles komt uit de officiële documentatie van Ollama, Open WebUI, LM Studio en Docker (geraadpleegd op 29 november 2026, voor Ollama 0.40.x, Open WebUI 0.13.x en LM Studio 0.4.x). Programma's veranderen: controleer bij twijfel `ollama --help` of de documentatie van jouw versie. Waar `MODEL` staat, vul je een modelnaam in, zoals `ministral-3`. Actuele namen en tags staan op https://ollama.com/library.

## Ollama: de opdrachtregel

| Commando | Wat het doet | Hoofdstuk |
|---|---|---|
| `ollama -v` | Toont de versie | 3 |
| `ollama run MODEL` | Start een chat (haalt het model eerst binnen als het ontbreekt) | 4 |
| `ollama run MODEL "vraag"` | Stelt één vraag en toont het antwoord | 4, 9 |
| `ollama run MODEL ""` | Laadt het model in het geheugen zonder vraag | 13 |
| `ollama pull MODEL` | Downloadt of werkt een model bij | 4, 13 |
| `ollama list` (of `ollama ls`) | Toont je modellen met grootte | 4, 13 |
| `ollama ps` | Toont geladen modellen, met **PROCESSOR** en **CONTEXT** | 4, 13 |
| `ollama rm MODEL` | Verwijdert een model van je schijf | 4, 13 |
| `ollama show MODEL` | Toont gegevens over een model | 4 |
| `ollama show --modelfile MODEL` | Toont de Modelfile van een model | 7 |
| `ollama stop MODEL` | Laadt een model uit het geheugen | 4, 13 |
| `ollama create NAAM -f ./Modelfile` | Maakt een eigen model uit een Modelfile | 7 |
| `ollama serve` | Start de server handmatig (alleen als hij niet al draait; draait hij al, dan meldt Windows `Only one usage of each socket address ... is normally permitted`) | 3 |
| `ollama signin` / `ollama signout` | Inloggen of uitloggen bij een Ollama-account (alleen voor cloudfuncties) | 3, 12 |

Een commando `ollama update` bestaat niet: een model werk je bij met `ollama pull`. `ollama launch` start koppelingen met andere programma's en komt in dit boek niet aan bod.

**In een chat:** `/bye` verlaat de chat, `"""` begint en sluit een bericht met meerdere regels, `/set parameter num_ctx 4096` zet de context van dit gesprek op 4096 tokens.

## Ollama: omgevingsvariabelen

Hoe je ze instelt, staat in hoofdstuk 3: Windows via de omgevingsvariabelen van je account (Ollama daarna opnieuw starten), macOS met `launchctl setenv NAAM WAARDE` en de app herstarten, Linux met `sudo systemctl edit ollama.service`.

| Variabele | Wat het doet |
|---|---|
| `OLLAMA_HOST` | Adres waarop Ollama luistert; standaard `127.0.0.1:11434`. Met `0.0.0.0` luistert hij op alle netwerkkaarten (alleen met firewallregel, hoofdstuk 6 en 11) |
| `OLLAMA_MODELS` | Map waar modellen staan |
| `OLLAMA_KEEP_ALIVE` | Hoe lang een model in het geheugen blijft; standaard 5 minuten; `0` is meteen uitladen, een negatief getal altijd laten staan |
| `OLLAMA_CONTEXT_LENGTH` | Standaard contextlengte in tokens |
| `OLLAMA_NO_CLOUD` | Op `1`: zet cloudmodellen en webzoeken uit |

Er zijn er meer (`OLLAMA_NUM_PARALLEL`, `OLLAMA_MAX_LOADED_MODELS`, `OLLAMA_KV_CACHE_TYPE` en andere); `ollama serve --help` toont de lijst.

## Open WebUI met Docker

| Commando | Wat het doet |
|---|---|
| `docker run -d -p 127.0.0.1:3000:8080 --add-host=host.docker.internal:host-gateway -v open-webui:/app/backend/data -e WEBUI_SECRET_KEY=<jouw-eigen-sleutel> --name open-webui --restart always ghcr.io/open-webui/open-webui:main` | Installeert en start Open WebUI, alleen bereikbaar vanaf deze computer (hoofdstuk 6) |
| `docker ps` | Toont draaiende containers |
| `docker logs -f open-webui` | Volgt het log; wacht op `Application startup complete` |
| `docker exec open-webui curl --fail --show-error --silent --max-time 5 http://host.docker.internal:11434/api/version` | Test of de container Ollama bereikt |
| `docker rm -f open-webui` | Verwijdert de container (gegevens blijven in het volume) |
| `docker pull ghcr.io/open-webui/open-webui:main` | Haalt de nieuwste versie op |
| `docker image prune` | Verwijdert ongebruikte images zonder naam |

De back-up van het volume staat in hoofdstuk 6 ("Bijwerken").

| Variabele (met `-e` aan het commando) | Wat het doet |
|---|---|
| `WEBUI_SECRET_KEY` | Je eigen sleutel; blijft gelijk bij elke update. Genereren: `openssl rand -hex 32` |
| `OLLAMA_BASE_URL` | Adres van Ollama als dat ergens anders draait |
| `ENABLE_VERSION_UPDATE_CHECK=false` | Zet de versiecontrole bij GitHub uit |
| `ENABLE_OPENAI_API=false` | Zet de standaard OpenAI-verbinding uit |
| `RAG_EMBEDDING_MODEL_AUTO_UPDATE=false` | Geen controle op een nieuw embeddingmodel bij elke start |
| `WHISPER_MULTILINGUAL=true` | Nodig voor andere talen dan Engels in lokale spraakherkenning |
| `WHISPER_LANGUAGE=nl`, `WHISPER_MODEL=small` | Taal en grootte van het lokale Whisper-model (standaardmodel `base`) |

## Open WebUI zonder Docker

| Commando | Wat het doet |
|---|---|
| `pip install open-webui` | Installeert Open WebUI (Python 3.11 of 3.12) |
| `open-webui serve --host 127.0.0.1` | Start het op `http://localhost:8080`, alleen voor deze computer |
| `open-webui serve --port 9999` | Start op een andere poort |
| `pip install -U open-webui` | Werkt bij |

## LM Studio

| Commando | Wat het doet |
|---|---|
| `lms get MODEL` | Downloadt een model |
| `lms load MODEL --gpu max` | Laadt een model, alle lagen op de GPU (`off` = processor, `0.5` = de helft) |
| `lms server start` | Start de lokale server (voorbeeldpoort in de documentatie: 1234) |
| `lms log stream --source server` | Toont de serverlogs |

## Netwerk en systeem

| Commando | Systeem | Wat het doet |
|---|---|---|
| `netstat -an \| findstr 11434` | Windows | Toont op welk adres poort 11434 luistert |
| `ss -tlnp \| grep 11434` | Linux | Idem |
| `sudo systemctl status ollama` | Linux | Controleert de Ollama-service |
| Logs van Ollama | alle | Zie hoofdstuk 13 |
| `nvidia-smi` | Linux, NVIDIA | Controleert of de videokaart zichtbaar is |

### Bronnen

- Ollama, CLI en broncode van de opdrachtregel, https://raw.githubusercontent.com/ollama/ollama/main/docs/cli.mdx en .../cmd/cmd.go (geraadpleegd op 29-11-2026)
- Ollama, FAQ, https://raw.githubusercontent.com/ollama/ollama/main/docs/faq.mdx (geraadpleegd op 29-11-2026)
- Open WebUI, Quick start, Updating en Environment Variable Configuration, https://docs.openwebui.com (geraadpleegd op 29-11-2026)
- LM Studio, documentatie, https://lmstudio.ai/llms-full.txt (geraadpleegd op 29-11-2026)
- Docker, opdrachtregelreferentie, https://github.com/docker/cli/tree/master/docs/reference/commandline (geraadpleegd op 29-11-2026)
