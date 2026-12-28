# Global AI Volunteer Initiative

> Intelligence is a shared inheritance of humanity. Its benefits should reach everyone.

English · [简体中文](README.zh-CN.md)

**Have AI credits left before your plan resets? Help one developer with one open-source task, and stay for the follow-up.**

[Contact me about your project](https://github.com/sakuramisakas-max/global-ai-volunteer-initiative/issues/new?template=request-help.md) · [Browse requests](https://github.com/sakuramisakas-max/global-ai-volunteer-initiative/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22) · [Volunteer guide](FIELD-GUIDE.md) · [Impact](IMPACT.md)

## To developers building with limited resources

I started this initiative to support **developers in lower-income countries and regions who maintain open-source projects with few stars**. A tool can matter to an entire community long before it gets noticed on GitHub.

If you’re building a keyboard for your language, making a school app work offline, or trying to get your first release running on an older phone, **I’d love to hear from you.** You know what your users need. Tell me where another pair of hands would help.

You can [write to me directly in a public GitHub issue](https://github.com/sakuramisakas-max/global-ai-volunteer-initiative/issues/new?template=request-help.md) and mention [@sakuramisakas-max](https://github.com/sakuramisakas-max). Use whichever language feels most natural. A short note is enough, even if you’re still working on your first prototype.

> I’m building a reading app for schools with unreliable internet. After a restart, downloaded lessons disappear. Could someone help me reproduce this on another Android phone?

A public link helps if you have one. You don’t need an existing issue, a minimum star count, or proof of financial need. Let us know whether you welcome AI assistance and where you’d like us to use it. **Requests are public.** Please keep private code, personal details, keys and user data out of them.

## Contributions before launch

I submitted a pull request to each of **13 projects with four stars or fewer**. By 28 December 2026, **two had been merged and 11 were still open**. Both projects that merged a change had zero stars at the time of this check.

| Merged change | What changed |
| --- | --- |
| [TempoBench #44](https://github.com/djeada/TempoBench/pull/44) | Users can filter trials by benchmark name and still see statistics for the entire run. |
| [Keysight N6700 #105](https://github.com/ami3go/keysight-n6700-driver/pull/105) | The simulator reports malformed channel lists instead of silently selecting channel 1. |

[See all 13 pull requests, verification notes and maintainer feedback](IMPACT.md)

## How to volunteer

1. **Find one request.** Browse the requests here or start with a project you know. Give priority to small, overlooked projects from lower-income regions. Follow what local developers share about their work. Don’t guess their circumstances from a name or profile.
2. **Check what’s welcome.** Read the project’s rules and AI policy. Check for work already in progress. Ask before taking on an unclear task, and respect a decision to decline AI assistance.
3. **Choose a task you can verify.** Test an installation guide on a clean system, check a translation in a language you know, reproduce a bug, or add a regression test and a small fix. Use your own account. Nobody needs to share a subscription, password or API key.
4. **Come back for review.** Explain how you used AI, what you checked yourself and what remains uncertain. Respond to feedback. If you need to step away, leave a useful handoff.

There’s no leaderboard. Don’t send bulk comments or unsolicited automated pull requests. A clear reproduction that saves a maintainer an afternoon is a contribution worth making.

No suitable task yet? [Offer help](https://github.com/sakuramisakas-max/global-ai-volunteer-initiative/issues/new?template=offer-help.md) with a language you know or a task you can take on. This is optional and public. A GitHub username is enough.

[Practical examples and an optional AI prompt](FIELD-GUIDE.md) · [Share the initiative in English or Chinese](LAUNCH.md)

## Why I started this

I came across a bug in [Bikram Sambat](https://github.com/Nakarmi23/bikram-sambat), a library for Nepali dates. Calling `day(0)` should select Sunday, but the library treated zero as if no argument had been supplied.

I [submitted an AI-assisted patch](https://github.com/Nakarmi23/bikram-sambat/pull/67). The maintainer tested it and [showed me a case I’d missed](https://github.com/Nakarmi23/bikram-sambat/pull/67#issuecomment-8135734977). An invalid number could slip into the calendar calculations and cause a confusing error much later.

I reproduced the issue and [added an integer check and 16 regression cases](https://github.com/Nakarmi23/bikram-sambat/pull/67#issuecomment-8136593127). The PR was still open on 28 December.

My AI allowance resets. The time that maintainer spent reviewing my work was a gift. That’s why I ask every volunteer to stick around after submitting a patch.

## Thanks to those who came before us

[Token Steward](https://github.com/mainnebula/Token-Steward), [Open Agent Contribution](https://github.com/Open330/open-agent-contribution) and [OpenSauce](https://devpost.com/software/opensauce) showed how unused AI capacity could help with real open-source work. [Spare Tokens](https://github.com/LuizPiccini/spare-tokens), [Tokens of Appreciation](https://donatetokens.org/) and [Good First Token](https://goodfirsttoken.org/) explored public benefit, verifiable results and maintainer-led requests.

Thank you also to [heyzen and the volunteers on V2EX](https://www.v2ex.com/t/1265750) for showing how much can start with a simple offer to help. This is an independent initiative. We’re grateful for the example these projects and communities set.

— [@sakuramisakas-max](https://github.com/sakuramisakas-max), founder
