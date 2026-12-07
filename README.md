# Chapter-5-Virtual-Networking


## Scenario
2 to 3 sentences. What was the situation and what question did the investigation answer? Frame it like a work ticket, not homework.
I have picked up a ticket  "our new service can reach the customer-data storage account, but I don't understand why or how. Can someone walk me through the network path?" I'm looking for it and walk through the workload subnet to see what is happening.

## Environment
One list: platform, services, tools, access level. Honest framing: "live multi-user Azure training tenant, Reader access."
Platform: Microsoft Azure Environment: Live multi-user Azure training tenant Services: Azure Function App, Azure Storage Account, Microsoft Entra ID Tools: Azure Portal Access Level: Reader access



## Investigation
The core. Numbered steps IN YOUR OWN WORDS: what you looked at, what you found, what you concluded at each step. 6 to 12 screenshots of meaningful moments (portal views, query results, before/after).
I first went to the vnet to find where the traffic came from. I went into the subnets and I found the IP that was used. 

<img width="1892" height="714" alt="Screenshot 2026-12-04 182003" src="https://github.com/user-attachments/assets/ee03d492-8d38-4cfb-b372-b304140c92e1" />

I then went to check the filter and went to the nsg lad workload I found that one source is allowed over the http. 

<img width="1518" height="512" alt="Screenshot 2026-12-04 182343" src="https://github.com/user-attachments/assets/9b4aefc2-7b8c-403f-8a5f-3f4caf72c705" />


Then I did a filter check to where do the packets leaving this subnet go. The subnet has a route table attached in the rt-lab-workload and I looked for the next hop IP address.

<img width="686" height="386" alt="Screenshot 2026-12-07 181345" src="https://github.com/user-attachments/assets/f46adc3b-b1e3-49dd-9086-57bcc75f6707" />

So everything is forced through the appliance but the storage account arrive without ever touching it. The public network access is disabled. I go to the endpoint private Ip address to see what happen.

<img width="946" height="437" alt="Screenshot 2026-12-07 182736" src="https://github.com/user-attachments/assets/7d4b3b06-58bc-40fa-8ad1-250edf90ccb2" />


<img width="834" height="409" alt="Screenshot 2026-12-07 183407" src="https://github.com/user-attachments/assets/c8b2b629-31e2-4789-843c-d125226d64c9" />


The last part was the name the one that closes the ticket. So I'm looking up the name and DNS. I'm back to the private DNS zone and looking for the records set under DNS management. I went into the 
storage and looked in the Ip configurations for the private Ip address that closed the ticket. 

<img width="879" height="427" alt="Screenshot 2026-12-07 184059" src="https://github.com/user-attachments/assets/238530d9-7919-4001-b1d8-af09c4d39fb9" />




## What broke / what surprised me
The most credible section in the document. Dead ends, wrong guesses, the thing that took an hour. Employers know real work is messy. This section separates you from certificate collectors.

I struggled to understand how the flows worked and how they are all connected with each other. 

What surprised me is that how the nvet packet never leaves while everything else is doing their own thing without it. 

at are the implications of not having PIM. Or what if interns or even seniors deploy resources carelessly without reviewing anything? 


As you learn more, you can pick up on worse case scenario's and as cybersecurity professional, our jobs are entirely focused on knowing every possible way something can break or be abused.


## Findings and recommendations
What you determined, plus 2 or 3 recommendations as if you were reporting to the resource owner.



## What I learned
3 to 5 bullets. At least one technical, one "what I'd do differently."






HOW TO WRITE IT: A TICKET REPLY, NOT REALLY A REPORT

You can keep this shorter and keep in mind it's addressed to a person. Structure:





THE TICKET: Quote the question as the app team asked it. Two sentences.



THE TRACE: Five short sections, one per hop, each in the same shape: what I checked, what I found (described, not quoted), what it means for the path. Keep each one to a paragraph.



THE ANSWER: One paragraph, the actual reply you would send to the app team. The lab's wrap-up is a model for this. Yours should read something like: the app asks for storage by name, a private DNS zone answers with a private IP belonging to an endpoint inside your own subnet, the packet never leaves the VNet, the NSG outbound defaults allow it, and the endpoint's /32 route outranks the forced tunnel so the firewall never sees it. That is why it works.







THE FIVE HOPS ARE YOUR SECTION HEADERS

The lab hands you the structure so you can use it exactly, because it is the order a real trace runs in.





THE VNET: Where does the traffic start? Which subnet, which slice of address space?



THE NSG: What is the filter at the subnet edge allowing in and what is it denying?



THE ROUTE: Where does the route table send outbound packets and why does some traffic ignore it?



THE PRIVATE ENDPOINT: How does a PaaS service with public access disabled become reachable from inside the VNet?



THE NAME: How did the app find the private address?











WHAT I WOULD FLAG: One or two lines. Even a correctly configured path has something worth noting: is the network team aware storage traffic bypasses inspection? Is that intended? A good analyst questions risky configurations they find and report back, not necessarily just an answer to their original question.
