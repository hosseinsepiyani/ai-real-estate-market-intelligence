# 🏡 AI Real Estate Market Intelligence

> An AI-powered market intelligence workflow built with n8n that collects real estate data from multiple trusted sources, analyzes market trends using AI, and automatically delivers actionable market reports.

---

# 💡 Why This Project?

The real estate market changes every day, making it difficult for agents, investors, and professionals to keep up with multiple news sources and economic indicators.

This workflow automates the entire process by gathering data from several trusted sources, combining everything into a single pipeline, generating AI-powered market insights, and delivering a structured report automatically.

Instead of manually checking multiple websites every morning, users receive one concise, intelligent market briefing.

---

# ✨ Features

📊 Collects market data from multiple trusted sources

🏠 Realtor.com Market Data

📈 Redfin Housing Market Trends

🏛 FRED Economic Indicators

🏢 U.S. Census Housing Data

📰 HousingWire Industry News

🔄 Merges and normalizes data from different sources

🤖 Generates AI-powered market analysis using OpenAI

📢 Automatically publishes structured reports to Slack

⚡ Fully automated with n8n

🛠 Modular and easy to extend

---

# 📊 Data Sources

- Realtor.com
- Redfin
- Federal Reserve Economic Data (FRED)
- U.S. Census Bureau
- HousingWire

These sources provide a combination of housing market trends, economic indicators, demographic data, and industry news to generate a comprehensive daily market report.

---

# 📂 Use Cases

This workflow can be used for:

🏠 Real Estate Agencies

📈 Market Research

💰 Property Investors

👨‍💼 Brokers & Agents

🏢 Real Estate Companies

📊 Daily Market Monitoring

---

# 🚨 Error Handling & Reliability

Reliability is an important part of any production workflow.

This project includes a  error-handling workflow that automatically captures unexpected failures and sends instant notifications through Telegram, allowing issues to be identified and reviewed as quickly as possible.

The goal is to ensure the automation remains reliable, transparent, and easy to monitor.

---

# 🛠 Built With

- n8n
- OpenAI
- Slack
- Realtor API
- Redfin
- FRED API
- U.S. Census API
- HousingWire

---

# 📸 Workflow Preview

![Workflow](docs/images/market-intelligence-workflow.png)

---

## AI Daily Market Report

![Daily Market Report 1](docs/images/daily-market-report-overview1.png)

![Daily Market Report 2](docs/images/daily-market-report-overview2.png)

![Daily Market Report 3](docs/images/daily-market-report-overview3.png)


![Daily Market Report 4](docs/images/daily-market-report-overview4.png)

---

## Error Handling Workflow

![Error Handling Workflow](docs/images/workflow-error-handling.png)

---

## Telegram Error Notification

![Telegram Error Notification](docs/images/error-notification-telegram.png)

---

# 🔄 Workflow Architecture

```text

                         Schedule Trigger
                               │
                               ▼
                    Prepare Request Parameters
                               │
      ┌───────────────┬───────────────┬───────────────┬───────────────┬───────────────┐
      ▼               ▼               ▼               ▼               ▼
  Realtor.com      Redfin         FRED API      U.S. Census     HousingWire
      │               │               │               │               │
      └───────────────┴───────────────┴───────────────┴───────────────┘
                               │
                               ▼
                     Normalize Source Data
                               │
                               ▼
                        Merge All Sources
                               │
                               ▼
                     AI Market Intelligence
                               │
                               ▼
                    Generate Daily Report
                               │
                               ▼
                     Publish Report to Slack
```

# 👨‍💻 Author

**Hossein Sepiyani**

LinkedIn:
https://linkedin.com/in/hosseinsepiyani

---

⭐ If you found this project useful, consider giving it a Star.
