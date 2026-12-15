# IbisPanel Wings

Wings runs Docker workloads for IbisPanel and provides server files, console streams, SFTP, backups and resource reporting. This repository derives from upstream Pterodactyl Wings v1.13.3. See [upstream provenance](UPSTREAM.md) and the [original MIT notice](LICENSE.upstream).

Build for the Linux node using the Go version in go.mod:

    go test ./...
    go build -trimpath -o wings .
    ./wings version

The binary keeps the wings command. See [the Wings development notes](IBISPANEL.md) for the retained config locations and transport identifiers.

Project information is available at [ibispanel.online](https://ibispanel.online).
