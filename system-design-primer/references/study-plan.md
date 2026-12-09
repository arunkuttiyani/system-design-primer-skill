# Study plan, practice questions and resources

From the primer's Study guide, "How to approach a system design interview
question", and Appendix. Link rot is likely (many links date from 2010-2017),
so treat links as pointers and check them before relying on them.

## Do I need to know everything?

No. What you are asked depends on your experience, technical background, the position, the company, and luck. More experienced candidates, architects and team leads are expected to know more; top tech companies often have one or more design rounds. **Start broad, go deeper in a few areas**, and adjust to your timeline, experience, target role and company.

## Study tracks by timeline

| Activity | Short | Medium | Long |
|---|---|---|---|
| Read through the system design topics for broad understanding (`concepts.md`) | Yes | Yes | Yes |
| Read a few articles from the engineering blogs of the companies you are interviewing with | Yes | Yes | Yes |
| Read a few real-world architectures | Yes | Yes | Yes |
| Review how to approach a system design interview question (SKILL.md framework) | Yes | Yes | Yes |
| Work through system design questions with solutions (`case-studies.md`) | Some | Many | Most |
| Work through OOD questions with solutions (`ood.md`) | Some | Many | Most |
| Review the additional system design questions below | Some | Many | Most |

- **Short**: breadth, solve some questions.
- **Medium**: breadth plus some depth, solve many questions.
- **Long**: breadth plus more depth, solve most questions.

## Interview approach (the four steps)

The interview is an open-ended conversation you are expected to lead.
1. **Outline use cases, constraints, assumptions**: who, how, how many users, what does it do, inputs and outputs, data volume, requests per second, read:write ratio.
2. **High-level design**: main components and connections; justify them.
3. **Core components**: for a URL shortener: hashing (MD5 + Base62), collisions, SQL vs NoSQL, schema, hash-to-URL lookup, API and OO design.
4. **Scale the design**: load balancer, horizontal scaling, caching, sharding; discuss solutions and trade-offs.

Back-of-the-envelope estimates may be requested: use the powers of two and latency tables in `estimation.md`.

## Running a mock interview

1. Pick a question from the lists below (match difficulty to the user's track).
2. Give a one-line prompt and nothing more; the user must clarify.
3. Answer clarifying questions with the primer's assumptions for that problem (see `case-studies.md`), or invent consistent ones.
4. Let them go through the four steps. Interrupt with probes: "what is your read:write ratio?", "what happens when this node fails?", "where is the bottleneck at 10x load?", "why SQL here?".
5. Grade: Did they clarify and state assumptions? Estimate numbers? Present a high-level design before details? Name trade-offs and alternatives for every component? Identify bottlenecks and iterate? Cover failure and availability?
6. Give 3 concrete strengths, 3 concrete gaps, and a next question.

## System design questions with solutions (in `case-studies.md`)

1. Design Pastebin.com (or Bit.ly)
2. Design the Twitter timeline and search (or Facebook feed and search)
3. Design a web crawler
4. Design Mint.com
5. Design the data structures for a social network
6. Design a key-value store for a search engine
7. Design Amazon's sales ranking by category
8. Design a system that scales to millions of users on AWS

## Object-oriented design questions (in `ood.md`)

Hash map, LRU cache, call center, deck of cards, parking lot, chat server. Listed as to-do in the primer: circular array.

## Additional system design questions (primer reference links)

| Question | Reference(s) |
|---|---|
| Design a file sync service like Dropbox | youtube.com/watch?v=PE4gwstWhmc |
| Design a search engine like Google | queue.acm.org (id 988407); stackexchange (implementing Google search); ardendertat.com implementing search engines; Stanford "The Anatomy of a Large-Scale Hypertextual Web Search Engine" (infolab.stanford.edu/~backrub/google.html) |
| Design a scalable web crawler like Google | quora.com "How can I build a web crawler from scratch" |
| Design Google Docs | google-mobwrite; neil.fraser.name/writing/sync |
| Design a key-value store like Redis | codecapsule.com "Implementing a key-value store" series; Amazon Dynamo paper |
| Design a cache system like Memcached | slideshare "Introduction to memcached" |
| Design a recommendation system like Amazon's | Hulu tech blog recommendation system; ijcai13 tutorial slides |
| Design a tinyurl system like Bitly | n00tc0d3r.blogspot.com |
| Design a chat app like WhatsApp | highscalability "The WhatsApp architecture Facebook bought for $19 billion" |
| Design a picture sharing system like Instagram | highscalability Flickr architecture; Instagram architecture (14 M users, terabytes of photos) |
| Design the Facebook news feed | quora "best practices for building a News Feed"; Etsy activity feeds architecture |
| Design the Facebook timeline | facebook.com note; highscalability "Facebook Timeline: brought to you by the power of denormalization" |
| Design the Facebook chat function | Erlang at Facebook (erlang-factory); facebook.com note |
| Design a graph search function like Facebook's | Facebook Engineering "Under the hood" series on Graph Search (infrastructure, indexing and ranking, natural language interface) |
| Design a content delivery network like CloudFlare | "Globally distributed content delivery" (figshare) |
| Design a trending topic system like Twitter's | michael-noll.com real-time trending topics in Storm; snikolov "early detection of Twitter trends" |
| Design a random ID generation system | Twitter Snowflake (blog announcement and GitHub) |
| Return the top k requests during a time interval | cs.ucsb.edu 2005-23 paper; wpi.edu EDBT11 paper |
| Design a system that serves data from multiple data centers | highscalability "How Google serves data from multiple datacenters" |
| Design an online multiplayer card game | indieflashblog asynchronous multiplayer game; buildnewgames real-time multiplayer |
| Design a garbage collection system | stuffwithstuff "Baby's first garbage collector"; washington.edu paper |
| Design an API rate limiter | Stripe blog "rate limiters" |
| Design a stock exchange (like NASDAQ or Binance) | Jane Street talk (youtu.be/b1e4t2k2KJY); building a trading engine for a crypto exchange (around25.com); building a simple limit order book in Go (bhomnick.net) |

## Real-world architectures

Primer guidance: **do not focus on nitty-gritty details**. Instead identify shared principles, common technologies and patterns; study what problem each component solves and where it works or does not; review the lessons learned.

| Type | System | Notes |
|---|---|---|
| Data processing | MapReduce (Google), Spark (Databricks), Storm (Twitter) | Distributed batch and stream processing |
| Data store | Bigtable (Google), HBase (open-source Bigtable), Cassandra (Facebook), DynamoDB (Amazon), MongoDB, Spanner (Google, globally distributed), Memcached, Redis | Wide column, document, key-value, global SQL-like |
| File system | Google File System (GFS), Hadoop File System (HDFS) | Distributed file storage |
| Misc | Chubby (lock service, Google), Dapper (distributed tracing, Google), Kafka (pub/sub queue, LinkedIn), ZooKeeper (coordination) | Coordination, tracing, messaging |

### Company architectures

Amazon, Cinchcast (1,500 hours of audio per day), DataSift (realtime data mining at 120,000 tweets/s), Dropbox, ESPN (100,000 events/s), Google, Instagram, Justin.tv (live video), Facebook (Scaling memcached, TAO social graph store, photo storage "Haystack", Live streaming to 800,000 viewers), Flickr, Mailbox (0 to 1 M users in 6 weeks), Netflix (360 degree view of the stack; what happens when you press play), Pinterest, Playfish, PlentyOfFish, Salesforce (1.3 B transactions/day), Stack Overflow, TripAdvisor, Tumblr, Twitter (making Twitter 10000 percent faster; storing 250 M tweets/day using MySQL; 150 M active users and 300K QPS; timelines at scale; images at 3,000/s), Uber (real-time market platform; scaling to 2000 engineers and 1000 services), WhatsApp, YouTube. Most links point to highscalability.com.

### Company engineering blogs

Study blogs of the companies you interview with, because the questions may come from the same domain. The primer lists: Airbnb, Atlassian, AWS, Bitly, Box, Cloudera, Dropbox, Quora, eBay, Evernote, Etsy, Facebook, Flickr, Foursquare, GitHub, Google Research, Groupon, Heroku, HubSpot, High Scalability, Instagram, Intel Software, Jane Street, LinkedIn, Microsoft (and Python Engineering), Netflix, PayPal, Pinterest, Reddit, Salesforce, Slack, Spotify, Stripe, Twilio, Twitter, Uber, Yahoo, Yelp, Zynga. For a broader list, the primer points to the `kilimchoi/engineering-blogs` repo.

## Learning resources (recommended order)

1. Video: Scalability lecture at Harvard (vertical and horizontal scaling, caching, load balancing, replication, partitioning).
2. Article series: "Scalability for Dummies" (clones, databases, caches, asynchronism).
3. Video: "Scaling up to your first 10 million users" (also the source of the AWS solution's flow).
4. The topic index (`concepts.md`), then the solutions.
5. Papers behind the data stores: Bigtable, Dynamo, GFS, MapReduce, Spanner, Chubby, Dapper.
6. Reference reading for estimation: Google "Use back of the envelope calculations to choose the best design"; "Latency numbers every programmer should know"; Jeff Dean's talks on large distributed systems.
7. Interview-process pages: "How to ace a systems design interview" (Palantir blog), HiredInTech "The system design interview", "Intro to Architecture and Systems Design Interviews" (video), LeetCode "My System Design Template".

## Spaced repetition

The repo ships three Anki decks under `resources/flash_cards/`: **System Design** (42 cards: each topic in the index, the latency and powers-of-two tables, MD5, Base62, HATEOAS, the RPC vs REST table), **System Design Exercises** (8 cards, the solutions) and **OO Design** (6 cards). A sister repo, `interactive-coding-challenges`, offers a Coding deck for the coding interview.

When a user wants study material, offer to generate flash cards (question on the front, definition, pros/cons and example systems on the back) from `concepts.md`.

## Under development in the primer

Distributed computing with MapReduce, consistent hashing, scatter-gather. The primer invites contributions for these; do not attribute detailed content on them to the primer.
