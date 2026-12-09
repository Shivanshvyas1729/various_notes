SYSTEM DESIGN / LECTURE 03

# Measuring and estimating a system

Interview notes, worked example, quick explanation and numerical practice

> **Central idea.** Before choosing servers, databases, caches or other components, estimate the system workload. Start with users and actions, convert them into requests per second and data per second, account for peak traffic, then estimate compute and storage capacity.

# 1. Why measurement comes first

A small website and a large platform may use similar building blocks: a frontend, backend and database. Their engineering requirements differ because the amount of traffic and data differs. System design is concerned with building a system that can handle its expected scale with acceptable performance and reliability.

- Over-engineering: buying or designing far more capacity than the workload needs. Example from the lecture: using expensive cloud infrastructure for a college website that may serve only a few hundred users.

- Under-engineering: providing too little capacity for the workload. Example from the lecture: running a streaming service on a laptop and expecting it to handle a sudden audience spike during a major cricket match.

Both problems come from estimating the workload poorly or skipping estimation altogether.

# 2. Back-of-the-envelope estimation

A back-of-the-envelope calculation is a quick estimate using simple arithmetic and explicit assumptions. The goal is to get a sensible order of magnitude, not an exact production forecast.

1. Clarify the product and its scope. State which actions and data types are included.

1. Estimate users and activity. Use daily active users (DAU), actions per user per day and concurrent activity where relevant.

1. Estimate request rate and payload size. Convert daily activity into requests per second (RPS), then calculate data rate.

1. Ask about peak traffic. Use the interviewer’s assumption or state a multiplier, such as 3x normal traffic, as a working assumption.

1. Estimate capacity. Divide required load by the capacity of one server or storage unit, then round up.

> **Interview habit.** Say your assumptions aloud and write down the formulas. Invite the interviewer to change an assumption. Recalculate using the new value instead of arguing about the assumed number.

# 3. Main criteria for measuring a system

| Metric | Meaning | How to measure / ask |

| --- | --- | --- |

| Latency | Time taken to return a response after a user action or request. | Milliseconds (ms). Ask what response-time target is expected. |

| Throughput | Number of requests or operations handled per second. | Requests/second (RPS). Estimate incoming workload and required processing rate. |

| Bandwidth | Amount of data transferred per second. | Bits/second (bps). Request rate x average payload size x 8. |

| Traffic pattern | Difference between normal load and peak load. | Ask for peak RPS or agree on a peak multiplier. |

| Read/write mix | Whether the application reads data more often, writes more often, or does both at similar levels. | Estimate the relative volume of read and write operations. |

| Latency percentiles | Response-time distribution, especially for slower requests. | Sort observations and inspect P95, P99 or other agreed percentiles. |

## 3.1 Latency

Latency is the time between a user action and the system response. Examples include sending a message, opening a video or submitting a search.

| Lecture guideline | Interpretation |

| --- | --- |

| Below 100 ms | Very fast response; generally feels immediate. |

| 100 to 300 ms | Usually considered a good response range in the lecture. |

| Around 1 second | Users may start noticing the delay. |

| Above 1 second | Can produce a poor user experience, especially when repeated. |

These are rough interview guidelines from the lecture, not universal service-level targets. The right target depends on the operation and product.

## 3.2 Throughput

Throughput is the number of requests or operations processed in one second. It is commonly written as RPS. For example, 5,000 requests per second means the system is handling 5,000 requests each second.

Average request rate: Total requests in a period / number of seconds in that period

From DAU: DAU x requests per user per day / 86,400

> **Precision note.** The lecture sometimes treats active users as if each active user produces one request in the same second. That is a simplifying assumption. A more accurate estimate is active users x average requests per active user per second. Active-user count alone does not determine RPS.

## 3.3 Bandwidth

Bandwidth measures data volume transferred each second. Two systems can have the same RPS and very different bandwidth because their request payloads can have different sizes.

Bandwidth in bits/second: RPS x average request size in bytes x 8

Example: 50 requests/second, each carrying 10 bytes, gives 500 bytes/second or 4,000 bits/second. The lecture measures bandwidth in bits per second.

# 4. Traffic patterns and application workload

## 4.1 Normal traffic vs peak traffic

Traffic is rarely uniform throughout the day. A streaming platform may have low traffic on an ordinary day and a large spike during a major live match. A ticket-booking website may receive a burst when a high-demand booking window opens.

Peak RPS: Normal RPS x peak multiplier

The lecture suggests 3x normal traffic as a rough starting assumption when the interviewer gives no peak value. It also mentions 5x or 10x as possible assumptions. Ask the interviewer for the required peak factor whenever possible.

> **Design target.** Estimate capacity against the agreed peak load. A system sized only for average traffic may fail during a predictable spike.

## 4.2 Read-heavy, write-heavy and balanced systems

| Workload type | Meaning | Examples used in the lecture |

| --- | --- | --- |

| Read-heavy | Users retrieve or view existing data much more often than they create or update it. | YouTube and Instagram: most users watch content; a smaller share creates it. |

| Balanced | Read and write activity are of broadly comparable importance. | WhatsApp: users both send and receive messages. |

| Write-heavy | The system receives frequent updates or new data. | Uber and Zomato tracking: driver location or order-status updates are repeatedly sent to the system. |

Classify the workload based on the dominant operations for the use case being designed. One product can have different read/write patterns across different features.

# 5. Percentiles: why an average can mislead

The average latency can hide a slow experience for a meaningful group of users. Percentiles show how far the slower requests extend into the tail of the distribution.

| Measure | Meaning |

| --- | --- |

| P50 | 50% of observed requests completed at or below this latency. |

| P95 | 95% of observed requests completed at or below this latency. |

| P99 | 99% of observed requests completed at or below this latency. |

## Lecture example: 100 users

- 90 users experience 50 ms latency.

- 10 users experience 2,000 ms latency.

Average latency: (90 x 50 + 10 x 2,000) / 100 = 245 ms

P95 and P99: 2,000 ms, using the sorted 100 observations and nearest-rank interpretation

The average is 245 ms, which looks acceptable under the lecture’s rough guideline. However, the slowest 10% of users wait 2 seconds. P95 and P99 expose this tail latency and show why the average alone is insufficient.

> **Placement analogy from the lecture.** If nine students receive 3 LPA and one student receives an unusually high package, the average package can look much higher than what most students received. A percentile gives a better view of the typical range and the distribution.

# 6. Useful latency and data units

| Unit | Equivalent in seconds | Typical example from the lecture |

| --- | --- | --- |

| Nanosecond (ns) | 10^-9 seconds | RAM read: roughly 100 ns |

| Microsecond (us) | 10^-6 seconds | SSD read: roughly 100 us |

| Millisecond (ms) | 10^-3 seconds | HDD read: roughly 10 ms |

Time conversions: 1 second = 1,000 ms; 1 ms = 1,000 us; 1 us = 1,000 ns

## Network distance and latency

The lecture gives rough examples of about 20 ms for a Bangalore-to-Mumbai request and about 200 ms for a Bangalore-to-US request. These figures are illustrative estimates, not fixed network guarantees. Longer physical distance usually adds network delay.

A Content Delivery Network (CDN) places content closer to users. This can reduce the distance data must travel for content delivery. Caching can also reduce repeated reads from slower storage.

## Data units used in the worked estimate

| Unit | Conversion used in the lecture |

| --- | --- |

| 1 byte | 8 bits |

| 1 KB | 1,000 bytes for the rounded estimate |

| 1 day | 86,400 seconds |

Some systems use 1 KiB = 1,024 bytes. State which convention you are using and stay consistent. The worked example below uses decimal units for easy estimation.

# 7. Worked back-of-the-envelope example: WhatsApp-style messaging

The lecture uses a simplified messaging workload. Every number below is an assumption for the exercise, not a claim about WhatsApp’s actual traffic or infrastructure.

| Assumption | Value |

| --- | --- |

| Daily active users (DAU) | 500 million |

| Messages per user per day | 40 |

| Text message size | 200 bytes |

| Photo message size | 200 KB = 200,000 bytes |

| Message mix | 90% text, 10% photo |

| Assumed capacity per server | 1,000 requests/second |

## Step 1: Calculate total messages per day

Daily messages: 500,000,000 x 40 = 20,000,000,000 messages/day

## Step 2: Convert messages per day into throughput

Average RPS: 20,000,000,000 / 86,400 = 231,481 requests/second

Rounded result: about 2.31 lakh requests/second. The lecture rounds 86,400 seconds to 100,000 for mental arithmetic and reports roughly 2 lakh requests/second.

## Step 3: Estimate the number of servers

Server count: 231,481 / 1,000 = 231.48, so round up to 232 servers

Using the lecture’s rough 2 lakh RPS estimate gives about 200 servers. This is a simplified capacity calculation. Real capacity planning would also include headroom, redundancy, uneven load, failures and workload differences.

# 7. Worked example continued: bandwidth and peak load

## Step 4: Calculate data generated per user per day

Text messages per user: 40 x 90% = 36 text messages

Photo messages per user: 40 x 10% = 4 photo messages

Text data per user/day: 36 x 200 bytes = 7,200 bytes

Photo data per user/day: 4 x 200,000 bytes = 800,000 bytes

Total per user/day: 7,200 + 800,000 = 807,200 bytes

## Step 5: Calculate total data rate

Total bytes/day: 807,200 x 500,000,000 = 403,600,000,000,000 bytes/day

Bytes/second: 403,600,000,000,000 / 86,400 = 4,671,296,296 bytes/second

Bits/second: 4,671,296,296 x 8 = 37,370,370,368 bits/second

> **Estimated average bandwidth.** Approximately 37.4 Gbps under the stated assumptions. This estimates message payload volume only. It excludes protocol overhead, metadata, replication, retries, encryption overhead and other production details.

## Step 6: Estimate peak bandwidth

Peak bandwidth at 3x: 37.4 Gbps x 3 = approximately 112.2 Gbps

The 3x multiplier is a working assumption from the lecture. Confirm it with the interviewer or clearly state it before using it.

## Step 7: Estimate storage

Raw storage over N days: Daily data generated x N days

For a storage estimate, first calculate the bytes generated per day, then multiply by the retention period. Add separate allowances for metadata, indexes, replication, backups and growth when the design requires them. The lecture does not provide a final WhatsApp storage figure, so none is assumed here.

# 8. Interview checklist

| Ask or state | Why it matters |

| --- | --- |

| How many users? DAU or MAU? | Sets the user population for the estimate. |

| How many actions or requests per user per day? | Converts users into total requests. |

| How many users are active at the same time? | Helps estimate concurrent load when required. |

| What is the average request or payload size? | Converts RPS into bandwidth and data volume. |

| What percentage is text, image, video or another payload type? | Different payload sizes change bandwidth and storage. |

| What is the peak-to-average multiplier? | Determines the capacity target. |

| Is the workload read-heavy, write-heavy or balanced? | Helps identify the dominant access pattern. |

| What latency target should the system meet? | Defines the response-time requirement. |

| What P95/P99 target is expected? | Prevents slow tail requests from being hidden by the average. |

# 9. How to explain the topic in very little time

## 90-second explanation for an interview

> **Ready-to-say version.** “Before I choose the architecture, I estimate the workload. I first clarify the number of daily active users, how many requests each user makes per day, the average request size, the read/write mix and the expected peak traffic. I calculate average throughput as DAU multiplied by requests per user per day, divided by 86,400. Then I calculate bandwidth as requests per second multiplied by the average payload size in bytes and by 8. I estimate storage from the daily data generated and the retention period. I also clarify the latency target and look at P95 or P99, because an average can hide slow requests. Finally, I size the servers against the peak load. For example, 500 million users sending 40 messages a day produce 20 billion messages per day, or about 231,000 requests per second. If one server handles 1,000 requests per second, the simple estimate is about 232 servers. These are assumptions, so I would confirm or adjust them with the interviewer before moving to the architecture.”

## 30-second revision version

> **Remember this sequence.** Users -> requests -> bytes -> peak -> machines. First estimate users and actions. Convert actions into RPS. Multiply RPS by average payload size to get bandwidth. Apply a peak factor. Divide required peak capacity by one server’s capacity. Check latency, P95/P99 and the read/write mix.

## Formula sheet

| What you need | Formula |

| --- | --- |

| Requests/day | DAU x requests per user per day |

| Average RPS | Requests/day / 86,400 |

| Peak RPS | Average RPS x peak multiplier |

| Bandwidth (bps) | RPS x average bytes/request x 8 |

| Daily data volume | Bytes/request x requests/day |

| Storage for N days | Daily data volume x N |

| Servers required | Peak RPS / capacity per server, rounded up |

| Average latency | Sum of all request latencies / number of requests |

> **Common mistakes to avoid.** Do not confuse users with requests per second. Do not report bandwidth in bytes/second when the question asks for bits/second. Do not size only for average traffic. Do not rely only on average latency. State whether KB means 1,000 or 1,024 bytes. Keep every assumption visible.

# 10. Numerical practice questions

Try each question before checking the worked answers. Use 86,400 seconds per day and decimal KB (1 KB = 1,000 bytes) unless the question says otherwise.

## Question 1: Throughput and server count

A messaging application has 10 million DAU. Each user sends 60 requests per day. Assume peak traffic is 3 times the average traffic. One server can process 2,000 requests per second. Calculate (a) average RPS, (b) peak RPS and (c) the minimum number of servers required for the peak load.

## Question 2: Bandwidth

An application has 1 million DAU. Each user makes 20 requests per day. Of these requests, 95% carry 500 bytes and 5% carry a 100 KB image. Calculate the average bandwidth in bits per second. Then calculate the bandwidth required at a 4x peak.

## Question 3: Average latency and percentiles

A service records 100 requests. Ninety requests take 50 ms each and ten requests take 2,000 ms each. Calculate the average latency. After sorting the observations, what are P95 and P99 using the nearest-rank interpretation? Explain why the average alone gives an incomplete picture.

# Answer key and working

## Answer 1

Requests/day: 10,000,000 x 60 = 600,000,000

Average RPS: 600,000,000 / 86,400 = 6,944.44 RPS

Peak RPS: 6,944.44 x 3 = 20,833.33 RPS

Servers: 20,833.33 / 2,000 = 10.42, so round up to 11 servers

## Answer 2

Requests per user/day: 20; 19 text-like requests and 1 image request on average

Data per user/day: (19 x 500) + (1 x 100,000) = 109,500 bytes

Total data/day: 109,500 x 1,000,000 = 109,500,000,000 bytes

Average bytes/second: 109,500,000,000 / 86,400 = 1,267,361.11 bytes/second

Average bandwidth: 1,267,361.11 x 8 = 10,138,888.9 bps, approximately 10.14 Mbps

Peak bandwidth: 10.14 x 4 = approximately 40.56 Mbps

## Answer 3

Average latency = ((90 x 50) + (10 x 2,000)) / 100 = 245 ms. P95 = 2,000 ms and P99 = 2,000 ms (nearest-rank interpretation). The average is pulled down by the 90 fast requests, while P95 and P99 expose the 2-second delay experienced by the slowest 10%.

Source basis: “Measuring A System | System Design Course Lecture 3” transcript supplied with the request. Calculations marked as worked examples use the lecture’s assumptions. Precision notes are included where the transcript uses simplified wording or rounded arithmetic.
