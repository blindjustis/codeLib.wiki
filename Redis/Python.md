# Python API

## get a connection to the server
	import redis
	conn = redis.Redis()


## string		A string

	success = conn.set('key', 'Value')
	value = conn.get('key')
	conn.del('key')

## list		A list of strings


## set			A unique set of strings
	conn.sadd(key, value)

## hash		A string,string dictionary
Set all the fields in a hash

	conn.hmset(article, {
			'title': title,
			'link': link,
			'poster': user,
			'time': now,
			'votes': 1
		})

## zset		An ordered unique set, order based on assigned scores


## Expiry

	conn.expire(key, 60)		expire key in 60 seconds



