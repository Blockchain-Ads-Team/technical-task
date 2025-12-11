# RTB Bid Management Service - Technical Assessment

Welcome! This is a technical assessment for backend/adtech engineering roles.

## The Challenge

Build a **bid management service** that sits between our ad server and multiple RTB bidders.

**The Problem:** Our ad server is struggling under the load of managing hundreds of RTB integrations. We need a dedicated service to handle bid aggregation, selection, and optimization logic.

**Your Task:** Build this service with intelligent bid management logic.

**Time:** 2-4 hours

---

## Quick Overview

```
Ad Server → Your Bid Management Service → RTB Bidders (dynamic list)
                                               ↓
                                        Returns best bid
                                               ↓
                                     Ad Server displays ad
```

Your service receives:
- List of RTB endpoint URLs (could be 1 or 1000+)
- Request context (country, device, IP, etc.)

Your service must:
- Call the RTB endpoints
- Apply smart bid selection logic
- Return the winning bid quickly

---

## Test RTB Endpoints

We provide 3 live endpoints:

```bash
curl -X POST https://us-central1-web3-marketing-hub.cloudfunctions.net/dev_api/rtb1 \
  -H "Content-Type: application/json" -d '{}'
```

Each returns different bids. Your service handles any number of URLs dynamically.

---

## What We're Looking For

- **Problem Solving** - Understanding the real scalability/performance challenge
- **System Design** - Clean architecture that handles dynamic inputs
- **Bidding Intelligence** - Creative logic beyond "highest price wins"
- **Code Quality** - Readable, maintainable, production-quality code
- **Performance** - Efficient concurrency, proper error handling

---

## Get Started

**Read:** [TASK.md](TASK.md) - Full challenge description with scenarios and requirements

**Submit:** Public GitHub repository (see [SUBMISSION.md](SUBMISSION.md))

**Reference:** [QUICK_REFERENCE.md](QUICK_REFERENCE.md) - OpenRTB cheat sheet

---

## Questions?

Contact your interviewer if anything is unclear.

**Good luck! We're excited to see how you solve this.**
