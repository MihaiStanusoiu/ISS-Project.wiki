## Introduction

The active user refers to the identifier our application uses to determine which client did an action.

## Problem encountered

Initially, identifying who did an action so that we could use the user information for data consistency. Given two logged in user windows, each of them with their own active user identifier. When one of them does an action, the active user identifier is overwritten globally.

## Solution

To solve this rather complicated problem, we created a new table in the database that stores the ip and identifier of the active user. This allows us to no longer directly use the active user from the client, but to get the client's ip and then from the database to extract who the active user of the action should be, thus avoiding the global overwriting of the active user for all clients.