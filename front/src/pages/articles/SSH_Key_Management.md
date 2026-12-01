---
layout: ../../layouts/MarkdownPostLayout.astro
title: SSH Key Management
slug: ssh-key-management
publishDate: 2026-11-29
tags:
  - terminal
  - dev_environment
---

For my personal machine I've only really needed one ssh key and that was for Github. The pass year or so I've been getting together a home sever, and ya I could use the browser to access it. But I would rather have access through my terminal. To do so I would like to not have to put the password everything.

Going to follow the Github tutorial but with some extra commands.

## Setting up SSH

creating keys for ssh for Github

1. generate key

   `ssh-keygen -t ed25519 -C "youremail@example.com" -f ~/.ssh/id_ed25519_github`

2. copy internal file:

   `pbcopy < ~/.ssh/id_ed25519_github.pub`

3. Do the GitHub thing where you put the public keys

Now We've been through the process once we can some what repeat step 1 something like

`ssh-keygen -t ed25519 -C "youremail@example.com" -f ~/.ssh/id_ed25519_homeserver`

## Setting up config

Before we are able to make a connections we will need to set up a config file as such

```
# ~/.ssh/config

Host github.com
   AddKeysToAgent yes
   UseKeychain yes
   IdentityFile ~/.ssh/id_ed25519_github
   IdentitiesOnly yes

Host homeServer
   AddKeysToAgent yes
   UseKeychain yes
   IdentityFile ~/.ssh/id_ed25519_homeServer
   IdentitiesOnly yes

```

## Checking connection

Once we have the public key stored in Github we can type `ssh -T git@github.com` in our terminal.

for the server, need to paste the public key in the server ssh. and then connect to home server

```
ssh <username>@<ip address>
```

### Keychain for the MacOS

It will still ask for the pass phrase every git action, to avoid it we are going to add apples keychain. we also need to add an option to the config, which we already did above.

`ssh-add --apple-use-keychain ~/.ssh/id_ed25519_github`

check the connection again and hopefully it all worked out for you.
