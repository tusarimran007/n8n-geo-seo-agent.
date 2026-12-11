# 🚀 GEO & AI Visibility Report Agent (n8n + Google Gemini)

An automated AI workflow built with **n8n** and **Google Gemini** that transforms any blog post URL and brand name into a comprehensive **5-section Generative Engine Optimization (GEO), Technical Schema, and AI Search Visibility Report**—delivered directly through an interactive browser form.

---

## ✨ Key Features

- **🖥️ Interactive Web Form UI:** Built-in n8n Form Trigger (`Blog URL` & `Brand Name`) with a clean completion report screen—no external frontend required.
- **🤖 Dual-Stage Gemini AI Pipeline:** Sequential AI processing using Google Gemini models with automated retry handling (`Retry on Fail`) for high reliability.
- **📊 5-Section Comprehensive Audit:**
  1. **GEO-Optimized Content Structure** (Direct Answer Summary & AI Citation-Ready Formatting)
  2. **Restructured Content Framework** (2026 AEO/GEO aligned headings, bullet breakdowns & E-E-A-T signals)
  3. **Technical Schema Markup** (Ready-to-use JSON-LD structured data for AI crawlers)
  4. **Multi-Channel Content Repurposing Plan**
  5. **AI & Search Visibility Report** (Brand citation & zero-click search insights)

---

## 🏗️ Workflow Architecture

```text
<img width="1713" height="875" alt="image" src="https://github.com/user-attachments/assets/a02feec2-e011-4485-8b6d-9c660b624c5e" />

[On Form Submission] 
       │
       ▼
[HTTP Request (Scrape Blog)] ──► [Gemini Model 1 (Content & GEO Analysis)]
                                           │
                                           ▼
[Form Ending (5-Section Report)] ◄── [Gemini Model 2 (Visibility Audit)] ◄── [HTTP Request 1 (Live Search/Brand Check)]
