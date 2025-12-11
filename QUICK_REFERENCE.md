# Quick Reference Card

A handy cheat sheet while building your RTB Bid Management Service.

## RTB Test Endpoints

```
RTB1: https://us-central1-web3-marketing-hub.cloudfunctions.net/dev_api/rtb1
RTB2: https://us-central1-web3-marketing-hub.cloudfunctions.net/dev_api/rtb2
RTB3: https://us-central1-web3-marketing-hub.cloudfunctions.net/dev_api/rtb3
```

All are POST endpoints, no auth required, return static bid responses.

## Test Commands

```bash
# Test an endpoint
curl -X POST https://us-central1-web3-marketing-hub.cloudfunctions.net/dev_api/rtb1 \
  -H "Content-Type: application/json" -d '{}'

# Test all three
curl -X POST https://us-central1-web3-marketing-hub.cloudfunctions.net/dev_api/rtb1 -H "Content-Type: application/json" -d '{}'
curl -X POST https://us-central1-web3-marketing-hub.cloudfunctions.net/dev_api/rtb2 -H "Content-Type: application/json" -d '{}'
curl -X POST https://us-central1-web3-marketing-hub.cloudfunctions.net/dev_api/rtb3 -H "Content-Type: application/json" -d '{}'
```

## System Flow

```
Ad Server → Your Bid Management Service → RTB Bidders
                                              ↓
                                       Collect bids
                                              ↓
                                       Select best
                                              ↓
Ad Server ← Return winning bid ←─────────────┘
    ↓
Display ad
```

## Your Service API (You Design This!)

### Input (from Ad Server)
```json
{
  "rtb_endpoints": [
    "https://.../rtb1",
    "https://.../rtb2",
    "https://.../rtb3"
  ],
  "request_data": {
    "country": "USA",
    "ip": "192.168.1.1",
    "device_type": "mobile",
    "os": "iOS"
  }
}
```

### Output (to Ad Server)
```json
{
  "winning_bid": {
    "price": 2.50,
    "adm": "<html>ad markup</html>",
    "source": "rtb2",
    "width": 300,
    "height": 250
  },
  "metadata": {
    "bids_received": 3,
    "response_time_ms": 85
  }
}
```

## OpenRTB Response Format (from RTB Bidders)

What the RTB endpoints return:

```json
{
  "id": "bid-id",
  "seatbid": [{
    "bid": [{
      "id": "1",
      "impid": "imp-id",
      "price": 2.50,           // CPM price
      "adm": "<html>ad</html>", // Creative markup
      "adid": "ad-123",
      "crid": "creative-123",
      "w": 300,
      "h": 250,
      "nurl": "https://.../win?price=${AUCTION_PRICE}",
      "burl": "https://.../billing?price=${AUCTION_PRICE}"
    }]
  }],
  "cur": "USD"
}
```

## Common Implementation Patterns

### Pattern 1: Parallel Calls (Fast)
```
Request → [RTB1, RTB2, RTB3] in parallel → Select best → Response
Pros: Low latency (wait for slowest)
Cons: More complex, handle partial failures
```

### Pattern 2: Sequential with Fallback
```
Request → RTB1 → If good enough → Response
               → If not → RTB2 → If good enough → Response
                              → If not → RTB3 → Response
Pros: Simple, can optimize for preferred bidders
Cons: Higher latency on fallbacks
```

### Pattern 3: Parallel with Timeout
```
Request → [All RTBs] with 100ms timeout → Use whatever arrived → Response
Pros: Fast, handles slow bidders
Cons: Might miss good bids from slow bidders
```

### Pattern 4: Prioritized Batching
```
Request → [Tier 1 bidders] first → If no good bid → [Tier 2] → Response
Pros: Optimize for quality bidders, scale to many bidders
Cons: More complex logic
```

## Bid Selection Strategies

### Simple
- Always highest CPM
- Random selection on tie
- Round-robin for equal prices

### Intermediate
- Weight by response time (price - penalty for slow response)
- Track bidder reliability, prefer reliable bidders
- Filter by minimum quality threshold

### Advanced
- Multi-factor scoring: `score = price * 0.7 + speed * 0.2 + reliability * 0.1`
- Contextual routing (premium traffic → premium bidders)
- Budget pacing per bidder
- A/B testing between strategies

## Error Handling Checklist

- [ ] Timeout on RTB calls (100-150ms recommended)
- [ ] Handle RTB returning no bid / empty response
- [ ] Handle HTTP errors (500, 503, timeout)
- [ ] Handle malformed JSON from RTB
- [ ] Handle missing required fields
- [ ] What if ALL bidders fail? Return error or empty?
- [ ] Log failures for debugging

## Performance Considerations

- **Concurrency**: Use goroutines/async/threads for parallel RTB calls
- **Timeouts**: Don't wait forever for slow bidders
- **Connection Pooling**: Reuse HTTP clients
- **Response Time Target**: < 100ms total (RTB is real-time!)
- **Memory**: Avoid leaks in long-running service
- **Scaling**: 1 bidder vs 1000 bidders - what changes?

## Scaling to 1000 Bidders

**Problems:**
- Can't call 1000 endpoints in parallel (connection limits, memory)
- Slowest bidder blocks response
- Timeout * 1000 = too slow

**Solutions:**
- Batch calls (top 20 first, then more if needed)
- Prioritize bidders by historical performance
- Aggressive timeouts (50ms per bidder?)
- Return as soon as you have a "good enough" bid
- Cache bidder responses briefly

## Testing Your Service

```bash
# Start your service
./your-service

# Test with 1 bidder
curl -X POST http://localhost:8080/bid \
  -H "Content-Type: application/json" \
  -d '{
    "rtb_endpoints": ["https://...rtb1"],
    "request_data": {"country": "USA"}
  }'

# Test with 3 bidders
curl -X POST http://localhost:8080/bid \
  -H "Content-Type: application/json" \
  -d '{
    "rtb_endpoints": [
      "https://...rtb1",
      "https://...rtb2",
      "https://...rtb3"
    ],
    "request_data": {"country": "USA", "device": "mobile"}
  }'

# Test concurrent requests
ab -n 100 -c 10 -p request.json -T application/json http://localhost:8080/bid
```

## Example Scenarios

### Scenario: All return same price
```
RTB1: $2.50, 50ms response
RTB2: $2.50, 120ms response
RTB3: $2.50, 80ms response

Strategy options:
- Pick fastest (RTB1)
- Round-robin for fairness
- Pick most reliable bidder
```

### Scenario: One bidder is slow
```
RTB1: $2.00, 40ms
RTB2: $2.50, 200ms (timeout at 100ms)
RTB3: $1.80, 45ms

If timeout < 200ms: Pick RTB1 ($2.00)
If wait for all: Pick RTB2 ($2.50) but slow!
```

### Scenario: Premium traffic
```
Request: country=USA, device=iOS (high value)

Strategy options:
- Only call premium bidders
- Call all but prioritize premium responses
- Increase timeout for high-value traffic
```

## Time Management

**2 hour approach:**
- 15min: Design API and architecture
- 60min: Core implementation (call bidders, basic selection)
- 30min: Add one smart feature (your choice!)
- 15min: Documentation

**4 hour approach:**
- 20min: Design
- 90min: Core implementation
- 60min: Smart logic + error handling
- 30min: Testing/extras
- 20min: Documentation

**Remember:** Working simple solution > Broken complex solution

---

**Focus on:** Clear thinking, good architecture, smart logic, documentation

**Don't worry about:** Perfection, 100% edge cases, production-level observability
