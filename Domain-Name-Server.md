Welcome to the system-design wiki!

The very first component that we are going to discuss is the Domain Name Server (aka DNS).
Everything on the interest starts with a request. A request could be initiated in several ways, you typing a URL on google, you clicking a button, or submitting a form. But how does your request know where to take the information? How do you identify a machine on the internet?

Yes the IP address, uniquely identifies every machine on the internet. That's how you get caught when you commit a crime online.

So a Domain name server is someone who has all the information about all the resources accessible via the internet.
Thus you no longer have to remember the number, we can easily access the resource using the URL.

When you hit that request, your query is first sent to:

**DNS recursor:** The DNS recursor acts as a middleman for your DNS requests. It either returns the requested record from cached data (if available). Else if first sends the request to the root name server, then forwards it to the TLD server and then to the Authoritative Name server, then finally returns the response to the client.

**Root name server:** It points the recursive resolver to the specific TLD server as per the domain of the query.
There are 13 main root name servers, maintained by a non-profit organization named: ICANN

**TLD server:** This contains information for all the domain names sharing a specific extension eg: org, nic, com etc. This further responds to the recursive resolver with the specific authoritative server to be queried for that domain.

**Authoritative name server:** Last stop for the DNS query, it usually contains information specific to the domain name it serves.

TADA, you now have the IP address for the domain name you searched for, quite a lot of queries!!!