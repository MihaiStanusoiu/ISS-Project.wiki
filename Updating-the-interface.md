used in **Network**

## Introduction

The process of **updating the interface** with the latest information available is one of the core functionalities of the application.

## Problem encountered

Initially this functionality presented a bit of a problem. Given two logged in users' windows, at the action of one user, both windows should update with the latest information. However, the problem was that, since the system uses the identifier of the user that did the action to perform permission checking, when the update was distributed across all user windows, it would also update the active user of all windows with the user that did the latest action.

## Solution

To solve this rather complicated problem, we created a new table in the database that stores the ip and identifier of the active user. This allows us to distribute the update to all active users with only the necessary information, without updating the active user of all windows. A record is added to the table when a user logs in and deleted when it logs out, keeping the table clean and eliminating the possibility of errors because of non-existent active users.