Endpoints on one switch can only ping each other if they're on the same VLAN.
For configuring Trunk, ensure that you've changed it from access to trunk, then double check that your VLANS are selected. If those two things are done, then you're good.
For configuring as an access port, make sure that you set the VLAN number to match the VLAN you desire from you're database. Then, when you connect the endpoint to the switch, make sure that it's connected to the port that has the VLAN you want that endpoint to be on. 
