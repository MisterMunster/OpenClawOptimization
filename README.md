# OpenClaw Cost Optimization Guide

A comprehensive guide to optimizing OpenClaw for minimal API costs while maintaining full functionality.

## 📊 Optimization Overview

This repo documents all the steps to keep OpenClaw running under **$100/month** via a hybrid approach: local Ollama for free inference + Anthropic Claude for intelligent tasks.

### Target Setup
- **VPS:** 2 CPU, 8GB RAM, 100GB disk (Hostinger)
- **Models:** 
  - Primary: `claude-haiku-4-5` (API)
  - Heartbeat/free tasks: `llama3.2:3b` (local Ollama)
- **Monthly cost target:** <$100

---

## 🎯 Optimization Strategies

### 1. **Heartbeat Model → Local Ollama** ✅
Use free local inference for periodic checks instead of API calls.

**Config:**
```json
{
  "agents": {
    "defaults": {
      "heartbeat": {
        "model": "ollama/llama3.2:3b"
      }
    }
  }
}
```

**Impact:** Saves ~$5-10/month by eliminating heartbeat API calls.

---

### 2. **Context Token Limits**
Cap maximum tokens per session to prevent runaway costs.

**Config:**
```json
{
  "agents": {
    "defaults": {
      "contextTokens": 50000
    }
  }
}
```

**Strategy:** When context hits the limit, the oldest messages are pruned automatically.

**Cost Benefit:** Prevents accidentally sending 100k+ token conversations to the API.

---

### 3. **Context Pruning (Cache-TTL Mode)**
Automatically shed old messages after a time period to keep sessions lean.

**Config:**
```json
{
  "agents": {
    "defaults": {
      "contextPruning": {
        "mode": "cache-ttl",
        "ttl": "4h",
        "keepLastAssistants": 5,
        "softTrimRatio": 0.75,
        "hardClearRatio": 0.9
      }
    }
  }
}
```

**How it works:**
- **TTL (4h):** Messages older than 4 hours are candidates for pruning
- **Soft trim (75%):** When hitting 75% of context limit, remove old messages
- **Hard clear (90%):** At 90%, aggressively clear to keep under budget
- **Keep last 5:** Always preserve the last 5 assistant responses

**Cost Benefit:** Keeps context size small without losing recent conversation history.

---

### 4. **Message Debouncing**
Batch incoming messages to reduce session resets and API calls.

**Config:**
```json
{
  "messages": {
    "inbound": {
      "debounceMs": 3000,
      "byChannel": {
        "whatsapp": 3000
      }
    }
  }
}
```

**How it works:**
- Messages arriving within 3 seconds are batched together
- Reduces redundant context loading and API calls

**Cost Benefit:** ~10-15% fewer API calls for rapid-fire messages.

---

### 5. **Rate Limiting (Attempted)**
Protect against message floods and queue overflow.

**Proposed config:**
```json
{
  "gateway": {
    "rateLimit": {
      "enabled": true,
      "requests": 50,
      "window": 60000,
      "queueOverflow": "drop"
    }
  }
}
```

**Status:** Not yet supported in OpenClaw 2026.2.12 (may be future feature).

**Goal:** Drop excess messages if >50 arrive per minute to avoid accidental API spam.

---

## 📈 Current Setup Status

**Version:** OpenClaw 2026.2.12

### Active Optimizations
✅ Heartbeat model: `ollama/llama3.2:3b` (zero cost)  
✅ Context limit: 50,000 tokens (hard cap)  
✅ Pruning: Cache-TTL with 4h TTL  
✅ Message debounce: 3000ms (WhatsApp)  
❓ Rate limiting: Not yet available

### Token Usage (Current Session)
- Direct session: ~16k tokens
- Main session: 50k tokens (at capacity)
- Heartbeat: Running on local Ollama (no API cost)

---

## 🔧 How to Apply This Config

### Step 1: Update `openclaw.json`

Copy the relevant config blocks from this repo's `config/` directory into your `/root/.openclaw/openclaw.json`:

```bash
# Backup your current config
cp /root/.openclaw/openclaw.json /root/.openclaw/openclaw.json.backup

# Merge optimized config (use your preferred merge method)
# Then restart OpenClaw
openclaw gateway restart
```

### Step 2: Monitor Token Usage

```bash
# Check session status
openclaw sessions list

# View detailed stats
openclaw status --verbose
```

### Step 3: Adjust if Needed

If you're still hitting token limits:
- Lower `contextTokens` from 50k → 35-40k
- Tighten `ttl` from 4h → 2h or 1h
- Increase `softTrimRatio` from 0.75 → 0.70

---

## 💰 Expected Monthly Costs

### Baseline (No Optimization)
- All tasks on Claude Haiku: ~$15-25/month
- Inefficient context management: add $10-20/month
- Uncontrolled message debouncing: add $5-10/month
- **Total unoptimized: $30-55/month**

### With Optimization
- Heartbeat on Ollama: $0 (was $5-10)
- Context pruning + token limits: -$10-15 (prevents waste)
- Message debouncing: -$5-10 (fewer redundant calls)
- **Total optimized: $5-20/month** ✅

---

## 📚 References

- [OpenClaw Docs](https://docs.openclaw.ai)
- [OpenClaw GitHub](https://github.com/openclaw/openclaw)
- [Anthropic API Pricing](https://www.anthropic.com/pricing)
- [Ollama](https://ollama.ai)

---

## 🚀 Future Optimizations

- [ ] Test `softTrimRatio` at 0.70 (more aggressive pruning)
- [ ] Implement context compaction for long sessions
- [ ] Use local Ollama for more task types (summaries, routing)
- [ ] Set up cron jobs for cost audits
- [ ] Cache frequently-used prompts

---

**Last Updated:** February 14, 2026  
**Maintained by:** MisterMunster  
**Questions?** Check the config/ directory for example configurations.
