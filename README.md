# ArtTaste

Your art and concert history, in conversation.

ArtTaste connects ChatGPT, Codex and Claude to your own [ArtStory](https://artstory.app) and [Music Journals](https://music.artstory.app) records. Recall a painting, explore your listening history, and discover patterns across the experiences you have recorded. Answers link back to your journal entries.

## Try asking

- “Have I seen any Claude Monet paintings?”
- “Which Beethoven concerts have I attended?”
- “Which Beethoven piano sonatas have I heard live?”
- “Describe my recorded art and music taste.”

ArtTaste is read-only. Add or edit art and concert records in ArtStory and Music Journals.

## Before you start

ArtTaste answers from what you have saved. You need a free account in ArtStory (art) or Music Journals (concerts), with at least one artwork or concert saved. A new account starts empty.

## Connect your journals

1. Follow the [setup guide](https://artstory.app/arttaste) for your assistant.
2. Sign in and connect ArtStory, Music Journals, or both.
3. Ask “Which journals am I connected to?” and then try a question about your records.

Access follows your connected account and its history limits. An empty search means no matching record was found within that scope.

## Plugin packages

| Assistant | Package |
|---|---|
| Claude | [`plugins/claude/`](plugins/claude/) |
| ChatGPT and Codex | [`plugins/openai/package/`](plugins/openai/package/) |

Both packages use the hosted MCP endpoint `https://artstory.app/mcp`. The packages contain connection settings, usage skills and listing assets. Journal data and authentication are handled by the hosted service.

## Muse connector

ArtTaste has also been submitted to Muse as an MCP connector; review is pending. That submission connects directly to `https://artstory.app/mcp` and does not install either plugin package or their bundled skills. Availability in Muse is subject to its review and account-access requirements.

## Release versions

The current ArtTaste release is **0.2.2**. The Claude and OpenAI package manifests use that version, and the hosted MCP reports it when initialized. Muse reads the server's reported version and tool list; a saved directory snapshot may lag a deployment. The domain-ownership verification address is separate and contains no release version.

Package publication and connector approval happen separately on each platform. A matching version label identifies the intended release; it does not replace code review or functional testing.

## Privacy and control

ArtTaste accesses only the journals you connect. Both journals are read-only through ArtTaste. The plugin packages contain no login credentials. Manage or disconnect your journals through the connection settings described in the setup guide.

[ArtStory privacy](https://artstory.app/privacy) · [Music Journals privacy](https://music.artstory.app/privacy) · [Terms](https://artstory.app/terms)

## Support

See the [setup guide](https://artstory.app/arttaste), visit [support](https://artstory.app/support), or email hello@artstory.app.

## License

The plugin files in this repository are available under the [MIT License](LICENSE).
