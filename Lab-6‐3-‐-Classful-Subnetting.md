In this lab, we built three networks and connected them so they could communicate. 


the issue I was running into was that although the routers could communicate and the endpoints could communicate with their respective routers, an endpoint in one network couldn't contact the other. The issue was that I had set the IPv4 for the serial the same on both routers connecting.

When rip routing, ensure that you're in version 2. Once you've inputted the network ID, go to CLI and type "version 2". 

