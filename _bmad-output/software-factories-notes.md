# Software Factories: rough notes

Original notes, saved as written on 2026-12-26. Input for the product brief.

---

I want to create an AI Factories System that allows me to spin up speciallized factories, e.g. a software factory focused on dead code removal or a factory that continuously improves documentation. Or a generalized software factory that can work with my human team to get work done within our existing tools and SDLC.

It needs to be multi-player, meaning that multiple agents and people can interact in a single thread. This is explicitly different from "coordination via git commits".
Threads should be permanent and immutable. 
Agents should have permanent definitions (areas of focus, rules, models, etc.)
The agents should work in the cloud or locally.
The agent execution environment should be hardened against undesirable agent behavior.
Execution environments can be ephemeral.

We will need evals.
I'd like to be able to use subscriptions to access the LLMs. Claude Code is the one that is likely to be problematic.
I was thinking that probably Pi Durable would be a good harness for this, and then the Pi team came out with Pi Roam, which appears to have basically all of the features that we need to get this to work. 

I'd like for everything to be pluggable. For instnace, it should be able to keep track of a simple text-based todo list, but it should also be able to keep track of a task hierarchy with dependencies or integrate with Jira or Linear (as examples). The idea is that it needs certain primitives (like tasks) but shouldn't force the user into a particular mechanism. 

It should work for monorepos and multi-repos equally well.

I'd like for it to be capabable of self-improvement.

It needs to be able to build apps for Windows, Mac, Linux, Android, and iOS.

I like the idea of factories-as-code using something like https://github.com/warpdotdev/open-factory-spec.

I also like the idea of agentic readiness similar to https://factory.com/product/agent-readiness. I would be great to have factory definition starting points that help organizations improve their readiness for broader factory use.

Things to incorporate:
- linters
- formatters
- static quality checkers
- fuzzers / property testers
- mutation testing
- Playwright
- Turborepo
- BMad Method v7

I'm considering utilizing Kubernetes and container images to define and spin up/down execution environments.

For deterministic workflows, something like N8N or LangGraph.

I like the idea of automation tiers as discussed in https://blog.bmadcode.com/blog/field-guide-automating-epics-and-multi-session-builds/.

I like the hiearchical breakdown of work into Initiatives, Epics, Stories, and Tasks, but I don't want to force the structure. For example, an agent should be able to work on a simple bug fix story without needjng to create an artificial Initiative or Epic above it.

I'm also interested in potentially using a terminal multiplexer like tmux, rex, herdr, etc. that would allow the factories to use any agent harness that they already have access to rather than customizing something on pi durable or langgraph.

I've also been looking into other implementations of software factories or agent coordination setups to see the current state of what's possible and what is common/unique among them.
- https://www.software-factory.dev/
- https://ona.com/
- https://openchamber.dev/
- https://openrig.dev/
- https://www.warp.dev/
- https://www.openhands.dev/
- https://factory.com/
- https://t3.codes/
- https://orca.dev/
- https://www.superlogical.com/rex
- https://herdr.dev/
