This section outlines the design of the system, and how each of the components work, at a high level.

> Note: this is being written as if it is the final product, so some of the details may not be fully fleshed out yet.

# Overall Architecture
![Overall Architecture](https://github.com/SaxyPandaBear/TwitchSongRequests/blob/mainline/architecture/architecture.png?raw=true)

# Web application
The web application is the main user interface that is customer-facing. The purpose of this, from a client's perspective, is that they should be able to authorize our service to perform the required actions (and only those required actions) in order to integrate their Twitch channel's channel points economy with their Spotify song queue.

The UI code is an Angular project, and is backed by a NodeJS backend. The UI directs the user through authorizing Spotify and Twitch access, in that order, in order to allow the service to interact on the user's behalf. The backend interacts with AWS Secrets Manager in order to create the OAuth tokens for the authorization, and also sends a message to SQS, in order to initiate a persistent connection to the streamer's channel events. 

# Twitch event interceptor
![Twitch event interceptor architecture](https://github.com/SaxyPandaBear/TwitchSongRequests/blob/mainline/architecture/event_interceptor.png?raw=true)
The Twitch event interceptor is a Scala app that polls for messages from SQS, which are populated from messages initiated from the web app. The event interceptor is the main workhorse of the service, in that it creates persistent WebSocket connections to the Twitch PubSub API. The service looks up the OAuth access token for Twitch in Secrets Manager, based on the Twitch channel ID, and requests a WebSocket connection to the PubSub API, to start receiving events from Twitch for the channel topic. 

The interceptor manages it's own connections, and is able to accept SQS messages that indicate that a channel should be disconnected, such as in the case that the user chooses to turn off usage of the service, or the passive activity monitor determines that the Twitch channel is not active anymore. It has an internal, custom round-robin load balancer that delegates WebSocket connections to a set of static clients that are instantiated when the app starts up. The load balancer is intelligent enough to not attempt to create a new client connection to Twitch on a WebSocket client that is already at capacity - [Twitch documentation](https://dev.twitch.tv/docs/pubsub#api-limits) dictates that there should not be any more than 10 connections per client IP, so 10 client connections per host. That being said, the docs also state that each client connection can listen to up to 50 topics on the same connection. This means that we can have up to 500 concurrent connections on a host.

When the app receives a channel point redemption from a given channel topic, it parses the event, and determines if the app needs to act on the event by checking for `TwitchSongRequests` in the title of the event. If so, then the app parses the user input to send the Spotify URI that it expects in an SQS message to a queue that is connected as an event source to the queueing Lambda.

## Latency considerations
Ideally, we would do all of the validations upfront with respect to the user submitted Spotify URI. Unfortunately, it doesn't make sense to in order to maintain a low latency execution for each event. that is parsed. In order to validate that the Spotify URI is truly valid, we would have to make a roundtrip request to Spotify (also authenticated) in order to check if the URI exists. This added latency means it takes longer for us to parse an event, and in the scenario where there are a lot of events streaming in (such as from a large channel), we introduce the concern of dropping messages because we are too slow in processing.

# Spotify queueing function
The queueing function is an AWS Lambda that receives events from an SQS queue. The messages on the queue indicate a Twitch channel ID, and the Spotify URI to queue up. The channel ID is used as a primary key to fetch the Spotify OAuth token, in order to queue the input Spotify URI in the user's player.

# Twitch stream activity monitor
The stream activity monitor workflow is a mechanism to passively check whether the given Twitch channel is currently live, If a channel is not live when this workflow runs, the workflow initiates the steps necessary to delete/free up resources (revoking OAuth access tokens, deleting DynamoDB records, and disconnecting from the user's channel topic). The purpose of this monitor is to clean up stale usage, so that we can have more capacity for other users. This will be executed in a state machine controlled in an AWS Step Function.

This workflow runs on a fixed time schedule with a CloudWatch event. The general order of operations is:
1. Scan/page through all of the active channels that are using the service, that have a connection check-in time from later than an hour before the start of the job
2. [Map](https://docs.aws.amazon.com/step-functions/latest/dg/amazon-states-language-map-state.html) over all of the records, and if a channel is still live on Twitch, update the check-in time, otherwise pass the channel to the next step
3. For the channels that are no longer live, initiate a request to stop the connection(s) to Twitch in the event interceptor, as well as delete the associated record(s) in Secrets Manager and DynamoDB. This can be done [in parallel](https://docs.aws.amazon.com/step-functions/latest/dg/amazon-states-language-parallel-state.html) with separate steps. It's safe to do in parallel because the channel is already offline so there shouldn't be any disruption to their service.

## Twitch API usage
In a perfect, parallel world, we could use the [Search API](https://dev.twitch.tv/docs/api/reference#search-channels) in order to make a separate request per channel that needs to be checked, and act on them all in parallel. This, however, does not fly in the real world, where we have to deal with the capacity of the server we are interacting with, whether it's their scale, or API limits defined by them, etc. Because of these real-world implications, we should (again, ideally) make a single request upfront to get the entire universe of streams, and then filter based on our needs. Again, this is impractical, because doing that requires to hold all of the items in memory, and this does not scale well for a cost-efficient serverless workflow.

This needs to be addressed.

# Authentication and authorization

![Secret management architecture](https://github.com/SaxyPandaBear/TwitchSongRequests/blob/mainline/architecture/oauth_management.png?raw=true)

> TODO: finish this

### User data

> TODO: finish this