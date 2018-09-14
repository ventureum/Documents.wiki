PDF From Tim [Milestone Protocol](https://v2.overleaf.com/read/knbyyssqsnxw)

This script trys to make the Milestone system complete with minimum addons.

### Principles:
- User action must be SIMPLE despite the complexity of the system.
- User profile must be intuitive.

### User profile parameter：
- (F) Fuel: defines how 
- (L) Level or Milestone or Reputation 
- (M) Miles points
- (A) recent activitivity (the average fuel cost in the past `4` blocks )
A user will see this `4` parameters in their profiles.

### Block
- A blolck is a fixed period of time, e.g. One week or one day
- Block is the time cycle of calculated limits of all user action.
- A user have fuel limit to spend in one block, depending on his profile.
- A user can exchange Mile points once in a block.

###  User Level/Reputation Model:
Regardless of exchange of Mile points, the level is the discete log function of the accumulated miles points.

### KOL
- A user can choose to become a KOL after reaching certain level, say level 10.
- KOLs can accept delegated fuel which enable potential extra mile-points gain.
- KOL will a KOL sign besign the his ID.
- Boosted KOL: to be decided.

### Mile-Point Mining Model
- MP gain is proportional to both fuel cost and level/repution.

### Fuel Model
#### Fuel limit
- The fuel limit of a user is the log function of the user's level. 

#### Fuel cost
- There are 2 types of cost: Base cost and Leverage cost.
- Every action has a base cost of fuel. Base cost of Post/reply is `5` and base cost of Vote is `1`.
- With the basic cost only, it is difficult to get high miles points gain even if the post is popular.
- A leverage cost can be add to the post or reply, which increases the milestone gain proportionally. In telegram user default leverage cost can be set via Bot interaction. In app, every post have an option to set the fuel cost.

#### Fuel & Mile-Point Delegation
- A user can choose to delegate his fuel to one or more KOLs. 
- Fuel can only be delegated to KOLs.
- The max amount of fuel one user can delegate equals his recent activity A.
- If a user have fuel delegated from other user, every action he makes will automatically inflate. For example, user B has 200 fuels himself, and 200 fuel delegated from other users in a certain block. He publishes a post using 10 fuels. Since he has delegated fuels, the actually fuel cost will inflate 100%. Therefore equivalently the post will be treated as it costs 20 fuels.
- A user can change his fuel delegation at any time but only be effective from the next block.
- The amount of fuel delegated will deflate according to the level gap between two users. For example, 50 fuel delegated from a level 2 user to a level 10 will become 10 fuel after accepted by level 10 user.
- Delegation of MP 

### Tag system & Milestone Registered Telegram Group:

- Group admins has at least one KOL.


_Why tags? Information from telegram is already really messy. To enable better reading experience, a tag system is needed. _ 

- `Telegram` itself is a tag, representing the source of the post.
- Each telegram group its tags. It can be set and changed via Bot.
- There is a limit for how many tags a group can have.Depending the level of 


### Badge System:



### Bot 1-1 Interactions:
- check profile.
- check groups.