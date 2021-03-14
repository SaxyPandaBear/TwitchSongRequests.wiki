Welcome to the TwitchSongRequests wiki!

The purpose of this project is to create a (hopefully) seamless integration between Twitch channel points and Spotify song requests.

# Inspiration 
This project was inspired by [Kaije](https://www.twitch.tv/kaije), because their Twitch channel has a channel point reward for requesting a song on Spotify. On that fateful day, I requested multiple songs in quick succession, and they told me to hold off on requesting songs because they have to stop working on art in order to manually copy the Spotify URIs I was sending, in order to queue the songs in their Spotify player.

# Usage
By reading the specific channel topic for when channel points are redeemed, this
app can intercept those events, and given a redemption that is configured to include `TwitchSongRequests` in the title, we can act react by taking the input for the reward redemption by queueing up a song in the user's Spotify player.

You can find a user guide [[here|User-Guide]]

# Architecture
The overall proposed archicture is shown below, and explained in greater detail in a separate [[wiki|Architecture-Deep-Dive]]:

![Overall Architecture](https://github.com/SaxyPandaBear/TwitchSongRequests/blob/mainline/architecture/architecture.png?raw=true)

# Contributing to the project

## Setup
Check the [[wiki|Developer-Setup]] to see how to get your dev environment set up. 

## Submitting pull requests
> TODO: add contributor guide