Cookie is a small piece of data sent from a website and stored on the user's computer by the user's web browser while the user is browsing [wiki](https://en.wikipedia.org/wiki/HTTP_cookie).

You can get access to work with cookie using cookie methods of request object:

```java 
request.cookies();                         // adds cookies to the map
request.cookie("example");                 // get access to the cookie via name
request.cookie("example", "value");        // set cookie with a value
request.cookie("example", "value", 1000);  // set cookie with max-age term (in sec)
request.removeCookie("example");           // remove cookie
```