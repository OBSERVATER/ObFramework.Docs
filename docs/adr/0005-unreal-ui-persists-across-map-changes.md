---
status: accepted
---

# Preserve application-owned Unreal UI across map changes

The Unreal adapter keeps the UI root, open and cached windows, and their paired Views when the same game application and local player travel to another map. The root uses a viewport slot that survives world removal, and the adapter refreshes the retained widgets' player context when the local player's controller changes. This preserves View identity and navigation across maps, matching the application-owned UI behavior in Unity and Godot.
