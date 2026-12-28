---
title: ThryveCTF Quals
description: Qualified + 3/4 web challs
date: '2026-8-14'
ranking: 31st
teams: 400
tags:
  - ssti
  - websockets
  - cmd-injection
published: false
---

<script lang="ts">
  import inconvenience from '$lib/assets/images/thryveCTF/inconvenience.png'
  import categories from '$lib/assets/images/thryveCTF/challenges.png'
  import webchallz from '$lib/assets/images/thryveCTF/webchalls.png'
  import chezz_website from '$lib/assets/images/thryveCTF/chezz/chezz_homepage.png'
  import chezz_websocket_first from '$lib/assets/images/thryveCTF/chezz/chezz_ws_connection.png'
  import chezz_websocket_second from '$lib/assets/images/thryveCTF/chezz/chezz_ws_response.png'
  import chezz_script_leak from '$lib/assets/images/thryveCTF/chezz/chezz_appjs.png'
  import chezz_vuln from '$lib/assets/images/thryveCTF/chezz/chezz_script_accepting.png'
  import chezz_exploit_1 from '$lib/assets/images/thryveCTF/chezz/chezz_exploit.png'
  import chezz_exploit_2 from '$lib/assets/images/thryveCTF/chezz/chezz_exploit_2.png'
  import chezz_exploit_3 from '$lib/assets/images/thryveCTF/chezz/chezz_exploit_3.png'
  import chezz_flag from '$lib/assets/images/thryveCTF/chezz/chezz_flag.png'
  import sketchy_homepage from '$lib/assets/images/thryveCTF/sketchy/homepage.png'
  import sketchy_admin from '$lib/assets/images/thryveCTF/sketchy/admin.png'
  import sketchy_bash_error from '$lib/assets/images/thryveCTF/sketchy/bash_error.png'
  import sketchy_beta_feature from '$lib/assets/images/thryveCTF/sketchy/beta_feature.png'
  import sketchy_cookie from '$lib/assets/images/thryveCTF/sketchy/cookie.png'
  import sketchy_credentials from '$lib/assets/images/thryveCTF/sketchy/credentials.png'
  import sketchy_flag from '$lib/assets/images/thryveCTF/sketchy/flag.png'
  import sketchy_jwt from '$lib/assets/images/thryveCTF/sketchy/jwt.png'
  import sketchy_ls from '$lib/assets/images/thryveCTF/sketchy/ls.png'
  import sketchy_otp from '$lib/assets/images/thryveCTF/sketchy/otp.png'
  import sketchy_robots from '$lib/assets/images/thryveCTF/sketchy/robots.png'
  import sketchy_vego from '$lib/assets/images/thryveCTF/sketchy/vego.png'
  import sketchy_admin_comment from '$lib/assets/images/thryveCTF/sketchy/admin_comment.png'
  import sketchy_decoding from '$lib/assets/images/thryveCTF/sketchy/decoding.png'
</script>

Hi again! :)

<br>

Some days ago I was browsing ctftime to check the upcoming CTFs, and, somehow, I stumbled upon this **ThryveCTF**.

<br> 

I was flabbergasted by the huge prize pool (*around $30k USD*), but, more than money, the thing that caught my attention was that this CTF was a **qualifier**, meaning that a restricted top cut of teams would be eligible to advance to the finals, where people meet up and play *on site*! And that's like super duper cool.

<br>

As usual, I started asking basically anyone I knew to form a team and play with me, since I really wanted to try my best and qualify for the finals.  
About an hour later, the team was ensembled, and it was a proper *fritto misto* of people.  
Just as I like it. :\>

<br>

The roster was as follows:
- **Me**: a mediocre *WEB* player
- **Cristiano**: a decent *MISC* player and my former team leader from the first CyberStrike team
- **Vego**: a solid *PWN* / *REV* player from my university who, miraculously, accepted my request
- **Dante**: a random guy I've never seen before, I stil have no clue how we did find him

Either way, we started a call on discord and things started looking scary when we took a closer look to the categories for this CTF

<img src={categories} alt="wbhook">

**DFIR** (Digital Forensics Incident Response) and **Malware Analysis** were two categories nobody was expecting, and they just happened to be two of the most rewarding categories, as they contains the highest number of challenges, and therefore, the most number of points (not considering the dynamic scoring)

<br>

I was a little disappointed in seeing only 4 web challenges, but overall i can call myself lucky after seeing the only 2 pwn challenges

<img src={webchallz} alt="wbchlz">

I started the CTF trying to play the web challenges, but after about 30 minutes the website became unresponsive, making dynamic analysis impossible, as all the web challenges were (kinda) blackbox. The situation that took an even worse turn since creating instances became impossible.  

<img src={inconvenience} alt="inconvenience">


Thankfully the announcers promptly made a post on discord addressing the issue where they stated that a fix was already on the way (overall, web challenges where down for 5 hours in total)

Having basically nothing to play on, I had to resort to one of the categories my team was not prepared for: Malware Analysis.

<br>

I'm not posting any writeup here but, with some patience, I managed to get all flags besides one, which still tickles my brain. 

<br>

After some good hours the web challenges were fixed, and I could finally play what I've ought to play.

## Chezz.com - 110 Solves

I spent way too much time on this challenge.

To put it simply, this is a website where you can play chess, but the admin never accepts your requests, so your objective is to somehow force the admin to accept your match.

<img src={chezz_website}>

One peculiarity is that websockets are used to communicate between client and server. As you can see, this is what our client sends to the server whenever we try to send an invite to the admin.

<img src={chezz_websocket_first}>

And this is the response the server sends back.

<img src={chezz_websocket_second}>

As you can see, both the `to_user_id` (the admin's id) and the `invite_id` are leaked.

This is the part where I lost most of my time. I was convinced there had to be a way to force the admin to accept our request, so I tried smuggling the protocol, which turned out to be the right instinct, only after checking a script I had, of course, missed.

<img src={chezz_script_leak}>

Now, this is what I was missing.

<img src={chezz_vuln}>

Whenever you accept a match, an `accepting_user_id` parameter was requested, and the server wasn't validating the origin of the request at all. This meant **anyone** could accept any pending match, as long as they had the opponent's id and the invite_id.

<br>

Time to do some exploiting. First, we send a legitimate invite to the admin.

<img src={chezz_exploit_1}>

Then, from the response, we copy both the `invite_id` and the `to_user_id`.

<img src={chezz_exploit_2}>

Finally, we craft and send our malicious request through the websocket.

<img src={chezz_exploit_3}>

And our job is done, now we can finally play with our non-consenting admin! The flag is then sent via the websocket.

<img src={chezz_flag}>

## Sketchy - 90 Solves

This challenge had some of the best and worst challenge design I've ever seen, and I'm sure you'll see what I mean.

<img src={sketchy_homepage}>

The website itself was pretty bland, there was just a canvas where you could draw, and two more buttons, one of which was disabled. Upon viewing the HTML source code, a peculiar comment caught my attention: some "credentials" had been left for everyone to see.

<img src={sketchy_credentials}>

Not knowing what to do with those credentials, I started making some educated guesses, beginning with the /robots.txt file, and my first guess wasn't wrong.

<img src={sketchy_robots}>

An /admin path was leaked, and visiting it revealed, unsurprisingly, an admin panel.

<img src={sketchy_admin}>

The credentials didn't work, so I inspected the HTML once more, and there it was: another HTML comment.

<img src={sketchy_admin_comment}>

Decoded from base64, it translated to "soup", and after cooking a bit in CyberChef, I found a way to decipher the credentials.

<img src={sketchy_decoding}>

The login process still wasn't complete, though, as an OTP was required. Fortunately, I quickly noticed that a cookie had been set: a JWT that included the correct OTP needed to log in as admin.

<img src={sketchy_cookie}>
<img src={sketchy_jwt}>

After logging in as admin, we were redirected to /ai-reading, where a "beta feature" allowed real-time text reading.

<img src={sketchy_beta_feature}>

After playing around a bit, I noticed a peculiar error popping up whenever I tried saving a file with a malformed name.

<img src={sketchy_bash_error}>

For whatever reason, this turned out to be the most effortless RCE the world had ever seen, and my teammate's reaction says it all.

<img src={sketchy_vego}>

Getting the flag from here was pleasantly funny.

<img src={sketchy_flag}>

## Inetrix Certifications - 10 Solves

I personally think this challenge was made to be anti-sloppable, but it backfired. Having only 10 solves, you might think it was a really complicated and complex challenge, but it really wasn't. Instead, it was really easy, but to get to the actual exploit you had to recon the whole website and try every single feature without giving everything for granted.  

The website was a really good-looking IT certification accademy, where you could register and take a test to get certificated, except you, for some reason couldn't. Every part of the website told you that you were ready to take the test, but you couldn't.

Now, here's the part where I spent most of my time: you had to analyze what happens when you try to logout of your account

For whatever reason, a cookie is_premium was created and set to false. I think their reasoning was that AIs almost never checks the /logout function, as it, in the 99% of the challenges, is self-explanatory and does not hide anything.

After setting that cookie to true you could take the test and get certificated.

Thank you for reading :) \<3