---
title: "Backing up a digital life"
showtoc: true
hideMeta: true
---

With today's technology, it's easy to be overwhelmed by how so many things are digital or otherwise non-tactile. It can lead to feelings that our important memories are never safe from being lost to the ether. At the same time, it's so easy to be inundated with a tidal wave of digital content. It becomes hard to sort through what is worth keeping versus what isn't when your phone can take 20+ photos a second at any time.

The purpose of this document is to describe how I have tried to tame this digital life. It's not perfect, and it sometimes changes when I find places for improvement. Hopefully, this can help others.

## Definitions

These definitions should be close to standard data storage terminology, but I make some clarifications for how they are used in this document.

| Term           | Definition                                                                                                                                                         |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Cold data      | Data that changes rarely, if at all (e.g., historical photos, important career work, etc.)                                                                          |
| Ephermal       | Temporary data that may not be backed up at all                                                                                                                    |
| Hot data       | Data that is constantly changing (e.g., current projects, recent photos, etc.)                                                                                      |
| Primary device | A device that you can funnel your important data through, used to organize your data for backup                                                                    |
| Warm data      | Data that is undergoing some changes, mostly for organization to be backed up or culled (e.g., just finished projects and documents, photos for organization, etc.) |

## Devices (sources of data)

There can be numerous sources of data that you create throughout the day. Devices that create data that may need to be backed up can be PCs, tablets, phones, or gaming consoles. The data can be photos, saved games, documents, projects, or contact info.

Out of all of these devices, pick one that you are the most comfortable using and designate it your digital life "hub". This device is where all important data will flow to be organized and then backed up.

## Data syncing (ephemeral data)

The one thing that can make wrangling a digital life easier is to find a good way to sync all of your ephemeral, or "in-flight", data. This is stuff that you create and might still be working on: a document you're typing, an application you're programming, photos you've just taken. Finding a good syncing service makes it so that whatever you're creating on one device automatically shows up on all your other devices. Thankfully, cloud syncing services are plentiful today, so you have many to choose from.

Here are some important factors when choosing a syncing service:

1. **Focus on a single syncing service.** Using multiple can be overwhelming and make it harder to know where any digital artifact is quickly.

2. **Make sure it supports all of your devices.** For the syncing to work seamlessly, it must support all the different devices you use. Regardless of whether you are Team Android or Team Apple, make sure all your data is synced across all your devices.

3. **It must make photo files easy to access.** You will need access to the actual files, not just the images, of your photos for organization and backups.

> [!WARNING]
> 
> One trap I fell into was using Google Photos for my photo organization. It works very well and has a lot of features, but once you try to get a copy of your photo files to back them up yourself, you will see the problem. Google Takeout is the only real way to get all of your photos, and it doesn't offer syncing, just a one-time data dump that will take a couple of days if you have many photos. It's nearly impossible to use this process for incremental backups. I would avoid Google Photos, and thus Google Drive, as your syncing service for this reason.

I've landed on **Microsoft OneDrive**. It automatically syncs my photos from all my devices and gives them to me as files, not as an opaque photo service like Google Photos. It also supports all of my devices.

## Data organizing

At this point in this document, absolutely nothing has been backed up. **That's right, do not think of syncing services as a backup.** Their purpose is to gather all of your data into one place. In our case, it's to funnel that data to your **Primary Device** for further organization.

Organizing your data will involve going through the synced data (in my case, my OneDrive) and determining what is "finished" and can be moved out of the cloud and onto my primary device for further organization. This process should become routine and should happen often enough that your cloud drive doesn't accumulate too much data.

> [!TIP]
> OneDrive gives me a terabyte, but I don't ever want to accumulate nearly that much data in my cloud syncing service. It becomes too much to mentally manage. Try to keep the amount of data in the cloud as slim as possible.

Examples of "finished" data that should be moved out of the cloud are: documents you've finished writing, nearly all your photos, and projects that have been completed.

The data organization process should loosely follow these steps:

* Move all your photos to the primary device. Once you've taken them, there's usually nothing more to do with them other than organize and or cull them. I organize all my photos by the date they were taken in a directory structure like "YYYY/YYYY-MM". Don't bother with special directories for albums. That level of organization happens when I upload some photos to a sharing service (see below).
* Any documents you finished or are seldomly changing and you want to keep, move them into an off-cloud documents directory. Do the same for any other projects.
* Financial documents should be moved off-cloud whenever it makes most sense for you. I move all mine after I finish filing my taxes.
* Any files left over that you don't want to keep should be deleted.

## Backups

### Tier 1 (working copy)

Tier 1 is your primary device. In my case, it's a combination of my desktop PC and my NAS. However, the NAS isn't important, and this method works without it. I use a NAS to make it simpler to access my warm and cold data storage items from devices in my house. When I am organizing my data as above, I store anything that is finished--warm or cold data--to the NAS. If I still have something I want to do with it, it stays on my PC's local drive.

I use Macrium Reflect to make daily backups of my PC's local drive (not including the OneDrive) to my NAS.

### Tier 2 (easiest backup)

I use Macrium Reflect to make daily backups of my data on my NAS to an external USB drive. This includes all my warm and cold data, as well as my PC's incremental backups of its hot data.

### Tier 3 (offsite backup)

This is where having a NAS comes in handy. I have a daily task that runs on my NAS that makes a backup to Backblaze. It happens when I'm asleep, and I never have to worry about it. I'll get an email if it fails. That's the best kind of backup-one that happens automatically, that you don't have to think about.

If you don't have a NAS, look into cloud backup services that provide software for you to back up a PC. I know Backblaze has an affordable desktop backup solution that includes backup software. However, you won't have as much control over the backups as you will with their B2 service.

### Cold storage (the irreplaceable stuff)

Some of your data may be of interest to others after you are no longer around. Think of photos of family, career milestones, emails to children in college, etc. I still have the earliest emails that I sent from college almost 30 years ago! I recovered them from ancient floppy disks that had been stored in my parents' attic.

For this type of data, I add an extra step that I call "cold storage". I burn this data to M-Disc Blu-rays, which are claimed to have a 100+ year lifespan. I don't count on that, though, so I check the discs for errors every couple of years.

Unfortunately, optical storage software and hardware seem to be dying. There's no real good solution here. What I do is:

* Invest in a full-size M-disc capable Blu-ray burner, not one of the slimline ones. It should need a separate power supply. The slimline ones seem to fail a burn every so often.

* Burn the M-disc Blu-rays using Nero Burning ROM (a shell of its former self) using the Nero SecurDisc option to get extra error recovery data burnt to the disc. I don't like that this ties me to a closed-source application for my most important data, but the only other good option is DVDisaster, which I've had no luck with.

* Include some way to easily check the validity of the data. Ideally, you can insert the disc and run a scrip to check that the data is good, or you need to make a new backup.

* Store the discs in actual jewel cases and someplace temperature-controlled and safe.

* **Absolutely do not encrypt or otherwise password-protect this data!** Remember, this is also for when you may not be around anymore. It should work for your next-of-kin with no trouble.

## The 3-2-1 rule

The 3-2-1 rule for backups is a good rule of thumb that can be used to determine if your important data is safe enough. It states:

* Maintain **three** copies of your data

* Use **two** different types of media for storage

* Keep at least **one** copy offsite

So, does this plan follow the 3-2-1 rule for backups? Let's map it out here:

| Copy                             | Media      | Offsite?           |
| -------------------------------- | ---------- | ------------------ |
| Primary device/NAS               | SSD or HDD | :x:                |
| External drive                   | HDD        | :x:                |
| Cloud backup service (Backblaze) | Cloud      | :heavy_check_mark: |
| Cold storage/M-disc[^1]          | Blu-ray    | :x:                |

It looks good to me. It's a good combination of "easy enough to follow through on, but robust enough to be worth it".

## Software used

| Purpose               | Application         | Open source alternative |
| --------------------- | ------------------- | ----------------------- |
| Photo management      | ACDSee Photo Studio | DigiKam                 |
| Backup                | Macrium Reflect     | Pika Backup for Linux   |
| Optical Disk Creation | Nero Burning Rom    | K3B for Linux           |
| Photo sharing         | Ente                | Immich                  |

[^1]: I'm including cold-storage copies in this table, but they aren't a true backup because they are only a subset of the data included in other backups.
