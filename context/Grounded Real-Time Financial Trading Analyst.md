### Step 1: Environment Setup

First, install the required packages:

```bash
pip install google-adk google-cloud-bigquery pydantic
```

Set up your `.env` file with your Gemini API key:

```env
GOOGLE_GENAI_USE_VERTEXAI=FALSE
GOOGLE_API_KEY=YOUR_GEMINI_API_KEY
```

---

### Step 2: Define the Tools

We will use the built-in `google_search` tool for real-time news grounding. For the historical analysis, we define a custom Python function to query BigQuery (mocked below for demonstration purposes, but easily replaceable with a live client call).

```python
import os
from google.adk.tools import google_search

# Custom tool representing a query to BigQuery
def query_historical_patterns(ticker: str) -> dict:
    """Queries an enterprise database (like BigQuery) to retrieve historical technical 
    patterns, volume indicators, and volatility metrics for a given stock ticker.

    Args:
        ticker (str): The stock ticker symbol (e.g., 'AAPL', 'GOOG').

    Returns:
        dict: A dictionary containing status, technical indicators, and trend analysis.
    """
    print(f"--- Tool: query_historical_patterns called for ticker: {ticker} ---")
    
    # In a production environment, you would initialize the BigQuery client here:
    # from google.cloud import bigquery
    # client = bigquery.Client()
    # query = f"SELECT ... WHERE ticker = '{ticker}'"
    # query_job = client.query(query)
    
    # Simulated response from BigQuery
    ticker_upper = ticker.upper()
    mock_db = {
        "AAPL": {
            "status": "success",
            "30d_moving_average": 182.40,
            "rsi_14": 48.5,
            "historical_trend": "consolidation",
            "volatility": "low"
        },
        "GOOG": {
            "status": "success",
            "30d_moving_average": 171.10,
            "rsi_14": 62.1,
            "historical_trend": "bullish",
            "volatility": "medium"
        }
    }
    
    return mock_db.get(
        ticker_upper, 
        {
            "status": "error", 
            "error_message": f"No historical technical data found in database for ticker '{ticker_upper}'"
        }
    )
```

---

### Step 3: Define Specialized Agents

Each agent has a clear description, distinct responsibilities, and saves its findings directly to the shared session state via `output_key`.

```python
from google.adk.agents import LlmAgent

GEMINI_MODEL = "gemini-2.5-flash"

# Agent 1: Real-time News Researcher
news_researcher = LlmAgent(
    name="NewsResearcher",
    model=GEMINI_MODEL,
    instruction="""You are an AI financial research assistant. 
    Your goal is to gather the latest news, regulatory updates, earnings announcements, 
    and general market sentiment for the provided stock ticker. 
    Use the 'google_search' tool to gather recent information. 
    Summarize major sentiment factors or breaking developments in 2-3 concise bullet points.
    """,
    description="Researches real-time financial news and market sentiment.",
    tools=[google_search],
    output_key="realtime_news_summary"
)

# Agent 2: Quantitative Technical Analyst
technical_analyst = LlmAgent(
    name="TechnicalAnalyst",
    model=GEMINI_MODEL,
    instruction="""You are an AI quantitative technical analyst. 
    Your goal is to analyze historical technical patterns, moving averages, and 
    indicators for the provided stock ticker.
    Use the 'query_historical_patterns' tool to retrieve technical metrics.
    Summarize the key trends, moving averages, and current volatility indicators in 2-3 bullet points.
    """,
    description="Analyzes historical patterns and technical database indicators.",
    tools=[query_historical_patterns],
    output_key="technical_analysis_summary"
)

# Agent 3: Lead Trading Analyst (Synthesizer)
lead_trader = LlmAgent(
    name="LeadTrader",
    model=GEMINI_MODEL,
    instruction="""You are the Lead Financial Trading Analyst. 
    Your task is to synthesize the real-time news sentiment and the historical 
    technical analysis to formulate a structured trading recommendation.

    You must base your analysis strictly on the summaries provided below:

    Real-Time News Summary:
    {realtime_news_summary}

    Technical Database Outlook:
    {technical_analysis_summary}

    Format your output cleanly:
    1. Sentiment Overview
    2. Technical Summary
    3. Actionable Recommendation (Buy, Sell, or Hold) with clear logical justifications.
    
    Strictly avoid introducing external facts or assertions not present in the input summaries.
    """,
    description="Synthesizes real-time news and historical metrics into final trade reports."
)
```

---

### Step 4: Orchestrate with a Sequential Workflow

We combine these specialized agents into a deterministic pipeline where execution flows in order.

```python
from google.adk.agents.sequential_agent import SequentialAgent

# Orchestrator
trading_pipeline = SequentialAgent(
    name="FinancialTradingAnalystPipeline",
    sub_agents=[news_researcher, technical_analyst, lead_trader],
    description="Orchestrates financial news search, database analysis, and trade decision synthesis."
)

# Assign to root_agent for standard entry point
root_agent = trading_pipeline
```

---

### Step 5: Execute the Agent

The runner executes the sequential pipeline asynchronously, utilizing an in-memory session service to preserve the shared variables across turns.

```python
import asyncio
from google.adk.sessions import InMemorySessionService
from google.adk.runners import Runner
from google.genai import types

async def run_pipeline(ticker_query: str):
    # Setup session tracking
    session_service = InMemorySessionService()
    app_name = "trading_assistant"
    user_id = "analyst_user"
    session_id = "session_001"
    
    await session_service.create_session(
        app_name=app_name, 
        user_id=user_id, 
        session_id=session_id
    )
    
    runner = Runner(
        agent=root_agent,
        app_name=app_name,
        session_service=session_service
    )
    
    # Format initial query
    user_message = types.Content(
        role='user', 
        parts=[types.Part(text=f"Analyze current performance and provide a trading decision for: {ticker_query}")]
    )
    
    print(f"\n>>> Query: {ticker_query}")
    
    # Run pipeline and capture intermediate events
    async for event in runner.run_async(user_id=user_id, session_id=session_id, new_message=user_message):
        if event.is_final_response():
            if event.content and event.content.parts:
                print("\n<<< Final Recommendation Response:")
                print(event.content.parts[0].text)
                break

if __name__ == "__main__":
    # Note: Running top-level async code in notebook environments like Jupyter or Google Colab 
    # would require directly calling `await run_pipeline("AAPL")` in a cell.
    try:
        asyncio.run(run_pipeline("AAPL"))
    except Exception as e:
        print(f"Execution error: {e}")
```

### Why this structure fits the ADK paradigm:
1. **Context Isolation & Shared State**: The pipeline passes the same `InvocationContext` across all stages. This allows `news_researcher` and `technical_analyst` to run independently, capture different source data, and securely store results under separate state keys (`realtime_news_summary` and `technical_analysis_summary`) to prevent overlapping histories.
2. **Deterministic Orchestration**: The sequence is strictly managed by code (`SequentialAgent`) rather than an LLM router. This ensures that the technical database and news search are always processed before the decision agent tries to compile the final recommendation, increasing workflow reliability.
