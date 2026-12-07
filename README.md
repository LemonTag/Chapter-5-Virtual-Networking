# Chapter-5-Virtual-Networking


## Scenario
2 to 3 sentences. What was the situation and what question did the investigation answer? Frame it like a work ticket, not homework.

## Environment
One list: platform, services, tools, access level. Honest framing: "live multi-user Azure training tenant, Reader access."

## Investigation
The core. Numbered steps IN YOUR OWN WORDS: what you looked at, what you found, what you concluded at each step. 6 to 12 screenshots of meaningful moments (portal views, query results, before/after).

## What broke / what surprised me
The most credible section in the document. Dead ends, wrong guesses, the thing that took an hour. Employers know real work is messy. This section separates you from certificate collectors.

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
