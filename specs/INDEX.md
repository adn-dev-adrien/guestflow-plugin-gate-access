# Specs — index

The specs of what this repository does: the spec answers *why*, the code answers *what*. Paths and method are those of
GuestFlow ([specs/README.md](https://github.com/adn-dev-adrien/guestFlow/blob/master/specs/README.md)); a spec cited but absent here is one of GuestFlow.
Paths `server/src/plugins/…` and `client/src/plugins/…` are where GuestFlow lays this repository.

## guest-app

- `gate-access-sowel-connector` — Sowel pulls the list of gate keys (create/revoke, `stay` block, every property — contract v4) and posts outcomes; signed responses, alerts, SAS and fiche display. GuestFlow never calls the house. Code: `server/src/plugins/gate-access/keys.js`, `server/src/plugins/gate-access/index.js`.
