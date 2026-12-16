# TrustDiagram compared with Mermaid, draw.io and Lucidchart

Every diagram tool makes a trade-off. This page says plainly where TrustDiagram is better, and where another tool
fits better. It reflects the tools as we know them in December 2026; check their own documentation for details.

## The gap TrustDiagram fills

Diagram tools fall into two families:

- **Text first** (Mermaid, PlantUML): the diagram is text in the page. It is readable, reviewable in page history and
  easy for an AI assistant to write. But the tool places the boxes, and you cannot fix the layout by hand.
- **Mouse first** (draw.io, Lucidchart): you place every box exactly where you want. But the diagram is stored as a
  drawing file (XML, or a document on another service), so page history only says "the diagram changed", and an AI
  assistant cannot easily read or edit it.

TrustDiagram is both: a short YAML block in the page that you can read and write, and a full-screen editor where you
drag, connect and restyle. Every change made with the mouse is written back into the same block, to the pixel.

## Side by side

| | TrustDiagram | Mermaid | draw.io | Lucidchart |
|---|---|---|---|---|
| Where the diagram lives | YAML block in the page or note | Text block in the page or note | XML file attached to the page | Document on Lucid's service |
| Edit with the mouse | Yes, full-screen editor | No, text only | Yes | Yes |
| Control of the layout | Exact positions, or automatic | Automatic | Exact positions | Exact positions |
| Readable diff in page history | Yes, line by line | Yes | No | No |
| Readable and writable by an AI assistant | Yes, plain YAML with a published schema | Yes | Hard (verbose XML) | No |
| Checked before drawing | Yes: schema, links, layout lint | Syntax only | No | No |
| Data on shapes and display rules | Yes: rules recolor shapes and add icons where a condition holds | No | Partly (custom properties) | Yes |
| Diagram kinds | Every box-and-arrow diagram: flowcharts, swimlane processes, decision trees, org charts, networks, architecture | Many kinds, each with its own syntax and a fixed look | Almost anything | Almost anything |
| Mix kinds in one diagram | Yes, one format for all: any shape next to any other | No, one syntax per diagram kind | Yes | Yes |
| Built-in shapes | About 11,600, ready to use: 131 shapes (general, process, business, UML, C4, network, Kubernetes) and 11,447 icons from Lucide, Tabler, Material Symbols and Scaleway, sorted by category and searchable | Fixed per diagram kind | Very large libraries | Very large libraries |
| Real-time co-editing | No | No | Depends on the host | Yes |
| Where your data goes | Stays in Atlassian or in your vault | Depends on the app | Depends on the app | Lucid's servers |
| Price | Free | Free (open source) | Paid in Confluence | Paid plans |
| Obsidian | Yes, same blocks | Built in | Community plugins | No |

## When to choose another tool

- **You need a sequence diagram, a Gantt chart or a pie chart**: use Mermaid. TrustDiagram only draws box-and-arrow
  diagrams today.
- **Several people edit the same diagram at the same moment**: use Lucidchart.
- **You need a very specific stencil** (electrical, floor plans): use draw.io or Lucidchart. TrustDiagram has
  general-purpose icons and the Scaleway product icons. It does not ship the official AWS, Azure or Google Cloud
  icons, whose terms do not allow us to, but you can import a pack you download yourself, such as the AWS, Azure or Google Cloud one.

## When TrustDiagram is the better fit

- The diagram belongs to the documentation and should change with it, reviewed like the rest of the page.
- You want the precise layout of a drawing tool without giving up readable text.
- AI assistants write or update your diagrams, and you want what they write to be checked.
- The same diagram has to render identically in Obsidian and in Confluence.
- Your diagrams must not leave Atlassian or your vault.
