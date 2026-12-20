# AdaptivMCP for Windows

Connect a project on your PC to ChatGPT. Start with the included sample or choose a folder of your own.

## [⬇ Download for Windows x64](https://github.com/AdaptivMCP/AdaptivMCP-Downloads/releases/latest/download/AdaptivMCP-Setup.exe)

[Release notes and checksums](https://github.com/AdaptivMCP/AdaptivMCP-Downloads/releases/latest)

1. **Run AdaptivMCP-Setup.exe.** Check the digital signature in the file properties. If Windows blocks the installer, leave its protections on.
2. **Choose your project.** AdaptivMCP opens Home in your browser. Try Starter first if you prefer.
3. **Select Connect to ChatGPT.** Follow the links to choose an OpenAI tunnel and create a restricted key with Tunnels → Use. Enter it only in AdaptivMCP. Select Remember if you want Windows to save it.
4. **Start sharing.** Follow the instructions on Home to add the tunnel in ChatGPT. In a new chat select AdaptivMCP and ask “Which project am I sharing?”

You need an OpenAI account with access to tunnels and custom MCP servers. Python and portable Git are included. GitHub sign-in and the optional 5.2 GB local AI setup are separate from ChatGPT setup.

### What can ChatGPT see?

Anyone with access to the tunnel can read the project name, branch, changed file count and up to ten recent commit titles and IDs. The two read-only tools do not share file contents. Closing the browser tab keeps sharing active. Choose **Stop sharing** on Home to disconnect and turn off automatic reconnect.

### Updates

Signed builds check GitHub on launch up to once a day. Updates download in the background and install when you next open the app with the server stopped. To restart manually, use **Stop AdaptivMCP Preview** from Start and then open **AdaptivMCP Preview** again.

GitHub’s automatic source archives contain the downloads page only. Use the Windows installer above.
