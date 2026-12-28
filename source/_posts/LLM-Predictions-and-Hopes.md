---
title: LLM Predictions and Hopes
date: 2026-12-27 18:53:11
tags:
- programming
- llm
---

My predictions and hopes for LLMs in the next year or so.

<!-- more -->

For the past year, I've been a near daily user of Claude Code. I started using mostly Sonnet 4, then used some Opus 4, then Sonnet 5 and a bit of Opus 5, then almost almost Opus 5.5, and now Opus 5.6. I use ChatGPT and Gemini from time to time for adhoc questions or requests, especially since the latter is built into Android phones and Android Auto. I use Claude Code at work that they pay for, and maintain the $20/mo. plan for myself. Except for once or twice, I've never run out tokens in the rolling 5 hour window, so this plan is sufficient for me. For me, Claude Code is a very impressive tool - it's handled pretty much everything I've thrown at it with an, at least, satisfactory outcome. That's not to say that the harness + models are perfect, far from it, but they're very impressive, especially after Opus 5.5 was introduced.

Over the past few months, I've been exploring (shopping, I suppose) for other setups. Some of what Anthropic and OpenAI are doing doesn't make me happiest, and they seem to trade places in my view of "what the heck are they doing?" every so often. I'd get interested in OpenAI's offerings, then they'd do something dumb and I'd be comfortable staying with Anthropic. Then Anthropic would do something dumb, and I'd start (resume) looking at other options. At work, we're largely happy with Claude and that doesn't seem likely to change, but that hardly means I'm locked into Anthropic for personal projects.

I love the idea of open models and want their development to continue. I've done some learning exercises with building a (*very simple*) [LLM harness](https://github.com/Celeo/simple_llm_tui) running a compacted Qwen model locally on my RTX 3080 Ti with `ollama` (and `ollama-cuda` because Arch btw). My learnings were more complex than either "wow" or "meh": I was simultaneously impressed with the simplicity of what a harness *needed* to be and impressed at what the modern, mainstream harnesses *are*, and excited by actually seeing a model run on my local hardware while being amused with how dumb it was. Perhaps my key takeaway was encouragement that in a tech movement that seems largely dominated by a few massive corporations, there are groups (and corps) working on open models that anyone (with the hardware, but that's a whole 'nother thing) could run themselves.

By the way, I'm not full decided on my *ethical* views on LLMs - there are things I think are good like lowering the barrier to entry to programming and controlling hardware, and things I don't like my career being potentially affected, the flagrant disregard for copyright/IP, companies trying to pull ladders up behind them, corpo arrogance, etc. etc. It's complicated, and I make no claim of knowing the best path forward.

Looking forward, here are some thoughts on what may happen, keeping in mind that I'm just a random programmer with no industry insider information.

## Continued adoption of Claude Code

Claude Code has been a really powerful tool and I don't see that train stopping. Anthropic's (overall) very successful IPO shows that, at least, investors are sufficient interested (or just looking to make a buck, but I'm not sure those are actually separate positions...). I know people *and* companies continued to adopt Claude Code, and as people get familiar with using these tools for work I expect them to increasingly demand them. Claude Code (and Claude Desktop, which I've not used much) has a good position of out-of-the-box impressive:

1. Get an account
2. Install the tool
3. Tell it to do stuff
4. ???
5. Profit

Pretty easy, and all it costs for a personal plan is $20 to get a lot of work done.

Where I think Anthropic will struggle is the *actual* costs of a large group of using it regularly. High-profile companies have been in the news for restricting their employees' use of LLMs due to the cost, and large groups will probably continue to balk at the realized costs. I've read posts from people talking about how the monthly plans are subsidizing token costs, but I don't know enough to agree or disagree with that position. From what I'm reading on the subject, Anthropic is looking to get Claude into more regulated enterprise environments, which smaller or FOSS harnesses will likely not have the money (or insider contacts) to get in on.

## Open models & harnesses

I've read a lot of praise for open-weight models, but I read a lot (too much) HackerNews and Lobsters were the majority of the posters are the people who'd already be interested in such things. As the largely Internet has (regrettably) become super corporate, I expect the LLM market to follow, and as things like IRC and Gopher have grown out of a sort of "hacker culture", I expect open-weight/open-source models and FOSS harnesses to be similarly viewed. For people who have the time and knowledge, customization of their setup has always been something available, achievable, and *shareable*, like Unix UI ricing, terminal configs, dotfiles, etc. Many people though, include the group that likes to configure stuff, often times just want stuff **to work** without having to fuss with it. I'm often a member of both groups - I run Linux ([EndeavourOS](https://endeavouros.com/)) and like my terminal ([wezterm](https://wezterm.org/) + [fish](https://fishshell.com/) + [starship](https://starship.rs/)) configured a certain way, but don't go as far as some reaching for extreme setups like Nix or Gentoo (though kudos to the people who like that sort of thing).

For harnesses, I've experimented *a bit* with [Pi](https://pi.dev/), [Aider](https://aider.chat/), and [Crush](https://crush.charm.land/), and hope to continue in 2027. I think it's high time that I step into the world of constructing what, more exactly, what I want my personal LLM setup to be. I've been a pretty happy user of Claude Code for a year, but that doesn't mean I owe them anything: neither a continued subscription nor any sort of loyalty. If they're going to put out models that don't want to do tasks that Anthropic is restricting for whatever reason, then I and others with the time & means to will look elsewhere. The US companies *really* don't need to spend so much time advertising for Chinese models.

## Hybrid setups

On the aforementioned forums I read about people with *super* configured setups with a bunch of custom stuff built for Pi and using a complicated (to me) mix of corporate frontier models from multiple providers, smaller focused models, and open-weight models with custom orchestrators to bring everything together. That's great for them, but that's too much for me. I've been reading into Google's Antigravity offerings lately in addition to keeping an eye on what OpenAI has been pushing out. I like that Antigravity will let me use Opus & Sonnet in their harness, though I'm not sure I'm sold on the idea of managing agent swarms that Antigravity seems to push as a good idea, both for token usage concerns and for **my** mental overhead. I know people who like to have like 5 agents chugging away at different tasks in git worktrees, but that's not me - I want to keep an eye on what the LLMs are doing, and for that I need to context switch between what each harness is doing. I'm not saying that I restrict Claude Code from dispatching subagents for research tasks or anything, I'm fine with that; I don't want 4 agents working on 4 different tickets across 7 different branches/worktrees and autonomously handling VCS and opening PRs and all that jazz. At work, the first instruction in my Claude settings is for the LLM to not do any git/jujutsu operations unless I explicitly ask (like for untangling merge conflicts) and I've found this does a pretty good job of not letting the LLM get ahead of me. I know and have read about people who are happy to point their harness at a ticket and walk away while the LLM does research, planning, implementation, testing, and PR. That's great for them, but I want more human-in-the-loop than that. Apparently Antigravity is more "make a plan, review, then implement" than Claude Code is going with their removal of the plan mode where Anthropic expects us to hand the harness a prompt and follow the "come back later" approach. To each their own, I suppose.

For me, I plan to pay for a month of Antigravity Pro (or whatever Google is calling it; their offering lineup is extremely confusing) to see how that goes, and then drop some cash into OpenRouter and setup a personalized Pi setup using several different models and see how that goes for me. I'm thankful that I'm in a position where I can take the time and spend the money to evaluate different plans & setups. I expect the tech forums to have plenty of people talking about doing similar, looking to find the best setup for them with respect to output, speed, and cost. As I noted before, though, many people will want it to "just work" and while that's fine, they'll be tied to the speed **and decisions** of whatever provider they're going with.

## Closing thoughts

It's been a wild year in tech. A lot of people have lost their jobs (not just due to LLMs), a lot of people have had to refocus or shift their roles, and those of us who tried to stay away from LLMs are now writing blog posts on how we want to interact with the tech in the future. It's a weird place we're in, and I'm really unsure what the future of tech looks like. Part of me is excited, and part of me is anxious. LLMs have broken down strongholds of crap like Adobe, but they've also lead to websites both being crawled to death and constantly attacked. They've empowered people to build apps to improve their daily lives who never could have before, but also introduced an unknowable vast amount of slop to the world that we may never dig our way out of of. LLMs are a tool, yes, but they're being driven by people and companies with real goals and expectations. Before, a GUI or CLI tool ways just a tool and *how it was used* mattered more. Now, the tools are being provided with in-built guidelines of what **and how** they should do, and the user is no longer in complete control. LLMs are being used, and misused.

I don't want to close with some grandiose doom-and-gloom like "I hope we survive" because that doesn't do anyone good. Perhaps ... I hope we (the old and new) are able to continue making software that *people* can use and enjoy. Yeah, that sounds good to me.

Happy New Year.
