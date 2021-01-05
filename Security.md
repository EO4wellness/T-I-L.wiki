# Code 

# Online 
## Fast or Slow: Check out Fast or Slow, the only free website speed profiler that tests your site from 18 locations worldwide. https://www.fastorslow.com

## WordPress 

## Word Fence: 

### Attended: https://youtu.be/mbyfP3Osty4 
              * Today: 2021-01-05
              * WP-Scan is a tool for WP to discover what plugins are being used at a site.
              * proof of concept in vulnerabilities: a way to duplicate the vulnerability 
              * don't disclose newly discovered vulnerabilities until the code author has a chance to patch/fix it 
              * Zero Day : it is already being hacked by hackers--so it just needs to be fixed ASAP. 

### This WordPress security plugin also provides ongoing security-related education for the WordPress community.  [the plugin](https://www.wordfence.com/), [the service](https://www.wordfence.com/), [weekly YouTube live stream](https://www.youtube.com/channel/UChUNbUrIUgvLpzXJrGHhOPA), or the [Think Like a Hacker](https://www.wordfence.com/blog/category/podcasts/) podcasts which are also available on [Spotify](https://open.spotify.com/show/4JN3SfhRpEsWQNzoZNWBaJ?si=ZcE9e1ZKTTGUdNzflGoHug). Generally, I try to catch and follow most of their weekly broadcasts.  
### Date / Topic / Resource URL / Notes:
* Dec 1 / [Spammers Can Use Your WordPress Domain...](https://youtu.be/3-IJw94hDvQ) 
   > 0:01    Introduction - Scott Miller -Stop Email Spammers from Destroying your Reputation. Message: feedback@wordfence.com Subject: WordFence >Live  

>5:05    Introducing Ram Gall (Threat Analysis ) and Chloe Chamberland (Threat Analysis)

>8:26    Swag Question:  What does SMTP stand for?  https://forms.gle/ML3JmfpDxJ1KWwzA8  

>9:11    How does email work? 

>10:00  Swag Answer: Simple Mail Transfer Protocol, Email doesn't always happen in one hop.  It is an old protocol so it opens security vulnerabilities. 

>11:16   Email Spoofing: what is it and demo. 

>15:24   Self-Hosted Email receiving bounce backs from messages you didn't send. 

>19:18   Simplest Solution:  SPF or Sender Policy Framework (DNS record, recommends adding it right away) 

>23:00   Harald Palma's  Recommendation TXT "v=spf1 mx-all"  (self-hosted email)  MX (mail exchange records) 

>25:09  DKIM (Domain Keys Identified Mail)  - public key encryption and TLS - Ensuring Integrity 

>27:00  Q & A

> DMRC 

### Date / Topic / Resource URL / Notes:
Attended 2020-12-22 Live Stream [WordFence live](https://youtu.be/sfLLrJc2K6k) hosted by Scott Miller whose topic today is: Soloarwinds Casualties Mount: Could it Happen to WordPress? #wordfencelive  

Tuesday, Dec 8, 2020, hacked.

United States Cybersecurty and Infrastructure Security Agency, US [CISA](https://www.cisa.gov/), announced, "...poses a grave risk to the federal government." 

Network Management System software provider, SolarWinds, was the victim of the attack.  Today's live-stream was about how this impacts WordPress & WordFence users. 

WordFence CEO:  Mark Maunder
WordFence Security staff: Chloe Chamberland and Ram Gall

What is a supply-chain attack?  Ram: "A supply-chain attack basically involves gaining access to a system by targeting a trusted third party used by that system. This can occur at any part in the supply chain." 

Mark Maunder spent much of his time in this live-stream recalling a lot of details regarding related hacker history. 

Next, Scott, Ram, and Chloe discussed more details which are known about this specific hacker attack and its details.

Ram reminded everyone, sarcastically, about Username/Password best practices are still an important and key security issue. 

This hacker attack included the hackers "signed" the code authentication certificate. This causes a lot of anti-virus programs to overlook it. 

What does "APT" stand for? [Advanced Persistent Threat](https://en.wikipedia.org/wiki/Advanced_persistent_threat). 

C2 stands for [Command and Control](https://en.wikipedia.org/wiki/Command_and_control)

[Network Management System](https://www.solarwinds.com/network-management-software) also known as NMS 

The attack itself have pivoted into secondary attacks. As such, there isn't any one specific recovery path for those who have been infected.  Look thru code, make certain you don't have new users who don't belong, and other aggressive security paths. 

WordPress:  Is it a target?  It could be, because 1/3rd of the internet runs on wordpress. These attacks were targeting the 3rd most popular software in its category. So far the attacks against WordPress are unclear if this is a nation state and/or organized crime. Wordpress core has already adverted major attack with an update security issue.  



# Back End 

