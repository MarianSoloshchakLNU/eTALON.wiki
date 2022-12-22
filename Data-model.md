# Class diagram

This section contains class diagram for chat app.


The main entities are:
* `User` - contains information about user
* `Message` - contains information about 1 message (text, receiver, date, etc)
* `Chat` - Unites 'Message' entities into 1 chat entity
* `UserChats` - unites `User` and `Chat` Entities

So the most important relationship is between `User` and `Chat` - **many-to-many** which is organised using additional table `UserChats`


<img width="1071" alt="image" src="https://user-images.githubusercontent.com/116181750/209132738-5a46ecc1-ae3e-4678-9aa0-7931b15a5e23.png">

# Data Retention Policy

A data retention policy defines why and how you store data, for how long, and then how you dispose of it. Data retention policies play a pivotal role in data management, enabling regulatory compliance, legal defenses, and disaster recovery.

**In this project we do not keep any sensitive data**

But we have monthly job to remove Images from the storage which are not longer in use (user sent image, but he deleted chat later)
