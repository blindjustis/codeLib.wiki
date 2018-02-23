#B asic Redis
Redis is an in memory shardable database that stores values against keys.
The values can be strings or more structured types (see later)

## Install
 * make sure make gcc and python-dev are installed
 * Download package from http://redis.io/download
 * Unzip
 * make
 * make test
 * sudo make install
 * redis-server redis.conf
 
## Basic access from Python
 * wget -q http://peak.telecommunity.com/dist/ez_setup.py
 * sudo python ez_setup.py
 * sudo python -m easy_install redis hiredis
 
Python client now installed

## simple use in python
from the python command line on the server

	import redis
	conn = redis.Redis()
	success = conn.set('key', 'Value')
	value = conn.get('key')

## command line
redis can be queried from the command line by running `redis-cli`

example

	set Hello World
	get Hello
	del Hello
	get Hello

## Types
Basic types supported by Redis

string		A string
list		A list of strings
set			A unique set of strings
hash		A string,string dictionary
zset		An ordered unique set, order based on assigned scores

## String Operations
set	key	value
get	key
del key

## List Operations
rpush key value							push string on end of list identified by key
lrange	key startindex endindex			fetch a range of values, use -1 for endindex to fetch to end
lindex  key index						fetch item counting from the left
lpop key								pop an item of the beginning

## Set Operations
sad key value							add a value to the set
smembers key							retrieve the set members
sismember key value						see if a value is a member
srem value								remove a value

## Hash Operations
hset key subkey value					add a pair to the dictionary
hget key subkey							get a value from a dictionary
hgetall key								get the whole dictionary
hdel key subkey							delete a pair from the dictionary

## Zset Oprerations
zadd key score value					add a value to a zset
zrange key startindex endindex			retrieve a list of values from index positions starting at startindex to endindex use -1 for to last
zrangebyscore startscore endscore		retrieve a list of values (and scores add `withscores`) by score values starting at startscore to endscore							
zdel key value