<h1 align="center">Leo Elstin</h1>
 
<p align="center">
  <b>Mobile engineer turned agentic AI engineer.</b><br/>
  10 years shipping Flutter and native Android apps. Now building AI agents that plan, write and test mobile code.
</p>
<p align="center">
  <a href="https://www.linkedin.com/in/leoelstin/"><img src="https://img.shields.io/badge/LinkedIn-leoelstin-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://pub.dev/publishers/leyo.dev/packages"><img src="https://img.shields.io/badge/pub.dev-packages-0175C2?style=flat&logo=dart&logoColor=white" alt="pub.dev"/></a>
  <img src="https://img.shields.io/badge/based%20in-Chennai%2C%20India-555?style=flat" alt="Chennai, India"/>
</p>
 
### What I do
 
- **Architect mobile apps from zero to production.** Offline-first data, sync, modular architecture, CI/CD.
- **Build agentic AI systems.** LLM tool use, multi-step agents, and coding agents wired into real dev workflows.
- **Lead small teams.** I currently lead 4–5 engineers and still write a lot of the code.
### Building now
 
#### [AppFast Studio](https://github.com/getappfast/appfast-studio) &nbsp;![Swift](https://img.shields.io/badge/SwiftUI-F05138?style=flat&logo=swift&logoColor=white) ![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat&logo=flutter&logoColor=white) ![Claude Code](https://img.shields.io/badge/Claude%20Code-D97757?style=flat&logo=anthropic&logoColor=white)
 
An open-source macOS app for building Flutter apps with a coding agent, as an alternative to FlutterFlow and Dreamflow. Your project, a live iOS Simulator and an agent chat sit in one window: ask for a change, watch it hot-reload, undo it if you don't like it. It runs the Claude Code you already pay for.
 
- The simulator streams inside the app, in a real device frame. The agent taps, swipes and screenshots it to check its own work.
- Every agent change is a checkpoint you can undo. **Point at…** lets you tap a widget in the running app to show the agent what you mean.
- Planning chat that turns an idea into milestones, an App Flow map drawn from your routes, and a Design canvas that applies themes back to code.
<a href="https://github.com/getappfast/appfast-studio"><img src="https://raw.githubusercontent.com/getappfast/appfast-studio/main/docs/images/appfast-studio.png" alt="AppFast Studio: project sidebar, live iPhone simulator and agent chat in one window" width="720"/></a>
 
#### [Elstin](https://github.com/elstinhq/elstin) &nbsp;![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat&logo=langchain&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white) ![OpenAI SDK](https://img.shields.io/badge/OpenAI%20SDK-412991?style=flat&logo=openai&logoColor=white) ![OpenRouter](https://img.shields.io/badge/OpenRouter-6566F1?style=flat)
 
Turns a Jira epic (or a set of GitHub Issues) into a pull request, running locally in one process with its state in one SQLite file.
 
- For each story, a planner agent reads the code and proposes a plan. You approve it, a dev agent writes the code in its own git worktree, then checks and a verifier agent review the result.
- A deterministic reconciler decides what runs next, not the agents. Independent stories run in parallel, and a project can span several repos.
- Human gates throughout. A PO agent drafts epics and stories from code, Confluence and Jira, and an Epic QA pass runs the full test suite on the epic branch.
- Runs as a Mac app, from source or in Docker. Works with any OpenAI-compatible endpoint, and ships its own Jira and GitHub MCP servers.
#### [FitPal](https://apps.apple.com/us/app/ai-calorie-tracker-fitpal/id6746667443) &nbsp;![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat&logo=flutter&logoColor=white) ![SwiftUI](https://img.shields.io/badge/SwiftUI-F05138?style=flat&logo=swift&logoColor=white) ![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat&logo=googlegemini&logoColor=white) ![On-device LLM](https://img.shields.io/badge/On--device%20LLM-34A853?style=flat) ![RAG](https://img.shields.io/badge/RAG-FF6F00?style=flat)
 
An AI calorie and macro tracker, live on the App Store. Snap a photo of a meal, or just say or type what you ate ("2 idlis and chutney"), and it logs the calories and macros.
 
- AI nutrition coach with daily and weekly progress summaries.
- Calorie and macro targets that adapt to your goal (weight loss, muscle gain) and diet (vegetarian, vegan, keto).
- Meal and snack reminders, and progress tracking over time.
<p>
  <img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource221/v4/51/eb/94/51eb94a9-3d76-41b6-0e34-00cb06bc7f10/iPhone_16_Pro_-_7__U00281_U0029.png/300x650bb.jpg" alt="FitPal: AI food suggestions" width="150"/>
  <img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource221/v4/f8/b9/69/f8b9698a-1fcc-684b-4b4a-d02ad087dbe5/iPhone_16_Pro_-_9__U00281_U0029.png/300x650bb.jpg" alt="FitPal: Progress tracking" width="150"/>
  <img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource211/v4/03/54/f3/0354f37e-0ca3-20cf-ad01-5e49422312e1/iPhone_16_Pro_-_4__U00281_U0029.png/300x650bb.jpg" alt="FitPal: Log a meal by photo or text" width="150"/>
  <img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource221/v4/89/64/7c/89647c36-d5c4-9f9d-1284-0c043e6594e0/iPhone_16_Pro_-_3.png/300x650bb.jpg" alt="FitPal: Smart macro insights" width="150"/>
  <img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource211/v4/9d/d8/37/9dd837cb-1292-8b49-85cf-62cf804dedae/iPhone_16_Pro_-_2__U00281_U0029.png/300x650bb.jpg" alt="FitPal: AI nutrition coach" width="150"/>
</p>
<a href="https://apps.apple.com/us/app/ai-calorie-tracker-fitpal/id6746667443"><img src="https://img.shields.io/badge/Download%20on%20the-App%20Store-000000?style=for-the-badge&logo=apple&logoColor=white" alt="Download FitPal on the App Store"/></a>
 
### Open source
 
| Repo | |
|---|---|
| [**fancy_bar**](https://github.com/leo-elstin/fancy_bar) <br/> ![pub](https://img.shields.io/pub/v/fancy_bar?label=pub) ![likes](https://img.shields.io/pub/likes/fancy_bar) | Animated bottom navigation bar for Flutter. |
| [**chat_gpt_api**](https://github.com/leo-elstin/chat_gpt) <br/> ![pub](https://img.shields.io/pub/v/chat_gpt_api?label=pub) ![likes](https://img.shields.io/pub/likes/chat_gpt_api) | Dart SDK for the OpenAI APIs (completions, chat, image generation), published in early 2023. |
| [**tg_case_study**](https://github.com/leo-elstin/tg_case_study) | Retail pricing platform for 3,000 stores. C4 architecture docs, a Spring Boot 4 / Java 25 API, a React + TypeScript UI and Docker Compose. |
| [**Flutter-UI-Kits**](https://github.com/leo-elstin/Flutter-UI-Kits) | UI experiments and animations, coded entirely in Flutter. |
 
### Stack
 
**Mobile** &nbsp;
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat&logo=dart&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)
![Swift](https://img.shields.io/badge/Swift%20%2F%20SwiftUI-F05138?style=flat&logo=swift&logoColor=white)
 
**AI** &nbsp;
![AI](https://img.shields.io/badge/AI-FF6F00?style=flat)
![LLM](https://img.shields.io/badge/LLM-8A2BE2?style=flat)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat&logo=googlegemini&logoColor=white)
![On-device LLM](https://img.shields.io/badge/On--device%20LLM-34A853?style=flat)
![RAG](https://img.shields.io/badge/RAG-FF6F00?style=flat)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat&logo=anthropic&logoColor=white)
![OpenAI SDK](https://img.shields.io/badge/OpenAI%20SDK-412991?style=flat&logo=openai&logoColor=white)
![OpenRouter](https://img.shields.io/badge/OpenRouter-6566F1?style=flat)
![MCP](https://img.shields.io/badge/MCP-000000?style=flat)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat&logo=langchain&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
 
**Backend & cloud** &nbsp;
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat&logo=springboot&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?style=flat&logo=firebase&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat&logo=googlecloud&logoColor=white)
 
---
 
<p align="center"><sub>Building mobile apps since 2014 · I used to write about Flutter at <a href="https://letsflutter.in">letsflutter.in</a></sub></p>
 
