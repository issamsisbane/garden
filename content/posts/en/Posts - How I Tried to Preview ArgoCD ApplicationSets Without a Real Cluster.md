---
lang: en
---

𝐇𝐨𝐰 𝐈 𝐓𝐫𝐢𝐞𝐝 𝐭𝐨 𝐏𝐫𝐞𝐯𝐢𝐞𝐰 𝐀𝐫𝐠𝐨𝐂𝐃 𝐀𝐩𝐩𝐥𝐢𝐜𝐚𝐭𝐢𝐨𝐧𝐒𝐞𝐭𝐬 𝐖𝐢𝐭𝐡𝐨𝐮𝐭 𝐚 𝐑𝐞𝐚𝐥 𝐂𝐥𝐮𝐬𝐭𝐞𝐫

It's very easy to make mistakes with ArgoCD ApplicationSet generators. A wrong selector or a typo in a template field, and you only find out once it's already generating (or deleting) Applications on a real cluster.

I wanted a guardrail in CI that answers one question before that happens: 𝘸𝘩𝘪𝘤𝘩 Applications will this ApplicationSet generate ? Name, project, repoURL, path, targetRevision, destination, which clusters match the selector.

𝗧𝗵𝗲 𝗥𝘂𝗹𝗲𝘀 𝗜 𝗦𝗲𝘁

- No real Kubernetes cluster
- No full ArgoCD install
- No Docker-in-Docker inside the CI runner
- Fast, one binary, one image

𝗙𝗶𝗿𝘀𝘁 𝗔𝘁𝘁𝗲𝗺𝗽𝘁: 𝗙𝗮𝗸𝗲 𝘁𝗵𝗲 𝗖𝗹𝘂𝘀𝘁𝗲𝗿

My first plan was to simulate the Kubernetes API with kwok (no Docker, no kubelet), seed it with fake cluster Secrets, and run `argocd appset generate --core` against it. 

But it was a dead end, this command search a running repo-server pod... With kwok I can't mock an entire pod...

𝗧𝗵𝗲 𝗣𝗶𝘃𝗼𝘁

The part I actually cared about, list/clusters/matrix/merge generators plus template rendering, is pure parameter substitution. None of it touches Git or the repo-server.

So instead of faking a cluster, I wrote a small Go binary that imports ArgoCD's own generator packages directly and runs them against in-memory fake Kubernetes clients preloaded with mock cluster Secrets. Literally the same code ArgoCD runs in production, no risk of drifting from its templating behavior.

I had a clear idea and not many free evenings, so I paired with Claude to get the first working version, then reviewed every generator quirk myself in a container to make sure the output matched real ArgoCD behavior.

𝗥𝗲𝘀𝘂𝗹𝘁

Tests pass, the tool correctly filters clusters by label selector, resolves targetRevision and server values from cluster labels, and cleanly rejects `git`/`pullRequest` generators with an explicit error.

𝗟𝗶𝗺𝗶𝘁𝘀

git, pullRequest and scmProvider generators need real network access to a repo-server or a forge API, so they're out of scope. And every new ArgoCD release risks breaking this since it depends on internal packages, not a public API.

𝗧𝗮𝗸𝗲𝗮𝘄𝗮𝘆

Fun project to explore how far you can push ArgoCD's internals without standing up a cluster, and a good excuse to try pairing with Claude on something outside my usual workflow. But honestly, maintaining this against every ArgoCD release is more work than I need for the little I actually use it for.

It would be nice, if the ArgoCd Team allow us to generate applicationSet like this but I guess it's too diffcult when you have to deal with git generator for example. I won't work on it anymore but you can find the repo there if you are curious.