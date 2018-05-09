# Reputation System

## Global Reputation System
For each regulator, we have a **reputation vector** of arbitrary dimensions. Each dimension is called **reputation context** and represents one aspect of audit, such as Financial Audit, Smart Contract Audit, Compliance audit, etc. 

## Project-specific Reputation System
Similar to the **reputation vector** described in **Global Reputation System**, except that the project-specific reputation vector can only be updated by the investors of that project

## Reputation Update Mechanism

Reputation update is a per-project operation. Investors of a project are only responsible to update the corresponding project-specific reputation system, and the global reputation system is passively updated by continuously aggregating project-specific reputation vectors.
 
Reputation update can only be initiated at most once for each milestone of a project, between the starting time and the deadline of the milestone, by any address.

Once the reputation update is initiated, a proxy voting is started, and investors of a project delegates their votes to regulators.

We convert project-specific tokens to votes by using the formula
```
votes = tokens * avg_price_per_tokens
```

where **avg_price_per_tokens** is the average ICO price in unit of ethers of the project. Essentially, we convert tokens to ethers, a standard unit, which is useful for updating our **global reputation system**.

Next step, for each **reputation context**, investors delegates their votes to regulators. Votes for each **reputation context** are independent, that is, investors have the same number of votes for each **reputation context**. 

For instance, an investor has 100 votes, and we have three **reputation context** -- context_a, context_b, context_c,   three **regulators** regulator_1, regulator_2, regulator_3. The following table shows a potential distribution of votes among regulators per reputation context.

| reputation context | regulator_1 | regulator_2 | regulator_3 |
| ------------------ |:-----------:|:-----------:|:-----------:|
| context_a          | 100         | 0           | 0           |
| context_b          | 50          | 0           | 50          |
| context_c          | 10          | 50          | 40          |

Let X denotes the above **proxy voting matrix**:
 $\text{S}_1(N) = \sum_{p=1}^N \text{E}(p)$




# Reference:
[1] Blockchain Based Reputation Systems - Doug King | March 2016 Presentation Night
  * video: https://www.youtube.com/watch?v=fj8nP2Bci-4
  * slide: https://docs.google.com/presentation/d/1O5PdYj1ZKMqZBIKPTVlYxpPC0Nvz9gAnfJ3uaIrjK3Q/edit?usp=sharing

[2] Randy Farmer and Bryce Glass. 2010. Building Web Reputation Systems (1st ed.). Yahoo! Press, USA
  * file: https://drive.google.com/file/d/1sckkwv8teJ48GxvSpc902X20PSETwjkC/view?usp=sharing

[3] Building Web Reputation Systems Google Talk
  * video: https://www.youtube.com/watch?v=Yn7e0J9m6rE 

[4] Decentralized Reputation System for Transaction Networks
  * file: https://drive.google.com/file/d/1UAfQKX2ekEky5p8i0PTHmF-rQwQU1GSJ/view?usp=sharing

[5] Colony: A platform for open organizations 
  * website: https://colony.io/

[6] Backfeed: Spreading Consensus
  * website: http://backfeed.cc/

[7] Fabriq: Reputation Management System - London 2015
  * video: https://www.youtube.com/watch?v=Gjakq911w5Q&t=6s

