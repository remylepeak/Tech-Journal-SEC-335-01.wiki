This link is to our full google doc which goes into more detail and has the overall scope which each specific question we answered. https://docs.google.com/document/d/1R4YEKHt0bNDePtg84mN5XSmP0c4MV25NvFVCCPo7GCA/edit

For this lab, we decided to run scans and find out more about chegg.com and the people who run it. I have used Chegg before in Champlain to help me out with statistics homework, so I was curious to learn more about this site. 

From simple Google searches, we found that Chegg has four different domains, all of which were hosted with QWS Cloudfront. We couldn't much info based on the IP addresses, other than the locations of two different servers, one being around the Chicago timezone, and the other being more specific in Ashburn, VA. 

This file, https://drive.google.com/file/d/1BvHlelq3-X4EwJukLWP_ygQlvT4hObZ8/view?usp=sharing was gathered from using theHarvester. 

Based off of what we found from simple passive recon, some notes for further recon are included as: 
Who owns the danlr@chegg.com email (possibly Dan Rosensweig, CEO of Chegg) and what kind of permissions do they have? There is also elee@chegg.com who might be another named user.
*Is there a way to find the IP address of the Chegg headquarters instead of just finding the AWS server IPs that the sites are hosted on?
These questions would take more than simple recon to figure, as you would need more advanced commands to find out. 

Using simple Nslookups, such as nslookup chegg.com, we were easily able to find IP addresses and aliases of the specific server. You can find specific pictures of the nslookups used in the google doc. 

