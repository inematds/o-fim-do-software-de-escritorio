# The End of Office Software

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

[![The End of Office Software](guia/assets/banner-en.jpg)](https://inematds.github.io/o-fim-do-software-de-escritorio/guia/en/)

## What It Is

The End of Office Software is Nei Maldaner’s vision for working with artificial intelligence based on business goals. It is for professionals, managers, and business owners who spend time preparing materials, filling out systems, and repeating information. The guide shows how to move from this preparatory work to a process of decision-making and supervised execution. You’ll find examples, a transition plan, and a free kit for testing a process with fictional data. To get started, simply read the guide and choose a task you know well.

## Free Guide and Kit

Read the **[complete guide](https://inematds.github.io/o-fim-do-software-de-escritorio/guia/en/)** and download the **[kit](https://inematds.github.io/o-fim-do-software-de-escritorio/kit-inteligencia-operacional.zip)**.

- [Nei Maldaner’s original vision](docs/visao-original.md) (in Portuguese).
- [Request by outcome, example, and expected response](kit/en/pedido-por-resultado.md).
- [Process map](kit/en/mapa-do-processo.md).
- [Time and quality measurement](kit/en/medir-antes-depois.md).
- [Decision and follow-up record](kit/en/decisao-e-acompanhamento.md).

## Run the Optional Example

Requires Python 3.9+. Extract the ZIP and open a terminal in the folder containing kit, or run this from the root of this repository:

```bash
python3 kit/conferir_exemplo.py
```

Windows: `py -3 kit/conferir_exemplo.py`. Without Python, follow the manual verification steps in the guide.

Expected: C001 (76 days) and C004 (46 days), duplicate C004, and missing date C003. Zero messages sent. **Deterministic checker, with no AI or network.** To use AI, copy the request and attach the CSV in a conversation with a tool you already use. No business productivity gains have been measured.

## How much it costs

The guide and the kit are free, and the checker runs on your computer at no cost. To test with AI, you paste the kit's request into the AI chat you already use. The kit doesn't charge for use, but your plan's limit applies. If you're going to subscribe to one, check the price on the official website.

- **🧠 AI:** Reads the request and the fictional spreadsheet, points out flaws in the data, and suggests the next action. Each conversation uses up your plan's limit.
- **⚙️ Software, no AI:** The Python checker calculates the list using a fixed rule, with no AI and no internet. You can also check it by hand.

## What’s in the kit

This kit helps you redesign a work process starting from the result, with templates to fill out, a ready-made prompt for the AI, and a test with fictional data. Here’s what you get:

**Templates for redesigning the work**

- **[Result-based prompt](kit/en/pedido-por-resultado.md)**: provides ready-made text for the AI to separate facts from assumptions, propose the next step, and wait for your decision.
- **[Process map](kit/en/mapa-do-processo.md)**: organizes who receives the result, the sources, what the AI prepares, and what depends on a person.
- **[Transition map](kit/en/migrar-por-resultado.md)**: guides the change in four parts, from the current work to the person's new role, and includes a prompt for the AI.
- **[Rules and exceptions](kit/en/regras-e-excecoes.md)**: records what the AI can do, the limits, and when to call in a person, with an inventory example.
- **[New roles](kit/en/novas-funcoes.md)**: compares five of today's tasks with new ways of working and includes questions to help you plan your own change.
- **[Decision record](kit/en/decisao-e-acompanhamento.md)**: brings together verified facts, alternatives, decision, owner, deadline, and result in a form to fill out.
- **[Before-and-after spreadsheet](kit/medir-antes-depois.csv)**: offers empty columns for you to note minutes per step, errors, and quality for each case.

**For testing and using in other languages**

- **[Fictional customer records](kit/clientes-ficticios.csv)**: simulates a small customer list, with one duplicate customer and one missing date, so you can test the prompt in the AI.
- **[Example checker](kit/conferir_exemplo.py)**: lists customers with no contact for more than 30 days and flags errors in the records, using fixed rules and no AI. Requires Python 3.9 or newer.
- **[Templates in English](kit/en)**: provides the prompt and the forms in English, with an explanation of each column in the measurement spreadsheet.
- **[Templates in Spanish](kit/es)**: provides the prompt and the forms in Spanish, with the measurement spreadsheet and an explanation of the columns.

## Video

🎬 [Watch the video](https://inematds.github.io/o-fim-do-software-de-escritorio/videos/) — Video with Portuguese voice and subtitles.

## Authorship and Sources

Thesis by Nei Maldaner; open educational content. Business failures and team reductions are scenarios, not guaranteed predictions. [ILO (2025)](https://www.ilo.org/publications/generative-ai-and-jobs-refined-global-index-occupational-exposure) · [Microsoft Work IQ](https://www.microsoft.com/en-us/copilot/features/work-iq).

## Maintenance

The PT content is in docs/guia-completo.md (in Portuguese). `python3 scripts/gerar_guia.py` uses the preserved INEMA template and requires the Python markdown package. Translations: inema-traduz via subscription. Generating the guide replaces the PT HTML; preserve any video embed that has already been published. Publication via git/GitHub Pages.

## Shift to a new role

The kit includes a [migration map](kit/en/migrar-por-resultado.md), [rules and exceptions](kit/en/regras-e-excecoes.md), and [new roles and responsibilities](kit/en/novas-funcoes.md). These are planning and testing templates, with no automatic implementation.
