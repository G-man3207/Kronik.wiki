# Agent guide

The agent guide is the one page an agent needs for the golden path. The
binary embeds it, so the copy that matches a commit lives in the repository:

[docs/AGENT_GUIDE.md](https://github.com/G-man3207/Kronik/blob/main/docs/AGENT_GUIDE.md)

`kronik explain agent` prints that same text, and the MCP server exposes it
as the `kronik://agent-guide` resource. A change to the guide is a change to
the binary, which is why this page does not keep a second copy.
