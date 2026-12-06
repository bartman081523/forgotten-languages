# Where do they have servers?

- **Subreddit:** r/ForgottenLanguages
- **Post ID:** `1nn0p4m`
- **Author:** u/CrabsNapoleon
- **Created:** 2025-09-21 19:10:12 UTC
- **Score:** 14 | **Reported comments:** 6 | **Archived comments:** 7
- **Permalink:** https://www.reddit.com/r/ForgottenLanguages/comments/1nn0p4m/where_do_they_have_servers/

## Post Body

Hello, I often come across translation attempts here, I used to spam it with hallucinations too. However, after deeper analysis and writing of tokenization nodes, my knuckles were already hurting. So I changed my approach. Where are they? 
The domain FL is registered with Whois Privacy Protection Service, Inc., state: Washington, USA.

Anyone try pinging?

## Comments (7)

- **u/bitcoin_moon_wsb** · 2025-09-21 20:38:50 UTC · score 0 · `nfhhf1b`

  Seattle

- **u/mattperkins86** · 2025-09-21 22:45:53 UTC · score 13 · `nfi5yet`

  Pinging the domain will do nothing but give you the A record for the webhost. If they use something like cloudflare or any type of reverse proxy, then this will also get in the way of a simple ping. 

  I am a cysec engineer and have done quite a bit of digging into the infrastructure of FL and the sister site, AL.

  Forgotten languages has nameservers hosted on (funnily enough) name-services.

  https://preview.redd.it/7xl24d3zilqf1.png?width=685&format=png&auto=webp&s=874b8492ea1ef34a5268468c028d5d25cf30ec8a

    
  This name services company is owned by a company named "eNom LLC" And is a basic domain registration company. 

  Their mail servers (MX Servers) point to google. Which makes sense, as the main forgotten languages pages are hosted through blogger (A google owned blogging platform)

  I will continue my dive in the comments of this comment, as I can only post 1 image per comment.

  - **u/mattperkins86** · 2025-09-21 22:48:34 UTC · score 10 · `nfi6fk7`

    Using a tool I wrote, I am also able to scrape any known subdomains from the forgottanlanguages domain. These are a little more interesting

    https://preview.redd.it/sbmxzwytjlqf1.png?width=744&format=png&auto=webp&s=8ff3de52b7f02779c5436d2125fc2cc59f725b6e

    But all leads nowhere as we don't have access to these pages on the blogger platform. (The 142.251.221.83 IP address leads to the blogger platform, you can do a whois lookup and see it is owned by google.)

    So while this information is interesting, it doesn't really lead anywhere as all name servers, web servers and mailservers are hosted on googles cloud platform.

    Where things DO get interesting though, is the sister site, AL. (aureumlinguae.com)

    - **u/mattperkins86** · 2025-09-21 22:57:29 UTC · score 11 · `nfi7zy7`

      Aureum Linguae's servers are a little different. Taking another look at their hosting providers, we see a lack of google. Which is a good sign.

      https://preview.redd.it/4lfxxyskklqf1.png?width=670&format=png&auto=webp&s=90891aaf0549c18f1fcf0a8bfe6b5e4d6a067521

      The block of IP addresses that 185.177.155.40 belongs to, is owned by someone names Mattias Kaneteg, an entrepreneur and CEO of various companies that includes a hosting provider. 

          inetnum:        185.177.155.0 - 185.177.155.255
          netname:        EPROFESIONALHOSTING
          country:        ES
          admin-c:        DC10120-RIPE
          tech-c:         DC10120-RIPE
          status:         ASSIGNED PA
          mnt-by:         es-ecommerce-1-mnt
          created:        2016-11-15T16:37:35Z
          last-modified:  2016-11-15T16:37:35Z
          source:         RIPE
          
          person:         Mattias Kaneteg
          address:        C/Hermanos Machado 19
          phone:          +34911401900
          nic-hdl:        DC10120-RIPE
          mnt-by:         PROFESIONALHOSTING
          created:        2013-02-07T12:11:06Z
          last-modified:  2019-09-25T15:23:07Z
          source:         RIPE # Filtered

      Taking a look at the location information of this particular IP, leads to Spain. Which, for anyone who has done any type of research into FL, is quite a juice piece of info considering the supposed identity of Ayndryl. 

      In any case and TL;DR: Yes, people have definitely looked into the location of the servers and where they are hosted. And no, there isn't too much in terms of interesting info to be gathered.

      - **u/random_access_cache** · 2025-09-22 11:35:27 UTC · score 1 · `nfkyl8m`

        What???? This is insane research, super fascinating stuff, anything we know about that CEO?

      - **u/Longjumping_Mud2449** · 2025-09-22 11:37:43 UTC · score 1 · `nfkywce`

        I'm frustrated about the lack of inflated-egos within FL's infrastructure. Normally you'd see someone involved pop up and share too much info out of pride/arrogance.

        One day someone's gonna slip up and start spillin the beans!

      - **u/justsomerandomdude10** · 2025-10-19 20:06:35 UTC · score 1 · `nkd5kxi`

        he certainly doesn't seem like the FL type to me, must have just be someone using his hosting service 
        https://kaneteg.com/mattias-kaneteg
