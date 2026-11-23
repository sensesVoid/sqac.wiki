# Graph Visualization

SQAC includes a 3D interactive visualization of cartridge entries.

## Launching

```bash
sqac serve --dir ./memory --port 8420
# Open http://localhost:8420/graph
# or the dedicated launcher:
sqac viz --dir ./memory --port 8420
```

## Features

- **Nodes**: One node per cartridge entry, colored by kind:
  - Blue: fact
  - Orange: skill
  - Green: doc
  - Purple: turn
  - Gray: generic
  - Teal: task (v1.4.0, #39c5cf)
  - Khaki: cartridge (center node)
- **Edges**: Similarity-based connections (adjustable threshold slider)
- **Cartridge center**: The cartridge itself is the central node at origin
- **Node details**: Hover for tooltip, click for focused panel with full content + connections
- **Search**: Filter nodes by key/content
- **Force layout**: Toggle force-directed animation
- **Clusters**: K-means clustering with legend
- **Timeline**: Audit log timeline (when available)
- **Export**: Save as PNG image
- **Labels**: Toggle node labels
- **Auto-rotate**: Toggle camera auto-rotation

## API

```bash
# Get graph data
curl -X POST http://localhost:8420/graph \
  -H "X-API-Key: your-key" \
  -H "Content-Type: application/json" \
  -d '{"threshold": 0.5, "max_edges": 200}'

# Response
{
  "nodes": [{"id": 0, "key": "...", "content": "...", "kind": "fact", "color": "#58a6ff", "position": [x,y,z], "is_cartridge": false}],
  "edges": [{"source": 0, "target": 1, "similarity": 0.85}],
  "dims": 1024,
  "total_entries": 100,
  "alive_entries": 95,
  "cartridge": "memory"
}
```

## Accessibility

- Skip-to-content link
- `aria-live` on loading state
- `aria-pressed` on toggle buttons
- `aria-label` on search input
- `prefers-reduced-motion` support
- Empty state message when no entries
