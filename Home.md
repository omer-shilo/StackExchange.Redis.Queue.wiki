Welcome to the StackExchange.Redis.Queue wiki!

Usage : Take a look at the publisher and Listener projects.

TODO : finish the alignment between the message publisher and the listeners , for some reason the distribution is not equal.

TODO : working on a "middle man" to have all the subscriber - connect to it , so it will be the only one getting the signal from the publisher - and then assign a worker to process a message according to the next free subscriber.