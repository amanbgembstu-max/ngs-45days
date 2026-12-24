# Day 01 (2026-12-23)

## Setup output
- uname -m: arm64
- brew --prefix: /opt/homebrew
- which python: /Users/gisac/miniforge3/bin/python

## What I did today
- Mac যাচাই করেছি: Apple Silicon (arm64), macOS 27.2.1, ২২১ GB ফাঁকা।
- Homebrew দিয়ে git, wget, tree, htop, coreutils, gnu-sed, gawk ও VS Code প্রস্তুত করেছি।
- Miniforge (conda, mamba) বসিয়ে `ngs-base` নামে প্রথম environment বানিয়েছি, তাতে seqkit v2.14.0 আছে।
- SSH key দিয়ে GitHub সংযোগ করেছি এবং প্রথম repo `ngs-45days` push করেছি।

## What worked / what did not (exact error message)
- চলেছে: চেক স্ক্রিপ্টে সব ইনস্টল ও GitHub সংযোগ `[OK]` এসেছে।
- চলেনি: কোন টুল কেন বসালাম তা প্রথমে বুঝিনি, শুধু কোড দেখে চালিয়েছি। পরে আলাদা শিট পড়ে বুঝতে হয়েছে।

## 3 things I learned, in my own words
1. brew পুরো Mac-এর জন্য টুল বসায়, আর conda/mamba আলাদা আলাদা environment বানায়, যাতে এক টুলের সংস্করণ অন্যটিকে না ভাঙে।
2. `command not found` মানে সবসময় টুল নেই, তা নয়। টুলটি PATH-এ না থাকলে বা ভুল environment-এ থাকলেও এটা আসে।
3. `git commit` আমার Mac-এ কাজের ইতিহাস রাখে, `git push` সেটা GitHub-এ পাঠায়।

## Questions
- কোন টুল brew দিয়ে আর কোনটা mamba দিয়ে বসাব, নতুন টুল দেখলে কীভাবে বুঝব?
- Mac-এর `sed` আর Linux-এর `sed`-এর পার্থক্য বাস্তবে কোথায় সমস্যা করে? (Day 2-তে দেখব)

## Career track
- Task: `career/applications.tsv` বানানো; Praktikum-এর নিয়ম খোঁজা; Prüfungsamt-কে ইমেইল
- Tracker updated: yes/no

## First task tomorrow
- Day 2: Linux command line I, ফাইল ও ফোল্ডারে চলাফেরা দিয়ে শুরু

## Hours: theory _ / hands-on _ / career _ / sleep _
