# Cost per Token

[Play Cost per Token](https://iaasgeek.github.io/cost-per-token/)

You run an AI inference service for four customers. Each gives you a traffic forecast and a minimum quality and streaming speed. Your job is to serve at least **95% of the day's token demand** within those limits while keeping the bill as low as possible.

## How to play

1. Open **Customers**, choose **Help desk bot** and click **Run the day** with the suggested deployment. Keep the bill from the **Day report** as your starting point.
2. Replay the same customer. Choose a model and a quantization level. Fewer bits reduce memory use but can push quality below the customer's minimum.
3. Pick hardware with room for both the model and its active streams. Under **One replica**, use **+** and **−** to change the batch size. Watch both throughput and speed per stream. If streams run too slowly, none of that hour's traffic counts towards the target.
4. Under **Fleet per shift**, set replica counts for each six-hour shift. The solid line shows on-demand capacity. The dashed line includes Spot. Compare both with the forecast, allowing some room for variation.
5. Run the day again. If a Spot interruption pauses the simulation, choose a response. In the report, look for slow hours, unmet demand and idle capacity before changing the next setting.

Try cutting one overnight on-demand replica from the help desk plan. Did the bill fall while the service still met its target? Now try the same change for the law firm.

## Customers

| Customer | Minimum quality | Minimum tok/s per stream | Planning challenge |
| --- | ---: | ---: | --- |
| Help desk bot | 55 | 15 | Keep daytime support affordable |
| Code assistant | 84 | 25 | Maintain quality and fast responses |
| Overnight documents | 75 | 4 | Handle a peak after midnight |
| Launch day | 76 | 20 | Prepare for the 14:00 surge |

## Handling Spot interruptions

Spot costs 35% of the on-demand rate. When replicas are reclaimed, compare the remaining capacity with demand before deciding.

- **Replace with on-demand** pays full price for reliable capacity.
- **Replace from a backup spot pool** costs 55% of the on-demand rate and carries a 30% chance of another interruption each hour.
- **Ride it out** adds no replacement cost. Replicas return after two hours. Excess demand goes unserved.

## Scoring

The service target is weighted by token demand. Missing a busy hour hurts more than missing a quiet one. Below 95% you earn no stars. Once you meet the target, the daily bill determines your score.

| Stars | Daily bill compared with the reference |
| --- | --- |
| ★ | Above 105% |
| ★★ | Above 70% and at most 105% |
| ★★★ | At most 70% |

The reference is the cheapest all-on-demand plan the simulator finds using the actual peaks for all four shifts. For a $100 reference, a $70 bill earns three stars if you meet the target.

Cost per million tokens divides the bill by the number of millions of tokens served within the limits. Prices and performance are simulated for gameplay.

## Run locally

Download the repository and open `index.html` in a browser. No build, backend or API key is required. The game saves progress in browser local storage. Google Fonts is optional.

## About and license

[About the game](About.md) · [Apache License 2.0](LICENSE)
