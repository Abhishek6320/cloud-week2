# Day 7: files, users and IP addresses


## Users and groups
- Nobody should work as root all day, because: One typing mistake then hits the whole system. With sudo you decide each time, and Linux writes down who did it.
- If I forget the a in usermod -aG, this happens: Without the a the user loses all other groups

## My IP addresses (only the first two parts, like 192.168.x.x)
- Laptop, private:192.168.X.X
- Phone on Wi-Fi, private: 192.168.X.X
- Codespace, private:10.0.X.X
- Laptop, public:122.167.X.X
- Phone on mobile data, public:127.59.X.X
- Codespace, public:4.240.X.X
- Laptop and phone on the same Wi-Fi share one public address, because: Because the router uses NAT to allow multiple devices to access the internet through a single public IP addr
- Does the shop's database server need a public address, and why: The shop's database doesnt need a public address as we dont need the customers to talk to the database its the web server that will talk to the database

## For my mentor
- The hardest part today: I'm still struggling to identify if the command i ran was successfully executed and the reason i felt this was because during creating and adding the users when i created the team.sh file and filled in the content and proceeded to the terminal and used bash team.sh it says that no such file or directory , so this is still confusing for me.
- One question I still have: Why does codespace have 2 private ip address and only one public address? are there two different ip addresses because we need to restrict accesses for certain people until a level ??
