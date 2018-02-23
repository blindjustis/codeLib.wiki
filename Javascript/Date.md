# Date
##Constructor
    new Date()          //today, now
    new Date( "yyyy, mm, dd, hh, mm, ss")   // NOTE month is 0-11
    new Date( "MMM DD, YYYY, HH:MM:SS");    //3 letter month name

## Methods
    getDate
    setDate             //day of month 1 - 31
    getDay              //day of week 0 - 6
    getFullYear
    setFullYear         //4 digit
    getHours
    setHours            //0 - 23
    getMilliseconds
    setMilliseconds     //0 - 999
    getMonth
    setMonth            //0 - 11
    getMinutes
    setMinutes          //0 - 59
    getSeconds
    setSeconds          //0 - 59
    getTime
    setTime             //millis from Jan 1 1970
    getTimezoneOffset   //mins for locale
    toDateString        // ex: Wed Apr 16 1975 
    toTimeString
    toString

##length of month in days

Javascript length of month in days

function getDaysInMonth(m, y) {
    return m===2 ? y & 3 || !(y%25) && y & 15 ? 28 : 29 : 30 + (m+(m>>3)&1);
}

A quick lesson in binary months:

If you interpret the index of the desired months (Jan = 1) in binary you will notice that months with 31 days either have bit 3 clear and bit 0 set, or bit 3 set and bit 0 clear.

Jan = 1  = 0001 : 31 days
Feb = 2  = 0010
Mar = 3  = 0011 : 31 days
Apr = 4  = 0100
May = 5  = 0101 : 31 days
Jun = 6  = 0110
Jul = 7  = 0111 : 31 days
Aug = 8  = 1000 : 31 days
Sep = 9  = 1001
Oct = 10 = 1010 : 31 days
Nov = 11 = 1011
Dec = 12 = 1100 : 31 days

That means you can shift the value 3 places with >> 3, XOR the bits with the original ^ m and see if the result is 1 or 0 in bit position 0 using & 1. Note: It turns out + is slightly faster than XOR (^) and (m >> 3) + m gives the same result in bit 0.

## NumericDate
      A JSON numeric value representing the number of seconds from
      1970-01-01T00:00:00Z UTC until the specified UTC date/time,
      ignoring leap seconds.  This is equivalent to the IEEE Std 1003.1,
      2013 Edition [POSIX.1] definition "Seconds Since the Epoch", in
      which each day is accounted for by exactly 86400 seconds, other
      than that non-integer values can be represented.  See RFC 3339
      [RFC3339] for details regarding date/times in general and UTC in
      particular.

public static DateTime ConvertJsonUnixTimestamp(long timestamp)
{
    DateTime origin = new DateTime(1970, 1, 1, 0, 0, 0, 0, DateTimeKind.Utc);
    return origin.AddSeconds(timestamp);
}

public static long ConvertToJsonTimestamp(DateTime date)
{
    DateTime origin = new DateTime(1970, 1, 1, 0, 0, 0, 0, DateTimeKind.Utc);
    TimeSpan diff = date.ToUniversalTime() - origin;
    return Math.Floor(diff.TotalSeconds);
}