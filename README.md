# Uncle_ChatBot 🧓

A Thai tourism chatbot ("ลุงพาเที่ยว") that recommends local products, activities, and places. It uses a lightweight **RAG pipeline**: it retrieves relevant data first, then asks Gemini to answer **only from that data**, keeping token usage low.

## Features

- **Lightweight RAG:** fuzzy search with Fuse.js over CSV data, with the top 3 results injected into the Gemini prompt
- **LLM-free FAQ layer:** common questions are answered straight from `faq.csv` without calling the LLM, so they cost no tokens
- **Intent routing:** regex-based intent detection (product / activity / place / recommend / buy / chat)
- **Grounded answers:** prompt rules stop the bot from making things up. If the data has no answer, it replies *"ลุงยังไม่มีข้อมูลเรื่องนี้"*
- **Token optimization:** limited chat history per session
- **Rate limiting:** per-session request limit to prevent abuse

## How It Works

```mermaid
flowchart LR
    Q[User question] --> F{FAQ match?}
    F -- Yes --> A1[Return FAQ answer<br/>no tokens used]
    F -- No --> I[Detect intent]
    I --> S[Fuse.js search<br/>products / activities / places]
    S --> C[Build context<br/>top 3 results]
    C --> P[Prompt = persona + rules<br/>+ context + history + question]
    P --> G[Gemini 2.5 Flash]
    G --> A2[Answer]
```

## Tech Stack

| Part | Tech |
|---|---|
| Backend | Node.js, Express |
| LLM | Google Gemini 2.5 Flash (`@google/genai`) |
| Retrieval | Fuse.js (fuzzy search) |
| Data | CSV (`csv-parser`) |
| Frontend | HTML / CSS / JS (`public/`) |

## Project Structure

```
├── app.mjs                  # Express app entry
├── bin/                     # Server startup
├── controllers/             # Request handlers
├── services/
│   ├── dataService.mjs              # Read products / activities / places CSV
│   ├── searchDataService.mjs        # Build searchable data
│   ├── intentSearchContextService.mjs # Intent detection, Fuse search, context builder
│   ├── faqService.mjs               # FAQ matching (no LLM)
│   ├── geminiService.mjs            # Gemini API + prompt template
│   └── sessionService.mjs           # Chat history, rate limit
├── utils/
├── public/                  # Chat UI
└── data/                    # products.csv, activities.csv, places.csv, faq.csv
```

## Getting Started

1. **Clone and install**

   ```bash
   git clone https://github.com/Jibtea/Uncle_ChatBot.git
   cd Uncle_ChatBot
   npm install
   ```

2. **Set your API key.** Create a `.env` file:

   ```env
   GEMINI_API_KEY=your_api_key_here
   ```

3. **Add data.** Put these CSV files in `data/`:

   | File | Key columns |
   |---|---|
   | `products.csv` | `product_id`, `product_name`, `product_price`, `product_note`, `product_highlight`, `product_link` |
   | `activities.csv` | `activity_id`, `activity_name`, `activity_price`, `activity_location`, `activity_description` |
   | `places.csv` | `id`, `name`, `origin`, `link` |
   | `faq.csv` | `question` (separate variants with `\|`), `answer` |

   > ⚠️ **Note:** These columns match the sample dataset used in this project. If your data or database has a different structure, update the column mappings in `services/dataService.mjs`, the search fields in `services/searchDataService.mjs`, and the context format in `buildContext()` (`services/intentSearchContextService.mjs`) to match.

4. **Run**

   ```bash
   npm start
   ```

## Cost

Measured at about **5.4k tokens or $0.0016 (~0.05 THB) per question** with Gemini 2.5 Flash. FAQ answers cost nothing.

## Limitations

- Keyword-based fuzzy search can miss questions with very different wording. Embeddings and a vector DB would handle this better on larger datasets.
- Sessions are stored in memory and reset when the server restarts.
