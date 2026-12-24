Hybrid key shares in TLS 1.3 December 2026

When Should TLS Clients Send Two Hybrid Key Shares?

A controlled study of post-quantum key exchange in TLS 1.3, December 2026

Abstract

A Transport Layer Security (TLS) 1.3 client can support two hybrid key exchange groups while sending a key share for only one. With the two ML-KEM groups studied here, a correct prediction saves over a kilobyte. A wrong prediction costs a round trip. This study tests a rule that predicts the group from the last authenticated handshake and sends both shares for 19 connections after a retry. In a sequential two-group model, the rule permits at most one group-selection retry in any 20 connections. Across 48,300 local OpenSSL handshakes, server order determined the benefit. Compared with always sending both shares, the rule saved 22.30% of TLS bytes when the group changed every 100 connections and used 0.05% more when it changed every 20. Randomizing the wait raised mean savings on the latter schedule to 8.67% in simulation. A deployment decision therefore needs the order of group changes as well as their frequency.

Keywords   TLS 1.3, ML-KEM, hybrid key exchange, post-quantum migration, crypto agility

1   The cost of offering two groups

During a migration to post-quantum cryptography, a service may need to accommodate several key exchange groups. A key share is the public data a peer sends to establish a secret. Offering a second hybrid group can duplicate much of that data before the server has made its choice.

Consider a service that routes connections to two types of server. One accepts X25519MLKEM768, abbreviated X here. The other accepts SecP256r1MLKEM768, abbreviated P. Both combine an elliptic curve exchange with the same post-quantum key encapsulation mechanism, ML-KEM-768. The client shares contain 1,216 and 1,249 bytes, respectively.1

The client lists both groups in its first message, the ClientHello. It can include both shares or predict which one the server will select. If the server needs the omitted share, it sends a HelloRetryRequest (HRR), and the client sends a second ClientHello. TLS permits the client to use information from a completed handshake when preparing later connections.2

RFC 9954 identifies the cost of carrying an ML-KEM key in each of these shares.3 The question here is how much of that traffic a client can avoid while limiting retries. The experiment keeps the permitted groups and their order fixed and varies only which shares the client sends first.

2   A limit on group-selection retries

NIST identifies interoperability and communication costs as practical constraints on cryptographic migration.4 Each ML-KEM-768 encapsulation key occupies 1,184 bytes, so even the smaller of the two hybrid shares is substantial.5

Paquin, Stebila, and Tamvada varied delay and loss in a network emulator to measure post-quantum TLS performance.6 This study isolates an earlier decision. Before any packets cross a network, how many bytes and extra exchanges does the choice of shares require?

2.1   Client policies

Every client advertises X followed by P. A prediction uses only the group name from the last successfully authenticated connection to the same service. The library generates fresh key material on each connection. History starts empty for each schedule and policy. The 20-connection window illustrates a 5% retry budget chosen for this experiment.

Table 1.  Initial shares sent by each client. The wait counts completed connections.

Policy

First ClientHello on each connection

Both shares

Send X and P on every connection.

Always X

Send X on every connection, even after negotiating P.

Last group

Start with both, then send the last negotiated group.

Periodic

Predict on connections 2, 22, 42 and so on. Send both otherwise.

Fixed wait

Follow Last group. Send both for 19 connections after each HRR.

Randomized wait

Follow Fixed wait, choosing 19 or 20 with equal probability.

The randomized policy was added after the first five policies revealed a recurring timing effect.

2.2   Why the limit holds

Assume one sequential client, a server accepting at least one of X and P, and retries caused only by a missing group share. Sending both then prevents a retry. After a retry on connection i, both waiting policies send both shares on connections i + 1 through i + 19. The earliest next retry is on i + 20. Any 20 consecutive connections therefore contain at most one such retry. The periodic policy has the same limit because its predictions are 20 positions apart.

3   Handshake measurements

Two OpenSSL 3.5.7 peers on Linux x86-64 ran TLS 1.3 handshakes in memory using TLS_AES_128_GCM_SHA256. The client verified lab.test against a directly trusted 290-byte Ed25519 certificate. Middlebox compatibility mode was on. The harness disabled tickets and resumption and sent no application data.

The harness counted all TLS record bytes in both directions through the client Finished message. A callback recorded handshake message sizes and identified HRR by its standard ServerHello marker.7 Both peers had to agree on the selected group. A second ClientHello had to correspond to exactly one HRR. All 48,300 handshakes completed and passed these checks.

3.1   Calibration against fixed server configurations

Three offers and four server configurations produced 12 cases. All 25 repetitions per case gave identical lengths and outcomes. Table 2 shows six of the 12 cases.

Table 2.  Measured bytes per full handshake with a server that accepts one group.

Server

Offer

First hello

Second hello

Client sent

Server sent

Total

X

Both

2,665

none

2,734

1,726

4,460

X

X

1,412

none

1,481

1,726

3,207

X

P

1,445

1,412

2,931

1,819

4,750

P

Both

2,665

none

2,734

1,759

4,493

P

P

1,445

none

1,514

1,759

3,273

P

X

1,412

1,445

2,931

1,852

4,783

Hello sizes include the handshake header. Client and server totals also include record framing. Each second ClientHello followed an 88-byte HRR carried in a 93-byte record.

A correct prediction saves 1,253 bytes for X or 1,220 for P. A miss adds 290 bytes for either group. The two ClientHellos total 2,857 bytes, exceeding the dual offer by 192. The additional record header adds 5 bytes and the retry record adds 93.

For example, one correct P prediction saves more bytes than four misses cost (1,220 versus 1,160). But those four misses still require four additional round trips. Reporting the byte count alone would hide that cost.

3.2   Servers that accept both groups

Two other server profiles preferred P. OpenSSL supports one or more preference tiers.8 With X alone in the first offer, a single tier accepted X. A higher tier for P triggered a retry for P. Single-group servers keep the negotiated group constant across policies at each position in the main schedules.

4   The same server mix produced different costs

Each policy ran on four schedules of 2,000 connections each, split evenly between the X and P configurations. The first two schedules alternated runs of 100 or 20 identical servers, starting with X. The third shuffled the balanced list using Python seed 2026. The fourth alternated X and P on every connection. This yielded 48,000 handshakes plus 300 controls.

The dual offer used 8,953,000 bytes per schedule, or 4,476.5 bytes per connection. Table 3 divides bytes saved by that baseline. In every rolling window of 20 connections, both waiting policies and the periodic policy stayed within one retry.

Table 3.  Percentage of TLS bytes saved relative to sending both shares. Negative values mean more traffic.

Policy

Runs of 100

Runs of 20

Shuffled

Alternating

Both shares

0.00%

0.00%

0.00%

0.00%

Always X

10.76%

10.76%

10.76%

10.76%

Last group

27.28%

25.92%

10.75%

−6.48%

Periodic

1.38%

1.38%

0.58%

−0.32%

Fixed wait

22.30%

−0.05%

1.39%

−0.32%

Randomized wait

22.11%

9.50%

1.05%

−0.32%

Table 4.  Group-selection retries per 2,000 completed connections.

Policy

Runs of 100

Runs of 20

Shuffled

Alternating

Both shares

0

0

0

0

Always X

1,000

1,000

1,000

1,000

Last group

19

99

989

1,999

Periodic

0

0

47

100

Fixed wait

19

99

94

100

Randomized wait

19

63

93

98

The randomized row uses one live run with seed 2026 for each schedule. Section 6 reports variation across seeds. The periodic policy’s starting position favors both regular block schedules.

4.1   What the aggregate percentages hide

On runs of 100, Last group and Fixed wait each retried 19 times. Last group saved 27.28%, the best result on this schedule. Fixed wait saved 22.30% because it sent both shares on 361 additional connections. The trade-off emerged when groups changed more often. Under strict alternation, Last group retried 1,999 times and Fixed wait retried 100 times.

On the shuffled schedule, Fixed wait sent both shares 1,783 times, predicted correctly 123 times and missed 94 times. Saving 124,648 bytes cost 94 extra round trips. A service sensitive to response time might instead send both shares.

5   Why prediction fails on a regular schedule

On runs of 20, the first server change occurs at connection 21. Fixed wait predicts X, receives a retry for P and sends both shares on connections 22 through 40. At connection 41 it can predict again, just as the server switches back to X. Every subsequent prediction falls on another change. The only correct predictions are the 19 made before the first switch.

5.1   A model of repeated runs

Let L be the number of connections between successive group changes and K the minimum distance between retries. After a retry at a boundary, the client next misses at the first boundary at least K positions away. The gap G is the smallest multiple of L at least as large as K.

G
=
L
⌈
K
/
L
⌉

Each cycle contains one miss, K − 1 dual offers and G − K correct predictions. Averaging equally over X-first and P-first schedules gives 1,236.5 bytes saved per correct prediction. Subtracting 290 bytes per miss and dividing by the dual cost of a cycle gives the long-run fraction of bytes saved.

S
= [1236.5 (
G
−
K
) − 290] / (4476.5
G
)



Figure 1.  Modeled savings relative to both shares for runs of 1 to 40 connections. The fixed rule sets K to 20. The randomized rule draws K = 20 or 21 after each miss. Lines connect integer run lengths.

5.2   The effect of one more connection

For L = 20, the randomized rule gives gaps of 20 or 40 with equal probability. A short cycle has zero hits and a long one has 19. Dividing expected savings per cycle by expected baseline bytes gives 8.53% savings, with 9.5 hits and one miss per 30 connections on average. With a fixed gap of 20 the model gives a 0.32% traffic increase. The finite run in Table 3 includes the 19 early hits, which reduce that increase to 0.05%.

6   Sensitivity and deployment implications

The randomized wait was an exploratory response to the result on runs of 20. To distinguish one favorable random sequence from a repeatable effect, the analysis replayed each schedule with 1,000 scheduling seeds, numbered 0 through 999. Each replay used the measured costs in Table 2. The 4,000 replays were simulations and add no live handshakes to the study.

Table 5.  Simulated randomized waits on the four fixed schedules, with 1,000 runs per row.

Schedule

Mean saved

5th percentile

95th percentile

Mean retries

Runs of 100

22.17%

22.12%

22.22%

19.000

Runs of 20

8.67%

7.43%

9.80%

66.172

Shuffled

1.01%

0.77%

1.25%

93.205

Alternating

−0.32%

−0.32%

−0.32%

98.000

Percentiles describe bytes saved across scheduling seeds. They are order statistics 50 and 950. Mean retries are per 2,000 connections. These ranges do not quantify uncertainty about other networks.

6.1   Does randomization improve the fixed rule?

On runs of 20, the randomized rule improved mean savings from −0.05% to 8.67%. A simpler change performed better on that particular schedule. Setting the minimum spacing to 21 in a deterministic replay saved 13.13% with 50 retries. This change moved the first prediction past the next boundary. With runs of 21, the same fixed spacing would again align predictions with changes.

On runs of 100, randomization reduced mean savings from 22.30% to 22.17%. On the shuffled schedule it reduced them from 1.39% to 1.01%. On strict alternation, every prediction misses regardless of the delay. The value of randomization depends on whether it breaks a recurring pattern of errors.

6.2   Conditions for use

Use this comparison only where local policy already permits both groups. RFC 10024 marks X as recommended and leaves P outside that category.9 If a particular group is required, enforce that requirement independently of traffic savings. A client should retain only authenticated group history within the appropriate service and privacy context.

The experiment used one library, one certificate size and constructed schedules. It did not measure latency, CPU cost, packet loss or failures on real paths. Field reports describe problems with large ClientHello messages at some intermediaries.10 A field trial should measure completion rates and tail latency alongside bytes. Parallel connections and retries for TLS cookies need separate accounting.

7   Conclusion

A recent successful negotiation can guide the next hybrid key share when consecutive servers tend to accept the same group. The client can limit the cost of an incorrect prediction by sending both shares for a fixed number of connections after each retry. That limit controls the frequency of group retries. It cannot guarantee a byte saving.

A deployment test should preserve the order of connections when replaying a service’s group choices. A histogram alone would treat all four schedules as identical. If predictions repeatedly coincide with changes, compare nearby waiting periods and a randomized extra connection against always sending both shares. When even one extra round trip is unacceptable, sending both avoids missing-share retries in the two-group setting studied here.

A follow-up experiment could choose the waiting period on one week of service logs and evaluate it on the next. Comparing the result with a shuffled copy of the same logs would isolate the value of temporal order while keeping the group frequencies fixed.

Data and reproducibility

The accompanying archive contains the C harness, Python scripts, all 48,300 handshake records, the server schedules and the derived tables. The verification commands in the README recompute the results from the archived observations without network access. A fresh experiment requires OpenSSL 3.5 with both hybrid groups available. Only key establishment used a post-quantum component. Server authentication used conventional Ed25519 signatures.

References

Barker, Elaine, et al. Considerations for Achieving Crypto Agility: Strategies and Practices. NIST CSWP 39-upd1. December 2025, updated June 2026. doi:10.6028/NIST.CSWP.39-upd1.

Kwiatkowski, K., P. Kampanakis, B. E. Westerbaan, and D. Stebila. Post-Quantum Traditional (PQ/T) Hybrid Key Agreement Mechanisms for TLS 1.3. RFC 10024, August 2026. doi:10.17487/RFC10024.

National Institute of Standards and Technology. Module-Lattice-Based Key-Encapsulation Mechanism Standard. FIPS 203, August 2024. doi:10.6028/NIST.FIPS.203.

OpenSSL Project. SSL_CTX_set1_curves and SSL_CTX_set1_groups_list. OpenSSL 3.5 documentation. Accessed December 23, 2026.

Paquin, Christian, Douglas Stebila, and Goutam Tamvada. “Benchmarking Post-Quantum Cryptography in TLS.” In Post-Quantum Cryptography, LNCS 12100, 72–91. Springer, 2020. doi:10.1007/978-3-030-44223-1_5.

Rescorla, E. The Transport Layer Security (TLS) Protocol Version 1.3. RFC 9846, July 2026. doi:10.17487/RFC9846.

Stebila, D., S. Fluhrer, and S. Gueron. Hybrid Key Exchange in TLS 1.3. RFC 9954, July 2026. doi:10.17487/RFC9954.

Westerbaan, Bas. “The State of the Post-Quantum Internet.” Cloudflare Blog, March 5, 2024.

 K. Kwiatkowski et al., Hybrid Key Agreement Mechanisms for TLS 1.3, RFC 10024, §§ 2, 4.1–4.2.

 E. Rescorla, The Transport Layer Security (TLS) Protocol Version 1.3, RFC 9846, §§ 4.2.1, 4.3.7–4.3.8.

 D. Stebila, S. Fluhrer, and S. Gueron, Hybrid Key Exchange in TLS 1.3, RFC 9954, §§ 1.4 and 4.

 E. Barker et al., Considerations for Achieving Crypto Agility, NIST CSWP 39-upd1, §§ 2.2 and 2.4.

 National Institute of Standards and Technology, Module-Lattice-Based Key-Encapsulation Mechanism Standard, FIPS 203, table 3.

 C. Paquin, D. Stebila, and G. Tamvada, “Benchmarking Post-Quantum Cryptography in TLS,” §§ 4.2 and 5.1, author version.

 Rescorla, TLS 1.3, §§ 4.2.3–4.2.4 and 4.3.8.

 OpenSSL Project, SSL_CTX_set1_groups_list, OpenSSL 3.5 documentation, “Description.”

 Kwiatkowski et al., Hybrid Key Agreement Mechanisms for TLS 1.3, §§ 7.1–7.2.

 Bas Westerbaan, “The State of the Post-Quantum Internet,” Cloudflare Blog, March 5, 2024, “Browser experiments.”

1
