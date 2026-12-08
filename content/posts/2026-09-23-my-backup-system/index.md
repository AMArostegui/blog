---
title: "Notes on my personal backup system"
date: 2026-09-25
draft: false
tags: [Computing, General]
author: "Antonio Miras"
description: ""
showToc: false
---

# How do most people store their data?

I often wonder how regular (non-computer) people keep their backups organized. It does not mind if you are tech-savvy or not, I'd think everyone keeping their information in the digital world actually have a strategy in case things go wrong, their cell phone is stolen, computers break down, cloud account access is lost, or other setbacks.

I think most people under my radarlocal, 90%? keep their data stored on the big american tech conglomerates. iPhone/Mac users store everything in Apple Cloud and Windows and Android users in OneDrive / Google Drive. But how many space do those providers grant for free? This is what ChatGPT has to say as of Sept 2026

| Ecosystem | Free cloud storage | Shared with |
| --- | --- | --- |
| Apple / iCloud | 5 GB | iPhone/iPad backups, iCloud Photos, iCloud Drive, Mail, etc. |
| Google / Google Drive | 15 GB | Google Drive, Gmail, and Google Photos |
| Microsoft / OneDrive | 5 GB | OneDrive files/photos, Outlook.com attachments, and Microsoft 365 app data |

CODEX says:

> The notable exception is email: Microsoft also gives 15 GB of separate Outlook.com mailbox storage, while OneDrive’s 5 GB is the cloud-file quota.
> Although Android does not inherently require Google Drive—manufacturers and users can choose alternatives. In practice, Google’s 15 GB is the most generous of the three default bundles, but it fills with mail and photos as well as files.

I think those are fairly generous free allowances, but not enough for the regular folk that spends his holidays shooting pictures. Let's see what paying a fee takes you. Local Spanish prices are shown:

| Provider | Paid storage tiers | Typical monthly price |
| --- | --- | --- |
| Apple iCloud+ | 50 GB · 200 GB · 2 TB · 6 TB · 12 TB | €0.99 · €2.99 · €9.99 · €29.99 · €59.99 |
| Google One | 100 GB · 200 GB | €1.99 · €2.99 |
| Microsoft / OneDrive | 100 GB · 1 TB · up to 6 TB family | €2 · €10 · €13 |

Again quoting CODEX:

> A few practical distinctions:
> - Apple: storage is for one Apple ecosystem; the 200 GB plan and up can be shared with family.
> - Google: the quota covers Gmail, Drive, and Photos, and can be shared with up to five other people. Google also now sells larger AI bundles: 400 GB (AI Plus), 5 TB (AI Pro), and 20–30 TB (AI Ultra), but these are primarily AI subscriptions rather than straightforward storage upgrades.
> - Microsoft: 100 GB is Microsoft 365 Basic. The 1 TB Personal plan (€99/year) includes Office apps; the €13/month Family plan is six separate 1 TB allocations, not one pooled 6 TB bucket.

To me, all are good value for money but, personally, I don't want to keep my personal data on foreign companies' servers, not just for privacy concerns (in the end, I'm a Windows user; you have to give something), but for the conflict of interests between a rich foreign company and me. It's not a fantasy scenario assuming that tomorrow, an AI bot trained to keep the legal interests of the company, and some regulation of the US goverment, would automatically flag my account as problematic, for some undeterministic reason not even the developers can identify. AI systems work like that. Who, then, would I complain to? These corporations are famous for their lack of customer service, and for them, a single user is a drop in the ocean, so they'd better remove a given account rather than risking giving access to a shady citizen or, worse, a terrorist. A few lucky people have proven it's possible to move things on Hacker News or Reddit and get the attention of an actual human employee in a high enough position to move things in your favor, but this scenario remains very unlikely and psicologically exhausting.

So I decided a long time ago that I wouldn't rely on any cloud or storage providers to keep my data, although I understand the tradeoff and accept I'm making my life more difficult. People choose the easy out-of-the-box solution because they are willing to trade privacy for convenience, knowingly or not. And regarding the safety concern that I explained in the above paragraph, let's also be honest and weight that risk. How often have you heard about an Apple/Google/MS account being frozen, compared to those people who lost all their data after a laptop was lost or a computer broke down or an external disk faulted. For your average non-computer guy, the safest option is also the more convenient, so they go for one of the major providers.

But back to my use case, I need to own my data, implement a reasonable level of security and to keep the effort to handle my backups low.

# What do I need? Categorizing the data to backup

I've come up with a double hierarchy to sort my data. According to privacy, **Offline, Online, Public, External** and according to access frequency, **Hot, Cool, Cold**. Each file can be sorted into one category for each hierarchy.

**Offline** data I consider too private to be accessed through the internet. However, this category name is only a guidance. It would be an acceptable compromise to keep these files behind a VPN, but only if managed by myself. This category includes my house legal deed, banking information, SSH certificates, or passwords I don't keep in my password manager. **Online** information is still only for my eyes, but unauthorized access wouldn't be the end of the world. It includes things like my pictures collection or private code repositories. I have very little **Public** information; I don't even use social media. It's limited to open source projects I keep on GitHub, and this blog. **External** is a special case I'll explain later

Access frequency needs not explaining. Everybody accesses newer information more often, but in some cases, a file can be quite old but still frequently accessed because it keeps the whole history, or simply, older information is constantly replaced by newer. For example, my pictures collection is **Cool Data**. My house scripture or the university practice I made 25 years ago is **Cold Data**. This blog, the repositories of active projects, and my national ID card are **Hot Data**.

![Data Classification Map](images/data-classification-map.svg)

Now, let me explain what I mean by **External** privacy category. No man is an island and although my desire would be to remain the sole owner of everything, that won't happen as long as you use any online service for copyrighted media. This is what *External* is for. The ownership of data stored in internet services is foggy as we have a mix of copyright, privacy and corporate laws that leaves the average guy clueless. In the old days you could by a music CD or a movie DVD and you were the owner of the data, as long as you didn't redistribute. But nowadays this seems not to apply anymore. I'm not elaborating on these topics as it is out of scope for this entry. Common sense does not seem to work anymore, however I want to keep access on material I have spend my money on, without the intent to redistribute. Hopefully I won't be breaking any law.

This is the list of the internet services I use and would like to, somehow, back up

1. Audiobooks: Audible
2. Music: Spotify
3. eMail / Calendar / Contacts: Fastmail
4. TV: Netflix 
5. Gaming: Steam / GOG
6. Banking

First, I'll keep this manageable. On TV and gaming, I give up. I find modern TV boring and even if I didn't, saving such content is impractical; the juice is not worth the squeeze. On gaming, I rather buy from GOG as they are DRM-free but many titles are Steam only. Anyway, I rarely play anymore, so the effort is not worth it either.

On banking, every January I used to save all movements from the past year, but new EU regulations have made it a hassle, and now 2FA is involved to download movements older than 90 days; so I need to keep authenticating on and on. That was the last straw so I decided to give up backing this up.

Now the interesting cases. I'm a casual on TV and gaming, but not with audiobooks. I curate my collection and I'm fond of most books I've read. I sometimes re-read those I found interesting. Of course *Audible* DRM-protect their books, so I had to find a workable system to remove it and store in an open format. I did manage to do it but won't elaborate. I purchased an application, run it against my library from time to time and store the unlocked books on my server. This is a previous step to put them in my backup system.

On *Spotify*, It would be impossible to save all music I listen to, but at least, I do want to keep my playlists, albums and favourite artists in an open format. I use [Exportify.net](https://exportify.net/) and [SpotMyBackup](http://www.spotmybackup.com/). Sadly as I'm writing this I noticed SpotMyBackup is not active anymore, altough [someone has forked](https://github.com/AlexanderMelde/MySpotBackup) I'm yet to try the new fork.

I also want to keep my emails, calendar entries and more importantly, contacts, safe. I use Fastmail and consider this company customer friendly so I'm not planning to leave anytime soon, but I'd rather keep my data safe. You never know when they are selling their company to private equity. For now, they making so easy to export your data only makes me trust them more.

![Fastmail Export](images/fastmail-export.png)

# My current setup

Four pieces of hardware are involved in my current setup:

1. MSI laptop; my daily workhorse
2. HP desktop server
3. External USB WD hard disk drive
4. Raspberry Pi 4B

I keep all *Offline-Hot* data in my **laptop**. I've used Bitlocker in the past, but since I got this computer I no longer take it out of home; anyway I should re-enable it. All development information is on this computer, no matter its category. Usually repositories are of small size and in case they have external big size artifacts, I store them elsewhere. If the repository is public, its *remote* will point to GitHub, otherwise it will point to my Raspberry.

The **HP desktop server** is still with me only for its storage; I don't care about its computing capabilities. It has 4TB in RAID 1 configuration. The server is usually powered down because it consumes a lot of power. It has HP's proprietary iLO system offering several server-oriented capabilities, like wake-on-lan and others I don't use. But even when it's off this server uses up too much power. So it makes sense to keep all *Cool/Cold* data here, as I don't care about storage size. Because this computer cannot be remotely accessed, it cannot keep *Online* information. This is one of the main points for improvement, since it would be nice to have my pictures collection (*Online-Cool*) accessible from the outside, something like my own private Instagram.

A basic norm of backup management is not to place all your information in the same physical space. To comply, I use an **External WD hard drive**, which I used to keep at my mother's place, but since I no longer have that possibility, it has to move to my sister's.

Finally, I keep the **Raspberry Pi** not for its importance in my backup setup. I use it as an *remote* for my private repositories, but this is not really necessary since I already keep them backed up. The real reason is that some repos implement long-running background processes. My personal laptop is not always activo, so it is not a candidate to run those daemons and, as already said, the server wastes too much energy. I also need to run background tasks having nothing to do with my own sources, like a *DDNS daemon*.

![Hardware for my backup setup](images/backup-hardware)

My current setup is not perfect. I ideally would be replacing the *HP Server* by a low-powered NAS I can keep all day powered on and online. It should, somehow, have two different sandboxes, one accesible from the internet, and the other hidden behind a VPN. Ideally it could also replace the *Raspberry PI* to run those background tasks. I might address this on a future entry.

# Synchronization

The files are distributed between these hardware devices so I need to keep them synchronized. The source of truth goes from left to right, in this hierarchy

`MSI Laptop => HP Server => External WD HDD`

If a file is found in my MSI Laptop, it is the source of truth and has to be copied and overwritten in the other two devices. If a file is not found in the laptop, then obviously the master copy is on the HP Server and has to be copied to the External WD HDD.

In Linux-land they usually do these things using [rsync](https://es.wikipedia.org/wiki/Rsync), but it has no Windows version and is a CLI-only tool. I didn't feel like mastering a bunch of commands and I was already used to [GoodSync](https://www.goodsync.com/es) from using it in a position I held in the past. GoodSync is very convenient. Its UI gives you a clear picture of the current state of the information flow that I find very hard to grasp using a command line tool. However, I had to migrate because they've focused on cloud infrastructure and monthly payments; good for their business but not what I was looking for as a personal low fee/free user. Luckily I found [Free File Sync](https://freefilesync.org/), a Windows alternative. Admittedly, its UI looks dated, but it works remarkably well and ONLY the looks are dated, because its functionality is all that I expected, and got used to working with GoodSync. I quickly went for the *Donation Edition*, and as I write, have donated again. The application is honest about its name; it is really free, but if someone out there find the software useful, I encourage you to support its developers.

I have configured several tasks. The first two copy from the *MSI Laptop* to the *HP Server*. Everything else copies from the *HP Server* to the *External WD disk*

![Free File Sync Tasks](images/freefilesync-tasks.png)

I've tried to keep sizes manageable by ignoring build artifacts and directories that became too big, like *Python Virtualenvs* containing native frameworks.

![Free File Sync Ignore](images/freefilesync-ignore.png)

A good thing about the UI is how easy you notice an unexpectedly big folder has slided into the backup.

![Free File Sync Analyze too big](images/freefilesync-warning.png)

Notice how I am, unexpectedly, about to copy 8.55GB and 77K new files. I need to explore what I did wrong.
