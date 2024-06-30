**Cosmos** is a WebGL Force Graph layout algorithm and rendering engine. All the computations and drawing are happening on the GPU in fragment and vertex shaders avoiding expensive memory operations.

It enables real-time simulation of network graphs consisting of hundreds of thousands of nodes and edges on modern hardware.

![](https://user-images.githubusercontent.com/755708/173392407-9b05cbb6-d39e-4c2c-ab41-50900cfda823.mp4)

### Quick Start

Install the package:

```bash
npm install @cosmograph/cosmos
```

Get the data, [configure](https://github.com/cosmograph-org/cosmos/wiki/Cosmos-v2-configuration) the graph and run the simulation:
```javascript
import { Graph } from '@cosmograph/cosmos'
import { pointPositions, links } from './data'

const canvas = document.querySelector('canvas')
const config = {
  simulation: {
    repulsion: 0.5,
  },
  renderLinks: true,
  events: {
    onClick: pointIndex => { console.log('Clicked point index: ', pointIndex) },
  },
  /* ... */
}

const graph = new Graph(canvas, config)

graph.setPointPositions(pointPositions)
graph.setLinks(links)
graph.render()
```

Where `pointPositions` - an array of `[x1, y1, x2, y2, x3, y3]` and `links` an array of `[sourceIndex1, targetIndex1, sourceIndex2, targetIndex2, sourceIndex3, targetIndex3]`.

> **Note**
> If your canvas element has no width and height styles (either CSS or inline) Cosmos will automatically set them to 100%.

### Examples
- [Basic Set-Up](https://stackblitz.com/edit/how-to-use-cosmos?file=src%2Fmain.ts)
- [Adding Node Labels](https://stackblitz.com/edit/cosmos-node-labels?file=src%2Fmain.ts) (via [`@interacta/css-labels`](https://www.npmjs.com/package/@interacta/css-labels))