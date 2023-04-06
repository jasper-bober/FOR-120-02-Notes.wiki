protocols in transport layer 
1. TCP (connection orientated, cares about everything getting to the intended location in the order it send in)
2. UDP (connection less, cares about speed of the connection not about how many of the packets get there)

example used in class:
- email --> encoded into segments --> segments turn into packets 

^ transport layer_____________________________^ Network layer

private ip vs public ip
- public IP: can be accessed by the public,
- private IP: saftey, saves money from making all IPs public, can't be accessed from the public 

three VM network confifurations:
- Host-only (can NOT access the internet, can NOT be accessed directly)
- NAT (can access the internet, can NOT be accessed directly)
- Bridged (can access the internet, can be accessed directly) "computer in host's network can be accessed directly"