# Day 8: permissions, processes and subnets

## Permissions
- chmod 640 allows the owner, the group and all others this: Owner: read and write. Group: read. Others: nothing
- The password file gets 600, because:it is given to restrict access and ensure only the owner can read and modify it

## Processes
- The program that ate the processor:stock-sync.sh
- I stopped it with this command:  kill 15146 ps aux | grep stock-sync.
- "Address already in use" means: "Address already in use" means the port  application is trying to use is already occupied by another program or process.

## Subnets
- The subnet I chose for Sales, and why this size:
Sales,50,192.168.20.0/26, 
Reason for choosing this size: I used the /26 subnet because it provides 62 usable IP addresses which are sufficient for 50 devices as per the request, and it leaves 12 additional IP's which can be used in future in case of team extension.

## For my mentor
- The hardest part today: Hardest part was understanding the subnet allocation and how different conditions are met with different subnets
- One question I still have:How can i assign subnets efficiently while also keeping in mind the possibility of future extension?
