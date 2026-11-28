# Amazon SDE-2 (L5) Interview Questions — LeetCode Discuss (2026)

> Collected from ~25 Amazon SDE-2 / L5 interview posts on LeetCode Discuss. Most are from Jul–Nov 2026, with a few from Jan–Jun 2026. No detailed SDE-2 posts from Nov 2025–Jan 2026 were found.
> (×N) = asked in N different posts · (P) = LeetCode Premium

---

## DSA

### Graphs / BFS
| Asked as | LeetCode / GfG |
|---|---|
| Rotting oranges (×2) | [994. Rotting Oranges](https://leetcode.com/problems/rotting-oranges/) |
| BFS problem that kept getting harder until it became multi-source BFS | [542. 01 Matrix](https://leetcode.com/problems/01-matrix/) |
| Safest path in a grid (Bar Raiser) | [2812. Find the Safest Path in a Grid](https://leetcode.com/problems/find-the-safest-path-in-a-grid/) |
| Fewest steps from top-left to bottom-right of a grid with obstacles → "you may remove up to K obstacles" → "fewest obstacles to remove" | [1293](https://leetcode.com/problems/shortest-path-in-a-grid-with-obstacles-elimination/), [2290](https://leetcode.com/problems/minimum-obstacle-removal-to-reach-corner/) |
| Course Schedule I and II + topo-sort follow-up (×2) | [207](https://leetcode.com/problems/course-schedule/), [210](https://leetcode.com/problems/course-schedule-ii/) |
| Cheapest flights with at most K stops | [787](https://leetcode.com/problems/cheapest-flights-within-k-stops/) |
| Lowest-cost path in a weighted graph / Dijkstra follow-up | [743. Network Delay Time](https://leetcode.com/problems/network-delay-time/), [1631](https://leetcode.com/problems/path-with-minimum-effort/) |
| Count connected components (phone screen) | [323](https://leetcode.com/problems/number-of-connected-components-in-an-undirected-graph/) (P), or [547](https://leetcode.com/problems/number-of-provinces/) |
| Given URL pairs (url1 links to url2), build the directed graph, then check whether url2 can be reached from url1 | [1971. Find if Path Exists](https://leetcode.com/problems/find-if-path-exists-in-graph/) |
| Common ancestor of two employees in an org chart | [236. LCA](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/), [1650](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree-iii/) (P) |
| LCA variant in an N-ary tree (Bar Raiser) | [GfG: LCA in N-ary tree](https://www.geeksforgeeks.org/lca-for-general-or-n-ary-trees-sparse-matrix-dp-approach-onlogn-ologn/) + LC 236 |

### Dynamic Programming
| Asked as | LeetCode |
|---|---|
| Longest strictly increasing subsequence where neighbouring elements differ by at most k | [2407. LIS II](https://leetcode.com/problems/longest-increasing-subsequence-ii/) (exact match) |
| Largest set of binary strings using at most m ones and n zeroes | [474. Ones and Zeroes](https://leetcode.com/problems/ones-and-zeroes/) (exact match) |
| Dungeon Game (×2) | [174](https://leetcode.com/problems/dungeon-game/) |
| Can you reach the last index? (DP solution expected) | [55. Jump Game](https://leetcode.com/problems/jump-game/) |
| A driver goes through warehouses in order. Each earns money (+) or costs a toll (−). Start at the first, end at the last, skip at most K warehouses in a row. Maximize net earnings | [1696. Jump Game VI](https://leetcode.com/problems/jump-game-vi/) (same problem, jump size = K+1) |
| N escalations, 3 teams, a value matrix (−1 = team can't take it) and a capacity per team. Every escalation must go to exactly one eligible team; maximize total value | DP over (index, capacity used). Practice [1029](https://leetcode.com/problems/two-city-scheduling/), [1947](https://leetcode.com/problems/maximum-compatibility-score-sum/) |
| Integer Break | [343](https://leetcode.com/problems/integer-break/) |
| Climbing stairs variation | [70](https://leetcode.com/problems/climbing-stairs/) |
| Pick/not-pick DP (exact question not given) | [198. House Robber](https://leetcode.com/problems/house-robber/) |
| N-Queens | [51](https://leetcode.com/problems/n-queens/) |

### Design-style DSA / Heaps / Streams
| Asked as | LeetCode |
|---|---|
| LRU cache (×3; one asked for a TTL follow-up) | [146](https://leetcode.com/problems/lru-cache/) |
| LFU cache with O(1) operations (×2) | [460](https://leetcode.com/problems/lfu-cache/) |
| First unique number / first character with count 1 in a stream (×3); optimal = hashmap + doubly linked list | [1429](https://leetcode.com/problems/first-unique-number/) (P), [387](https://leetcode.com/problems/first-unique-character-in-a-string/) |
| `upvoteSongByOne(song, artist)` and `getTopKSongs(artist)`, O(log K) set-based solution expected | [2353. Food Rating System](https://leetcode.com/problems/design-a-food-rating-system/) (very close) |
| Top K frequent elements (in-place bottom-up heapify expected) | [347](https://leetcode.com/problems/top-k-frequent-elements/) |
| Keep k elements with a min-heap | [703](https://leetcode.com/problems/kth-largest-element-in-a-stream/) |
| Task Scheduler | [621](https://leetcode.com/problems/task-scheduler/) |
| Optimal account balancing (Bar Raiser) | [465](https://leetcode.com/problems/optimal-account-balancing/) (P) |
| Find K pairs with smallest sums (phone screen) | [373](https://leetcode.com/problems/find-k-pairs-with-smallest-sums/) |
| Car pooling, but return the maximum passengers in the car at any time | [1094](https://leetcode.com/problems/car-pooling/) |

### Arrays / Binary Search / Others
| Asked as | LeetCode |
|---|---|
| Search in rotated sorted array (×2) | [33](https://leetcode.com/problems/search-in-rotated-sorted-array/) |
| Search a row-wise and column-wise sorted matrix | [240](https://leetcode.com/problems/search-a-2d-matrix-ii/) |
| Merge intervals (L5 phone screen) | [56](https://leetcode.com/problems/merge-intervals/) |
| Next greater element variant | [496](https://leetcode.com/problems/next-greater-element-i/), [503](https://leetcode.com/problems/next-greater-element-ii/) |
| Aggressive Cows | [GfG](https://www.geeksforgeeks.org/problems/aggressive-cows/1), [1552](https://leetcode.com/problems/magnetic-force-between-two-balls/) |
| Copy list with random pointer | [138](https://leetcode.com/problems/copy-list-with-random-pointer/) |
| Level order traversal | [102](https://leetcode.com/problems/binary-tree-level-order-traversal/) |
| Check whether each node equals the sum of its children | [GfG Children Sum](https://www.geeksforgeeks.org/problems/children-sum-parent/1), [2236](https://leetcode.com/problems/root-equals-sum-of-children/) |
| Find one string inside another, matching whole words instead of characters | KMP on word tokens: [28](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string/), [30](https://leetcode.com/problems/substring-with-concatenation-of-all-words/) |
| OA: pick one contiguous window of length K in a shipment array, sort it, return the lexicographically largest resulting array | No exact LeetCode match. Practise greedy window comparison ([670](https://leetcode.com/problems/maximum-swap/)) |
| OA: graph DFS + binary search on the answer | [1631](https://leetcode.com/problems/path-with-minimum-effort/), [778](https://leetcode.com/problems/swim-in-rising-water/) |

---

## LLD

1. **Notification system** (×3): multiple channels (SMS, email), per-user channel settings. Factory, Strategy and Singleton patterns, error handling, extensibility expected.
2. **Extensible return resolution system:** starts with Return and Refund, must be easy to extend with Gift Card. Rules differ by product, category and marketplace (e.g. items under $100).
3. **Order processing engine:** the same order can arrive more than once because of network retries, so it must be idempotent.
4. **BookMyShow-style real-time seat booking** (code directly, no diagrams).
5. **Teams meeting room booking** (code expected).
6. **Amazon Fresh delivery slot booking.**
7. **Reverse Amazon Locker:** the customer books a slot at the nearest drop-off store. Follow-up: how to find the nearest store (geosharding, the way Uber does it).
8. **Food ordering system** with search, sort, ordering and ratings.
9. **Amazon e-cart / e-commerce system.**
10. **Customer issue resolution system** (classes, interfaces, enums and patterns only; no working code).
11. **Ride matching service.**
12. **Linux `find` command API.**
13. **Examination system**, plus an explanation of SOLID principles.
14. **Agentic chatbot.**
15. **Amazon review system.**

---

## HLD

1. **News feed / Facebook feed** (×3): push vs pull fan-out, celebrity/viral post problem, real-time like and view counts.
2. **Twitter** (×2): tweet creation, feed aggregation with sub-second latency, ranking popular tweets.
3. **Instagram.**
4. **Social network with 2k+ friends per user**, feed built from friends' posts, focused on high read/write throughput.
5. **Event management / ticket booking** (×2): stop double booking, temporary seat holds with expiry, idempotent booking.
6. **CoWIN vaccine appointment booking.**
7. **Job scheduler** for one-time and recurring jobs: schema, MongoDB vs DynamoDB, queue vs in-memory, Kafka.
8. **Real-time game stats platform** with heavy data ingestion; follow-ups like "what if Redis fails?"
9. **Smart meter electricity monitoring** with a usage dashboard.
10. **Spotify / music streaming:** CDN for audio, search, playlists.
11. **Online multiplayer Battleship:** rating-based matchmaking, turn-based play with up to 2 days per move, users in several games at once, anti-abuse protection, multiple regions.
12. **Payment system.**
13. **Product reviews and ratings.**
14. **Vending machine leasing company.**
15. **Predict a customer's issue from past orders and route them to the right support agent.** Follow-ups: scaling chat for traffic spikes, SQL vs NoSQL, ACID.
16. **AI summarization for Amazon's contact centre.**
17. **Syncing configuration across a user's devices.**

---

## What the posts kept repeating

- **Leadership Principles are in every round.** They usually take 15–30 minutes, and several candidates were rejected mainly on LPs. Prepare 6–8 STAR stories with numbers.
- **Generative AI questions are new in 2026**, e.g. "how have you used GenAI to improve productivity?"
- **The OA has a new format:** one DSA question plus a debugging task in a real codebase (Spring Boot, Node, Django, MERN or C++). Get comfortable with at least one of these frameworks.
- **There's no compiler in the interviews.** Rounds use a plain editor or whiteboard, and you're expected to dry-run your code carefully.