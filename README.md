# mcp-bridge-dist

Temporary public hosting for the `mcp-bridge` binary used by
[docker/mcp-gateway-enterprise](https://github.com/docker/mcp-gateway-enterprise)
in `mcp-saas-stage`. The `mcp-saas` deployment mode of the gateway service
spawns Docker Cloud Sandboxes and each sandbox `wget`s
`DOCKER_GATEWAY_SBX_BRIDGE_URL` at boot to fetch the in-sandbox HTTP→stdio
bridge binary.

This is scaffolding. The production CDN setup lands in
[#1735](https://github.com/docker/mcp-gateway-enterprise/issues/1735) and
[#1736](https://github.com/docker/mcp-gateway-enterprise/issues/1736);
this repo is deleted then.

Builds are produced manually from `mcp-bridge/bridge/` per the procedure
in `mcp-bridge/RELEASE.md` in the parent repo. Releases here are
immutable per tag — never overwrite an existing tag.
