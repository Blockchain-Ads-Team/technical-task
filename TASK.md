# RTB Bid Management Service - Developer Challenge

## The Problem

Our ad server is under heavy load managing hundreds/thousands of RTB bidder integrations. We need to **offload the bidding logic** to a dedicated service that can:

- Handle dynamic lists of RTB endpoints (could be 1, 10, or 1000+ bidders)
- Make intelligent bid selection decisions
- Scale independently from the ad server
- Manage concurrent bid requests efficiently

**Your task:** Build this RTB Bid Management Service.

**Time:** 2-4 hours

---

## System Architecture

```
Ad Server → Your Bid Management Service → RTB Bidders (rtb1, rtb2, rtb3, ...)
                                                ↓
                                         Returns best bid
                                                ↓
                                      Ad Server displays ad
```

Your service sits between our ad server and multiple RTB bidders, handling all the complexity of bid aggregation and selection.

---

## What to Build

### Core Service

Build an HTTP service that:

**Receives requests from our ad server** with:
- List of RTB endpoint URLs (dynamic - could be 1 or 1000)
- Bid request data (country, IP, device info, etc.)
- Any other context you think is relevant

**Processes the request:**
- Calls all provided RTB endpoints (in parallel ideally)
- Collects bid responses
- Applies intelligent selection logic
- Handles failures, timeouts, slow bidders gracefully

**Returns the best bid** back to the ad server for display

---

## Test RTB Endpoints

We provide 3 live RTB endpoints for testing:

```
https://us-central1-web3-marketing-hub.cloudfunctions.net/dev_api/rtb1
https://us-central1-web3-marketing-hub.cloudfunctions.net/dev_api/rtb2
https://us-central1-web3-marketing-hub.cloudfunctions.net/dev_api/rtb3
```

**Test them:**
```bash
curl -X POST https://us-central1-web3-marketing-hub.cloudfunctions.net/dev_api/rtb1 \
  -H "Content-Type: application/json" -d '{}'
```

Each returns different bid prices/creatives. Your service should handle any number of these URLs dynamically.

---

## The Challenge: Smart Bid Management

This is **open-ended**. Design your own bid management strategy!

### Example Scenarios to Consider

**Scenario 1: Multiple bidders return the same price**
- How do you break the tie?
- Response time? Bidder reliability? Round-robin? Random?

**Scenario 2: High-value vs low-value traffic**
- Should country/device info influence which bidders you call?
- Should you route premium traffic differently?

**Scenario 3: Bidder performance tracking**
- Should you track which bidders respond fastest?
- Should you penalize slow or unreliable bidders?

**Scenario 4: Scaling to 1000 bidders**
- Call all 1000 in parallel? Sequential batches? Prioritize some?
- How do you prevent one slow bidder from blocking everything?

**Scenario 5: Ad quality filtering**
- Should you validate creative markup before returning?
- Filter out bids with missing/invalid ads?

**There's no single right answer** - show us your thinking!

---

## Technical Requirements

### Input Format (from Ad Server to Your Service)

Design your own API! At minimum, you'll need:

```json
{
  "rtb_endpoints": [
    "https://...rtb1",
    "https://...rtb2",
    "https://...rtb3"
  ],
  "request_data": {
    "country": "USA",
    "ip": "192.168.1.1",
    "device": "mobile",
    "os": "iOS"
    // ... whatever else you think is relevant
  }
}
```

**You decide:**
- What parameters to accept from the ad server
- How to structure the request/response
- What data helps make better bidding decisions

### Output Format (from Your Service to Ad Server)

Return the winning bid. Design makes sense to you, but include:
- Selected bid price
- Creative markup (adm)
- Which RTB endpoint won
- Any metadata you think is useful

### Must Haves

✅ **Dynamic endpoint handling** - Accept variable number of RTB URLs
✅ **Intelligent bid selection** - Not just "highest price wins"
✅ **Concurrent request handling** - Your service handles multiple ad server requests simultaneously
✅ **Error handling** - Gracefully handle bidder failures/timeouts
✅ **Performance** - Fast enough for real-time bidding (< 100ms ideal)

### Nice to Haves (Bonus Points)

- Performance tracking (which bidders are fast/slow/reliable)
- Configurable bidding strategies
- Metrics/logging
- Unit tests
- Docker setup
- Request prioritization
- Caching strategies

---

## Language & Tech Stack

**Your choice!** Use whatever you're most comfortable with:
- Go (great for concurrency)
- Python (fast prototyping)
- Node.js (event-driven)
- Rust (performance)
- Java/C# (enterprise)
- Anything else

---

## What to Submit

### 1. Public Git Repository

Create a public repo on GitHub with:
- Working code
- Dependencies file
- README with setup/run instructions
- API documentation (what endpoints, request/response format)

### 2. Design Document

Include in README or separate DESIGN.md:

**Problem Understanding**
- How did you interpret the problem?
- What assumptions did you make?

**Architecture & Design**
- Why this language/framework?
- How does your service work (flow diagram welcome!)
- API design choices

**Bid Selection Logic**
- What's your bidding strategy?
- How do you handle ties, failures, slow bidders?
- What parameters from ad server influence decisions?

**Scalability & Production**
- How does it handle 1 bidder? 10 bidders? 1000 bidders?
- What would break first under load?
- How would you scale to 100K requests/second?
- What's missing for production?

**Trade-offs**
- What did you prioritize and why?
- What would you add with more time?
- What did you intentionally leave out?

---

## Evaluation Criteria

| Criteria | What We're Looking For |
|----------|----------------------|
| **Problem Solving** | Did you understand the real problem and design a good solution? |
| **Bidding Intelligence** | Creative, thoughtful bid selection logic beyond obvious approaches |
| **System Design** | Good architecture, handles dynamic inputs, scales well |
| **Code Quality** | Clean, readable, well-structured, maintainable |
| **Performance** | Efficient concurrency, proper timeout handling |
| **Communication** | Clear explanation of decisions and trade-offs |

**Note:** We value thoughtful simplicity over complex over-engineering!

---

## FAQ

**Q: What format should RTB bidders return?**
A: The test endpoints return OpenRTB 2.x format. See `examples/sample_response.json`

**Q: Should I call all bidders every time?**
A: You decide! Maybe you want to be selective based on the request data.

**Q: What if all bidders return the same price?**
A: That's part of the challenge - how do you handle it?

**Q: Parallel or sequential calls to RTB endpoints?**
A: You decide the trade-offs! Document your reasoning.

**Q: Do I need a database?**
A: Only if your bidding logic needs it. In-memory is fine for this assessment.

**Q: How should I handle 1000 bidder URLs?**
A: Think about batching, prioritization, timeouts - it's part of the challenge!

**Q: What if an RTB endpoint is down?**
A: Handle gracefully - maybe try others, maybe return partial results.

---

## Example Request/Response

Your service receives something like:

```json
POST /bid
{
  "rtb_endpoints": [
    "https://us-central1-web3-marketing-hub.cloudfunctions.net/dev_api/rtb1",
    "https://us-central1-web3-marketing-hub.cloudfunctions.net/dev_api/rtb2",
    "https://us-central1-web3-marketing-hub.cloudfunctions.net/dev_api/rtb3"
  ],
  "request_data": {
    "country": "USA",
    "ip": "192.168.1.1",
    "device_type": "mobile",
    "os": "iOS"
  }
}
```

Your service returns something like:

```json
{
  "winning_bid": {
    "price": 2.50,
    "adm": "<html>ad creative markup</html>",
    "source": "rtb2",
    "width": 300,
    "height": 250
  },
  "metadata": {
    "bids_received": 3,
    "response_time_ms": 85,
    "selection_reason": "highest_cpm"
  }
}
```

**Design your own API!** This is just an example.

---

## Getting Started

1. **Test the RTB endpoints** to understand their responses
2. **Design your API** - what does ad server send, what do you return?
3. **Implement core logic** - call bidders, collect responses
4. **Add intelligence** - your bid selection strategy
5. **Handle edge cases** - failures, timeouts, ties
6. **Document everything** - explain your thinking

---

## Questions?

Reach out to your interviewer if anything is unclear.

**Good luck! We're excited to see how you solve this real-world problem.**
