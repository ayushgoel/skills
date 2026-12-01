# Technical Visuals

Use visuals to give readers a mental model they can carry into the detail.
Put each figure near the claim or explanation it helps the reader understand.
Choose views around the problem and the audience.

| Reader's question | Useful view |
| --- | --- |
| What changes if we choose this option? | Before and after or parallel paths, with the same boundary and labels so the change stands out. |
| What are the main pieces and how do they connect? | A simple block diagram with the components, connections, and boundaries the reader needs to understand. |
| How does this actually work? | Follow one request, record, or user journey. Use a sequence when order, replies, or retries matter. |
| What is this thing and how does it change? | Concept map, relationship diagram, or lifecycle. Use one example to distinguish objects, identifiers, and versions when they are easy to confuse. |
| What does the destination look like and what arrives when? | Target-state picture for a north star or project overview. Use a milestone map when order or dependencies matter to the plan. |

## Make The Point Visible

- Start with the path or relationship readers need to remember. Add a closer
  view when the mechanism needs detail. For example, show a source record,
  an internal record, and a destination object in the overview. In a separate
  flow, show which stage creates each identifier and where traceability is kept.
- Use short labels readers recognize from the text. Label arrows when the
  direction alone cannot convey what passes between stages. For a pipeline,
  showing what each stage receives, does, and produces can make ownership clear.
- Number the main path if readers benefit from following it in order. Put the
  numbers on the steps or arrows and use the same numbers in the explanation
  when it walks through the flow.
- Use alignment and grouping to make relationships easy to see. Show current,
  proposed, or optional paths with labels and a consistent visual treatment.
  Use color as a cue alongside text, line styles, or layout. Keep secondary
  detail in prose, tables, or a separate figure when it crowds the main view.
- Use a short caption to say what the reader should notice. Give meaningful
  figures alt text that conveys the key relationship or change. Keep essential
  guarantees, conditions, and exact contracts available as text.

## Choose The Visual Format

| Format | Prefer it when |
| --- | --- |
| Confluence whiteboard | Readers will edit a block diagram or system map. Keep components, labels, and connectors editable and embed the board in the document. |
| Mermaid | Message order, responses, or retries matter. Prefer it for sequence diagrams. It also works for compact state models and flows where text source is easy to maintain. |
| Image | Readers need an at-a-glance component view or a composed, colorful illustration of an idea, such as a project poster or North Star. Keep labels and relationships simple. |

A high-level design can open with an image or whiteboard view, then use Mermaid
for a sequence that needs more detail. Choose the format each figure needs and
use the [Confluence guidance](confluence-visuals.md) to embed it. In Markdown
that supports Mermaid, keep the diagram in a fenced `mermaid` block.

- For a static diagram with exact technical labels and relationships, render it
  from an editable source and keep that source accessible. Use illustrative
  imagery for concepts, screenshots or mockups for interfaces, and charts
  rendered from source data for quantitative claims.
- Check labels, arrow direction, order, boundaries, and status against the
  design. Inspect the rendered visual at the document's reading width and
  check contrast against the page background. If it is cramped, reduce the
  scope of the view or split it. Verify that the final document displays the
  visual and keeps its caption and links.
