# Build a DevOps MCP Server with Llama 3.2 (Corrected Full Guide)

For an Ubuntu server with **2 CPU, 8 GB RAM**, user **amit**, Python 3.13.
This version includes every fix found during setup.

## Fixes included in this guide

| Problem you hit | Fix applied here |
|-----------------|------------------|
| `No module named 'mcp.server.fastmcp'` (mcp 2.x) | Install with `pip install "mcp[cli]<2"` |
| Virtual env folder is `.venv`, not `venv` | All paths use `/home/amit/devops-mcp/.venv/` |
| Inspector refused `HOST=0.0.0.0` | Use SSH tunnel or CLI mode (override is optional and risky) |
| Running as `root` | Run everything as `amit` |
| "Connection closed" in `client.py` | Caused by the server crashing; test the server alone first (Step 7) |

---

## How it works

```
You -> client.py -> Llama 3.2 (Ollama) -> "call disk_usage"
                |
                +--> MCP server (server.py) runs it -> result -> Llama -> answer
```

Final folder layout:

```
/home/amit/devops-mcp/
├── .venv/
├── server.py
└── client.py
```

---

## Step 1: Work as user `amit`

If you are logged in as `root`, fix ownership and switch:

```bash
mkdir -p /home/amit/devops-mcp
chown -R amit:amit /home/amit/devops-mcp
su - amit
```

If `amit` needs sudo, run once as root: `usermod -aG sudo amit`.

Confirm you are not root:

```bash
whoami        # should print: amit
```

---

## Step 2: Install system packages

```bash
sudo apt update
sudo apt install -y python3 python3-venv python3-pip curl
```

Optional, only for the Inspector (Step 8):

```bash
sudo apt install -y nodejs npm
```

---

## Step 3: Install Ollama and pull Llama

```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama pull llama3.2
```

`llama3.2` is the 3B model (about 2 GB). Test it:

```bash
ollama run llama3.2 "Say hello in one sentence"
```

Exit with `/bye`. Check the service is running:

```bash
systemctl status ollama --no-pager
```

---

## Step 4: Create the virtual environment

```bash
cd /home/amit/devops-mcp
python3 -m venv .venv
source .venv/bin/activate
```

Install the libraries. **The `<2` pin is the important fix:**

```bash
pip install "mcp[cli]<2" ollama
```

Verify the version:

```bash
pip show mcp | grep Version
```

It must show `1.x.x`. If it shows `2.x.x`, run:

```bash
pip install --force-reinstall "mcp[cli]<2"
```

---

## Step 5: Create the MCP server

Create `/home/amit/devops-mcp/server.py`:

```python
import subprocess
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("devops")

ALLOWED_SERVICES = {"nginx", "docker", "ssh"}  # only these can be inspected


def run(cmd: list[str], timeout: int = 15) -> str:
    """Run a command safely (no shell) and return trimmed output."""
    try:
        r = subprocess.run(cmd, capture_output=True, text=True, timeout=timeout)
        return (r.stdout + r.stderr)[-5000:]
    except Exception as e:
        return f"Error: {e}"


@mcp.tool()
def disk_usage() -> str:
    """Show disk usage."""
    return run(["df", "-h"])


@mcp.tool()
def memory_usage() -> str:
    """Show RAM usage."""
    return run(["free", "-h"])


@mcp.tool()
def top_processes() -> str:
    """Show the top 10 processes by CPU."""
    return run(["bash", "-c", "ps aux --sort=-%cpu | head -n 11"])


@mcp.tool()
def open_ports() -> str:
    """Show listening network ports."""
    return run(["ss", "-tulpn"])


@mcp.tool()
def service_status(name: str) -> str:
    """Show status of an allowed systemd service."""
    if name not in ALLOWED_SERVICES:
        return f"Service not allowed. Allowed: {sorted(ALLOWED_SERVICES)}"
    return run(["systemctl", "status", name, "--no-pager", "-n", "20"])


@mcp.tool()
def service_logs(name: str, lines: int = 50) -> str:
    """Show recent logs of an allowed service."""
    if name not in ALLOWED_SERVICES:
        return f"Service not allowed. Allowed: {sorted(ALLOWED_SERVICES)}"
    lines = min(lines, 200)
    return run(["journalctl", "-u", name, "-n", str(lines), "--no-pager"])


@mcp.tool()
def docker_ps() -> str:
    """List running Docker containers."""
    return run(["docker", "ps", "--format", "table {{.Names}}\t{{.Status}}\t{{.Image}}"])


if __name__ == "__main__":
    mcp.run()  # stdio transport (default)
```

---

## Step 6: Create the client for Llama

Create `/home/amit/devops-mcp/client.py`:

```python
import asyncio
import ollama
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client

MODEL = "llama3.2"

SERVER = StdioServerParameters(
    command="/home/amit/devops-mcp/.venv/bin/python",
    args=["/home/amit/devops-mcp/server.py"],
)

SYSTEM = (
    "You are a DevOps assistant on an Ubuntu server. "
    "Use the provided tools to get real data. Never guess system information. "
    "Keep answers short."
)

OPTIONS = {"temperature": 0.1, "num_ctx": 4096}

# Tools that change things must be confirmed by you (none yet)
DANGEROUS = {"restart_service"}


async def main():
    async with stdio_client(SERVER) as (read, write):
        async with ClientSession(read, write) as session:
            await session.initialize()

            # Convert MCP tools into the format Ollama expects
            mcp_tools = (await session.list_tools()).tools
            tools = [
                {
                    "type": "function",
                    "function": {
                        "name": t.name,
                        "description": t.description or "",
                        "parameters": t.inputSchema,
                    },
                }
                for t in mcp_tools
            ]

            client = ollama.AsyncClient()
            messages = [{"role": "system", "content": SYSTEM}]

            while True:
                question = input("\nyou> ").strip()
                if question in {"exit", "quit"}:
                    break
                messages.append({"role": "user", "content": question})

                resp = await client.chat(
                    model=MODEL, messages=messages, tools=tools, options=OPTIONS
                )

                # Keep going while the model asks for tools
                while resp.message.tool_calls:
                    messages.append(resp.message)
                    for call in resp.message.tool_calls:
                        name = call.function.name
                        args = dict(call.function.arguments)
                        print(f"[tool] {name}({args})")

                        if name in DANGEROUS:
                            ok = input(f"Allow {name}({args})? [y/N] ").lower()
                            if ok != "y":
                                messages.append({
                                    "role": "tool",
                                    "tool_name": name,
                                    "content": "User denied this action.",
                                })
                                continue

                        result = await session.call_tool(name, args)
                        text = "\n".join(
                            c.text for c in result.content if hasattr(c, "text")
                        )
                        messages.append({
                            "role": "tool",
                            "tool_name": name,
                            "content": text[:3000],  # keep small for the 3B model
                        })
                    resp = await client.chat(
                        model=MODEL, messages=messages, tools=tools, options=OPTIONS
                    )

                print(f"\nllama> {resp.message.content}")
                messages.append(resp.message)


asyncio.run(main())
```

---

## Step 7: Test the server alone first

Always do this before `client.py`. A crash in `server.py` shows up as the confusing "Connection closed" error in the client.

```bash
cd /home/amit/devops-mcp
source .venv/bin/activate
python server.py
```

- If it starts with no output and waits, it works. Press `Ctrl+C`.
- If you see a traceback, fix that first (most often the `mcp<2` version issue from Step 4).

Check the files and paths exist:

```bash
ls -l /home/amit/devops-mcp/.venv/bin/python /home/amit/devops-mcp/server.py
```

---

## Step 8: Test the tools without a browser (CLI mode)

Best choice for a headless server:

```bash
cd /home/amit/devops-mcp
source .venv/bin/activate

# List the tools
npx @modelcontextprotocol/inspector --cli python server.py --method tools/list

# Call a tool
npx @modelcontextprotocol/inspector --cli python server.py \
  --method tools/call --tool-name disk_usage

# Call a tool with an argument
npx @modelcontextprotocol/inspector --cli python server.py \
  --method tools/call --tool-name service_status --tool-arg name=nginx
```

If options are not recognized, run `npx @modelcontextprotocol/inspector --help`.

---

## Step 9 (optional): Use the web Inspector over an SSH tunnel

The Inspector refuses `HOST=0.0.0.0` on purpose, because its backend can start processes on your server. Keep it on localhost and tunnel instead.

**On the server:**

```bash
cd /home/amit/devops-mcp
source .venv/bin/activate
npx @modelcontextprotocol/inspector python server.py
```

It prints a URL like `http://localhost:6274/?MCP_PROXY_AUTH_TOKEN=...`. Leave it running.

**On your own computer** (second terminal):

```bash
ssh -L 6274:127.0.0.1:6274 -L 6277:127.0.0.1:6277 amit@34.60.198.223
```

On Google Cloud you can also use:

```bash
gcloud compute ssh INSTANCE_NAME --zone YOUR_ZONE -- -L 6274:127.0.0.1:6274 -L 6277:127.0.0.1:6277
```

Then open the printed `localhost:6274` URL (with the token) in your own browser.

### Not recommended: bind to all interfaces

Your server has a public IP, so this exposes a tool that can run processes to the internet. Only use it with a firewall rule that allows **your own IP only**:

```bash
DANGEROUSLY_BIND_ALL_INTERFACES=true \
HOST=0.0.0.0 \
ALLOWED_ORIGINS=http://34.60.198.223:6274 \
npx @modelcontextprotocol/inspector python server.py
```

- Add a Google Cloud firewall rule (VPC network, Firewall) for TCP 6274 and 6277 from your home IP only, never `0.0.0.0/0`. Remove it when finished.
- Never set `DANGEROUS_OMIT_AUTH=true`.

---

## Step 10: Run the Llama client

```bash
cd /home/amit/devops-mcp
source .venv/bin/activate
python client.py
```

Try:

- `how much disk space is left?`
- `how much free memory do I have?`
- `is nginx running?`
- `show the last 20 nginx log lines`
- `which ports are open?`

You will see `[tool] ...` lines each time Llama calls your MCP server. Type `exit` to quit.

---

## Step 11: Permissions (only if needed)

```bash
# Docker tool (docker group is effectively root access, so only if needed)
sudo usermod -aG docker amit

# Journal logs for services
sudo usermod -aG systemd-journal amit
```

Log out and back in for group changes to apply.

---

## Step 12 (optional): Use the server from another computer

### Option A: stdio over SSH (safest, no open ports)

```bash
ssh-keygen -t ed25519
ssh-copy-id amit@34.60.198.223
```

MCP client config:

```json
{
  "mcpServers": {
    "devops": {
      "command": "ssh",
      "args": [
        "amit@34.60.198.223",
        "/home/amit/devops-mcp/.venv/bin/python",
        "/home/amit/devops-mcp/server.py"
      ]
    }
  }
}
```

### Option B: HTTP server through an SSH tunnel

Change the last line of `server.py` to:

```python
mcp.run(transport="streamable-http")  # serves on 127.0.0.1:8000/mcp
```

Create `/etc/systemd/system/devops-mcp.service`:

```ini
[Unit]
Description=DevOps MCP Server
After=network.target

[Service]
User=amit
WorkingDirectory=/home/amit/devops-mcp
ExecStart=/home/amit/devops-mcp/.venv/bin/python server.py
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now devops-mcp
sudo systemctl status devops-mcp --no-pager
```

From your computer, open a tunnel and connect to `http://127.0.0.1:8000/mcp`:

```bash
ssh -L 8000:127.0.0.1:8000 amit@34.60.198.223
```

Never expose port 8000 directly to the internet.

---

## Optional: use mcp 2.x instead of 1.x

Only if you want the newer version. In `server.py`, change the import and the server line:

```python
from mcp.server.mcpserver import MCPServer

mcp = MCPServer("devops")
```

and install with `pip install -U mcp`. Other APIs changed too, so `client.py` may need edits. See the migration guide at https://py.sdk.modelcontextprotocol.io/v2/migration/

---

## Performance expectations (2 CPU, 8 GB RAM)

| Item | Expectation |
|------|-------------|
| RAM use | Llama 3.2 3B about 2-3 GB, MCP server under 100 MB |
| Speed | A few tokens per second; answers take 10-60 seconds |
| Tool calling | Small models sometimes pick the wrong tool or ignore results |

Tips to improve reliability:

- Keep tool descriptions short and clear
- Expose only 5 to 8 tools
- Use simple argument types
- Keep `temperature` low
- Try `qwen3:4b` (`ollama pull qwen3:4b`), which often handles tools better; change `MODEL` in `client.py`

---

## Security rules

- **Start read-only.** The tools above only inspect, they change nothing.
- **Never add a generic "run any command" tool.** A weak model can be tricked, for example by malicious text inside a log file.
- **Use allowlists** like `ALLOWED_SERVICES` and avoid `shell=True`.
- **Never run as root.** Use `amit`.
- **Add action tools carefully.** Make each one narrow (restart one specific service) and keep the confirmation prompt in `client.py`.

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `No module named 'mcp.server.fastmcp'` | You have mcp 2.x. Run `pip install --force-reinstall "mcp[cli]<2"` |
| `Connection closed` in `client.py` | `server.py` crashed. Run `python server.py` alone to see the real error |
| `ModuleNotFoundError` | Run `source .venv/bin/activate` first |
| `Refusing to bind HOST="0.0.0.0"` | Use the SSH tunnel (Step 9) or CLI mode (Step 8) |
| Connection refused to Ollama | `sudo systemctl start ollama` and check `ollama list` |
| Model ignores tools | Lower temperature, simplify descriptions, or try `qwen3:4b` |
| Permission denied on docker | Add `amit` to the `docker` group and log in again |
| `journalctl` shows nothing | Add `amit` to `systemd-journal` and log in again |
| Permission errors on files | `sudo chown -R amit:amit /home/amit/devops-mcp` |
| Slow answers | Normal on CPU; use a smaller model or shorter prompts |

---

## Ideas for more tools

- Read specific log files (limited to `/var/log/`)
- Git status or pull for a specific repo
- Restart one allowed service (with confirmation)
- Check SSL certificate expiry
- Run backups and report the result
- Query Prometheus or Kubernetes

---

## Quick checklist

- [ ] Working as `amit`, not root
- [ ] System packages installed
- [ ] Ollama installed and `llama3.2` pulled
- [ ] `.venv` created and activated
- [ ] `mcp[cli]<2` and `ollama` installed (version shows 1.x)
- [ ] `server.py` created and runs alone without errors
- [ ] CLI test lists the tools
- [ ] `client.py` created with `.venv` paths
- [ ] `python client.py` answers a question using a tool
- [ ] Docker and journal permissions set (if needed)
- [ ] Remote access configured (if needed)
