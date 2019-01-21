# Welcome to the shopifychallenge wiki!

This is an attempt to build a server side (my first ever) api which has the capability of fetching the items one at a time or all at once.

This is actually a bike store where a user can see all the bikes by visiting the url. 

http://127.0.0.1:5000/bikes/all

or if the user is looking for a specific title the user can also find that by supplying the argument title and its value for instance.

http://127.0.0.1:5000/bikes/select?title=giant

This url will fetch the bikes which has the title giant. 

Finally if the user wants to purchase a bike, the user should visit this url by supplying the values of the title that the user wants to buy. This will bring down the inventory count by 1. 

for example if the user wants to buy a giant.

http://127.0.0.1:5000/bikes/purchase?title=giant


