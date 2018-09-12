This script trys to make the Milestone system complete with minimum addons.

### Principles:
- User action must be SIMPLE despite the complexity of the system.
- User profile must be intuitive.

### User profile parameter：
1. (F) Fuel: defines how 
2. (L) Level or Milestone or Reputation 
3. (M) Miles points
4. (A) recent activitivity (the average fuel cost in the past `4` blocks )

A user will see this `4` parameters in their profiles.

### Block
A blolck is a fixed period of time, e.g. One week or one day

Block is the time cycle of calculated limits of all user action. Say,
- A user have fuel limit to spend in one block, depending on his profile.
- A user can exchange Mile points once in a block.

### User Growth Model
`
### other concepts:
- KOL

### Fuel Model

#### Fuel limit
The fuel limit of a user is the log function of the user's level. 
* 
#### Base cost
There are 2 types of cost:
- Base cost
- Leverage cost

Every action has a base cost of fuel.
- Post/reply cost 5.
- Vote cost 1.

With the basic cost only, it is difficult to get high miles points gain even if the post is popular.

#### Leverage cost
- A leverage cost can be add to the post or reply, which increases the milestone gain proportionally. 

#### Fuel Delegation
A user can choose to delegate his fuel to another user. 
The max amount of fuel one user can delegate equals his recent activity A.

If a user have fuel delegated from other user, every action he makes will automatically inflate. For example,
User B has 200 fuels himself, and 200 fuel delegated from other users in a certain block. He publishes a post using 10 fuels. Since he has delegated fuels, the actually fuel cost will inflate 100%. Therefore equivalently the post will be treated as it costs 20 fuels.


###  User Level/Reputation Model:
Regardless of exchange of Mile points, the level is the discete log function of the accumulated miles points.


### Telegram Group Management:


### Tag system & Telegram Group:
_Why tags? Information from telegram is already really messy. To enable better reading experience, a tag system is needed. _ 

- `Telegram` itself is a tag, representing the source of the post.
- Each telegram group its tags. It can be set and changed via Bot.
- There is a limit for how many tags a group can have.Depending the level of 






### KOL & Telegram Group Admin:


### Badge System:



### Bot 1-1 Interactions:
- check profile.
- check groups.