# fediverse_osint
OSINT on fediverse Instances

Fediverse is catching up like wild fire. We need to some basic tooling to understand how things are working. Due to the open nature of protocols a lot of details are available if you check the right api.

This tool as of now performs following activities.

Current Status:

- [X] Check if a given domain belongs to fediverse or not
- [X] Check if a given username belongs to the given server or not
- [X] Hunt for a username across known discoverable fediverse servers

Future Scope:

- [ ] Extract User profile details and URL's.
- [ ] If url is verified on mastodon instances mark them as such
and more...

## Usage

```bash
# Check if a domain / user is part of the fediverse and extract details
python fediverse_osint.py -i <url-or-@user@domain>

# Hunt for a username across all known fediverse servers (slow, thorough)
python fediverse_osint.py -s <username>

# Fast search via an instance's Mastodon API v2 (results are instance specific)
python fediverse_osint.py -a <query>
python fediverse_osint.py -a <query> --instance infosec.exchange

# Update the local list of known nodes (nodes.json) from fediverse.party
python fediverse_osint.py -u          # only if older than 10 hours
python fediverse_osint.py -u -f       # force update
```
