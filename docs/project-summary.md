# Wealth Management Idea Engine - Project Summary
## For continuing development in new Claude chats

### What This Project Is
An AI-powered decision-support tool for wealth management firms. It ingests market signals (competitor product launches, macro data, fund flows), generates new investment product ideas using an LLM, organizes them into thematic hierarchies, and scores them on a Desirability-Viability-Feasibility (DVF) framework.

Built as a Deloitte-sponsored MSBA capstone at CMU Tepper, Spring 2026.

### Architecture
- **Frontend**: Streamlit (Python), deployed on AWS EC2 (Ubuntu)
- **LLM**: Claude Haiku 4.5 via AWS Bedrock (`us.anthropic.claude-haiku-4-5-20251001-v1:0`)
- **Region**: us-east-2 (Ohio)
- **Two LLM calls per generation**:
  1. Idea generation: full market context (~14K chars) + user scenario -> 5 product ideas with DVF scores (max_tokens: 6000)
  2. Hierarchy generation: idea summaries -> thematic grouping into 3-5 themes with sub-categories (max_tokens: 2000)
- **Pre-built fallback**: Two static scenarios (13 ideas total) with pre-generated hierarchies and feedback loop data, stored as JSON files
- **IaC**: CloudFormation template generated via AWS IaC Generator

### Key Files
- `app.py` - Main Streamlit app. Modes: Pre-built Scenarios, Live Generation. Views: Ranked List, Thematic Hierarchy. Includes Bedrock integration, DVF weight sliders, feedback loop panels.
- `context_assembler.py` - Reads `competitor_tracker_merged.csv` and macro summary, formats into structured LLM prompt context.
- `idea_engine_scenarios.json` - Pre-built scenarios (S1: Alternatives Democratization, S2: Aging Affluent & Retirement Income). 13 ideas total.
- `hierarchy_and_feedback.json` - Thematic hierarchy for both scenarios (4 themes each) + deep-dive feedback for 3 ideas (S1-001, S1-003, S2-001) with variations, segment adaptations, and implementation plans.
- `competitor_tracker_merged.csv` - 49 real product launches across 10 wirehouses (Sep 2024 - Mar 2026).
- `market_context.txt` - Assembled prompt context (~14K chars): competitor summary + trend synthesis + macro/fund flow data.
- `cloudformation.yaml` - AWS IaC template.

### Research Foundation
Yang, Y., Mohanty, V., Martelaro, N., Kittur, A., Chen, Y.-Y., & Hong, M. K. (2025). "From Overload to Insight: Scaffolding Creative Ideation through Structuring Inspiration." arXiv:2504.15482. CMU Human-Computer Interaction Institute.

Key concepts applied:
1. **Hierarchical organization** (mechanism trees): AI-generated ideas organized into thematic hierarchy via second LLM call, enabling exploration at different abstraction levels
2. **Interactive feedback loop** (analogical cues): Users drill into promising ideas with variations, segment adaptations, and implementation deep dives

### Known Issues / Limitations
- **Token truncation**: Haiku 4.5 sometimes cuts off JSON mid-response. A salvage function (`rfind("},")`) recovers complete ideas from partial responses.
- **Hierarchy inconsistency**: Live-generated hierarchies vary in quality. Short or vague prompts produce less coherent thematic groupings.
- **AWS credentials**: Session tokens expire. Need to regenerate access keys or resolve IAM role marketplace permissions with AWS admin.
- **Streamlit icon rendering**: Material Symbols font doesn't load properly. CSS fix in app.py uses border-triangle replacements targeting `[data-testid="stIconMaterial"]`.
- **Bedrock timeout**: Default boto3 timeout is too short. Client configured with `read_timeout=120`.

### What Was Not Built (Potential Future Work)
- **Data-grounded DVF scoring**: Currently DVF scores are LLM-generated opinions. Could derive partial scores from actual data (e.g., Desirability from fund flow inflows, Feasibility from # of competitor launches proving the concept).
- **Client segmentation layer**: Faculty-provided consumer dataset (3,000 records, 3 wealth tiers: Mass Market, Mass Affluent, Affluent Plus, 49 shared features) was assessed but not integrated. Could cluster into investor personas that adjust recommendations.
- **Automated data ingestion**: Competitor tracking is manual. Could automate via SEC EDGAR API, PitchBook API, financial news feeds.
- **On-demand feedback loop**: Currently pre-generated for 3 ideas. Live version would trigger a third LLM call when user clicks "Explore further."
- **More robust hierarchy**: Could generate larger idea sets (30-50) and use more sophisticated clustering before the hierarchy call.

### GitHub
https://github.com/brendanseven/Wealth-Management-Idea-Engine-Deloitte-Capstone-

### Tech Stack Summary
Python, Streamlit, AWS (EC2, Bedrock, IAM, CloudFormation), Anthropic Claude (Haiku 4.5), boto3, pandas, Git

### Contact
Brendan Bourges-Sevenier, MSBA 2026, bbourges@andrew.cmu.edu
