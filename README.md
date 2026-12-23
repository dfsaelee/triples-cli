# triples-cli
Ever want to watch the latest TripleS content without moving away from your command line, in a quick, cached, API-limited way? This is for you... (cricket noises)

![Terminal recording of triples interactive mode](docs/terminal-demo.gif)

## Installation / Setup
Make sure you have Go installed

```
# Build
go build ./cmd/triples 

# Install to $GOPATH/bin or $GOBIN 
go install ./cmd/triples 
```
Verify Installation 
```
which triples
```

If `triples` is not found, add Go's bin directory to your PATH in `~/.zshrc` or `~/.bashrc`:
```
export PATH="$HOME/go/bin:$PATH"
```

Set a YouTube data API v3 key as an environment variable:
```
# Bash / Zsh
export YOUTUBE_API_KEY=<YOUR_API_KEY>
```

## Usage
Without the `-s` flag, triples runs in interactive mode. Press `j` to browse older videos (up to 50), `k` to return toward the newest video, and `q` to quit.

## Command-Line Flags

| Flag | Description | Default |
|--------|------------|---------|
| `-ch <channel-name>` | Specify the YouTube channel handle. | `triplescosmos` |
| `-health` | Run a quick health check to verify API key, network connectivity, and cache status. | false |
| `-s` | Run command in short mode to display one video | false |