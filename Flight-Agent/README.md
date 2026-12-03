# Flight Agent

Flight Agent is an AI-powered flight search assistant that helps users compare cash fares and award flights redeemed with points or miles. It provides a Streamlit chat interface and uses Google Gemini through LangGraph to choose and run the appropriate flight search tools.

## Features

- Searches round-trip and one-way cash flights through Google Flights via SerpApi
- Searches award availability across loyalty programs through the seats.aero Partner API
- Handles round-trip award searches as two one-way searches (outbound and return)
- Calculates cents per point (CPP) for comparable cash and award itineraries
- Recommends cash or points based on redemption value, itinerary quality, and user preferences
- Keeps conversation state by Streamlit session and LangGraph thread ID
- Includes a debug expander showing tool calls and raw tool results

## Architecture

```text
User
  |
  v
Streamlit Chat UI (app/streamlit.py)
  |
  v
LangGraph workflow (src/agents/flight_agent.py)
  |                         |
  | agent node              | tool node
  | Google Gemini           | LangChain tools
  v                         v
System instructions ----> Cash / Award / CPP tools
                                  |
                                  +--> SerpApi / Google Flights
                                  +--> seats.aero Partner API
                                  +--> Local CPP calculation
```

### 1. Chat UI

`app/streamlit.py` owns the presentation and conversation state:

- Creates a Streamlit chat interface.
- Generates a unique LangGraph thread ID for each conversation.
- Stores UI message history in `st.session_state`.
- Runs the LangGraph workflow for every user prompt.
- Optionally displays tool calls, tool status, and tool output in a debug expander.
- Supports starting a new conversation with a new thread ID.

### 2. Agent workflow

`src/agents/flight_agent.py` creates a LangGraph state graph:

1. `START` sends the state to the `agent` node.
2. The agent combines the system instructions with the conversation messages.
3. Gemini decides whether to answer directly or call one or more tools.
4. `ToolNode` executes requested tools.
5. Tool results return to the agent node.
6. The agent produces a final response or decides whether another tool call is needed.

The graph uses `InMemorySaver` by default, so conversation memory is available while the Streamlit process is running.

```text
START -> agent -> tools_condition -> tool(s) -> agent -> END
```

### 3. System instructions

`prompts/flight_agent_prompt.py` defines the agent's flight-search behavior:

- Which tool to use for a request
- How to interpret one-way and round-trip searches
- How to normalize airports and dates
- How to search both directions for round-trip awards
- How to combine outbound and return award points and taxes
- How to format Markdown tables and recommendations
- When to ask for missing information instead of guessing

### 4. Tools

| Tool | Purpose | External service |
|---|---|---|
| `search_cash_flights` | Searches cash fares, durations, stops, airlines, and passenger counts | SerpApi Google Flights |
| `search_awards_flights` | Searches award mileage and taxes across cabin classes | seats.aero Partner API |
| `compare_cash_vs_points` | Calculates redemption value and cash-versus-points recommendation | Local calculation |

## Flight Search Flow

### Cash flights

`search_cash_flights` validates the request, then calls SerpApi Google Flights.

- Origin and destination must be supplied.
- `flight_type=1` represents a round trip.
- `flight_type=2` represents a one-way flight.
- Departure and optional return dates use `YYYY-MM-DD`.
- Adult passenger counts must be between 1 and 9.
- A one-way search must not include a return date.

### Award flights

`search_awards_flights` validates the IATA airport lists and date window, then queries seats.aero.

- `origin` and `destination` accept lists of IATA codes.
- `depart_date_start` and `depart_date_end` define the search window.
- The API returns up to 100 options ordered by lowest mileage cost.
- The tool extracts points and taxes for economy, premium economy, business, and first class.
- Award taxes are converted from cents to currency units in the normalized response.

For a round trip, the prompt instructs the agent to make one award search for the outbound direction and one for the return direction.

### Cash versus points

The CPP calculation uses:

```text
CPP = ((cash price - award taxes) / points required) * 100
```

The tool returns:

- CPP in cents per point
- A qualitative redemption tier
- A cash-versus-points recommendation
- A break-even cash price

A configurable threshold defaults to 1.5 CPP:

| CPP range | Classification |
|---|---|
| 3.0 or higher | Exceptional |
| 2.0–2.99 | Excellent |
| 1.5–1.99 | Good |
| 1.0–1.49 | Fair |
| Below 1.0 | Poor |

Only comparable itineraries and cabins should be compared. For round trips, outbound and return award points and taxes should be combined before calling this tool.

## Project Structure

```text
Flight-Agent/
├── app/
│   └── streamlit.py             # Streamlit user interface
├── notebooks/                   # API and workflow experiments
├── prompts/
│   └── flight_agent_prompt.py   # Agent system instructions
├── src/
│   ├── agents/
│   │   └── flight_agent.py      # LangGraph workflow and Gemini model
│   ├── core/
│   │   ├── exceptions.py        # Custom exception classes
│   │   ├── logger.py            # Logging configuration
│   │   └── validators.py        # Date, airport, and passenger validation
│   └── tools/
│       ├── awards_search_tool.py
│       ├── search_cash_flights.py
│       └── cents_per_points.py
└── test/
    └── workflow_test.ipynb      # Workflow examples and test output
```

## Setup

### 1. Create and activate a virtual environment

From the project root:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

### 2. Install dependencies

The project currently has no dependency manifest, so install the direct runtime packages:

```powershell
python -m pip install python-dotenv langchain-google-genai langchain-core langgraph google-search-results serpapi requests streamlit
```

Other packages required by SerpApi or the LangChain ecosystem may also be installed by these dependencies.

### 3. Configure API keys

Place credentials in `resources/.env`:

```dotenv
GOOGLE_API_KEY=your_google_api_key
SEATS_AERO_API_KEY=your_seats_aero_api_key
SERP_API_KEY=your_serpapi_api_key
```

The award and cash tools load `resources/.env`. The agent implementation separately loads `.env` from the process working directory. Run the app from the project root so both paths resolve consistently.

> **Security:** Never commit real API keys. If credentials have already been committed or shared, revoke and rotate them immediately.

## Run the application

From the project root:

```powershell
streamlit run app/streamlit.py
```

Open the local URL printed by Streamlit. Example prompts:

```text
Find a one-way cash flight from JFK to LHR on 2027-06-15 for 1 adult.
```

```text
Find round-trip award flights from CLT to PRG, departing 2027-06-15
and returning 2027-06-22.
```

```text
Compare cash and award options from JFK to Prague for 1 adult.
```

## Debugging

Enable **Debug Mode** in the Streamlit sidebar to inspect:

- Agent and tool message types
- Gemini tool calls and arguments
- Tool status
- Tool result content
- Exceptions raised by the UI workflow

The workflow notebook in `test/workflow_test.ipynb` also demonstrates direct invocation with `InMemorySaver` and a fixed thread ID.

## Validation and error behavior

- Invalid airport codes, dates, date ranges, and passenger counts are handled through `ValidationError`.
- Cash search errors return a structured validation or flight-search error message.
- Award search errors distinguish validation errors, API request failures, and invalid API responses.
- Missing required trip details should be asked for rather than invented.
- No availability and API/tool failure are treated as separate outcomes.

## Current limitations

- LangGraph memory is in-memory and resets when the Streamlit process restarts.
- Award searches operate on available data and may not reflect seats available by the time a booking is made.
- Cash fares, award availability, and taxes can change after a search.
- The Gemini model name and API behavior should be verified against the installed Google package version.
- The environment has no visible dependency manifest or automated test suite; notebooks are the primary examples.
- The `resources/.env` file must not be committed or shared because it contains secrets.
