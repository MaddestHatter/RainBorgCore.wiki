# Operator List

1. MadHatter
2. Morpheus
3. Neo
4. Hooftly

Defined Prefix = "..." Example ...Command <Value1> <Value2>"

# Operational Commands
| Command | Usage Example | Description |
| --- | --- | --- |
| ...pause | ...pause | Pauses the tip cycle from running. |
| ...resume | ...resume | Resumes the tip cycle if it is paused. |
| ...adduser | ...adduser @BasedVico @Ereptor | Adds user(s) to the user pool in the current channel. |
| ...removeuser | ...removeuser @BasedVico @Ereptor | Removes user(s) from the user pool in the current channel. |
| ...reset | ...reset | Empties all current user pools and clears the current greylist. |
| ...dotip | ...dotip | Manually spends the current tip cycle if there is an eligible channel. |

# Setup Commands
| Command | Usage Example| Description |
| --- | --- | --- |
| ...addchannel | ...addchannel #general 5 | Adds a new tip-able channel with the specified randomization weight. Weight must be over 0. |
| ...removechannel | ...removechannel #general | Removes a tip-able channel. |
| ...addstatuschannel | ...addstatuschannel #raindance | Adds a new status message channel, this is the channel the bot shows its "tut tut" messages on. |
| ...removestatuschannel | ...removestatuschannel #raindance | Removes a status message channel. |
| ...addoperator | ...addoperator @User | Adds user(s) as a bot operator. |
| ...removeoperator | ...removeoperator @User | Removes a bot operator. |

Note: The above commands also accept channel or user IDs accordingly.

# Configuration Commands
| Command | Usage Example | Description |
| --- | --- | --- |
| ...tipmin | ...tipmin 10 | Sets the minimum tip size, the bot must have this much in its balance to tip. Amount is in TRTL. |
| ...tipmax | ...tipmax 100 | Sets the maximum tip size, the bot will always tip the max amount when possible. Amount is in TRTL. |
| ...usermin | ...usermin 3 | Sets the minimum number of users the bot must see active in a channel to consider it eligible. |
| ...usermax | ...usermax 5 | Sets the maximum number of users the bot will tip. If the channel has more active users than this number, it will tip the ones that were active last at the time of tipping. |
| ...waitmin | ...waitmin 1800 | The minimum time (in seconds) the bot will wait until the next tip is sent. |
| ...waitmax | ...waitmax 3600 | The maximum time (in seconds) the bot will wait until the next tip is sent. |
| ...timeout | ...timeout 1200 | The timeout period (in seconds) since a user's last message - once their last message is older than this value, they are removed from the user pool for the channel the message was sent on. |
| ...accountage | ...accountage 3 | The minimum age an account must be (in hours) to receive tips from the bot. |

Note: Wait time is randomized between waitmin and waitmax to keep it from being predictable.

# Informational Commands
| Command | Usage Example | Description |
| --- | --- | --- |
| ...info | ...info | Displays all assignable bot values as well as a few other statistics, such as amount needed for next tip, time of next tip, number of operators, etc. |
| ...blacklist | ...blacklist | Shows all blacklisted and greylisted users. |
| ...userpools | ...userpools | Lists all users in the current user pool for each channel. |
| ...channels | ...channels | Lists all tip-able channels, as well as their randomization weight. |
| ...operators | ...operators | Lists all bot operators. |
| ...stats | ...stats 388915017963143169 | Lists tracked statistics for a specific channel or user using the specified ID. Leave blank to view global statistics. |

Note: These commands all DM you their output.

# Moderation Commands
| Command | Usage Example | Description |
| --- | --- | --- |
| ...warn | ...warn @User1 | Adds user(s) to greylist for the current tip cycle, and sends them a spam warning with a link to How To Be a Good Turtle. |
| ...exile | ...exile @User1  MessageReason | Blacklists a user from all future tips, with an optional reason only viewable with $blacklist. |
| ...unexile | ...unexile @User1 @User2 | Removes a user from the blacklist. |

Note: The above commands all also accept user IDs.

