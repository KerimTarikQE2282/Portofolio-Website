---
title: "Meet Fekri Corp: The Company I'm Building to Break"
description: "I'm building an entire enterprise network from scratch, a fake company with real infrastructure, and then I'm going to attack it."
pubDate: 2026-12-08
tags: [active-directory, homelab, fekri-corp]
cover: ./images/cover.png
coverAlt: "Glowing purple network diagram of a DMZ, internal network and domain controller, with a long-haired anime figure looking up at it from below"
draft: false
---

A week ago I said pentest certs are losing their meaning, because too many people learn to attack systems they've never built. That post reached more people than anything I've ever written. So here's me putting my money where my mouth is.

I'm building an entire enterprise network from scratch. A fake company, real infrastructure. Then I'm going to attack it.

This is the company.

## Fekri Corp

Fekri Corp is a fictional civil engineering firm. They design buildings for construction companies: drawings, CAD files, project folders, the usual. I've cast myself as their newly hired system administrator, the person who has to stand the whole thing up and keep it running.

Why civil engineering? Because it's boring in the best way. It's a normal company with normal needs: file shares, a few servers, departments that shouldn't see each other's data. No fantasy, no CTF gimmicks. Just the kind of network thousands of real small firms actually run, which is exactly the kind that gets breached.

## Who works at Fekri Corp

A network is only interesting because of what's on it. So Fekri Corp is a real little company on paper.

There's an engineering team, senior and junior, who own the project and CAD files — the actual designs the company sells. There's HR, sitting on contracts and personnel records. Finance, with invoices and payroll. A CEO and a CFO at the top. And me, the lone IT admin holding it all together.

![Fekri Corp org chart: CEO Feruz Abdu over three senior engineers and their junior engineers, alongside the CFO, HR, Finance, the office administrator, the IT admin accounts and two service accounts](./images/org-chart.png)

Each department has data the others shouldn't see, and that's the whole point. HR shouldn't read Finance. Engineering shouldn't read HR. The office administrator shouldn't have the keys to the domain. Getting those boundaries right is the job. Getting them subtly wrong is how real companies get owned — and it's exactly the kind of mistake I'll be planting later.

That mix — valuable data plus human-shaped access rules — is what makes even a small firm like this worth attacking. It's not the size of the network that matters. It's who can reach what.

## The architecture

![Fekri Corp network: Internet to the DMZ (10.0.20.0/24), through JUMP01 into LabNet (10.0.10.0/24) with DC01/DNS, File01, Srv01 and Workstation01](./images/network-architecture.png)

Two networks, not one.

- **The internal network (LabNet)** is where the company actually works. The domain controller, the file server, a Linux box running the day-to-day services, and an engineer's workstation all live here.
- **The DMZ** is the slice exposed to the outside world. It holds the company's public website.
- **JUMP01** sits between them. It has one foot in each network and is the only way across. In a real attack this is the pivot: you compromise the public-facing side, land on the jump host, and use it to reach the internal network you were never supposed to touch.

Everything routes out to the internet through a NAT gateway, and nothing from outside can reach the internal machines directly. That separation is the whole point. It's what turns "I found a vulnerable website" into the long, interesting road to "I own the domain."

## How an attacker would move through it

Here's the thing about that diagram: it isn't just topology, it's a route.

Picture someone who wants Fekri Corp's project files. They can't reach the internal network — nothing from the outside can. All they can see is the company website, sitting alone in the DMZ. So that's where they start.

1. **Break in through the website.** A vulnerable web app, an outdated component, a weak login. However they get in, they now have a foothold on JUMP01, the machine hosting the site.
2. **Realise where they've landed.** JUMP01 isn't just any box. It has a second network card — one foot in the internal network. It's the bridge.
3. **Pivot inward.** Using JUMP01 as a stepping stone, they can now reach machines they could never touch from outside: the file server, the Linux services box, the workstation, and the domain controller.
4. **Go for the domain.** Once inside, the real game begins — hunt for credentials, abuse misconfigurations, and work toward Domain Admin, the keys to the entire company.

Every step of that chain only exists because of how the network is built. That's why I'm designing the structure carefully before planting a single weakness: so when the attacks come, you can see exactly which door each one walked through.

## Why build it clean first

Here's the discipline I'm holding myself to: build it properly before breaking it.

It's tempting to litter the network with vulnerabilities from day one so there's something to hack by the weekend. I'm not doing that. First I'm building Fekri Corp the way a competent-but-overworked sysadmin would: sensible defaults, a real group structure, least privilege where it counts.

Then, deliberately and one at a time, I'll introduce the weaknesses real companies actually have. A service account with a weak password. A share readable by people it shouldn't be. A user with rights they were never meant to get.

The reason is simple. If I plant twenty vulnerabilities at once, I can't tell which attack path I created on purpose and which one I made by accident. Worse, I never get to see the contrast: the clean version, then the one changed thing, then the attack path appearing. That before-and-after is where the actual understanding lives.

## What's coming

This is post one of a series. The plan:

- Standing up the domain controller, the first real day of building
- Users, departments, and how a company's org chart becomes an attack surface
- File shares and the permission model that quietly decides who can read what
- And eventually, the fun part: breaking it, and watching the attacks light up

I'm documenting all of it. The wins, the mistakes, the two-hour detours over something that should've taken five minutes. Because that's the part the courses skip, and it's the part that actually teaches you.

If you want to follow along, [follow me / subscribe link].

*Understand the ground before you learn to break it.*
