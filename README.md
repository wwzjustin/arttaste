# ArtTaste

Your art and concert history, in conversation.

ArtTaste connects ChatGPT, Codex and Claude to your own [ArtStory](https://artstory.app) and [Music Journals](https://music.artstory.app) records. Recall a painting, explore your listening history, and discover patterns across the experiences you have recorded. Answers link back to your journal entries.

## Try asking

- “Have I seen any Claude Monet paintings?”
- “Which Beethoven concerts have I attended?”
- “Which Beethoven piano sonatas have I heard live?”
- “Describe my recorded art and music taste.”

ArtTaste is read-only. Add or edit art and concert records in ArtStory and Music Journals.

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

## Privacy and control

ArtTaste accesses only the journals you connect. Both journals are read-only through ArtTaste. The plugin packages contain no login credentials. Manage or disconnect your journals through the connection settings described in the setup guide.

[ArtStory privacy](https://artstory.app/privacy) · [Music Journals privacy](https://music.artstory.app/privacy) · [Terms](https://artstory.app/terms)

## Support

See the [setup guide](https://artstory.app/arttaste), visit [support](https://artstory.app/support), or email hello@artstory.app.

## License

The plugin files in this repository are available under the [MIT License](LICENSE).
