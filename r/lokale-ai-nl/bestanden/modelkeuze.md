# Bijlage C: Modelkeuze per geheugen

Deze tabel helpt je een model te kiezen dat bij je computer past. Modelnamen en tags veranderen elke paar maanden. **Controleer de huidige tag en de downloadgrootte op https://ollama.com/library/<naam>** voor je iets downloadt, en lees de modelkaart. De gegevens komen van de Ollama-bibliotheek en de officiële Hugging Face-kaart van de maker, gelezen op 29 november 2026.

## Hoe lees je de tabel

- **Downloadgrootte** is de bestandsgrootte op de modelpagina. Een draaiend model heeft meer geheugen nodig: volgens Hugging Face tot ongeveer 20% extra, en een groter contextvenster kost nog meer (hoofdstuk 2). De downloadgrootte is dus een ondergrens. Een bereik als "6,6 tot 9,5 GB" staat zo op de pagina. Een officiële regel als "8 GB voor 7B" bestaat niet in de documentatie van Ollama; test met `ollama ps` of het model op de videokaart past.
- **Nederlands op de kaart**: *ja* betekent dat de officiële kaart Nederlands noemt. *Niet genoemd* betekent dat het er niet op staat. Dat zegt niets over hoe goed het model Nederlands schrijft; dat beoordeel je zelf.
- **Vision**: het model kan afbeeldingen lezen. Controleer bij een kleine tag op de modelpagina of het label er echt bij staat.

## Zeer klein (minder dan 2 GB)

Voor oude of zwakke computers. Verwacht eenvoudige antwoorden.

| Model | Download | Nederlands op de kaart | Licentie | Vision |
|---|---|---|---|---|
| `llama3.2:1b` | 1,3 GB | Nee (Engels, Duits, Frans, Italiaans, Portugees, Hindi, Spaans, Thai) | Llama 3.2 Community License | Nee |
| `qwen3.5:0.8b` | 1,2 tot 1,3 GB | Niet genoemd | Apache 2.0 | Ja |

## Klein (2 tot 4 GB): Sannes laptop zonder videokaart

| Model | Download | Nederlands op de kaart | Licentie | Vision |
|---|---|---|---|---|
| `granite4:3b` | 2,1 GB | **Ja** | Apache 2.0 | Nee |
| `phi4-mini` | 2,5 GB | **Ja** | MIT | Nee |
| `ministral-3:3b` | 3,0 GB | **Ja** | Apache 2.0 | Ja |
| `llama3.2` (3b) | 2,0 GB | Nee | Llama 3.2 Community License | Nee |
| `qwen3.5:4b` | 3,3 tot 4,0 GB | Niet genoemd | Apache 2.0 | Ja |

## Middel (4 tot 10 GB): Daans pc met 8 GB VRAM en de MacBook

| Model | Download | Nederlands op de kaart | Licentie | Vision |
|---|---|---|---|---|
| `ministral-3` (8b) | 6,0 GB | **Ja** | Apache 2.0 | Ja |
| `gemma4:e4b` | 6,6 tot 9,5 GB | Niet genoemd | Apache 2.0 | Ja |
| `gemma4:12b` | 7,7 tot 8,0 GB | Niet genoemd | Apache 2.0 | Ja |
| `mistral` | 4,4 GB | Niet genoemd | Apache 2.0 | Nee |

Daans RTX 4060 heeft 8 GB videogeheugen. Een model van 6 GB zit dan tegen de grens aan. Bij een proef (Ollama 0.40.19, Windows 11, RTX 4060 van 8 GB) draaide `ministral-3` met de standaardcontext voor 92% op de GPU en 8% op de processor, en met context 2048 helemaal op de GPU. Dat is een voorbeeld, geen garantie: controleer het met `ollama ps`.

## Groot (15 tot 20 GB)

Alleen voor computers met veel geheugen; voor de beginner niet nodig.

| Model | Download | Nederlands op de kaart | Licentie | Vision |
|---|---|---|---|---|
| `gemma4:26b` | 16 tot 19 GB | Niet genoemd | Apache 2.0 | Ja |
| `gemma4:31b` | 19 tot 20 GB | Niet genoemd | Apache 2.0 | Ja |
| `qwen3.5:27b` | 17 tot 20 GB | Niet genoemd | Apache 2.0 | Ja |

## Embeddingmodellen voor je eigen documenten (hoofdstuk 8)

| Model | Download | Opmerking | Licentie |
|---|---|---|---|
| `bge-m3` | 1,2 GB | De keuze van dit boek. Meertalig ("meer dan 100 talen"); test met je eigen documenten | MIT |
| `qwen3-embedding:0.6b` | 639 MB | Meertalig ("meer dan 100 talen"); test zelf | Apache 2.0 |
| `embeddinggemma` | 622 MB | Getraind op meer dan 100 talen | Gemma-licentie |
| `nomic-embed-text` | 274 MB | Alleen Engels op de kaart: **niet** voor Nederlandse documenten | Apache 2.0 |

## Beeld (hoofdstuk 9)

Kies een model met het label **vision**; probeer en controleer. De keuzes van dit boek zijn `ministral-3` en `gemma4:e4b`. `llama3.2-vision` (7,8 GB) is volgens zijn kaart voor beeld plus tekst alleen voor Engels bedoeld, dus ik raad het niet aan.

## Wat ontbreekt met opzet

- **GEITje en Fietje.** De maker van GEITje heeft de gewichten op verzoek van Stichting BREIN van Hugging Face gehaald. Wat er nog staat, is door derden geplaatst en vaak niet-commercieel gelicentieerd (CC-BY-NC-4.0). Geen startmodel (hoofdstuk 4).
- **Modellen waarvan ik Nederlandse ondersteuning of licentie niet kon vaststellen**, zoals `qwen3.8` en `gpt-oss`. Ze kunnen prima zijn; kijk zelf op de kaart.
- **Kwaliteitsoordelen.** Geen kolom zegt hoe goed een model is. Dat weet je pas na een test met je eigen vragen.

Lees van elk model de licentie op de modelkaart voor je het zakelijk gebruikt.

### Bronnen

- Ollama-bibliotheek, https://ollama.com/library/ministral-3, /granite4, /phi4-mini, /gemma4, /gemma3, /llama3.2, /llama3.2-vision, /qwen3.5, /mistral, /bge-m3, /qwen3-embedding, /embeddinggemma, /nomic-embed-text (geraadpleegd op 29-11-2026)
- Hugging Face, officiële modelkaarten en licenties, https://huggingface.co/api/models/<maker>/<model> (geraadpleegd op 29-11-2026)
- Hugging Face Accelerate, geheugenschatting, https://raw.githubusercontent.com/huggingface/accelerate/main/docs/source/usage_guides/model_size_estimator.md (geraadpleegd op 29-11-2026)
