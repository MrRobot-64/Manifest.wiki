# Updating containers

Rows with "Update available" have an **Update** button. It asks Portainer to pull the latest image and recreate the container (the same as Portainer's "Recreate" with "Pull latest image"), then re-checks it. Notes:

- The Portainer token's user needs rights to manage containers (a read-only user gets a clear error).
- It recreates the container with its existing settings, which works well for standalone and Compose containers. Containers that need a compose-file change to update should still be redeployed from their stack.
- Manifest refuses to update its own container.
- Only signed-in users can press Update. Set `ENABLE_UPDATES=false` to hide the button entirely.
