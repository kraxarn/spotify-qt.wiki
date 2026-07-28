## What do I need to do in the Spotify dashboard?

1. Open the [Spotify Dashboard](https://developer.spotify.com/dashboard).
2. Create a new app with any name.
3. Go to "Settings".
4. Add "http://127.0.0.1:8888" to "Redirect URIs".
   * *Make sure to remove any trailing slashes that may be added after copying the URL.*
5. Click "View client secret".
6. Enter "Client ID" and "Client Secret" in the client in their respective fields.
7. Click "Authenticate" and login to Spotify as usual!

## Where is the Privacy Policy?

Currently, no telemetry is collected by the client, and as you setup your own app, no usage information is collected, so there's no use for a privacy policy. A privacy policy will be added if a public app is ever added, or optional telemetry is added, but there are currently no plans for either of them.

## Why do I need to log in to Spotify again when starting librespot?

spotify-qt and librespot are completely separate applications, using completely different Spotify APIs, and thus requires you to sign in twice. Even if they were connected, they would *probably* require different scopes and API keys for the different endpoints.

## Is spotify-qt dead?? It hasn't been updated in over a week???

No.

I consider this app to be very feature-complete, and not really requiring a lot of more work. I still very actively use it, and have a bunch of features I want to add at some point, it's just not very prioritised. I have other projects and things I want to work on too :)