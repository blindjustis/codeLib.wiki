# The Redis Hash type
hash		A string,string dictionary

from basic 

## Hash Operations
hset key subkey value					add a pair to the dictionary
hget key subkey							get a value from a dictionary
hgetall key								get the whole dictionary
hdel key subkey							delete a pair from the dictionary

## Advanced Operations
hincrby key subkey int					increment the number stored at the subkey by int

hmset key subkey value subkey value...	set a bunch of pairs at once. e.g. hmset structkey name fred address london