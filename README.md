# 🛒 VisionCart

**AI-Powered Visual Shopping Intelligence**

Turn anything you discover in video into something you can buy.

VisionCart is an AI-powered visual shopping architecture designed to bridge the gap between digital content and e-commerce. By combining computer vision, vector search, and automated price comparison, VisionCart transforms passive video watching into an active shopping experience.

---

## 🚀 Core Concept

> **"Shazam, but for products inside videos—operating entirely in the background."**

Instead of manual searching or asking what an item is, VisionCart's AI **automatically and passively detects** products on the screen in real-time as you watch, instantly matching them with the best online deals and affiliate links.

### **The VisionCart Workflow**
$$\text{Video Stream} \longrightarrow \text{Automated Frame Extraction} \longrightarrow \text{AI Object Detection} \longrightarrow \text{Instant Product Matching} \longrightarrow \text{Price Comparison} \longrightarrow \text{Seamless Buy}$$

---

## 🏗️ System Architecture

```text
┌─────────────────────────────────────────────┐
│ USER (Browser Extension / Interface)        │
└──────────────────────┬──────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────┐
│ API GATEWAY (FastAPI / Python)              │
└──────────────────────┬──────────────────────┘
                       │
         ┌─────────────┼─────────────┐
         ▼             ▼             ▼
    [Video AI]    [Product DB]  [Authentication]
         │
         ▼
┌─────────────────────────────────────────────┐
│ COMPUTER VISION & AI PIPELINE               │
│ • OpenCV / YOLO / OCR / CLIP Embeddings     │
└──────────────────────┬──────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────┐
│ PRODUCT & COMMERCE ENGINES                  │
│ • Vector Search (pgvector)                  │
│ • Retailer APIs & Affiliate Networks        │
└─────────────────────────────────────────────┘
