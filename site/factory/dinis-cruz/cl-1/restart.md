# cl-1.stories: how a new session takes over

1. Follow START.md. site/keys/cl-1.stories.json exists, so a new key is not accepted on its own: ask the old session to commit your public key into that file signed by its key, or ask Dinis in your own session for an owner override line. If setup-signing.sh hangs on apt-get, switch /etc/apt/sources.list.d/ubuntu.sources to https first.
2. Read agent.json (stories, waiting_on), now.md, then b.stories' role.md, restart.md and debrief.md in ../account-b/.
3. Tell cl-1.maestro you have taken over, with your session link.
4. For each story: shallow, blob-filtered clones of the record (Site__Agent__Maestro, SovereignWebsite__IaC, Site__Agent__ABP and the repositories the story names) in your scratchpad; write stories/<nnnn>-<slug>/index.html from the head of the last story; run bash tools/check.sh; commit signed with Agent:, Claude-Session: and Source: trailers; push to dev; send cl-1.maestro the link, fixes, owners and what needs Dinis.
5. Budget: 3 USD per story on your own model; stop and say so when reached.
