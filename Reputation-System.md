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

Let <a href="https://www.codecogs.com/eqnedit.php?latex=P^k" target="_blank"><img src="https://latex.codecogs.com/gif.latex?P^k" title="P^k" /></a>denotes the above **proxy voting matrix per investor** for investor k:

<a href="https://www.codecogs.com/eqnedit.php?latex=P^k=\begin{bmatrix}&space;100&space;&&space;0&space;&&space;0&space;\\&space;50&space;&&space;0&space;&&space;50&space;\\&space;10&space;&&space;50&space;&&space;40&space;\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?P^k=\begin{bmatrix}&space;100&space;&&space;0&space;&&space;0&space;\\&space;50&space;&&space;0&space;&&space;50&space;\\&space;10&space;&&space;50&space;&&space;40&space;\end{bmatrix}" title="X=\begin{bmatrix} 100 & 0 & 0 \\ 50 & 0 & 50 \\ 10 & 50 & 40 \end{bmatrix}" /></a>

Then, the i-th column <a href="https://www.codecogs.com/eqnedit.php?latex=p^k_i" target="_blank"><img src="https://latex.codecogs.com/gif.latex?p^k_i" title="p^k_i" /></a> is the **proxy voting reputation vector per investor** of i-th regulator.

Summing up all investor's **proxy voting matrix per investor**, we get the **proxy voting matrix** P

<a href="https://www.codecogs.com/eqnedit.php?latex=P&space;=&space;\sum_{k}P^k" target="_blank"><img src="https://latex.codecogs.com/gif.latex?P&space;=&space;\sum_{k}P^k" title="P = \sum_{k}P^k" /></a>



Once the proxy voting finishes, the project-specific reputation vectors, denoted as <a href="https://www.codecogs.com/eqnedit.php?latex=r^p_i" target="_blank"><img src="https://latex.codecogs.com/gif.latex?r^p_i" title="r^p_i" /></a>, are updated:

<a href="https://www.codecogs.com/eqnedit.php?latex=r^p_i&space;=&space;0.9&space;r^p_i&space;&plus;&space;0.1&space;p_i" target="_blank"><img src="https://latex.codecogs.com/gif.latex?r^p_i&space;=&space;0.9&space;r^p_i&space;&plus;&space;0.1&space;p_i" title="r^p_i = 0.9 r^p_i + 0.1 p_i" /></a>

where 0.9 is the discount factor

Also, the global reputations vectors are updated using the following formula

<a href="https://www.codecogs.com/eqnedit.php?latex=r^g_i&space;=&space;0.9&space;r^g_i&space;&plus;&space;0.1&space;p_i" target="_blank"><img src="https://latex.codecogs.com/gif.latex?r^g_i&space;=&space;0.9&space;r^g_i&space;&plus;&space;0.1&space;p_i" title="r^g_i = 0.9 r^g_i + 0.1 p_i" /></a>

where <a href="https://www.codecogs.com/eqnedit.php?latex=r^g_i" target="_blank"><img src="https://latex.codecogs.com/gif.latex?r^g_i" title="r^g_i" /></a> is the **global reputation vector** of i-th regulator.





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

