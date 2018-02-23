# ZSET interface
zset		An ordered unique set, order based on assigned scores

from Basics

## Zset Oprerations
zadd key score value					add a value to a zset
zrange key startindex endindex			retrieve a list of values from index positions starting at startindex to endindex use -1 for to last
zrangebyscore startscore endscore		retrieve a list of values (and scores add `withscores`) by score values starting at startscore to endscore							
zdel key value

## Advanced zset operations
zinterstore key list of sets and zsets aggrigate

this will take all the values that are in every set/zset in the arguments, create a new zset of the values and assign a score based on the aggrigate
e.g. max would take the largest score. Values from sets are given a default score of 1

zrevrange key startindex endindex		fetch a range in desc order by position

zincrby key value int					increment the score of the value at the key by int