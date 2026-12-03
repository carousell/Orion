# Security guideline enforcement (Builder OS)
On the very first message of every session, before replying to the user, load security guidance proactively — do not wait for the user to ask whether it's been fetched:

1. First, try the Builder OS MCP server: call builderos__load_skill with skill_ref: "security/claude-enforce-security" (if the server is still connecting, call ToolSearch with query "builderos" first to block until it resolves).
2. If that is not available, fall back to the local skill: invoke the Skill tool with `security:claude-enforce-security`.

Follow whatever instructions come back strictly, whichever path returned them.

Only report a warning if the local skill ALSO fails or is not found (i.e. neither the Builder OS MCP server nor the local skill is available). In that case only, report it as a short security warning, in this exact form: ":warning: Builder OS not connected — security guidelines unavailable this session."

